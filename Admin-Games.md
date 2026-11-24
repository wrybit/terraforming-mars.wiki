# Admin: Games

All games on the server. Back to [[Admin]] · Pages: [[Dashboard|Admin-Dashboard]] · **Games** · [[Players|Admin-Players]] · [[Push|Admin-Push]] · [[Settings|Admin-Settings]] · [[Raw data|Admin-Raw-data]]

![Games](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/games.jpg)

## Import result
Paste a player ID (`p…`) or the result link of a finished game from **another server**. The result is added to this server's statistics.

## Load a game
Reloads a game by its game ID. With **Number of saves to delete before loading** you roll the game back: `1` takes back the last saved move, `3` the last three. Use it to rescue a game that got stuck after a bug.

## Game lists
The games are split into three tables:

| Table | Contains |
|---|---|
| Open games with players online | Running games where somebody has the game page open right now. **Don't delete these** – people are playing. |
| Open games | Running games nobody is looking at. |
| Finished games | Games that reached the end. |

Each row shows:

| Column | Meaning |
|---|---|
| Game | Game ID, creation date and which AI engine plays it. |
| Gen | Current generation. |
| Last activity | Time since the last move. |
| Spectator | **Watch** opens the spectator view. |
| Player 1–6, AI | Each seat with name, color and current VP; a green dot means the player is online. |
| Delete | Removes the game for good. |

> Unfinished games are deleted automatically after the number of days set in [Settings → Games](Admin-Settings#games).
