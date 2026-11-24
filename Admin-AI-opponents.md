# Admin: AI opponents

Which AI plays the AI seats and how strong it is. All settings here take effect at once – no restart. Back to [[Admin pages\|Admin]].

![AI opponents tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/ai-opponents.png)

## Server load

Live processor, core and memory load, split into game server, AI and other programs. Use it to see how much strength your server can handle. The AI share is only measured on Linux servers.

## AI program

| Setting | `.env` key | What it does | Default |
|---|---|---|---|
| AI engine | `AI_ENGINE` | Program that plays the AI seats of new games: TypeScript or Rust. Running games keep theirs. | TypeScript |
| TypeScript as a stand-in | `AI_TYPESCRIPT_FALLBACK` | On: settings the Rust AI cannot play get the TypeScript AI, and it decides when the Rust AI drops out mid-game. Off: such settings count as not compatible with the AI; mid-game a standard move decides. | On |
| Fallback to TypeScript after (ms) | `AI_RUST_EXTRA_WAIT_MS` | Extra time on top of the thinking time. Without an answer of the Rust AI by then, the TypeScript AI decides. | `10000` |

The Rust AI needs the Rust AI package – see [[Installation]].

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

## What the AI can play

Lists the expansions, options and boards each AI engine supports. Settings outside this list make a game *not compatible with the AI* (or hand the seat to the TypeScript stand-in). The Rust column stays empty until the Rust AI package is installed.

## Training data

| Setting | `.env` key | What it does | Empty means |
|---|---|---|---|
| Folder for decision logs | `AI_DECISION_LOG_DIR` | The AI writes every decision there (for training). | No logs |
| AI test runs in the lobby | `AI_TRAINING_FEED` | Address of an AI test run feed, e.g. `http://…/api/lobby-feed?instance=<name>`. The lobby shows its running and last finished games. | None |
