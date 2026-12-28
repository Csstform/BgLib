# Accounts, onboarding, and groups

This guide documents the account setup, onboarding, invite-link, active-group,
and group-management flows.

## Intent

Every signed-in user needs at least one group before they can use the shared
library. Groups scope catalogue rows, plays, loans, game nights, and member
visibility. The app therefore keeps account setup and group setup connected:

1. Supabase Auth creates the account.
2. Database triggers create a profile and a personal starter group.
3. The onboarding wizard lets the user keep that group, join a friend's group,
   add starter games, install the PWA, and opt into notifications.
4. Middleware redirects unfinished users back to onboarding until
   `profiles.onboarding_completed` is true.
5. After onboarding, the header group switcher and Profile page manage the
   active group, invites, group creation, member removal, and leaving groups.

## Primary codepaths

- `src/app/signup/page.tsx`
- `src/app/login/page.tsx`
- `src/app/forgot-password/page.tsx`
- `src/app/reset-password/page.tsx`
- `src/app/auth/callback/route.ts`
- `src/app/onboarding/page.tsx`
- `src/app/onboarding/OnboardingWizard.tsx`
- `src/app/join/[code]/page.tsx`
- `src/app/profile/page.tsx`
- `src/app/users/page.tsx`
- `src/lib/group.ts`
- `src/lib/group-actions.ts`
- `src/lib/group-invite.ts`
- `src/lib/supabase/middleware.ts`
- `src/components/GroupSwitcher.tsx`
- `src/components/GroupSettingsCard.tsx`
- `src/components/GroupInviteCard.tsx`
- `src/components/JoinGroupCard.tsx`
- `src/components/RemoveMemberButton.tsx`

## Data model and RPCs

| Object | Purpose |
|--------|---------|
| `profiles.onboarding_completed` | Middleware gate for first-run setup. Existing users were backfilled to `true`; new users start `false`. |
| `profiles.active_group_id` | Preferred group for the user. Kept in sync with the `GROUP_COOKIE` browser cookie. |
| `groups` | Group metadata, invite code, and owner creator id. RLS lets members read rows and owners update rows. |
| `group_members` | Membership and `owner` / `admin` / `member` role. Current UI uses `owner` for privileged actions. |
| `handle_new_user()` | Auth trigger that creates the profile, starter group, owner membership, and active group after signup. |
| `create_group(group_name, group_description)` | Security-definer RPC used by onboarding and Profile to atomically create a group, add the caller as owner, and make it active. |
| `join_group_by_invite(invite)` | Security-definer RPC that resolves an invite code, inserts member membership idempotently, and makes the joined group active. |
| `lookup_group_by_invite(invite)` | Public lookup used by `/join/<code>` before the visitor is a group member. |
| `is_group_member()` / `is_group_owner()` | Security-definer helpers used by RLS policies to avoid recursive group-member policy checks. |

Relevant migration files are `003_priority_features.sql`,
`006_fix_group_members_rls.sql`, `007_fix_group_create_rls.sql`,
`013_group_member_management.sql`, `014_profile_real_name.sql`, and
`016_lookup_group_by_invite.sql`. Fresh installs get the same definitions from
`supabase/install.sql`.

## Account workflow

Signup uses `supabase.auth.signUp` with `display_name` metadata. The database
trigger reads that value, creates the profile, creates a starter group named
`<display_name>'s Library`, makes the user an `owner`, and stores the starter
group as `profiles.active_group_id`.

If signup started from an invite link, `/signup?invite=<code>` redirects to
`/join/<code>` after the Auth user is created. Otherwise signup redirects to
`/library`; middleware then sends unfinished users to `/onboarding`.

Login accepts an optional `redirect` query parameter, but only follows safe
relative paths that start with `/` and not `//`. Password reset sends Supabase's
reset email to `/auth/callback?next=/reset-password`; the callback exchanges
the code for a session before showing `/reset-password`.

## Onboarding gate

`src/lib/supabase/middleware.ts` enforces two gates:

| Gate | Behavior |
|------|----------|
| Protected routes | Anonymous users are redirected to `/login?redirect=<path>` for app routes such as `/profile`, `/add-game`, `/loans`, `/picker`, and `/plays`. |
| Onboarding | Signed-in users with `profiles.onboarding_completed = false` are redirected to `/onboarding` unless the path is explicitly exempt. |

Onboarding-exempt paths include `/onboarding`, `/login`, `/signup`,
`/forgot-password`, `/reset-password`, `/join`, `/auth`, and `/api`.

The wizard always starts at the group step:

1. **Group**: keep the starter group, create a different group, or join by
   invite code. An `invite` query parameter pre-fills the join field.
2. **Games**: quick-add starter games for the selected group.
3. **App**: show PWA install guidance and notification toggles.
4. **Done**: `completeOnboarding()` marks the profile complete and sends the
   user to the home page.

Until onboarding is complete, routes outside the exempt list will bounce back to
the wizard. For example, the onboarding quick-add UI is the safe place to add
starter games; direct navigation to `/add-game` is intentionally blocked until
the wizard is finished.

## Invite links

Invite codes are normalized by `normalizeInviteCode`: trim whitespace, uppercase,
and remove non-`A-Z0-9` characters. Generated codes are eight uppercase
alphanumeric characters.

Owners and members share invites from the Profile page's group section:

- Copy code writes only the invite code.
- Copy/share message includes the group name, invite code, and a `/join/<code>`
  URL.
- The URL uses `NEXT_PUBLIC_APP_URL` when configured, otherwise the browser
  origin.

`/join/<code>` uses `lookup_group_by_invite` so visitors can see the target
group name without already being members. Anonymous visitors can sign up with
the invite preserved or sign in with a redirect back to the join route.
Authenticated visitors are joined through `joinGroupByInvite`, then redirected
to `/library` if onboarding is complete or `/onboarding` if it is not.

## Active group resolution

Server reads use `getActiveGroupId()`:

1. Use the `GROUP_COOKIE` value if the user is still a member of that group.
2. Otherwise use `profiles.active_group_id` if it is still a valid membership.
3. Otherwise fall back to the first membership row.
4. Return `null` if the user belongs to no groups.

`setActiveGroup()` verifies membership before updating both
`profiles.active_group_id` and the `GROUP_COOKIE`. `GroupSwitcher` calls this
from the header. Creating or joining a group also makes that group active.

When a user leaves a group, or an owner removes a member, the code checks whether
the removed group was the affected user's active group. If so, it moves that
user to another membership when one exists, otherwise clears
`profiles.active_group_id`; self-leave also deletes the cookie when no groups
remain.

## Group management rules

Profile's **Your group** section exposes the main group actions:

| Action | Who can do it | Constraints |
|--------|---------------|-------------|
| Rename group / description | Active group owner | Empty group names are rejected. |
| Create another group | Any signed-in member | New group becomes active. The UI can copy the creator's collection from the previous group. |
| Join another group | Any signed-in user with an invite code | Joining an existing membership is idempotent and still switches active group. |
| Leave group | Any member | The only owner cannot leave until another owner exists. |
| Remove member | Active group owner | Owners cannot remove themselves through this action and cannot remove another owner. |

Owners and members are listed at `/users`. The member page counts how many games
each member owns in the active group and shows owner-only removal controls.

## Operational checklist

When deploying or debugging account and group setup:

1. Confirm the Supabase project has the base schema plus migrations through
   `016_lookup_group_by_invite.sql`, or has run `supabase/install.sql`.
2. Confirm Auth signup triggers are installed; new signups should immediately
   get a `profiles` row, starter `groups` row, owner `group_members` row, and
   `profiles.active_group_id`.
3. Keep `supabase/config.toml` `auto_expose_new_tables = true` for local
   development. Missing grants often show up as an onboarding loop because group
   reads or the profile completion update fail.
4. Set `NEXT_PUBLIC_APP_URL` in production so copied invite messages point at
   the public HTTPS origin instead of the current browser origin.
5. Configure Supabase Auth redirect URLs to allow
   `<app-origin>/auth/callback` for password reset emails.
6. After changing RLS or group RPCs, test creating a user, joining by invite as
   a second user, switching groups, leaving a group, and removing a non-owner
   member.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| New user keeps returning to onboarding | Verify `profiles.onboarding_completed` can be updated and local anon/authenticated table grants were created. See `supabase/README.md` for the `auto_expose_new_tables` note. |
| Signup succeeded but no group exists | Check the `handle_new_user()` trigger and Supabase Auth trigger logs; the starter group is created in the database trigger, not the client. |
| Invite link says no group uses the code | Confirm the code after normalization and that `lookup_group_by_invite(text)` is installed and granted to `anon` and `authenticated`. |
| User joins a group but still sees old data | Confirm `setActiveGroup()` or `join_group_by_invite()` updated `profiles.active_group_id`; clear the `GROUP_COOKIE` if it points at a stale membership. |
| Owner cannot leave | Expected when they are the only owner. The current UI has no ownership-transfer flow, so keep the owner in the group or use trusted admin tooling to adjust roles. |
| Password reset link returns to login | Confirm the Supabase redirect allowlist includes `/auth/callback` on the deployed origin and that the link has not expired. |
