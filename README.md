# Palien – update board

The main menu of Palien reads `news.json` from this repository and shows it on the update board.
Edit the file and commit it: players see the change the next time they open the game (GitHub can take about 5 minutes to serve the new version).

- `discord`: invite link for the Discord button, for example `https://discord.gg/abc123`. While it is empty, the button says the server is coming soon.
- `news`: newest entry first. Every entry needs a unique `id`; players see a "NEW" badge until they have opened the latest one.
- `date`: `YYYY-MM-DD`, optional.
- `title`, `intro` and `items` hold Turkish (`tr`) and English (`en`) text. Plain text only.
