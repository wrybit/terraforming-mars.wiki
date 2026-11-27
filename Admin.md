# Admin

The administration of your server – everything in the browser, no command line needed.

## Log in

Open `https://<your-server>/admin` and enter the **server ID** – the value of `SERVER_ID` in the `.env` file (the installer asks for it). The browser keeps the login for the [login duration](Admin-Settings#access); the passphrase never goes into an address.

![Login](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/login.png)

**Log out** (top right of every admin page) ends the login in this browser. Changing the passphrase ends every admin login.

## Pages

After the login, the top bar leads to six pages:

| Page | What you do there |
|---|---|
| [Dashboard](Admin-Dashboard) | Server health at a glance: processor, memory, disk, players online, availability, restart. |
| [Games](Admin-Games) | All running and finished games: watch, delete, roll back, import results. |
| [Players](Admin-Players) | Merge duplicate player names in the statistics. |
| [AI opponents](Admin-AI-opponents) | Strength of the AI, what it can play, its version and updates. |
| [Settings](Admin-Settings) | Every server setting: appearance, games, limits, chat filter, access, export, push notifications, technical. |
| [Raw data](Admin-Raw-data) | The server's data as JSON: games, visitors, metrics, memory snapshot. |
