# Admin: Access

Who may log in and how. Back to [[Admin pages\|Admin]].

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
