# Admin: Chat filter

Words that are hidden in the lobby chat. Back to [[Admin pages\|Admin]].

![Chat filter tab](https://raw.githubusercontent.com/wiki/wrybit/terraforming-mars/images/admin/chat-filter.png)

- One word list per language (all 17 game languages). One word or phrase per line.
- Every list applies to every message, whatever language the player uses.
- An entry matches at the start of a word in any case: "bad" also catches "badword", but not "abad". Chinese and Japanese entries match anywhere. Pure numbers (e.g. "88") match only as a whole number.
- Links to other websites are always blocked, whatever the lists say.
- **Reset to default** brings back the list that ships with the game.
- The lists are stored in `db/chat-words.json` (or `CHAT_WORDS_FILE`), not in the `.env` file. Until you save, the defaults apply.

> The screenshot shows placeholder words.
