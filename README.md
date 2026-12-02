# Corp Privacy Policy

Corp is an independent bot running on Micup; it is not an official Micup bot. This policy covers only the data Corp
processes. Micup's own privacy policy applies to your Micup account and messages.

## 1. Data controller and contact

- **Data controller:** Aquinas
- **Contact / requests:** aquherdaim@gmail.com
- **Support server:** https://micup.gg/invite/FWq5beSF

## 2. What we collect and why

Corp only processes the data needed for the features a server's management enables. All records are kept
**per server**.

| Data | Why | How long |
| --- | --- | --- |
| Micup user, server, channel and role IDs; server settings (prefix, language, roles, channels) | Running the bot in the server and remembering its settings | As long as the server uses Corp |
| **Registration:** registration name, female/male registration group, roles given and removed, the staff member who registered, date | Registration system, registration log and staff statistics | As long as the server uses Corp (anonymized on a deletion request) |
| **AFK:** reason, start time, the last 5 people who mentioned you and the mention count | Telling people who mention you that you are AFK | Deleted when you send a message or leave the server |
| **Private rooms and locas:** owner, added/blocked members, room name and saved room templates | Managing private voice rooms | While the room/loca exists; templates until deleted |
| **Custom commands, voice lock, role menus:** lists of authorized/allowed people | Deciding who may give a role or join a channel | Until the server's management changes them |
| **Welcome delivery records** (to whom, in which channel, when) | Preventing the same welcome message from being sent twice | 30 days |
| **Ghost ping job records** | Verifying that the mention message was sent and deleted | 7 days |
| **Command usage records:** command name, user, server and channel ID. **Command content and arguments are not recorded.** | Detecting abuse and errors, service security | 30 days |
| Short cooldown records | Preventing the same command from running repeatedly | A few seconds |

### Message content, member list and voice data

- **Message content:** Read to recognize prefix commands (e.g. `.yardim`), to detect messages mentioning an AFK person
  and returning from AFK, and — if a server admin enables it — for message edit/delete logs. Message content is
  **never written to the database**. To show a deleted message in the log channel, the last 2000 messages are kept in
  memory only and are cleared when the bot restarts.
- **Member list:** Used to process new members and role changes for autorole, welcome messages, the registration system,
  ghost pings and member logs.
- **Voice states:** For private rooms, locas, voice lock and voice logs, Corp processes who joins/leaves which voice
  channel and turns camera/streaming on or off. **No voice, video or stream content is recorded.**
- **Avatar:** For the ship image, your avatar is fetched from Micup's media server and kept in memory for at most
  10 minutes.

### Server logs

Server logs only run if a server admin enables them. Message edit/delete content, voice join/leave, camera/stream and role
changes are sent to that server's **admin-only** log channel. Messages in those channels belong to that server's
management and are not written to Corp's database.

## 3. What we do not collect

Corp does not record voice/video chats, does not store message content in its database, and does not collect email
addresses, passwords, IP addresses, location or payment information.

## 4. Sharing and cross-server tracking

- Data is only shown in the channels of the server it belongs to. It is not sold, not used for advertising or
  profiling, and not shared with third parties. Lawful requests from competent authorities are reserved.
- Records are kept per server; `/my-data` only shows data from the server where the command is used. Corp does not track
  users across servers and does not combine records from different servers into personal profiles.
- Error and command usage records (with IDs, without content) are sent to the operator's private log channels only for
  security and error investigation.
- **Hosting:** Data is stored in a MongoDB database hosted in Turkiye.

## 5. If Corp is removed from a server

When Corp is removed from a server, all data of that server is automatically deleted **after 30 days**. If the bot is
added back within that period, the deletion is cancelled.

## 6. Your rights and deletion requests

- `/my-data` — privately shows what is kept about you on this server.
- `/delete-my-data` — immediately deletes your AFK record, room templates and delivery records, and anonymizes
  registration records about you without breaking staff statistics.
- For other requests (information, correction, objection, deletion of your data on all servers, etc.), write to
  aquherdaim@gmail.com or the https://micup.gg/invite/FWq5beSF support server. Requests are concluded free of charge **within 30 days at
  the latest**, and you are informed of the outcome in writing or electronically.
- Records kept by a server's management (permission lists, staff registration counts) and messages sent to channels
  belong to that server's management; you may also contact the server's management about them.
- Deleting your Micup account does not automatically delete Corp records; use the options above.

## 7. Changes

If this policy changes, the version date is updated. If the data collected changes, the policy is updated before the
change takes effect.
