# Admin: Technical

Network, database and caching. Changes here need **Restart server**. Back to [[Admin pages\|Admin]].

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
