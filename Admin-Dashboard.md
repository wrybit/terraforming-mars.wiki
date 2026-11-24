# Admin: Dashboard

The administration of your server. Pages: **Dashboard** · [[Games|Admin-Games]] · [[Players|Admin-Players]] · [[Push|Admin-Push]] · [[Settings|Admin-Settings]] · [[Raw data|Admin-Raw-data]]

## Log in

Open `https://<your-server>/admin` and enter the **server ID** – the value of `SERVER_ID` in the `.env` file (the installer asks for it). The browser keeps the login for the [login duration](Admin-Settings#access); the passphrase never goes into an address.

![Login](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/login.png)

**Log out** (top right) ends the login in this browser. Changing the passphrase ends every admin login.

## Overview

![Dashboard](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/dashboard.jpg)

**Refresh** reloads all cards; the time next to it shows when they were read.

### Server
Server name, host name, operating system, architecture, Node.js version, how long the game server and the machine have been running, the deployed version (commit and date) and whether the **public address** (`URL_ROOT`) answers from outside.

### Processor
Current load, model, cores, the load average over 1 / 5 / 15 minutes and the temperature (if the machine has a sensor).

### Memory and Disk
How much the game server uses, how much the rest of the system takes, and what is free. The disk card shows the space of the saved games separately.

### Games
Players with an open game page right now, running games, finished games.

### Graphics
The graphics adapter, if any – relevant if you run the AI on the same machine.

### Players per day / per week
Distinct human players who made at least one move. AI players are not counted.

### Availability
Share of each day the server was running, plus the last server starts. Gaps show restarts or outages.

### Players online by time of day
Players with an open game page, in 5-minute steps: one line per day, today highlighted, plus the average. Good for picking a quiet time for updates.

### Rust AI fallbacks
How often in the last 24 hours the Rust AI had to hand a decision to the TypeScript AI (no answer in time, an error, or a setting it can't play). See [AI opponents](Admin-Settings#ai-opponents).

### Recent commits
The latest changes of the code that is running. **Restart server** restarts the game server.
