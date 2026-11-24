# Admin: Push

The browser notifications of the [[Lobby]]. Back to [[Admin]] · Pages: [[Dashboard|Admin-Dashboard]] · [[Games|Admin-Games]] · [[Players|Admin-Players]] · **Push** · [[Settings|Admin-Settings]] · [[Raw data|Admin-Raw-data]]

![Push](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/push.jpg)

## Key figures
Subscribed browsers, messages delivered lately, events with push, notifications that only work while the page is open, and how long a subscription lives without a lobby visit (30 days).

**Delay of test messages** (top right): time between clicking a test button and sending – enough to switch to another app and see the notification arrive like a real one.

## Messages
One card per message. Each card says when it fires, who gets it, when it is **not** sent, how it is shown, the deep link and a preview.

| Message | Fires when | Goes to |
|---|---|---|
| Somebody joined your game | A player takes a free seat. | The host. |
| Somebody asks to join | A player removed twice by the host tries again. | The host, who can let them in or decline. |
| The game has started | The host starts, or the last seat gets ready. | Everybody seated in the lobby, except whoever started it. |
| Your turn | The open game page notices it is your move. | Only the open game tab – no push. |

**Send test to this browser** shows the message in your own browser.

Good to know:
- If the page is in front, players see a message inside the page instead of a system notification.
- Players can switch each message off in the game settings.
- A host who can be reached by push keeps the open game for 30 minutes with the lobby closed (otherwise 45 seconds).

## Recent deliveries
The last messages the server sent.
