Let your players report bugs and ideas right from the game – with a screenshot, marked spots and the technical details that make a bug reproducible.

Off by default. Back to [[Admin]] · Setting: [Settings → Feedback](Admin-Settings#feedback)

## Switch it on

**Admin → Settings → Feedback → Feedback function**, then **Save**. It applies at once, no restart needed.

![Feedback tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/feedback-switch.png)

## How players open it

| Where | How |
|---|---|
| Desktop | Key **O**, or menu **Setup → Feedback** |
| Phone and tablet | Shake the phone, or the menu |

![Feedback in the menu](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/feedback/menu.png)

## What a report contains

- **Screenshot** of the page as it was, to zoom and crop
- **Points and areas** marked on it, each with its own text
- **Text** about what was noticed
- **Game data**: players, board, expansions, settings, version
- **Technical details**: browser, system, screen and window size, WebGL, language, local time

Player ids never leave: the address of a game is the spectator link, which only allows watching.

## Where it goes: GitHub

A report becomes a **public issue** of [wrybit/terraforming-mars](https://github.com/wrybit/terraforming-mars/issues), submitted with the player's **own GitHub account** – no token or mail account on your server.

1. **Send feedback** puts the screenshot into the clipboard. The form makes way for a card *Almost done: paste the screenshot into the issue* with the copied picture and three steps.
2. **Open GitHub** opens a new issue, already filled in with text, markers and details; the place for the picture is marked in bold.
3. The player pastes the screenshot – the card shows the keys of the device (⌘ V on a Mac, Ctrl V elsewhere, a long touch → *Paste* on phones) – and submits.

![After sending](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/feedback/steps.png)

<img src="https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/feedback/steps-phone.png" width="300" alt="On a phone">

> Players need a GitHub account to submit. Everything in the issue is public – the overlay says so before sending.

## Troubleshooting

| Problem | Meaning |
|---|---|
| No **Feedback** in the menu | The function is off: switch it on in Settings → Feedback. |
| *Not in your clipboard yet* on the card | The browser refused the clipboard (it needs HTTPS). Click **Copy screenshot**, then paste. |
| 404 on GitHub | Issues are switched off in the repository (forks start without): Settings → General → Features → Issues. |
| Nothing happens when shaking | iPhones ask for the motion sensor once; open the feedback from the menu instead. |
