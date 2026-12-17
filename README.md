# Weather check-in

A quick team mood check-in for the start of meetings. Share your screen, each person puts their sticky note on the weather board, then reveal the team forecast and a GIF. The whole thing has a 5-minute timer.

**Open it:** https://nhmy05.github.io/team-checkin/

## How it works
1. Tap anyone who's away, then **Start check-in**.
2. Someone volunteers to go first. Tap their name. No volunteer? Use **Pick at random**.
3. Drag their note onto the board.
4. They call on the next person. Tap that name, and repeat until everyone is placed.
5. **Reveal team forecast**.

Where a note lands sets its score: the middle of Thunderstorm is 1, the middle of Sunny is 5, and anywhere in between counts (for example 3.24). Scores aren't shown during the check-in, only the team average at the end.

Use **Edit team** if the team changes.

## Where things are saved
The team list, check-in history and GIFs are saved in a Google Sheet, so whoever opens the site sees the same data.

- Check-ins are saved as scores only, without names. The Sheet also keeps the team list and who's away.
- Look at the tag in the bottom left. "Saved to Google Sheet" means it worked. If the Sheet can't be reached, the check-in stays in your browser and retries later.
- Anyone with the site link can add or delete check-ins, so don't put anything private in it.

## New chair?
Just open the link above. Nothing to install, and past check-ins are already under **Trend**.

## GIFs
Open **GIFs** and paste a link to a GIF. It has to be the link to the image itself. On Giphy: open a GIF, right-click it, then "Copy image address".

The reveal shows a "Celebrate" GIF when the average is 3.5 or higher and nobody is in a storm. Otherwise it shows a "Cheer up" one.

## Keyboard shortcuts
- R: pick who goes first at random
- 1 to 5: place the note in the middle of that weather
- Left and right arrows: nudge the note sideways
- Up and down arrows: move a placed note up or down
- Backspace: undo
- Enter: reveal the forecast, once everyone is placed

## Changing the app
Everything is in `index.html`. Opening that file on your computer uses the same Google Sheet, so delete any test check-ins under **Trend** afterwards.

A push to `main` updates the live site after a minute or so.
