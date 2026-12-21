# Notification delivery

This guide documents the shared push and email delivery layer used by game
nights, loans, and reminder crons.

## Intent

Notifications are best-effort delivery helpers around product workflows. They
do not decide whether a game night or loan action is valid; route handlers make
that decision first, then ask the notification layer to contact the affected
users.

Delivery has two channels:

- **Web push** for installed or push-capable browsers that opted in through
  **Game night notifications**.
- **Email** through Resend for users whose profile has email notifications on.

Either channel can be configured independently. If keys are missing, helper
functions return without throwing so product actions can still complete.

## Primary codepaths

- `src/components/ServiceWorkerRegister.tsx`
- `src/components/PushNotificationToggle.tsx`
- `src/components/EmailNotificationToggle.tsx`
- `src/app/api/push/subscribe/route.ts`
- `src/lib/push.ts`
- `src/lib/email.ts`
- `src/lib/send-game-night-invite.ts`
- `public/sw.js`
- `src/app/api/cron/game-night-reminders/route.ts`
- `src/app/api/cron/loan-reminders/route.ts`

## Data model

| Table / column | Purpose |
|----------------|---------|
| `push_subscriptions.user_id` | Owner of a browser push subscription. Cascades when the profile is deleted. |
| `push_subscriptions.endpoint` | Browser push endpoint. Unique with `user_id` so repeated opt-ins upsert the same browser. |
| `push_subscriptions.p256dh` / `auth` | Web Push encryption keys sent by the browser. |
| `profiles.email_notifications` | Per-user email preference. Defaults to `true`; `false` opts out of app email notifications. |

RLS lets users manage only their own push subscription rows. Server-side
delivery uses the Supabase service-role key because reminder crons and group
notifications need to look up other users' subscriptions and email addresses.

Schema support lives in:

- `supabase/migrations/002_extensions.sql` for `push_subscriptions` and its RLS
  policies
- `supabase/migrations/004_tier1_features.sql` for
  `profiles.email_notifications`

Fresh installs through `supabase/install.sql` include both migrations.

## Push opt-in workflow

1. `ServiceWorkerRegister` registers `/sw.js` from the root layout so the PWA
   can install and receive push events.
2. `PushNotificationToggle` is shown only when the browser supports service
   workers, `PushManager`, `Notification`, and
   `NEXT_PUBLIC_VAPID_PUBLIC_KEY` is present in the client build.
3. Turning the toggle on requests browser notification permission, registers the
   service worker if needed, subscribes through `pushManager.subscribe`, then
   posts `{ endpoint, keys }` to `POST /api/push/subscribe`.
4. The route requires a signed-in Supabase user and upserts the subscription on
   `(user_id, endpoint)`.
5. Turning the toggle off sends `DELETE /api/push/subscribe` with the endpoint,
   then calls `unsubscribe()` in the browser. If no endpoint is provided, the
   route deletes all subscriptions for the user.

The service worker expects JSON push payloads with:

```json
{
  "title": "Game night tomorrow",
  "body": "\"Friday games\" is tomorrow (Jan 2, 7:00 PM)",
  "url": "/game-nights/<id>"
}
```

Notification clicks focus an existing BgLib window on the same origin when
possible; otherwise they open the payload URL in a new window.

## Email opt-in workflow

`EmailNotificationToggle` updates `profiles.email_notifications` for the
current user. Email delivery defaults to on for profiles that do not explicitly
store `false`.

`sendEmailToUsers` sends only when both `RESEND_API_KEY` and `EMAIL_FROM` are
configured. For each target user it:

1. Reads profile preferences.
2. Skips users with `email_notifications = false`.
3. Uses `supabase.auth.admin.getUserById` to look up the account email.
4. Sends through Resend with optional attachments, such as the game-night
   `.ics` calendar file.

Because account email lookup uses the Supabase Admin API,
`SUPABASE_SERVICE_ROLE_KEY` must be present for email delivery to find
recipients.

## Delivery behavior by workflow

| Workflow | Trigger | Recipients | Channels |
|----------|---------|------------|----------|
| Game night created | `POST /api/game-nights` | Group members except the host | Push always attempted. Invite email with `.ics` attachment is sent unless the form submits `send_email: false`. |
| Game night updated | `PUT /api/game-nights/[id]` | Group members except the host | Push always attempted. Updated invite email is sent unless the form submits `send_email: false`. |
| Game night cancelled | `PATCH /api/game-nights/[id]` with `cancelled` | Group members except the host | Push and generic email through `notifyGroupMembers`. |
| Game night tomorrow reminder | `GET /api/cron/game-night-reminders` | Group members whose RSVP is not `declined` | Push and email. |
| Loan requested | `POST /api/loans` | Lender | Push and email. |
| Loan approved or declined | `PATCH /api/loans/[id]` | Borrower | Push and email. |
| Loan marked returned | `PATCH /api/loans/[id]` | The other party on the loan | Push and email. |
| Loan due reminder | `GET /api/cron/loan-reminders` | Borrower and lender | Push and email. |

`sendPushToUsers` deletes stored subscriptions when the push provider returns
`404` or `410`, which keeps stale browser endpoints from accumulating.

## Configuration checklist

| Variable | Required for | Notes |
|----------|--------------|-------|
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | Push opt-in UI and browser subscription | Must be available at build time because it is read by a client component. |
| `VAPID_PRIVATE_KEY` | Server push delivery | Must pair with the public VAPID key. |
| `VAPID_SUBJECT` | Server push delivery | Optional contact URI; defaults to `mailto:support@bglib.app`. |
| `SUPABASE_SERVICE_ROLE_KEY` | Push delivery, email address lookup, reminder crons | Required anywhere the server needs admin reads across users. |
| `RESEND_API_KEY` / `EMAIL_FROM` | Email delivery | The game-night email checkbox is disabled until both are configured. |
| `NEXT_PUBLIC_APP_URL` | Absolute links in emails and calendar URLs | Use the public HTTPS origin in production. |
| `CRON_SECRET` | Reminder endpoints | Required as `Authorization: Bearer <secret>` for cron routes. |

Generate VAPID keys locally:

```bash
npx web-push generate-vapid-keys
```

Push requires HTTPS in production. Local development can exercise the UI on
`localhost`, but phones and production browsers need the deployed HTTPS origin.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Push toggle is hidden | Browser support is missing, the page was built without `NEXT_PUBLIC_VAPID_PUBLIC_KEY`, or the unsupported fallback is being rendered. |
| Toggle shows "Notification permission denied" | The browser permission was denied. Reset the site notification permission in the browser or OS settings before trying again. |
| Push opt-in returns `401` | The user is not signed in; `/api/push/subscribe` requires a Supabase session. |
| Push opt-in returns `400` | The browser did not send `endpoint`, `keys.p256dh`, and `keys.auth`. |
| Push sends to nobody | Confirm VAPID public/private keys are both set, `SUPABASE_SERVICE_ROLE_KEY` is set, and the user has a row in `push_subscriptions`. |
| A previously subscribed browser stopped receiving push | The endpoint may have expired; `404` and `410` responses delete stale rows. Re-enable the toggle on that device. |
| Email sends to nobody | Confirm `RESEND_API_KEY`, `EMAIL_FROM`, and `SUPABASE_SERVICE_ROLE_KEY` are set, and target profiles have `email_notifications` enabled. |
| Email link points at localhost | Set `NEXT_PUBLIC_APP_URL` to the public HTTPS app URL before starting the production server. |
| Reminder route returns `401` | Pass the exact `Authorization: Bearer <CRON_SECRET>` header. |
