# Admin: Games

How long games are kept and how the server handles them. Back to [[Admin pages\|Admin]].

![Games tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/games.png)

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Delete unfinished games after (days) | `MAX_GAME_DAYS` | Unfinished games older than this are deleted (checked every hour). Finished games are never deleted. | Never (PostgreSQL: 10 days) |
| Shrink finished games after (days) | `COMPRESS_COMPLETED_GAMES_DAYS` | Finished games keep only their final state (about 18 MB → 0.1 MB); the single moves are lost. | Never |
| Waiting check interval (ms) | `WAITING_FOR_TIMEOUT` | How often a waiting player asks whether it is their turn again. | `1000` |
| Game memory | `GAME_CACHE` | When games are removed from memory, e.g. `sweep=auto;eviction_age=15m;idle_age=1h;sweep_freq=5m`. | Never |
