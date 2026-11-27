Help the AI of this fork get better: let your server share its finished games. The AI learns from how people really play – every game against humans makes it a stronger opponent for everybody.

Every finished game is shared by default, anonymously. You can switch to a button per game or off. Back to [[Admin]] · Setting: [Settings → Export](Admin-Settings#export)

## Change it

**Admin → Settings → Export**, then **Restart server**. Without any change your server shares every finished game anonymously. To stop it, choose **Off** (`TRAINING_SHARE=off`).

![Export tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/export-receiver.png)

| Setting | `.env` key | What it does | Default |
|---|---|---|---|
| Share games for the AI training | `TRAINING_SHARE` | **Off** · **Button per game**: you choose in [Games](Admin-Games) · **Every finished game**: right after the end, failed uploads are tried again. | Every finished game |
| Anonymous | `TRAINING_SHARE_ANONYMOUS` | Player names become "Player 1", "Player 2" …; the game name and rating texts are left out. | On |
| Receiver | – | Fixed for every server, shown read-only: `https://terraforming-mars.baiz.org/api/training-upload`. **Test connection** checks that your server gets through to it (firewall, proxy, DNS) without sending a game. | – |

Only **finished games with at least one human** are shared. Games of AI players alone, running games and imported results never are.

### Button per game

In [Admin → Games](Admin-Games) every finished game gets **Share** next to **Delete**. A shared game shows **✓ Shared** instead. With *Every finished game* the button stays, for games that ended before this server shared automatically.

![Share in the games list](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/share-button.png)

### Shared so far

Below the settings: how many games went out, the last one, games waiting for a retry, the start of your server's key and the last problem with its reason.

## What is in a shared game

One file per game (JSON, packed with gzip):

| Part | Content |
|---|---|
| Every save | The full game after each move: cards, board, log, options. The training replays every decision from it. |
| Decisions | Each decision of AI and humans: the situation, the options (for the AI with their values) and the choice. |
| Ratings | 👍 / 👎 / 🚩 on AI moves from analysis games. |
| Meta | Number of players and AI players, generation, board, start and end, AI version, game version. |

### What never leaves your server

| | Anonymous on | Anonymous off |
|---|---|---|
| Game, player and spectator ids | replaced | replaced |
| Player names | "Player 1", "Player 2" … | as entered |
| Game name | left out | included |
| Texts of ratings | left out | included |
| Discord ids | left out | left out |
| IP addresses | never part of it | never part of it |
| Address of your server | never part of it | never part of it |

The ids are always replaced because they are the keys to the seats of a game: with them anybody could play in it. The replacement is a keyed hash, so the same game keeps the same pseudonym, but nobody can turn it back into the real id.

> Players' names stay on your server when *Anonymous* is on. If you switch it off, tell your players.

## Your server's key

With the first share your server creates a random key in `db/training-share.json`. It is sent with every upload, so the receiver can keep the games of each server apart and block a server that sends junk. Only its first characters are shown in the admin page. Keep the file: a new key looks like a new server.

## The receiver

The games go to a small program of its own on the public server of this fork – separate from the game, without access to anything else:

- It takes only packed JSON in the [file format](https://github.com/wrybit/terraforming-mars/blob/main/src/common/trainingShare/trainingExportContract.json) of the game, within fixed size limits. Anything else is refused.
- What it stores is the checked JSON written anew – nothing that arrives is ever executed.
- At most 300 games per server and day; one upload at a time, the others are tried again later.

## Troubleshooting

| Message | Meaning |
|---|---|
| *Sharing is switched off* | `TRAINING_SHARE` is `off`: choose another mode in Settings → Export and restart. |
| *… is not finished yet* / *… has no human player* | Only finished games with a human are shared. |
| *The receiver … refused the game (HTTP 413)* | The game is larger than the receiver takes (very long game). |
| *The receiver is busy* | Another game was arriving; it is tried again (automatic mode) or click **Share** again. |
| *fetch failed* / *… cannot be reached (ENOTFOUND, ECONNREFUSED, no answer within 15 s)* | Your server cannot reach the receiver: check DNS, firewall and proxy for outgoing HTTPS. Click **Test connection** again after the change. |
| *… answered HTTP 502* | The receiver is down for a moment; uploads are tried again (automatic mode). |
| *The receiver takes version …* | Your game is older or newer than the receiver: [[Updating]]. |
