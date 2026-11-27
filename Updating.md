The game and the AI are updated separately: the **game server** comes from this repository, the **Rust AI** (the program that plays the AI seats) from the [releases](https://github.com/wrybit/terraforming-mars/releases).

| [Game server](#game-server) | [Rust AI](#rust-ai) | [AI agents](#ai-agents) |
|---|---|---|
| Installer, Git or Docker | One button in the admin page | Commands with checks |

> Back up first if your games matter: the `db` folder (SQLite and the Rust AI) or your PostgreSQL database. See [[Databases]].

## Game server

Games are saved after every move. After the restart everybody continues exactly where they were; open game pages show a short notice and a **Reload** button.

### With the installer

Run the same command as for the [installation](Installation#quick-install) again and choose the same folder:

```bash
curl https://terraforming-mars.baiz.org/install | sh        # Linux / macOS
```

```powershell
irm https://terraforming-mars.baiz.org/install | iex        # Windows
```

It finds the existing installation, offers your current settings as defaults, gets the new code (*Update code*), builds and restarts the server. Your `.env` and your games stay.

![The installer updating an existing installation](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/installer-update.png)

### By hand

In the folder of the game:

```bash
git pull --ff-only
npm ci
npm run build
```

Then restart the server, e.g. `sudo systemctl restart <your service>` or stop and start `npm run start`.

### Docker

```bash
git pull --ff-only
docker compose up -d --build
```

The games live in the volume and survive the rebuild. See [[Docker]].

### Update notice on the dashboard

The [[Dashboard|Admin-Dashboard]] can show how many commits your server is behind, with **Update to latest**. That needs an update script of your own that watches for the request – a plain installation does not have it and shows no such notice. Update as above instead.

## Rust AI

The server checks GitHub every 6 hours for a newer Rust AI. It never installs on its own: you decide when.

![Rust AI update on the admin page](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/ai-update.png)

1. A waiting version shows as *Version … is available* on the [[Dashboard|Admin-Dashboard]] and on [Admin → AI opponents](Admin-AI-opponents#updates-of-the-rust-ai).
2. Click **Install now**. The server downloads the package for its system, checks it and swaps it in. No restart needed.
3. The line then says *Updated to version …*, and the version line shows the new number.

**Check now** looks right away instead of waiting for the next check.

Good to know:
- Only a server that already has the Rust AI gets updates. To add it, see [Installation → Rust AI](Installation#rust-ai).
- It never goes back to an older version.
- **Undo:** the replaced version is kept in `db/rust-ai/.previous`. Copy its files back into `db/rust-ai` and restart the server.

| Message | What to do |
|---|---|
| *The game server may not write to the bot folder …* | Give the user of the game server write access to `db/rust-ai`. In Docker the container user is `node` (uid 1000): `sudo chown -R 1000:1000 db/rust-ai`. |
| *No package of version … for this system yet* | Nothing – the package for your system follows later. Check again later. |
| *Update failed: …* | The reason follows the colon (e.g. no internet). Fix it and click **Check now**. |

### By hand

Download the newest package as in [Installation → Rust AI](Installation#rust-ai), unpack it over `db/rust-ai` and restart the server.

## AI agents

Ask the human before updating while people play – the restart interrupts them briefly. Then:

```bash
cd <game folder>
git pull --ff-only && npm ci && npm run build
# restart the way the server runs (systemd, launchd, Docker, …)
```

Docker: `git pull --ff-only && docker compose up -d --build`. Or rerun the installer without questions: `bash install.sh --defaults --yes` (keeps `.env`).

- **Check:** `curl -s -o /dev/null -w '%{http_code}' localhost:<port>` prints `200`, and the commit in the footer of the start page is the new one.
- **Rust AI:** don't touch `db/rust-ai` – the admin installs AI updates with **Install now**.
- **On failure:** `git pull --ff-only` stops on local changes – report them, don't discard them. Stop and report if the build fails.
