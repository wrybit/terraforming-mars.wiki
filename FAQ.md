# FAQ

## Playing

<table width="100%"><tr><td>

**❓ Do I need an account?**

No. In the [[Lobby]] you pick a name and a picture; they are stored only in your browser. Your seat in a game is your personal game link – keep it.

</td></tr></table>

<table width="100%"><tr><td>

**❓ I lost my game link.**

Open the [[Lobby]] in the same browser: your games are listed there and your own waiting room opens by itself. If you joined via a link on another device, ask the host – they can **Copy link** for every seat.

</td></tr></table>

<table width="100%"><tr><td>

**❓ How do I invite friends?**

Open the game in the lobby, open its waiting room and **Copy link**. Or leave seats free and let people from the lobby join. See [[Lobby]].

</td></tr></table>

<table width="100%"><tr><td>

**❓ Can I play against the computer?**

Yes – set the AI row in **Create game**. Three strengths, works with most expansions. See [[AI opponents]].

</td></tr></table>

<table width="100%"><tr><td>

**❓ Why did my AI players disappear?**

You picked an expansion or option the AI can't play yet. Options with the 🤖 icon work; hover the AI row to see which setting blocks it.

</td></tr></table>

<table width="100%"><tr><td>

**❓ Can I take a move back?**

Only if the game was created with **Allow undo** ([[Game options]]). Otherwise ask the server admin – they can roll a game back ([Admin → Games](Admin-Games#load-a-game)).

</td></tr></table>

<table width="100%"><tr><td>

**❓ Does it work on my phone?**

Yes, in the browser. See [[Mobile view]].

</td></tr></table>

<table width="100%"><tr><td>

**❓ How do I change the language?**

With the flag button at the top of the game – 17 languages.

</td></tr></table>

<table width="100%"><tr><td>

**❓ What do the keyboard keys on the buttons mean?**

Every main button has a shortcut, shown as a small keycap on the button (for example **↵** to confirm, **⌥ 1** for the first game in the lobby).

</td></tr></table>

<table width="100%"><tr><td>

**❓ Where are the rules?**

Use the official rulebooks of FryxGames for the base game and its expansions. The ⓘ buttons in **Create game** explain each expansion and option.

</td></tr></table>

## Running a server

<table width="100%"><tr><td>

**❓ How do I run my own server?**

One command – see [[Installation]]. With Docker: [[Docker]].

</td></tr></table>

<table width="100%"><tr><td>

**❓ Where are the settings?**

In the browser under `/admin` → [[Settings|Admin-Settings]]. Everything is stored in the `.env` file ([[Configuration]]).

</td></tr></table>

<table width="100%"><tr><td>

**❓ Can my server help the AI get better?**

Yes – switch on [[Sharing game data]] in Admin → Settings → Export. Finished games go to the AI training, anonymous by default.

</td></tr></table>

<table width="100%"><tr><td>

**❓ Which database should I use?**

SQLite (the default) for a private server, PostgreSQL for many players. See [[Databases]].

</td></tr></table>

<table width="100%"><tr><td>

**❓ My games disappear after 10 days!**

That is the PostgreSQL default for unfinished games. Set **Delete unfinished games after** in [Admin → Settings → Games](Admin-Settings#games).

</td></tr></table>

<table width="100%"><tr><td>

**❓ How do I update?**

See [[Updating]]: start the installer in the folder of your installation – it shows what is new and updates with one choice. The Rust AI updates with **Install now** in the admin page.

</td></tr></table>

## About this project

<table width="100%"><tr><td>

**❓ Is this the official game?**

No. This is a fan-made fork of the open-source [terraforming-mars](https://github.com/terraforming-mars/terraforming-mars) project, with a redesigned interface, a lobby, mobile view and AI opponents. It is not affiliated with FryxGames, Asmodee Digital or Steam. Please support the publisher and buy the board game.

</td></tr></table>

<table width="100%"><tr><td>

**❓ What changed lately?**

See the [Changelog](https://tm.baiz.org/showcase-gallery/feature-log).

</td></tr></table>

<table width="100%"><tr><td>

**❓ I found a bug.**

Open an issue on [GitHub](https://github.com/wrybit/terraforming-mars/issues) with what you did and what happened. Please don't post your game links or player IDs – they give access to your seat.

</td></tr></table>

