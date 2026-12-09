# 🚆 Fare Signal

<div align="center">

### I wanted a train ticket below €40. I built a watcher that would tell me on Telegram.

*Check twice. Tell me once.*

[▶ Watch the walkthrough](https://annamariadirella-coder.github.io/fare-signal/demo-video.html) · [🚆 Try the interactive demo](https://annamariadirella-coder.github.io/fare-signal/) · [Read the full story](docs/CASE_STUDY.md)

</div>

---

## See the whole idea in two minutes

<div align="center">

[![Watch the Fare Signal walkthrough](assets/video-poster.svg)](https://annamariadirella-coder.github.io/fare-signal/demo-video.html)

**A rising fare, two checks, one useful message. All demo data is made up.**

</div>

## Why I built it

I needed a train ticket for a trip in Germany, and the fare I was watching kept going up. Going back to the booking site again and again wasn’t helping.

So I widened the search: **same day and route, direct trains after 12:30, below €40**. I built a watcher to check for a suitable fare about every two hours, verify it a second time and send me a Telegram alert.

I bought a ticket for a later train, then switched the alerts off. The system didn’t buy anything; it helped me know when to look. The paid fare is private, so this project doesn’t claim a saving I can’t show.

> **Two versions, one story.** The original private system read real railway prices and sent real Telegram alerts. It is now off. This public repository recreates the journey with made-up trains, prices and messages. It does not check live fares or send messages to your phone.

## What you can explore

The browser demo lets you play through the idea without an account or installation:

1. Set up a pretend bot and start a pretend chat.
2. Start the watcher, move the clock forward two hours and run a check.
3. See a suitable train checked twice before an alert appears.
4. Open the notebook to see what the watcher found and remembered.
5. Stop the watch after the pretend purchase.

Nothing runs in the background. Reloading the page clears the demo.

## The rules behind the alert

The alert only goes out when the fare is **strictly below €40**, the train matches the route and timing rules, and two reads agree.

| What the system sees | What happens |
|---|---|
| €47.90, checked twice | No alert: over budget. |
| €34.90 for a suitable train, checked twice | One alert. |
| Exactly €40.00 | No alert: the rule is below €40. |
| €34.90, then €39.90 | No alert: the reads do not match. |
| The same train and fare were already sent | No duplicate alert. |
| It is unclear whether an alert arrived | Pause for review instead of risking a duplicate. |

Checking twice helps catch mistakes; it does not hold a fare. The booking site can change the price before you buy.

## What’s real, and what’s simulated?

| Part | Original private system | Public project |
|---|---|---|
| Train prices | Read from the railway site | Made-up data |
| Two-hour checks | GitHub Actions; now off | A button moves a pretend clock |
| Telegram | Real alerts to my chat; now stopped | Simulated setup, chat and message |
| Purchase | I bought the ticket on the booking site | No purchase |

The original project’s story is shared without keys, private chats, ticket details or monitoring history. This repo is a runnable demo, not a public live-fare service.

## The little tech corner

The demo uses **JavaScript**, with no extra libraries. Its page and tests share the same fare-checking rules. Money is counted in cents, so €34.90 is represented as `3490` for comparisons.

| Where to look | What you’ll find |
|---|---|
| `src/monitor.mjs` | Fare rules and the alert notebook |
| `demo/fixtures.mjs` | Made-up trains and prices |
| `demo/journey.mjs` | Pretend bot, clock and stop button |
| `demo/app.mjs` | Demo controls and chat |
| `tests/` | Checks for the rules and walkthrough |
| `assets/` | Illustrations, cover and examples |
| `.github/workflows/` | Checks and GitHub Pages publishing |

The tests check the train, price limit, matching reads, duplicate alerts and unclear delivery. Passing tests does not mean every possible case is covered.

[![Automatic checks](https://github.com/annamariadirella-coder/fare-signal/actions/workflows/ci.yml/badge.svg)](https://github.com/annamariadirella-coder/fare-signal/actions/workflows/ci.yml)

## Project documentation

- [The full story: problem, choices and outcome](docs/CASE_STUDY.md)
- [The journey from search to message](docs/JOURNEY.md)
- [How the code works](docs/ARCHITECTURE.md) and [what I checked](docs/QA.md)
- [How to publish a copy](docs/PUBLISHING.md)
- [How to contribute](CONTRIBUTING.md) · [security](SECURITY.md) · [code of conduct](CODE_OF_CONDUCT.md)

## Run the demo on your computer

You need **Node.js 22 or newer**.

```powershell
git clone https://github.com/annamariadirella-coder/fare-signal.git
cd fare-signal
npm start
```

Open **http://127.0.0.1:8765** in your browser. Keep the terminal open while you use the demo; press **Ctrl+C** there to stop it. There are no extra packages to install.

If you’re on Windows and `git` or `npm` isn’t recognised, install [Git for Windows](https://git-scm.com/download/win) or [Node.js](https://nodejs.org/en/download), then reopen PowerShell. No Git? Download the ZIP from GitHub, unzip it and run `npm start` in the project folder.

| Command | What it does |
|---|---|
| `npm start` | Runs the demo locally |
| `npm test` | Runs 16 checks |
| `npm run check` | Checks syntax, files and a few private-data patterns |
| `npm run build` | Builds the site into `dist/` |
| `npm run standalone` | Creates a single-file demo |


## Notes & credits

- **Code licence:** [MIT](LICENSE).
- **Demo:** Trains, fares, clocks and chat messages are simulated. The project is not affiliated with Telegram or a railway company.

<div align="center">

**Thanks for taking a look.**<br>
[🚆 Try the Fare Signal demo](https://annamariadirella-coder.github.io/fare-signal/)

</div>
