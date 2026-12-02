# Weather check-in

A quick team mood check-in for the start of meetings. Share your screen, drag each person's sticky note anywhere on the weather board, then reveal the team forecast and a GIF.

Where a note lands sets its score: the middle of Thunderstorm is 1, the middle of Sunny is 5, and anywhere in between counts (for example 3.24). Scores aren't shown during the check-in, only the team average at the end.

The first time you open it, add your team. After that, just tap anyone who's away. Use "Edit team" if the team changes.

## Use it locally
Double-click `index.html` to open it in your browser. Everything is saved in that browser.

## Live site
https://nhmy05.github.io/team-checkin/

## Put it on GitHub Pages
1. On GitHub, create a new repository, for example `weather-checkin`.
2. Click **Add file > Upload files** and upload `index.html` (and a `gifs` folder if you have one).
3. Go to **Settings > Pages**. Under "Build and deployment", pick **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
4. After a minute your app is live at `https://<your-username>.github.io/weather-checkin/`.

History saved on your laptop doesn't carry over to the GitHub Pages version. Use **Trend > Export CSV** on one, then **Import CSV** on the other.

## GIFs
Open **GIFs** from the start screen and paste direct GIF links. On Giphy, open a GIF, right-click it, then "Copy image address".
You can also put GIF files in a `gifs` folder next to `index.html` and add them as `gifs/name.gif`.

## Shortcuts during a turn
- 1 to 5: place the note in the middle of that weather
- Left and right arrows: nudge the note sideways
- Up and down arrows: move the note up or down
- R: pick a random next person
- Enter: reveal the forecast (after the last person)
- Backspace: undo
