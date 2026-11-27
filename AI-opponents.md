# AI opponents

Play against the computer – alone or together with friends. The AI runs on the server, so it works on every device.

## Add AI players

In **Create game** (see [[Game options]]) set the **AI** row to 1–4. Humans and AI share the six seats.

![Create game with an AI seat](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/create-ai.jpg)

| Strength | Tag | Plays like | Thinking time | Rollouts | Candidates | Randomness |
|---|---|---|---|---|---|---|
| Easy | `[AI-]` | A relaxed opponent – good to learn the game. | 0.75 s | 4 | 4 | 0 % |
| Normal | `[AI]` | A solid player. | 1.7 s | 16 | 6 | 0 % |
| Hard | `[AI+]` | Plays to win. Default for every new AI seat. | 2.6 s | 64 | 8 | 0 % |

These are the defaults. The server admin can make each strength stronger or weaker in [Admin → AI opponents](Admin-AI-opponents#strength-of-the-rust-ai), at once and without a restart:

| To make it | Change | Why |
|---|---|---|
| Stronger | more **Rollouts** | Each candidate move is played ahead more often – the main lever. |
| Stronger | more **Candidates** | It considers more moves and overlooks fewer good ones. |
| Stronger | more **Thinking time** | It searches longer per move (and you wait longer). |
| Weaker | fewer Rollouts or Candidates | Less searching, more mistakes. |
| Weaker | more **Randomness** | It now and then takes a slightly worse move – never nonsense. |

*Threads* only make it faster on a server with several cores, not stronger.

The tag is added to the AI's name automatically. You can also add an AI later in the [[Lobby]] waiting room (**Seat an AI**) and choose its strength there.

## What the AI can play

The 🤖 icon in **Create game** marks every expansion, board and option the AI knows. Pick something without it and the AI seats disappear; hover the AI row to see which option is the reason. The AI learns more over time – new icons show up by themselves.

## During the game

While the AI thinks, the game log shows a short "thinking" line with a countdown; the AI takes about as long as a human would, so the game stays easy to follow. Without any humans in the game it plays at full speed.

![AI taking its turn](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/game-ai-turn.jpg)

The AI only knows what a human player would know: no peeking at your hand or at the deck.

## Analysis game

**Analysis game** (on by default as soon as an AI plays) turns the game into a training session:

- The log shows which cards the AI drafted, bought and discarded – but only after you made the same choice yourself, so nothing is spoiled.
- In the card view of an AI player you also see its hand.
- Hover an AI entry in the log and rate it 👍 / 👎 / 🚩, optionally with a comment (touch: double-tap, keyboard: **I**). Your ratings help to make the AI better.

Your own cards are never shown to anybody.

## Statistics

Games of humans against the AI count in the statistics. Games with only AI players don't.

## For server admins

How strong each level is and what the AI can play: [Admin → AI opponents](Admin-AI-opponents). Installing the Rust AI: [[Installation]]. New versions: [[Updating]].
