# Blaze Client

High-performance Minecraft Java Edition launcher & PvP client.

## Download

- **[Download BlazeClient-Setup-1.2.95.exe (v1.2.95)](https://github.com/H4K4ISHIN/Blaze-Client/releases/latest/download/BlazeClient-Setup-1.2.95.exe)**
- Browse all versions on the **[Releases](https://github.com/H4K4ISHIN/Blaze-Client/releases)** page.

## v1.2.95
- Fixes GitHub auto-update selecting the matching Windows installer, avoiding a silent fallback to the old launcher after an ASAR write is denied.

## v1.2.94
- Removes the empty friends card and puts accepted friends below incoming and sent requests.
- Adds private one-to-one messaging between accepted friends, with messages refreshed automatically.
- Displays Discord avatars and names in account and friend cards.
- Run `friends-avatar-sync.sql` and `friends-chat.sql` once in Supabase SQL Editor before using friend avatars and chat.

## v1.2.93
- Syncs each user's current Discord display name and avatar after Discord sign-in and during Minecraft playtime heartbeats.
- Keeps Discord provider tokens encrypted in the local launcher profile and refreshes expired Discord tokens through the Supabase Edge Function.
- Removes the legacy `#0` suffix from leaderboard names.
- Includes Supabase migration and Edge Function code for profile sync; see `SUPABASE-SETUP-HI.md`.

## v1.2.92
- Reduced leaderboard panel width on the right.
- Added Supabase Friends schema and profile setup; see `SUPABASE-SETUP-HI.md`.
- Improved custom Discord avatar lookup; requires the updated SQL and Edge Function to be deployed.

