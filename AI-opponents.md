# AI opponents

Play against the computer – alone or together with friends. The AI runs on the server, so it works on every device.

## Add AI players

In **Create game** (see [[Game options]]) set the **AI** row to 1–4. Humans and AI share the six seats.

![Create game with an AI seat](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/create-ai.jpg)

| Strength | Tag | Plays like |
|---|---|---|
| Easy | `[AI-]` | A relaxed opponent – good to learn the game. |
| Normal | `[AI]` | A solid player. |
| Hard | `[AI+]` | Plays to win. Default for every new AI seat. |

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

Which AI engine runs and how strong each level is: [Admin → Settings → AI opponents](Admin-Settings#ai-opponents). Installing the optional Rust AI: [[Installation]].
