# Groups and onboarding

This guide documents how BgLib creates the first group for a new account, gates
new users through onboarding, and lets members join, switch, and manage groups.

## Intent

Groups are the app's sharing boundary. A group owns one catalogue plus related
plays, loans, wants, and game nights. Every signed-in user should have an active
group before using those workflows, so onboarding focuses on:

1. creating or joining a group
2. adding a few starter games
3. installing the PWA and enabling optional notifications

## Primary codepaths

- `src/app/signup/page.tsx`
- `src/app/join/[code]/page.tsx`
- `src/app/onboarding/page.tsx`
- `src/app/onboarding/OnboardingWizard.tsx`
- `src/components/OnboardingQuickAdd.tsx`
- `src/components/GroupSwitcher.tsx`
- `src/components/GroupSettingsCard.tsx`
- `src/components/JoinGroupCard.tsx`
- `src/components/GroupInviteCard.tsx`
- `src/app/users/page.tsx`
- `src/components/RemoveMemberButton.tsx`
- `src/lib/group.ts`
- `src/lib/group-actions.ts`
- `src/lib/group-invite.ts`
- `src/lib/supabase/middleware.ts`

## Data model

| Table / column | Purpose |
|----------------|---------|
| `groups` | One shared library. Each row has a generated `invite_code` and optional description. |
| `group_members` | User membership and role. Roles currently used by the UI are `owner` and `member`; the schema also accepts `admin`. |
| `profiles.active_group_id` | Server-side default group for queries and navigation. |
| `profiles.onboarding_completed` | Middleware gate that keeps new users in onboarding until they finish the wizard. |
| `games.group_id` | Catalogue scope. Deleting a group cascades its games and dependent rows. |
| `game_nights.group_id`, `plays.group_id` | Event and play-history scope. |

Schema support lives in:

- `supabase/migrations/003_priority_features.sql`
- `supabase/migrations/007_fix_group_create_rls.sql`
- `supabase/migrations/013_group_member_management.sql`
- `supabase/migrations/016_lookup_group_by_invite.sql`

Fresh installs through `supabase/install.sql` include all four migrations.

## Signup and default groups

Supabase runs `handle_new_user` after auth signup. The trigger:

1. Creates a `profiles` row using `raw_user_meta_data.display_name`, falling
   back to the email prefix.
2. Creates a personal group named `<display name>'s Library`.
3. Adds the new user as that group's `owner`.
4. Writes `profiles.active_group_id` to the new group.

Existing users were backfilled by migration `003`: any profile without a group
received a personal group, orphaned games and game nights were assigned to the
creator's active group, and existing profiles were marked onboarded.

## Active group resolution

Most feature pages call `getActiveGroupId()` or helpers built on top of it. The
active group is resolved in this order:

1. `GROUP_COOKIE`, if it exists and the user is still a member of that group.
2. `profiles.active_group_id`, if the user is still a member.
3. The first `group_members` row for the user.
4. `null`, which sends group-dependent pages back to onboarding or profile.

`setActiveGroup(groupId)` verifies membership before updating both
`profiles.active_group_id` and `GROUP_COOKIE`. The header `GroupSwitcher` uses
that server action, so switching groups changes the scope for library, picker,
plays, game nights, loans, and profile group tools.

## Onboarding workflow

`/onboarding` requires a Supabase session. If the profile already has
`onboarding_completed = true`, the page redirects to `/library`.

The wizard has four steps:

| Step | Behavior |
|------|----------|
| Group | Shows the personal group created at signup. The user can continue with it or join a friend's group by invite code. Users without a group can create one or join by code. |
| Games | `OnboardingQuickAdd` inserts starter games into the active group and creates an `ownership` row for the onboarding user. BGG search can fill metadata; manual add only requires a title. |
| App | Shows PWA install guidance, push notification setup, and email notification setup when email is configured. |
| Done | Calls `completeOnboarding()`, sets `profiles.onboarding_completed = true`, then routes to home. |

Middleware redirects signed-in, not-yet-onboarded users to `/onboarding` except
for onboarding, auth, invite, password reset, and API routes. Protected app
routes such as `/add-game`, `/profile`, `/loans`, `/picker`, and `/plays` also
redirect signed-out users to `/login`.

## Invite and join workflow

Invite codes are normalized with `normalizeInviteCode`: trim, uppercase, and
remove non-alphanumeric characters. `GroupInviteCard` shares both the code and
the `/join/<code>` link. Production deployments should set `NEXT_PUBLIC_APP_URL`
so copied invite links use the public HTTPS origin.

`/join/[code]` uses the `lookup_group_by_invite` RPC to show a group name before
the viewer is a member. That RPC is `security definer` and executable by `anon`
and `authenticated`, because regular `groups` RLS only lets existing members
read group rows.

Join behavior:

- Signed-out visitors see signup and login links. Signup preserves the invite as
  `/signup?invite=<code>`, then redirects back to `/join/<code>` after account
  creation.
- Signed-in users call `joinGroupByInvite(code)`, which inserts a `member` row
  with `on conflict do nothing`, updates the active group, and redirects to
  `/library` or `/onboarding` based on profile state.
- Invalid codes show an error instead of adding a membership.

The Profile page also exposes `JoinGroupCard` for already-onboarded users who
want to join another group later.

## Group management

The Profile page's **Your group** section is the operational surface for group
management:

- Owners can rename the active group and edit its description.
- All members can copy or share the active group's invite code.
- Members can create another group. When **Copy my collection** is checked, the
  app calls `POST /api/groups/copy-library` with `mode = my_collection` to seed
  the new group with games the current user owns.
- Members can leave a group unless they are the only owner.
- Owners can open `/users` and remove non-owner members from the active group.

Removing a member updates that member's `profiles.active_group_id` if it pointed
at the removed group. Leaving a group similarly switches the leaver to another
remaining group when possible, or clears the active group cookie.

## Operational checklist

When deploying or debugging groups and onboarding:

1. Confirm `supabase/install.sql` or migrations `003`, `007`, `013`, and `016`
   have run.
2. Confirm `groups`, `group_members`, `profiles`, and group-scoped tables are
   exposed to the Supabase Data API according to `supabase/README.md`.
3. Create a fresh user and verify the signup trigger creates a profile, personal
   group, owner membership, and active group.
4. Test `/join/<invite-code>` while signed out and signed in.
5. Verify switching groups changes library and profile data before testing
   feature-specific bugs.
6. Use copy-library preview or the Profile create-group flow when seeding a
   second group from an existing collection.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| New user loops back to onboarding | Confirm `profiles.onboarding_completed` updates successfully and the local Supabase Data API has grants for `profiles` and `group_members`. |
| User has no active group | Check `profiles.active_group_id`, `GROUP_COOKIE`, and whether the user still has a `group_members` row. |
| Invite link shows "No group uses invite code" | Confirm the code after normalization matches `groups.invite_code`, and migration `016` has granted `lookup_group_by_invite` to `anon` and `authenticated`. |
| Join succeeds but the wrong library appears | Refresh after `joinGroupByInvite`; it updates both `profiles.active_group_id` and the active-group cookie. |
| Owner cannot leave | Expected when they are the only owner. Keep that membership or create another group before leaving the current one. |
| Removed member still sees old data | Confirm their active group was changed or cleared and that cached pages were refreshed. RLS should block new reads once the membership row is gone. |
