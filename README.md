#🤖 TALHA X TMS 9X — Railway Edition

Telegram Live VC Joiner with approval-first access, personal accounts, shared pool via Access Key, Command Center dashboard, SEND REACT, QR / Session-String login, a full Admin Panel and an in-bot Emoji Manager. Every bot message is English, bold and card-styled.

👥 How access works

Who| What they get
New user| "/start" → request goes to the admins → Approve / Reject
Approved user (Member)| Adds their own accounts (ADD ACCOUNT) and runs them (JOIN LIVE, JOIN CH/GRP, SEND REACT…)
User with an Access Key (Premium)| Unlocks the admin's shared account pool. "SWITCH ACCESS" toggles personal ⇄ shared
Owner / Admin| Everything + ADMIN PANEL. Accounts they add form the shared pool

User keyboard: "JOIN LIVE · JOIN CH/GRP · ADD ACCOUNT · ALL ACCOUNT · LEAVE LIVE · SEND REACT · DASHBOARD · ACCESS KEY"

Admin keyboard: Same, with "ADMIN PANEL" instead of "ACCESS KEY", plus "BOT IMPORT · BOT EXPORT".

📲 Login codes

Phone login supports normalized numbers ("01712345678", "+88001…", Bangla digits…). QR Login and Session String login are also supported.

⚡ Speed engine

- Parallel account preparation.
- Concurrent voice-chat operations.
- Automatic replacement of failed accounts.
- Warm-start support.
- Measured link-check, join and total time displayed in cards.

🛰️ Dashboard — Command Center

Fleet · Voice Ops · Health · Activity · Alerts · Live Monitor · Refresh — with 24h incident monitoring.

👑 Admin Panel

Generate Key · All Keys · Pending · All Users · Blocked · Find User · Broadcast · Stats · Settings · Live Sessions · Admins · Activity · Emoji Manager · Backup · Cleanup.

Additional tools: Quick Key (7d/30d/Lifetime), User Accounts, Top Users, Pool Health, Server Info, Export/Import Accounts, Approve All, Users CSV, Free Memory, Clear Incidents.

Per-user controls: Approve/Reject, Shared +7d/+30d/♾, Revoke Shared, Revoke Access, Block, Set Limit, Message, Delete.

Settings: Approval ON/OFF, Maintenance ON/OFF, Notify Admins, Welcome Message, Support Contact, Shared Per-Join Limit, Max Accounts Per User.

💎 Premium Emoji Manager

Admin Panel → Emoji Manager → All Emojis → Select an emoji → Send Premium Emoji → Save.

Button Slots provides individual emoji customization for each button.

Storage: "DATA_DIR/emoji.json"

⚙️ Configuration

Open "bot.py" → "CONFIG" block:

- "BOT_TOKEN_VALUE"
- "OWNER_ID_VALUE"
- "API_ID_VALUE"
- "API_HASH_VALUE"
- "DEV_CONTACT_VALUE"

Environment variables are supported as fallback.

🚀 Deploy on Railway

1. Push the project folder to a private GitHub repository.
2. Railway → New Project → Deploy from GitHub Repo.
3. Configure:
   - "BOT_TOKEN"
   - "OWNER_ID"
   - "API_ID"
   - "API_HASH"
   - "DEV_CONTACT"
   - "DATA_DIR=/data"
4. Add a persistent Volume mounted at "/data".
5. Deploy and check the logs.

Expected startup message:

"✅ TALHA X TMS 9X Bot is running!"

🧭 Commands

/start
/cancel
/panel
/genkey 30 1 5 Rahim
/approve id
/block id
/unblock id
/add id
/rm id
/admins
/raise
/leave
/emojiid

---

PROJECT OWNER: TALHA
DEVELOPER: TALHA
BRAND: TMS CYBER 9X
PROJECT: TALHA X TMS 9X

© 2026 TALHA X TMS 9X — ALL RIGHTS RESERVED