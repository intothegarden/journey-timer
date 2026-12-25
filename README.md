# Journey Timer

A single-page, client-side timer with a nature-themed journey animation. Hosted on GitHub Pages.

- **Start** begins timing from now, or from an earlier time today chosen in the time picker.
- The start time is saved in `localStorage`, so reloading the page keeps the timer running.
- **Intensity** (1–20, set before starting) scales the height of the hills: about 1–7 is mild (gentle hills), 8–12 moderate, 13–20 intense (a tall mountain). The timings stay the same.
- A little cart rides a stepped track through the hills:

| Elapsed    | Height |
|------------|--------|
| 0 – 30 m   | 0 (Meadow) |
| 30 m – 1 h | 1 (Foothills) |
| 1 h – 1 h 30 | 2 (Ridge) |
| 1 h 30 – 3 h | 3 (Summit) |
| 3 – 4 h    | 2 |
| 4 – 5 h    | 1 |
| 5 h +      | 0 – parks by the lake and stays still |

Each climb or descent takes 6 minutes, starting at the time shown.
