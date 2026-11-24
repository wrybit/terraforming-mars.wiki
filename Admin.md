# Admin pages

Every setting of your server can be changed in the browser – no need to edit the `.env` file by hand.

## Log in

Open `https://<your-server>/admin` and enter the **admin passphrase**. The installer asks for it; it is stored as `SERVER_ID` in the `.env` file.

![Admin login](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/login.png)

## Settings

**Settings** in the top bar has one tab per area:

| Tab | What you set there |
|---|---|
| [[Appearance\|Admin-Appearance]] | Server name, logo, tab titles, tab icon |
| [[Games\|Admin-Games]] | When old games are deleted or shrunk, game memory |
| [[Limits\|Admin-Limits]] | Game quota per address, input rate, blocked addresses |
| [[Chat filter\|Admin-Chat-filter]] | Word lists for the lobby chat, per language |
| [[AI opponents\|Admin-AI-opponents]] | AI engine, strength of the Rust AI, training data |
| [[Access\|Admin-Access]] | Passphrase, Discord login, login duration, public address |
| [[Technical\|Admin-Technical]] | Port, TLS, database, caching |

## Save and restart

- **Save** writes the changes to the `.env` file. An empty field removes the line, so the default applies.
- Most settings take effect after **Restart server**. Settings marked *takes effect at once* (the AI settings) work right after saving.
- Below each setting you see its `.env` key, so you can also set it in the file or in `docker-compose.yml`.

## Other admin pages

**Dashboard** (server overview), **Games** (all games), **Players** (merge player names in the statistics), **Push** (notifications), **Raw data** (game files).
