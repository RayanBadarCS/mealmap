# MealMap

MealMap is a local-first weekly meal planner that turns a few dinner ideas into a practical, deduplicated grocery list. It is designed for the moment between “what should we eat?” and leaving for the shop.

## Features

- Plan meals across a Monday–Sunday board.
- Add ingredients line-by-line or comma-separated.
- Automatically merge repeated grocery items and show how many meals use them.
- Check off items while shopping and copy the list to the clipboard.
- Generate a nudge when the plan is blank.
- Store everything in the browser with no account, backend, analytics, or tracking.

## Run locally

Open `index.html`, or use any static server:

```bash
npx serve .
```

## Validation and deployment

GitHub Actions runs JavaScript syntax and asset checks on every push and pull request. The main branch deploys to GitHub Pages after validation.

## Privacy

MealMap stores meal names and ingredients only in local browser storage. Do not use it on a shared device if your grocery notes are private.

## License

MIT
