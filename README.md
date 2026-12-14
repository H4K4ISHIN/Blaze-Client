# Blaze Client

High-performance Minecraft Java Edition launcher & PvP client.

## Download

- **[Download BlazeClient-Installer-1.2.98.exe (v1.2.98)](https://github.com/H4K4ISHIN/Blaze-Client/releases/latest/download/BlazeClient-Installer-1.2.98.exe)**
- Browse all versions on the **[Releases](https://github.com/H4K4ISHIN/Blaze-Client/releases)** page.

## v1.2.99
- Adds a notification bell beside the profile head with friend activity and unread chat counts.
- Shows unread chat badges on the Friends icon and the matching friend row; opening a chat marks received messages read.
- Alerts when accepted friends come online or start Minecraft.
- Run `friends-notifications.sql` once in Supabase SQL Editor after `friends-chat.sql`.
- GitHub release not created; installer and notes are staged locally.

## v1.2.98
- Adds live friend activity in the Friends screen (Offline, In launcher, or Playing Minecraft with version).
- Presence is visible only to accepted Blaze friends and expires after 75 seconds without a heartbeat.
- Run `friends-presence.sql` once in Supabase SQL Editor to enable this feature; no Edge Function changes or new secrets are needed.
- Keeps auto-update metadata installer-only to avoid reopening an older launcher build.
- Removes the experimental startup animation and restores the original startup screen.
- Upload the installer only; do not attach BlazeClient-Update.zip.

## v1.2.96
- Offline Minecraft profiles work without Microsoft sign-in.
- Cancelling Microsoft sign-in is silent; Browse grid/list toggle buttons are removed.
- Upload only the installer for this bootstrap release; do not attach BlazeClient-Update.zip.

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




