# Saffron sample tests

A few end-to-end tests in plain language, run by [Saffron](https://saffron-ai.io). They test [Haven & Pine](https://bookingtestarena.lovable.app), a fictional hotel made for test automation demos.

```gherkin
Scenario: Only rooms with breakfast are listed
  StepSet Search for a two-night stay
  When I tick the "Breakfast included" filter
  Then I should see "3 rooms match your stay"
  And I should not see the room "Rooftop Loft"
```

There is no test code behind these lines. An AI agent recorded each scenario once, and the recordings are in `.saffron/cache/`. Every run after that replays them in a real browser, with no AI and no AI key.

## Run them

You need Node.js 22.12 or later.

```bash
npm ci
npx playwright install chromium
npm test
```

The report is in `.saffron/reports/latest.html`.

## What is here

| File | What it holds |
|---|---|
| `features/search.saffron` | Searching for a room, and a search without dates |
| `features/rooms.saffron` | Filtering and sorting the rooms, and the booking summary |
| `features/shared.steps.saffron` | The search that the other scenarios share |
| `.saffron/cache/` | The recordings |
| `.github/workflows/saffron.yml` | The build that replays them |

The dates are written as "7 days from today", so the tests do not go out of date.

## Change one

Edit a scenario, then record it with your own AI account:

```bash
npx saffron run features/rooms.saffron
npx saffron diff
npx saffron accept --all
```

The [documentation](https://saffron-ai.io/docs) has the rest.
