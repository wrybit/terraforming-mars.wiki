# Admin: Raw data

The server's data as JSON, for debugging and your own tools. Back to [[Admin]] · Pages: [[Dashboard|Admin-Dashboard]] · [[Games|Admin-Games]] · [[Players|Admin-Players]] · [[AI opponents|Admin-AI-opponents]] · [[Settings|Admin-Settings]] · **Raw data**

![Raw data](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/raw.jpg)

Each block has **Reload** and **Open in new tab** (the plain endpoint, only reachable while you are logged in as admin).

| Block | Endpoint | Contains |
|---|---|---|
| Statistics data | `api/stats` | Database type, path and size. |
| List of games | `api/games` | All game IDs with their participant IDs (players and spectator). |
| Visitor addresses | `api/ips` | IP addresses with number of requests and the player IDs they used. |
| Server metrics | `api/metrics` | Prometheus metrics: database operations, errors, latencies. Point your monitoring here. |
| Memory snapshot | `api/heapsnapshot` | Download of a Node.js heap snapshot for memory leaks. Large – not shown in the page. |

> ⚠️ Player IDs are the keys to the seats of a game, and IP addresses are personal data. Don't paste this page into public bug reports.
