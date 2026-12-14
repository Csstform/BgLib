# Groups, onboarding, and invites

This guide documents how BgLib creates groups, guides first-run setup, joins
members by invite code, and decides which group a request is scoped to.

## Intent

Groups are the tenancy boundary for the app. A group owns its catalogue, game
nights, plays, loans, wants, and membership. Every signed-in user should have an
active group before using the main app, and every group-scoped query should use
that active group instead of trusting a group id from the browser.

## Primary codepaths

- `src/lib/group.ts`
- `src/lib/group-actions.ts`
- `src/lib/group-invite.ts`
- `src/lib/supabase/middleware.ts`
- `src/app/onboarding/page.tsx`
- `src/app/onboarding/OnboardingWizard.tsx`
- `src/app/join/[code]/page.tsx`
- `src/app/profile/page.tsx`
- `src/components/GroupSwitcher.tsx`
- `src/components/GroupSettingsCard.tsx`
- `src/components/GroupInviteCard.tsx`
- `src/components/JoinGroupCard.tsx`

## Data model

| Table / column | Purpose |
|----------------|---------|
| `groups` | Group library and membership container. `invite_code` is unique and shareable. |
| `group_members` | Membership rows with `owner`, `admin`, or `member` roles. |
| `profiles.active_group_id` | Server-side default group for the signed-in user. |
| `profiles.onboarding_completed` | Middleware gate for the first-run wizard. |
| `games.group_id` and related feature tables | Scope catalogue and activity data to one group. |

Schema support lives in:

- `supabase/migrations/003_priority_features.sql` for groups, membership,
  active group, onboarding, default signup groups, and `join_group_by_invite`
- `supabase/migrations/007_fix_group_create_rls.sql` for the `create_group`
  RPC used by the UI
- `supabase/migrations/013_group_member_management.sql` for owner removal of
  non-owner members
- `supabase/migrations/016_lookup_group_by_invite.sql` for public invite-link
  previews

Fresh installs through `supabase/install.sql` include these migrations.

## Signup and onboarding workflow

New users are handled by the database `handle_new_user` trigger. It creates:

1. a `profiles` row
2. a personal default group named from the display name
3. an owner `group_members` row
4. `profiles.active_group_id` pointing at that new group

New profiles start with `onboarding_completed = false`. Middleware redirects
signed-in users to `/onboarding` until that flag is set, except for auth,
signup/login, `/join`, `/api`, and onboarding routes.

The onboarding wizard has four steps:

1. **Group** - continue with the default group, create another group with
   `createGroup`, or join a friend's group with `joinGroupByInvite`.
2. **Games** - add a few games through the onboarding quick-add component, or
   skip. The full `/add-game` route is protected until onboarding is complete.
3. **App** - show install guidance and optional push/email notification toggles.
4. **Done** - call `completeOnboarding`, then route into the app.

Existing users backfilled by migration `003` are marked onboarded so older
accounts are not forced through the wizard.

## Invite links and join flow

Group invites can be shared from Profile -> **Your group**:

- `GroupInviteCard` copies the raw invite code, a complete message, or uses the
  Web Share API when available.
- Join URLs use `NEXT_PUBLIC_APP_URL` when set. In the browser, the component
  falls back to `window.location.origin`.
- `normalizeInviteCode` trims input, uppercases it, and strips non-alphanumeric
  characters before building `/join/<code>`.

`/join/[code]` supports both anonymous and signed-in users:

1. The route normalizes the code and calls `lookup_group_by_invite`. This RPC is
   `security definer` because normal group RLS only lets members read group
   rows.
2. Signed-out visitors see the group name when the code is valid, then choose
   signup with `?invite=<code>` or login with `redirect=/join/<code>`.
3. Signed-in visitors call `joinGroupByInvite`. On success they are redirected
   to `/library` if onboarding is complete, otherwise `/onboarding`.
4. Invalid codes render a retry message and do not expose any private group
   data beyond the absence of a match.

Members can also join another group from Profile by entering an invite code in
`JoinGroupCard`. Joining a group switches the active group immediately.

## Active group resolution

`getActiveGroupId` decides the current group in this order:

1. `bglib_group_id` cookie, if it still belongs to the signed-in user
2. `profiles.active_group_id`, if it still belongs to the signed-in user
3. the first remaining `group_members` row

`setActiveGroup` validates membership, updates `profiles.active_group_id`, sets
the `bglib_group_id` cookie for one year, and revalidates the app layout. The
header `GroupSwitcher` uses this action when a user belongs to multiple groups.

Feature routes should continue to call `getActiveGroupId` or `requireGroupId`
server-side. Do not accept a client-supplied group id for mutations unless the
route also verifies that the current user belongs to that group.

## Group management

Profile -> **Your group** exposes the management surface:

| Action | Who can use it | Behavior |
|--------|----------------|----------|
| Rename group / description | Owners | Updates the `groups` row through `renameGroup`. |
| View members | Members | Opens `/users` scoped to the active group. |
| Share invite | Members | Copies or shares the group's invite code/link. |
| Create another group | Members | Calls `createGroup` and switches to the new group. |
| Copy my collection on create | Members | Calls `POST /api/groups/copy-library` with `mode = my_collection`. |
| Join another group | Members | Calls `joinGroupByInvite` and switches active group. |
| Leave group | Members | Deletes the caller's membership unless they are the sole owner. |
| Remove member | Owners | Removes non-owner members from `/users`; owners cannot remove themselves through this action. |

Leaving or removing a member clears or changes `active_group_id` when the removed
group was active. Users who leave their last group are sent back to Profile so
they can join another group.

## Operational checklist

When deploying or debugging group setup:

1. Confirm migrations `003`, `007`, `013`, and `016` have run, or use a fresh
   `supabase/install.sql` install.
2. Confirm Supabase grants are intact for public tables and RPCs. Locally,
   `supabase/config.toml` must keep `auto_expose_new_tables = true`.
3. Sign up with a new test user and verify a default group, owner membership,
   and `active_group_id` are created.
4. Visit a protected route before completing onboarding and verify it redirects
   to `/onboarding`.
5. Share `/join/<code>` in a signed-out browser session and verify signup/login
   returns to the join flow.
6. Switch groups from the header and verify group-scoped pages change data.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| New user loops back to onboarding | Verify group reads and the profile `onboarding_completed` update are not blocked by Supabase grants/RLS. |
| Invite link says no group exists | Normalize the code, then confirm `lookup_group_by_invite` exists and is executable by `anon` and `authenticated`. |
| Signed-in user joins but sees the wrong library | Check that `setActiveGroup` updated both `profiles.active_group_id` and the `bglib_group_id` cookie. |
| User cannot create a group | Confirm the `create_group(text, text)` RPC from migration `007` is installed and executable by `authenticated`. |
| Owner cannot leave a group | Expected when they are the only owner; another owner must exist before the last owner can leave. |
| Removed member still sees a group briefly | Refresh the app; membership checks should reject stale active-group cookies and fall back to another membership. |
