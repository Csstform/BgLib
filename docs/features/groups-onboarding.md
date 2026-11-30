# Groups, invites, and onboarding

This guide documents how BgLib creates a first group, resolves the active
group, lets people join by invite link, and gates first-run setup.

## Intent

Groups are the tenancy boundary for shared catalogues, plays, loans, game
nights, and wants. Every signed-in user should have an active group before using
the main app, and every group-scoped query should resolve through the same
membership checks.

## Primary codepaths

- `src/app/signup/page.tsx`
- `src/app/onboarding/page.tsx`
- `src/app/onboarding/OnboardingWizard.tsx`
- `src/app/join/[code]/page.tsx`
- `src/app/profile/page.tsx`
- `src/components/GroupSwitcher.tsx`
- `src/components/GroupSettingsCard.tsx`
- `src/components/JoinGroupCard.tsx`
- `src/components/GroupInviteCard.tsx`
- `src/components/RemoveMemberButton.tsx`
- `src/lib/group.ts`
- `src/lib/group-actions.ts`
- `src/lib/group-invite.ts`
- `src/lib/supabase/middleware.ts`

## Data model and RPCs

| Table / function | Purpose |
|------------------|---------|
| `profiles.onboarding_completed` | False for new signups until the wizard completes. Middleware redirects incomplete users to `/onboarding`. |
| `profiles.active_group_id` | Server-side active group preference. Used after the cookie check. |
| `groups` | Group name, description, invite code, creator, and creation time. |
| `group_members` | User-to-group membership and role. Roles currently used by the UI are `owner` and `member`. |
| `create_group(group_name, group_description)` | Security-definer RPC that creates a group, inserts the caller as owner, and updates `active_group_id`. |
| `join_group_by_invite(invite)` | Security-definer RPC that joins the caller to a group by invite code and makes it active. |
| `lookup_group_by_invite(invite)` | Public read RPC for `/join/<code>` so signed-out users can see the group name before joining. |

Schema support lives in:

- `supabase/migrations/003_priority_features.sql`
- `supabase/migrations/007_fix_group_create_rls.sql`
- `supabase/migrations/013_group_member_management.sql`
- `supabase/migrations/016_lookup_group_by_invite.sql`

Fresh installs through `supabase/install.sql` include all of the above.

## Signup and default group creation

Supabase Auth calls the `handle_new_user` trigger after signup. The trigger:

1. Inserts a `profiles` row using `display_name` from signup metadata, or the
   email local part as a fallback.
2. Creates a default group named `<display_name>'s Library` with an eight
   character uppercase invite code.
3. Inserts the new user as that group's `owner`.
4. Sets `profiles.active_group_id` to the new group.

Signup then redirects to:

- `/join/<invite>` when the signup URL included `?invite=<code>`
- `/library` otherwise

Middleware still enforces onboarding for new users whose
`onboarding_completed` flag is false, so a direct `/library` redirect becomes
`/onboarding` until the wizard finishes.

## Active group resolution

Use `getActiveGroupId()` for server-side active group lookup. It resolves in
this order:

1. `bglib_group_id` cookie, only if the current user is still a member.
2. `profiles.active_group_id`, only if the current user is still a member.
3. The first `group_members` row for the user.
4. `null` when the user has no groups.

`setActiveGroup(groupId)` verifies membership, updates
`profiles.active_group_id`, and writes the `bglib_group_id` cookie for one year.
Group creation and invite joins also update the cookie so subsequent navigation
uses the selected group.

## Onboarding flow

`/onboarding` requires a signed-in user and redirects completed users to
`/library`. The wizard has four steps:

1. **Group** - keep the default group, create a new group, or join with an
   invite code. An invite passed as `/onboarding?invite=<code>` pre-fills the
   join field.
2. **Games** - add games with the quick-add component, or skip. The full BGG
   collection import stays on Profile for later.
3. **App** - show install guidance and optional push/email notification toggles.
4. **Done** - call `completeOnboarding()`, set
   `profiles.onboarding_completed = true`, and route to Home.

Middleware exempts `/onboarding`, auth routes, `/join`, and `/api` from the
onboarding gate. Other app pages redirect incomplete signed-in users to
`/onboarding`.

## Invite links and joins

Invite codes are normalized by `normalizeInviteCode`:

```text
trim -> uppercase -> remove non-alphanumeric characters
```

`groupJoinPath(code)` returns `/join/<normalized-code>`, and
`groupJoinUrl(origin, code)` builds an absolute URL without a trailing slash in
the origin.

`/join/[code]` behavior:

- Signed-out visitors see signup and login links. Signup keeps the invite in
  `?invite=<code>`; login redirects back to `/join/<code>`.
- Signed-in visitors call `joinGroupByInvite(code)`. On success they redirect
  to `/library` if onboarding is complete, otherwise `/onboarding`.
- Invalid codes render an error state rather than attempting a join.

The public lookup route uses `lookup_group_by_invite` because normal `groups`
RLS only lets existing members read group rows.

## Managing groups

Profile's **Your group** section is the management surface for the active group:

- Owners can rename the group and edit its description.
- Everyone can copy/share the invite link through `GroupInviteCard`.
- Members can create another group. The new group becomes active immediately.
- When creating another group, the UI can copy the current user's collection
  into the new group via `POST /api/groups/copy-library`.
- Users can join another group with an invite code via `JoinGroupCard`.
- The top navigation `GroupSwitcher` calls `setActiveGroup()` and links to
  Profile for group management.

Leaving and removal constraints:

- A user cannot leave a group when they are its only owner.
- `leaveGroup()` deletes the caller's `group_members` row. If the left group
  was active, it switches `active_group_id` and the cookie to another remaining
  group, or clears both when none remain.
- Only owners can remove other members, and owners cannot remove another owner.
- `removeGroupMember()` also clears the removed user's active group when needed
  by selecting another remaining membership or setting it to `null`.

## Operational checklist

When deploying or debugging group onboarding:

1. Confirm migrations `003`, `007`, `013`, and `016` are present, or use the
   current `supabase/install.sql`.
2. Confirm `supabase/config.toml` keeps `auto_expose_new_tables = true` for
   local development. Without the expected grants, group reads and the
   `onboarding_completed` update can fail, which looks like an infinite
   onboarding loop.
3. Test a fresh signup and verify the user has one `profiles` row, one default
   `groups` row, and one owner `group_members` row.
4. Test an invite link while signed out and while signed in; both paths should
   land in the joined group after authentication.
5. Test switching groups before validating group-scoped features such as
   Library, Plays, Loans, and Game nights.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| New users keep returning to onboarding | Confirm `profiles.onboarding_completed` can be updated and local grants are available through `auto_expose_new_tables = true`. |
| User has no active group | Check `group_members` rows first, then `profiles.active_group_id` and the `bglib_group_id` cookie. `getActiveGroupId()` ignores stale group IDs where membership no longer exists. |
| Invite link does not show the group name | Confirm migration `016` ran and `lookup_group_by_invite` is executable by `anon` and `authenticated`. |
| Joining a valid code fails | Check `join_group_by_invite`, normalized invite-code casing, and whether the user is already a member. Existing members are handled with `on conflict do nothing`. |
| Owner cannot leave | Expected when they are the only owner. There is no in-app owner promotion flow today, so the owner must stay in that group unless an operator changes roles directly in the database. |
| Removed user still sees old group data | Confirm their `profiles.active_group_id` no longer points at the removed group and that stale browser cookies are not overriding a valid remaining membership. |
