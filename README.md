# december

A one-page habit tracker for 31 days of success spirals, December 2026.

Live at https://chrcha1.github.io/december/

## The habits

| habit    | target  | minimum |
| -------- | ------- | ------- |
| meditate | 20 min  | 13 min  |
| explain  | 1+ min  | 1 min   |
| read     | 30 min  | 5 min   |
| speak    | 2+ min  | 2 min   |
| abs      | 3 x 10 hanging straight leg raises | 1 min |

Explain is talking through something I learned that day; speak is reading words on a page out loud.

The minimum is what keeps the streak alive. The streak only counts days with all five boxes checked.

## Scar cream

Its own column in the grid, one tap per day. It does not affect the streak, perfect days or the progress bar.

## Bonus habits

Optional extras (sprints, presentation, splits, posture, daylight, recall, new word, reach out, cook). They never affect the streak, perfect days or the progress bar.

- Tap a day's bonus cell to open a dropdown and check off that day's bonus habits.
- Tap the "bonus" column header to add or remove bonus habits.

## How to use it

- Tap a box to check it off. Tap again to undo.
- Press and hold a box (or right-click) to write a note. Boxes with a note get a yellow corner; tap the corner to read it.
- Tap a habit's icon to see its purpose card, target and minimum. The text is editable.
- Future days are locked. Past days can be backfilled.

## Vocab

Below the tracker: tap a word for its meaning and ten example sentences, then practise with fill-the-blank and a word-to-meaning matching round. New words are added to the `WORDS` list in `index.html`.

## Where the data lives

Each device saves to its browser's local storage. With sync on, the page also keeps a secret gist on your GitHub account (`december-habits.json`) in step, so every device shows the same thing.

To turn sync on, tap "sync: off" at the top of the page and follow the two steps. It needs a GitHub token with only the `gist` scope, pasted once per device. The token is stored in that browser only and is never in this repo.

When two devices change different boxes, both changes are kept. When they change the same box, the most recent change wins.

## Files

The whole site is `index.html`. No build step, no dependencies. GitHub Pages serves it from the `main` branch.
