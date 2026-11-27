# Admin: Dashboard

Overview of your server. Back to [[Admin]] · Pages: **Dashboard** · [[Games|Admin-Games]] · [[Players|Admin-Players]] · [[AI opponents|Admin-AI-opponents]] · [[Settings|Admin-Settings]] · [[Raw data|Admin-Raw-data]]


![Dashboard](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/dashboard-overview.jpg)

**Refresh** reloads all cards; the time next to it shows when they were read. The cards load one by one, each with its own spinner.

## Update notices
At the bottom of the **Games** card, only while there is something to do:

- **Rust AI**: *Version … is available* with **Install now** – the same as on the [[AI opponents|Admin-AI-opponents#updates-of-the-rust-ai]] page.
- **Game server**: how many commits the server is behind, with **Update to latest**. This needs an update script of the server operator that reports new commits; a plain installation does not show it.

Details: [[Updating]].

## Server
Logo and name of the server ([Settings → Appearance](Admin-Settings#appearance)), host name, operating system, architecture, Node.js version, how long the game server and the machine have been running, the deployed version (commit and date) and whether the **public address** (`URL_ROOT`) answers from outside.

## Processor
Current load, split by who uses it – game server, AI, Docker, other programs, system – then model, cores, the load average over 1 / 5 / 15 minutes and the temperature (if the machine has a sensor).

## Memory and Disk
The same split for memory, plus the cache the system frees on demand and the swap. The disk card shows system, Docker, game code, saved games, logs and AI decision logs separately.

The split by area needs a small measuring script of the server operator; without it the cards show the game server and the rest.

## Games
Players with an open game page right now (large number), running games, finished games.

## Graphics
The graphics adapter with type and driver, if any – relevant if you run the AI on the same machine. A virtual adapter of a VM computes nothing.

## Players per day / per week
Distinct human players who made at least one move – per day for the last 14 days, per calendar week for the last 12 weeks. AI players are not counted.

## Availability
Share of each day the server was running, plus the last server starts. Gaps show restarts or outages.

## Players online by time of day
Players with an open game page, in 5-minute steps: one line per day, today highlighted, plus the average. Good for picking a quiet time for updates.

## Rust AI fallbacks
How often in the last 24 hours the Rust AI gave no usable answer (no answer in time, an error), so a standard move decided instead. The table lists the latest cases with game, generation, decision and reason. The waiting time is set on [[AI opponents|Admin-AI-opponents#ai-program]].

## Recent commits
The last ten changes of the code; the running version is highlighted. **Restart server** restarts the game server.
