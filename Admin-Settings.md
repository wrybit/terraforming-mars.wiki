# Admin: Settings

Back to [[Admin]] · Pages: [[Dashboard|Admin-Dashboard]] · [[Games|Admin-Games]] · [[Players|Admin-Players]] · [[AI opponents|Admin-AI-opponents]] · **Settings** · [[Raw data|Admin-Raw-data]]

Every server setting in the browser – no need to edit the `.env` file by hand. One tab per area; jump to it:

[Appearance](#appearance) · [Games](#games) · [Limits](#limits) · [Chat filter](#chat-filter) · [Access](#access) · [Export](#export) · [Feedback](#feedback) · [Push](#push) · [Technical](#technical)

## Save and restart

- **Save** writes the changes to the `.env` file. An empty field removes the line, so the default applies.
- Most settings take effect after **Restart server**.
- Below each setting you see its `.env` key – you can also set it in the file. See [[Configuration]] for settings that only exist in the file.

## Appearance

**Appearance** · [Games](#games) · [Limits](#limits) · [Chat filter](#chat-filter) · [Access](#access) · [Export](#export) · [Feedback](#feedback) · [Push](#push) · [Technical](#technical)

How your server presents itself.

![Appearance tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/appearance.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Server name | `SERVER_NAME` | Shown in white under the title on the start page. | Nothing shown |
| Logo name | `SERVER_LOGO_NAME` | Shown large next to the logo on the admin dashboard. | Server name, else host name |
| Logo image | `SERVER_LOGO_IMAGE` | Upload an image or enter its web address (PNG, JPEG, WebP; ideally transparent). | No image |
| Long tab title | `TITLE_LONG` | Browser tab of the start page. | `Terraforming Mars` |
| Short tab title | `TITLE_SHORT` | End of all other tab titles, e.g. "Cards List \| TM". | `TM` |
| Tab icon | `FAVICON_ICON` | Picture in the browser tab. | Mars |
| Tab icon color | `FAVICON_COLOR` | A color per server tells several servers apart at a glance. | Orange |

> Tip: running a test and a live server? Give them different tab icon colors.

## Games

[Appearance](#appearance) · **Games** · [Limits](#limits) · [Chat filter](#chat-filter) · [Access](#access) · [Export](#export) · [Feedback](#feedback) · [Push](#push) · [Technical](#technical)

How long games are kept and how the server handles them.

![Games tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/games.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Delete unfinished games after (days) | `MAX_GAME_DAYS` | Unfinished games older than this are deleted (checked every hour). Finished games are never deleted. | Never (PostgreSQL: 10 days) |
| Shrink finished games after (days) | `COMPRESS_COMPLETED_GAMES_DAYS` | Finished games keep only their final state (about 18 MB → 0.1 MB); the single moves are lost. | Never |
| Waiting check interval (ms) | `WAITING_FOR_TIMEOUT` | How often a waiting player asks whether it is their turn again. | `1000` |
| Game memory | `GAME_CACHE` | When games are removed from memory, e.g. `sweep=auto;eviction_age=15m;idle_age=1h;sweep_freq=5m`. | Never |

## Limits

[Appearance](#appearance) · [Games](#games) · **Limits** · [Chat filter](#chat-filter) · [Access](#access) · [Export](#export) · [Feedback](#feedback) · [Push](#push) · [Technical](#technical)

Protection against abuse.

![Limits tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/limits-rows.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| New games per address | `GAME_QUOTA` | How many games one address may create, as rows like *5 games per 10 minutes*. **Add limit** adds another one; every limit applies (e.g. a short burst and a daily maximum). In the `.env` it is stored as JSON: `[{"limit":5,"per":"10m"},{"limit":30,"per":"1d"}]`. | Unlimited |
| Minimum time between inputs (ms) | `MIN_RESPONSE_INTERVAL_MS` | Faster inputs of a player are refused (against bots). | `0` = no limit |
| Blocked addresses | `IP_BLOCKLIST` | IP addresses, separated by spaces, that get no answer. | None |

## Chat filter

[Appearance](#appearance) · [Games](#games) · [Limits](#limits) · **Chat filter** · [Access](#access) · [Export](#export) · [Feedback](#feedback) · [Push](#push) · [Technical](#technical)

Words the lobby chat masks with asterisks.

![Chat filter tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/chat-filter.png)

- One word list per language (all 17 game languages). One word or phrase per line.
- Every list applies to every message, whatever language the player uses.
- An entry matches at the start of a word in any case: "bad" also catches "badword", but not "abad". Chinese and Japanese entries match anywhere. Pure numbers (e.g. "88") match only as a whole number.
- Links to other websites are always blocked, whatever the lists say.
- **Reset to default** brings back the list that ships with the game.
- The lists are stored in `db/chat-words.json` (or `CHAT_WORDS_FILE`), not in the `.env` file. Until you save, the defaults apply.

> The screenshot shows placeholder words.

## Access

[Appearance](#appearance) · [Games](#games) · [Limits](#limits) · [Chat filter](#chat-filter) · **Access** · [Export](#export) · [Feedback](#feedback) · [Push](#push) · [Technical](#technical)

Who may log in and how.

![Access tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/access.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Admin passphrase (serverId) | `SERVER_ID` | Log in to the admin pages with it. Changing it ends every admin login. | A new random one at every start |
| Discord client ID | `DISCORD_CLIENT_ID` | Login with Discord (experimental). | No Discord login |
| Discord client secret | `DISCORD_CLIENT_SECRET` | Login with Discord (experimental). | – |
| Discord admins | `DISCORD_ADMIN_USER_IDS` | Discord IDs, separated by semicolons, that may use the admin pages without the passphrase. | None |
| Login duration | `SESSION_DURATION` | How long a login (admin and Discord) stays valid, e.g. `30d` or `12h`. | `30d` |
| Public address | `URL_ROOT` | Root address of this server, used for login redirects. | – |

> Keep the passphrase secret. Secret fields stay hidden until you click **Show**.

## Export

[Appearance](#appearance) · [Games](#games) · [Limits](#limits) · [Chat filter](#chat-filter) · [Access](#access) · **Export** · [Feedback](#feedback) · [Push](#push) · [Technical](#technical)

Share finished games for the AI training: every finished game (default), a button per game, or off; anonymous by default. The receiver is fixed and shown read-only; **Test connection** checks that your server reaches it. All details: [[Sharing game data]].

![Export tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/export-switch.png)

## Feedback

[Appearance](#appearance) · [Games](#games) · [Limits](#limits) · [Chat filter](#chat-filter) · [Access](#access) · [Export](#export) · **Feedback** · [Push](#push) · [Technical](#technical)

Lets testers send feedback with a screenshot (key **O**, menu or shaking the phone). Off by default. It becomes a public issue of this fork on GitHub, sent with the tester's own GitHub account. All details: [[Feedback]].

![Feedback tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/feedback-switch.png)

| Setting | `.env` key | What it does | Default |
|---|---|---|---|
| Feedback function | `FEEDBACK` | Menu entry, key O and shaking open the feedback window. | Off |

## Push

[Appearance](#appearance) · [Games](#games) · [Limits](#limits) · [Chat filter](#chat-filter) · [Access](#access) · [Export](#export) · [Feedback](#feedback) · **Push** · [Technical](#technical)

The browser notifications of the [[Lobby]]. This tab has no save button: nothing in it goes into the `.env` file. The old address `/admin-push` opens this tab.

![Push tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/push.png)

### Key figures
Subscribed browsers, messages delivered lately, events with push, notifications that only work while the page is open, and how long a subscription lives without a lobby visit (30 days).

**Delay of test messages** (top right): time between clicking a test button and sending – enough to switch to another app and see the notification arrive like a real one.

### Messages
One card per message. Each card says when it fires, who gets it, when it is **not** sent, how it is shown, the deep link and a preview.

| Message | Fires when | Goes to |
|---|---|---|
| Somebody joined your game | A player takes a free seat. | The host. |
| Somebody asks to join | A player removed twice by the host tries again. | The host, who can let them in or decline. |
| The game has started | The host starts, or the last seat gets ready. | Everybody seated in the lobby, except whoever started it. |
| Your turn | The open game page notices it is your move. | Only the open game tab – no push. |

**Send test to this browser** shows the message in your own browser.

Good to know:
- If the page is in front, players see a message inside the page instead of a system notification.
- Players can switch each message off in the game settings.
- A host who can be reached by push keeps the open game for 30 minutes with the lobby closed (otherwise 45 seconds).

### Recent deliveries
The last messages the server sent.

## Technical

[Appearance](#appearance) · [Games](#games) · [Limits](#limits) · [Chat filter](#chat-filter) · [Access](#access) · [Export](#export) · [Feedback](#feedback) · [Push](#push) · **Technical**

Network, database and caching. Changes here need **Restart server**.

![Technical tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/technical.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Port | `PORT` | Port the server listens on. In Docker it must stay 8080. | `8080` |
| Host | `HOST` | Network interface to listen on. | All |
| TLS certificate | `CERT_PATH` | Path of the certificate (`fullchain.pem`). | Plain HTTP |
| TLS key | `KEY_PATH` | Path of the private key (`privkey.pem`). | – |
| Store games as files | `LOCAL_FS_DB` | When set, games are saved as JSON files instead of the database. | Database |
| PostgreSQL connection | `POSTGRES_HOST` | Connection string of a PostgreSQL database. | SQLite file |
| PostgreSQL rows to trim | `POSTGRES_TRIM_COUNT` | Only with PostgreSQL. | `10` |
| Compress when saving | `DB_COMPRESS_ON_WRITE` | Only with PostgreSQL. | Off |
| Browser cache for images and fonts (s) | `ASSET_CACHE_MAX_AGE` | How long browsers keep images and fonts without asking the server again. | `0` = always ask |
| Stop on state errors | `THROW_STATE_ERRORS` | For development: inconsistent game states raise an error instead of a log line. | Off |

> ⚠️ Switching the storage (files, SQLite, PostgreSQL) loses access to the games of the other storage. Back up first.
