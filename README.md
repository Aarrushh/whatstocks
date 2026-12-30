# WhatStocks

**See what you really own, what the news means for it, and whether the money going into AI will pay off.**

Markets, AI adoption · Founder and sole developer · March to November 2026 · Early version (v0.4)

## The idea

If you own a world index fund, you probably think your money is spread across the whole world. On 9 November 2026, about 15.6% of it was riding on AI, and the name of the fund doesn't tell you that. (That's by WhatStocks' own map, which counts the big cloud companies as half.)

Companies are spending huge amounts on building AI. It only pays off if people start using it, and paying for it, fast enough. If they don't, your fund could fall too, even if you never chose to invest in AI.

So I built WhatStocks to answer three questions:

- What do I really own, once I look inside my funds?
- What does today's news mean for it?
- Is AI being adopted fast enough to pay back what's being spent on it?

It runs on your own computer, with Claude Code or any other AI coding agent. There's no account, and your amounts never leave your computer (see [What leaves your computer](#what-leaves-your-computer)).

![The Overview page: your mix against the world index and the Nasdaq-100, the morning brief, and your sectors against the sector average](docs/images/overview.png)

## What I did

- Built a private portfolio dashboard that compares your investments with the world index and each sector's average, and picks out the daily news that affects what you own; used regularly by me and one other investor
- Modelled whether AI is being adopted fast enough to pay back what's spent on it; found users paid about 18% of what's needed, with about 15.6% of a world index fund riding on AI

## What it found

With figures up to 8 November 2026:

![The bet page: what the AI build-out needs back each year against what end users pay, with the regime, the three readouts and the sliders](docs/images/bet.png)

- Over the last year, end users paid about **18%** of what the AI build-out needs to earn back (somewhere between 10% and 28%).
- whatstocks calls that **"Straining"**: some warning signs are on, but none of the four crash paths it watches has gone red.
- If AI use keeps growing fast, its projection has the money earned back by the end of 2030. That rests on the growth lasting, and you can change the assumptions yourself.

## What isn't true yet

- It's an early version (v0.4), so expect rough edges.
- Several figures behind the bet page are still estimates. Each one is graded on the page.
- It can't tell you if or when a crash will come, and it never tells you what to buy or sell.

## What it does

whatstocks is a personal news and portfolio tracker. Each morning it reads
the world's news against what you own, and shows how events reach your money:
which themes and regions you are exposed to, how that compares with a world
index fund, and how a conflict would ripple through your holdings. You can
also write down what you think will happen, and it keeps score of your calls
over time.

> **Status: early (v0.4).** The whole pipeline, the eight-page dashboard,
> conflict scans and "Will the bet pay off?" run on the demo user, and the
> tests pass offline. New in v0.4: [Will the bet pay off?](#will-the-bet-pay-off)
> The design is in [docs/SPEC.md](docs/SPEC.md), and the page's design in
> [docs/DASHBOARD.md](docs/DASHBOARD.md).

## What you see each morning

One page, `dashboard.html`, that works offline and fetches nothing. It has
eight pages, in a dark or a light theme:

| Tab | Question it answers |
|---|---|
| **Overview** | How did my mix do today and over the past year, next to the world index and the Nasdaq-100? How do my stocks in each sector do against that sector's average? What matters this morning, and what is coming up? |
| **Holdings** | My mix against the world index and the Nasdaq-100 over six windows, my sectors against their averages, and for each holding: its price line, what is inside it (companies, countries, themes), today's news on it, and the state of the themes around it. |
| **News & world** | Which of the 10 geopolitical themes matter to *my* money today, what state each is in, how events ripple from one theme to another (especially into AI), and what to watch next. |
| **Exposure** | Where is my money actually exposed (AI build-out, defence, oil, India, ...), and how does that compare with a plain world index fund? Which holding puts me into which theme? |
| **Scenarios** | If a conflict I name broke out, where would it reach my money? A bubble map of every theme and region it touches, my share against the world's. |
| **Views** | What do I think will happen, how sure am I, and what did today's news say for or against it? |
| **Record** | Were my past calls right? Did my trades follow my own views? |
| **The bet** | Will the AI build-out pay off? Is the world adopting AI fast enough, and paying enough for it, to earn back what is being spent? Which of four possible crashes are flashing, and how much of my money would each reach? |

<table>
<tr>
<td width="50%"><img src="docs/images/world.png" alt="News and world: the morning brief and each theme that matters to your money"><br><b>News & world.</b> Today's news, theme by theme, with your share next to the world's.</td>
<td width="50%"><img src="docs/images/exposure.png" alt="Exposure: every theme and country, you against the world index"><br><b>Exposure.</b> Where your money really sits, looked through funds.</td>
</tr>
<tr>
<td><img src="docs/images/scenarios.png" alt="Scenarios: a bubble map of where a China blockade of Taiwan would reach the portfolio"><br><b>Scenarios.</b> Where a conflict you name would reach your money.</td>
<td><img src="docs/images/holdings.png" alt="Holdings: your mix against the world index and the Nasdaq-100, your sectors against their averages, and every holding with its moves"><br><b>Holdings.</b> Your mix and sectors against their benchmarks, and each holding's moves and themes.</td>
</tr>
<tr>
<td><img src="docs/images/views.png" alt="Views: your calls with probabilities, deadlines and today's evidence for or against"><br><b>Views.</b> Your calls, and the news for and against them.</td>
<td><img src="docs/images/record.png" alt="Record: Brier score of your calls and your trades next to the views they cite"><br><b>Record.</b> How your calls scored, and whether your trades followed your views.</td>
</tr>
</table>

The screenshots show the demo: a fictional investor, not a real portfolio.

Press `Ctrl K` (`⌘K` on a Mac) or `/` to jump to any page, holding, theme,
view, scan or crash path, or to copy a command for Claude Code. `1` to `8` switch pages,
`T` switches the theme and `Esc` closes a card. Every mark on a chart has a
hover tip.

The **morning brief** covers the day's world events, and it reads each one
through the same four questions:

1. What happened? (with a source link)
2. Where does money move: who pays, and who gets paid?
3. Which themes, regions and holdings of yours does it touch?
4. Does it count for or against any of your views?

The brief does not tell you what to think about an event. It gives you a
fixed way to read one. It must give a line on every theme that is 2% or more
of your portfolio or that one of your views names, and it leaves out the
themes that do not touch you.

### Against the Nasdaq and your sectors

The Overview chart draws your mix next to the world index and the
Nasdaq-100, all in your own currency. Below it, your stocks are grouped by
sector, and each group is set against that sector's average: the MSCI World
fund for the sector (for example `XDWS.DE` for consumer staples), over one
month, three months, the year to date or a year. Funds and cash have no
single sector, so they stay out of that table. Every line is today's mix
replayed over the window, not your actual past return.

To compare with another index, add it to `my/settings.yaml`:

```yaml
compare:
  Nasdaq-100: EQQQ.DE
  S&P 500: SXR8.DE
```

### Conflict scans

Type `/scan` and name any conflict, for example "China blockade of Taiwan".
The code searches the past week's news for it. Your AI marks which themes and
regions the conflict would hurt or help, and how strongly. The code then
computes how much of your portfolio, and of the world index, each one reaches
(each company counted once), which of your holdings it reaches, and how
today's holdings did in past episodes your AI picks. The Scenarios tab draws
it as a bubble map. A scan is a map of where a conflict would reach your
money, not a forecast.

### Will the bet pay off?

AI infrastructure is built like a utility: the money goes out now, as
capex, and comes back only as the world adopts AI and pays for it. The bet
page puts two curves on one chart: what end users must pay for AI each year
for the build-out to earn back its cost, and what they actually pay, in
tiers from the most solid (paying customers) to the least (investor money
paying for compute). The bet pays off if the second catches the first
before the GPUs bought in 2024 to 2026 are written off. The picture at the
top of this page shows it.

Sliders change the assumptions (GPU life, cost of capital, how fast prices
fall), and every piece of both curves can be switched off to see what it
does to the answer. Around the chart: four ways it could crash (capex cuts,
an equity drawdown, a credit event, a price collapse) and the pace of
adoption, each with visible amber and red levels; how much of your
portfolio each would reach, next to the world index; and every figure with
its source and its grade.

Python computes every number. The figures the code cannot fetch sit in a
sourced ledger. Type `/bet` when you want the stale ones brought up to date:
your AI lists what is due, looks for each figure, and shows you each one
with its source before it writes anything. When a crash path changes state,
the morning brief says so, and it counts as evidence for or against the
views you link to it. The page shows no probability of a crash, and never
suggests one.

## What it will never do

- Tell you to buy or sell anything, or give price targets.
- Place orders, or ask for a broker login that can trade.
- Send money amounts to the AI. The AI sees only tickers and percentages.
- State a fact without a link to a source that the code fetched itself.
- Change your views for you. It shows evidence, and you decide.

## Getting started

You need [uv](https://docs.astral.sh/uv/) and an AI coding agent.
[Claude Code](https://claude.com/claude-code) is what the steps below use;
for another agent, see [Not using Claude?](#not-using-claude). uv installs
the right Python version for you.

`/setup` is the onboarding. It takes about 15 minutes, and Claude walks you
through it one step at a time, showing each file it writes:

1. **Your folder.** It creates `my/`, which stays on your computer.
2. **Your currency and benchmark.** The currency you think in, and the world
   index fund to compare against (MSCI ACWI unless you pick another).
3. **Your holdings.** Drop in a broker CSV export or type them in. It maps
   them to `my/holdings.csv` and asks you to check the result. It never
   connects to a broker.
4. **Your themes.** For each stock that sits in none of the 10 themes, it
   proposes one with a reason, and you accept or reject it.
5. **Your views.** It turns 2 or 3 things you believe about the next one to
   three years into dated calls a stranger could check. You set every
   probability; it never suggests one.
6. **Your first morning.** It runs `/morning` and opens your dashboard.

After that, the news, the brief and every chart are about your holdings and
your views.

```text
git clone https://github.com/Aarrushh/whatstocks
cd whatstocks
uv sync
claude
> /setup      # import a broker CSV, write your first 2-3 views
> /morning    # every morning: refresh, read the news, build the page
> /scan       # any time: "China blockade of Taiwan", "Iran war", ...
> /bet        # when you like: bring the bet page's figures up to date
```

`/setup` creates a `my/` folder. Git ignores it, so your own data never ends
up in a commit. `/morning` runs `whatstocks prepare`, has Claude write the
brief from the payload, then runs `whatstocks finish` and gives you
`my/out/dashboard.html`.

### Try the demo first

The demo is a fictional euro-based investor with three views and three
logged trades.

```text
uv run whatstocks --dir demo prepare
uv run whatstocks --dir demo finish --no-brief
```

Then open `demo/out/dashboard.html`. Inside Claude Code, ask for
"/morning on the demo folder" to get the brief as well, and "/scan Iran war
on the demo folder" for a scan.

### Not using Claude?

whatstocks is built around Claude Code, but nothing in it needs Claude. Any
AI coding agent that can read files and run commands in this folder can run
it: Codex, Cursor, Copilot, Gemini CLI, or a local model. The slash commands
are Claude Code's shortcuts for four instruction files, so with another
agent, ask it to follow the file instead:

| In Claude Code | With any other agent |
|---|---|
| `/setup` | "Follow `.claude/skills/setup/SKILL.md`." |
| `/morning` | "Follow `.claude/skills/morning/SKILL.md`." |
| `/scan Iran war` | "Follow `.claude/skills/scan/SKILL.md` for: Iran war." |
| `/bet` | "Follow `.claude/skills/bet/SKILL.md`." |

The checks that keep your amounts away from the AI, and advice out of the
brief, are in the code, so they work the same whichever model you use.

## Make it yours

`/setup` gives you a starting point. After that, the dashboard is yours to
change, and you do not need to write code to change it. Open your AI agent
(Claude Code or any other) in this folder and say what you want in plain
words:

| You say | What the AI changes |
|---|---|
| "Add Rheinmetall and BAE to defence." | Your theme file, `my/themes.yaml` |
| "I follow Japan closely. Add a Japan theme with its own news." | Your theme file: a new theme, its proxy fund and its news search |
| "Take Microsoft out of AI build-out. I don't see it that way." | Your theme file, with `remove:` |
| "Add the Financial Times and Nikkei Asia to the news." | The news feeds, `sources/feeds.yaml` |
| "Put my views at the top of the Overview page." | The page, in `web/` |
| "Add a card showing my exposure to the US dollar." | The numbers in Python, then a card on the page |
| "Make the accent colour green." | The page's colour tokens |
| "Compare my mix with the S&P 500 too." | Your settings, `compare:` in `my/settings.yaml` |
| "On the bet page, start with 6 years of GPU life, and count a crash in credit as evidence for my capex view." | Your bet file, `my/bet.yaml` |

The theme map that ships with whatstocks is a starting opinion, not a fact.
If you see the world differently, change it: your changes sit in your own
`my/themes.yaml`, on top of the shipped map, and never touch it.

### The guardrails

You can try things freely, because the repo is set up so that an
experiment cannot cost you your data:

- **Your data lives in one folder.** Everything about you is in `my/`, and
  git ignores it, so it never ends up in a commit or on GitHub.
- **The AI backs up before it edits your data.** Before it changes a file in
  `my/`, it copies the file into `my/backups/<date>/`, shows you the change
  and waits for your yes. It never deletes anything in `my/` by itself.
- **Your record cannot be rewritten.** Past forecasts and decisions are
  never edited or deleted, only added to, so your score stays honest.
- **Changes to the code happen on a branch.** For anything outside `my/`,
  the AI first makes a branch. If you don't like the result,
  `git switch main` takes you back to the version you had.
- **The AI checks its own work.** It runs the tests, rebuilds the page and
  looks at it before it says a change is done, and it tells you what it
  checked.
- **Some rules hold whatever you ask.** The core promises in
  [What it will never do](#what-it-will-never-do) stay: no buy or sell
  advice, no amounts sent to the AI, no broker logins, and a page that
  fetches nothing. If a request would break one, the AI says so and offers
  the nearest thing that keeps it.

These rules are written for the AI in [CLAUDE.md](CLAUDE.md), which Claude
Code reads when it opens this folder. Other agents look for
[AGENTS.md](AGENTS.md), which points them to the same rules. If yours reads
neither by itself, start by telling it: "Read CLAUDE.md first."

### If something goes wrong

| What happened | How to undo it |
|---|---|
| A change to your holdings, views, themes or bet figures | Copy the file back from `my/backups/<date>/` |
| A code or page change you don't like | `git switch main` |
| A change to one file that is not committed yet | `git restore <file>` |
| The page looks broken | `uv run pytest`, then ask your AI to fix what fails |

To be safe, keep your own copy of `my/` somewhere else too, for example in
a cloud drive folder. It is the one part of whatstocks that exists only on
your computer.

## What leaves your computer

| Goes to | What | Why |
|---|---|---|
| Yahoo Finance | The ticker symbols you hold, plus the theme proxy ETFs and the AI companies the bet page follows | Daily prices, and those companies' share counts |
| European Central Bank | Currency codes | Exchange rates |
| iShares | A request for the MSCI ACWI holdings file | Looking through funds |
| News feeds and Google News | The theme search queries in `themes/themes.yaml` | The day's news |
| Google News | The conflict name you type for a scan | The scan's news |
| FRED (St. Louis Fed) | Four fixed series ids | The bet page's adoption survey and credit spreads |
| SEC EDGAR, only if you set `sec_contact:` in `settings.yaml` | The name and email you set (the SEC asks every client for one), and the AI companies' SEC ids | The bet page's capex and cash-flow figures |
| Your AI (Claude, or the model you use) | Tickers, portfolio percentages, your open views, headlines, and the bet page's states and readings (as shares, never dollars) | Writing the brief |
| Your AI, for a scan | The conflict name, theme and country percentages, your holdings' percentages, headlines | Marking the channels |
| Your AI, for `/bet` | The bet page's due list (public figures about companies) and its web searches for them | Finding each figure, with its source |

Quantities, amounts and account names stay on disk. A check in code stops
the run if any of them would reach the AI.

## Known limits

- The world benchmark and Vanguard All-World funds are looked through with
  the iShares MSCI ACWI file. The Vanguard match is an approximation, and
  the page says so.
- Yahoo prices are free but unofficial. When they fail, the page uses the
  last cached prices and shows a banner.
- The theme map is a judgment call, written down where you can see it and
  change it. Partial members count half.
- Theme betas from calm years understate how closely things move together
  in a real crash.
- The bet page is only as fresh as its ledger. Figures go stale between
  `/bet` runs, and several of its judgment calls (the exit multiple, the
  stack's profit share, running costs) are estimates that still need a
  source. Each one is graded on the page, so you can see what rests on what.

## Development

```text
uv run pytest
```

The tests run offline, with synthetic prices, holdings files and news. To
add a fund that can be looked through, add it to `sources/funds.yaml`. To
add a theme or a company, edit `themes/themes.yaml`.

The page is a React app in `web/` (Vite, TypeScript, Tailwind, shadcn/ui,
Motion). Python computes every number and fills the page with them, so
using whatstocks needs Python only. To change the page itself you need
Node:

```text
cd web
npm install
npm run dev     # the page with the demo's data, reloading as you edit
npm run build   # type-check, build, and copy the page into the package
npm test
```

Commit the rebuilt `src/whatstocks/assets/dashboard.html` with your
change: a test fails when the page and its sources are out of step. The
design rules are in [web/CLAUDE.md](web/CLAUDE.md).

## Not financial advice

whatstocks describes your own portfolio and your own stated views. It is a
tool for thinking and keeping a record, not an adviser, and it makes no
recommendations. Any decision you make with it is your own.

## License

MIT. See [LICENSE](LICENSE).
