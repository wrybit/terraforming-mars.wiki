# Admin: Limits

Protection against abuse. Back to [[Admin pages\|Admin]].

![Limits tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/limits.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| New games per address | `GAME_QUOTA` | How many games one address may create, e.g. `{"limit":3,"per":"10m"}` or a list of such limits. | Unlimited |
| Minimum time between inputs (ms) | `MIN_RESPONSE_INTERVAL_MS` | Faster inputs of a player are refused (against bots). | `0` = no limit |
| Blocked addresses | `IP_BLOCKLIST` | IP addresses, separated by spaces, that get no answer. | None |
