# Admin: AI opponents

How strong the AI plays, what it can play and which version is installed. Back to [[Admin]] · Pages: [[Dashboard|Admin-Dashboard]] · [[Games|Admin-Games]] · [[Players|Admin-Players]] · **AI opponents** · [[Settings|Admin-Settings]] · [[Raw data|Admin-Raw-data]]

Every setting on this page takes effect at once – no restart. The AI players are played by the **Rust AI**, a separate program that the game server starts itself. Without it, *Create game* offers no AI players. Install it with the installer or by hand, see [[Installation]].

![AI opponents](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/ai-opponents.png)

## Server load
Live processor, core and memory load, split into game server, AI and other programs. Use it to see how much strength your server can handle. The AI share is only measured on Linux servers.

## AI program

| Setting | `.env` key | What it does | Default |
|---|---|---|---|
| Standard move after (ms) | `AI_RUST_EXTRA_WAIT_MS` | Extra time on top of the thinking time. Without an answer of the Rust AI by then, a standard move decides, so a game never hangs. | `10000` |

## Strength of the Rust AI

One column per strength (Easy `AI-`, Normal `AI`, Hard `AI+`). Keys follow `AI_<LEVEL>_<FIELD>`, e.g. `AI_HARD_ROLLOUTS`.

| Row | Key field | What it does | Easy / Normal / Hard |
|---|---|---|---|
| Thinking time (ms) | `THINKING_MS` | Per move while humans play along. Without humans the AI plays at full speed. | 750 / 1700 / 2600 |
| Rollouts | `ROLLOUTS` | Games played ahead per candidate move. The main lever of strength. | 4 / 16 / 64 |
| Candidates | `CANDIDATES` | Moves the AI considers at all. Fewer: it overlooks good moves. | 4 / 6 / 8 |
| Lookahead (moves) | `HORIZON` | How far each rollout looks ahead. 0: to the end of the game. | 0 / 0 / 0 |
| Randomness (%) | `RANDOMNESS` | 0: always the best move. Higher: more often a slightly worse one, never nonsense. | 0 / 0 / 0 |
| Threads | `THREADS` | Processor cores per decision. More is faster, not stronger. Capped at the server's cores. | 1 / 2 / 2 |

> Slow server? Lower the rollouts first, or raise the thinking time.

## Training data

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Folder for decision logs | `AI_DECISION_LOG_DIR` | The AI writes every decision there (for training). | No logs |
| AI test runs in the lobby | `AI_TRAINING_FEED` | Address of an AI test run feed, e.g. `http://…/api/lobby-feed?instance=<name>`. The lobby shows its running and last finished games. | None |

## What the AI can play

The version line names the installed Rust AI (version, bot build, file date). Below it, one table per block – expansions, boards, options, Dune – with a logo per AI program: green plays it, red does not. A yellow row is a gap between the programs. Settings the Rust AI does not play make a game *not compatible with the AI*: *Create game* removes the AI players and shows why on hover.

### Updates of the Rust AI

Next to the version line: the result of the last check – *Up to date*, *Version … is available* or *Updated to version …*. The server looks on GitHub every 6 hours but never installs on its own.

- **Check now** looks right away.
- **Install now** appears when a newer version waits. It is the only way an update gets installed. The same button shows on the [[Dashboard|Admin-Dashboard]].

How it works and how to undo it: [[Updating]].
