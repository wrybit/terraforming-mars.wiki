# Admin: Games

All games on the server. Back to [[Admin]] · Pages: [[Dashboard|Admin-Dashboard]] · **Games** · [[Players|Admin-Players]] · [[AI opponents|Admin-AI-opponents]] · [[Settings|Admin-Settings]] · [[Raw data|Admin-Raw-data]]

![Games](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/games.jpg)

## Import result
Paste a player ID (`p…`) or the result link of a finished game from **another server**. The result is added to this server's statistics.

## Load a game
Reloads a game by its game ID. With **Number of saves to delete before loading** you roll the game back: `1` takes back the last saved move, `3` the last three. Use it to rescue a game that got stuck after a bug.

## Wins
Closed by default. Wins per line-up (the same set of players), with the share of games won, the average number of generations and the average points of the winner. Only games with at least one human count.

## Game lists
The games are split into three tables:

| Table | Contains |
|---|---|
| Open games with players online | Running games where somebody has the game page open right now. **Don't delete these** – people are playing. |
| Open games | Running games nobody is looking at. Above the table: **Delete all open**, **Delete open older than 12 h** and **Delete unplayed** (generation 1–2, hardly any card played). |
| Finished games | Games that reached the end. |

Each row shows:

| Column | Meaning |
|---|---|
| Game | Game ID and creation date. |
| Gen | Current generation. |
| Last activity | Time since the last move. |
| AI | Version of the Rust AI that plays the game, if any. |
| Spectator | **Watch** opens the spectator view; for finished games **Show** opens the result. |
| Player 1–6, AI | Each seat with name, color and current VP (🏆 for the winner); a green dot means the player is online. |
| Share | Finished games, while sharing is on: sends the game to the AI training ([[Sharing game data]]); **✓ Shared** once done. |
| Delete | Removes the game for good. |

> Unfinished games are deleted automatically after the number of days set in [Settings → Games](Admin-Settings#games).
