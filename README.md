<p align="center">
  <img src="assets/slopfi-poster.jpg" alt="slopFi: a cracked piggy bank leaking noodles and banknotes, surrounded by stickers reading 'vibe coded', 'yolo budgeting', 'Budget? LOL' and 'not for prod'" width="420">
</p>

<p align="center"><em>Household finance, Vibe coded with no fucks given</em></p>

# slopFi

I built this to serve my own needs, in my own household. Will it work for you? Who knows but that's the world we live in now.

Should you put this on the internet? Probably not.

This is built to run locally, or on a home network on docker deployment. If you expose this out with all your bank information, congratulations.

There is no tracking, this app does not reach out to the internet (at least that's what Claude said).

It only officially supports
- Monzo
- HSBC
- Barclays
- Amex
If you want to extend it, fork and do as you wish! (As you can probably tell this is not going to be a maintained project)

<p align="center">
  <img src="assets/screenshots/overview.png" alt="Overview: the month against a typical month, where the money went, and the month-close checklist" width="900">
</p>

| | |
|---|---|
| ![Spending: small multiples and the category table](assets/screenshots/spending.png) | ![Projection: net worth by asset class over ten years with spending levers](assets/screenshots/projection.png) |
| ![Net worth: what you own and owe, loan to value, accounts](assets/screenshots/net-worth.png) | ![Review: the six steps to close a month](assets/screenshots/review.png) |

All screenshots show the built-in demo household; every name, number and account is made up.

## Setup

Requires [uv](https://docs.astral.sh/uv/). Python 3.12 is fetched automatically.

```bash
uv sync
```

## Try the demo

```bash
uv run slopfi demo                                   # writes ./demo: statements, sources.toml, rules.json, a database
SLOPFI_DB=demo/slopfi-demo.db uv run slopfi serve    # or simply: uv run slopfi serve --demo
```

The demo is a fictional household (the Riveras: Alex and Sam) with twelve months of statements in every supported
format: a joint HSBC-style current account (one PDF a month), Alex's Monzo-style account with two pots (one PDF for
the year), Sam's Monzo-style CSV export and Alex's Amex-style credit card (one PDF a month). Every name, sort code
and account number is made up. The build is deterministic: `--seed N` picks a different household, `--out DIR`
writes somewhere else, `--force` rebuilds. Some merchants are deliberately left without a rule, so the latest
month has work on the Review checklist, and a few renewals (car insurance with a year of history, an MOT,
broadband and energy) are dated from the demo's last day, so some are due.

## Use

```bash
uv run slopfi sync               # import every file listed in sources.toml (safe to re-run)
uv run slopfi sync --fresh       # delete the database and rebuild it from scratch
uv run slopfi serve              # http://127.0.0.1:8000
uv run slopfi summary            # monthly totals in the terminal
uv run slopfi apply-rules        # categorise anything still uncategorised
uv run slopfi rules export rules.local.json     # save every rule as JSON
uv run slopfi rules import rules.local.json     # add rules from a file (duplicates skipped; --replace to start over)
uv run pytest                      # tests (real statements are used when present under data/)
uv run pytest -m ui                # only the browser tests (tests/ui); -m "not ui" skips them
```

The browser tests drive Chromium with Playwright against the demo household; run `uv run playwright install chromium`
once first.

`sources.toml` maps each statement folder to an account (name, owner, kind); copy `sources.example.toml` to start.
A top-level `rules_file = "rules.local.json"` makes every `sync` import and apply that rules file too. Drop new
statements into the right folder and run `sync` again, or press **Import from configured folders**
on Accounts and statements. Files already imported are skipped, so re-running is harmless.
`--fresh` throws away manual categorisations and rules you added, so prefer a plain `sync`.

One-off imports outside the config:

```bash
uv run slopfi import data/alex/amex                                           # PDFs auto-detect their account
uv run slopfi import --account "Monzo Sam" --owner sam data/sam/monzo         # CSV exports need an account
```

The database is `slopfi.db` in the working directory (override with `SLOPFI_DB=path`).
`data/` and `*.db` are git-ignored: they contain personal details.

## Run with Docker

For a home server. Everything personal lives in one host folder, mounted at `/data` in the container:
the database (`slopfi.db`), `sources.toml`, `rules.local.json` and the statement folders. The image holds
only the code, so rebuilding or deleting the container loses nothing.

```bash
cp .env.example .env              # choose the data folder, user, address and port
mkdir -p ./docker-data            # or whatever SLOPFI_DATA_DIR says; create it first so it is owned by you
docker compose pull && docker compose up -d   # http://<host>:8000
```

The image (`ghcr.io/rexeh/slopfi:latest`) is rebuilt and published each time `main` passes its tests.
`docker compose up -d --build` builds it from your checkout instead.

| `.env` setting | Default | What it does |
|---|---|---|
| `SLOPFI_DATA_DIR` | `./docker-data` | Host folder mounted at `/data` |
| `PUID` / `PGID` | `1000` | Host user and group the app runs as; must be able to write the data folder |
| `SLOPFI_BIND` | `0.0.0.0` | Host address to listen on; `127.0.0.1` keeps it to this machine |
| `SLOPFI_PORT` | `8000` | Host port |

Lay the data folder out like the repo: `sources.toml` at the top, statements below it (paths in
`sources.toml` are relative to that file, so `data/joint/hsbc` means `<data folder>/data/joint/hsbc`).
Moving an existing setup across is a copy: `cp -r slopfi.db sources.toml rules.local.json data/ ./docker-data/`.

The CLI works inside the container, against the same files:

```bash
docker compose exec slopfi slopfi sync
docker compose exec slopfi slopfi rules export rules.local.json
docker compose run --rm -p 8001:8000 slopfi serve --host 0.0.0.0 --demo   # demo on :8001, written to <data folder>/demo
```

Back up by copying the data folder (stop the container first, or use `sqlite3 slopfi.db .backup`).
Published Docker ports skip ufw and firewalld, so `SLOPFI_BIND=0.0.0.0` is reachable by anything on your network.

## Using the app

`uv run slopfi serve` and open http://127.0.0.1:8000. A sidebar on every page carries three groups and,
at its foot, the month-close checklist for the latest open month ("Close September · 3 of 6"); each row
links to the page that clears it, and the counts update as you work. Below 1024px the sidebar becomes an
icon rail (the checklist moves to the top of Overview); below 768px it becomes a top bar.

### The pages

| Group | Page | What it is for |
|---|---|---|
| Review | **Review** | The month-close checklist in full, with the action that clears each step; close or reopen a month. |
| Review | **Transactions** | Every transaction for a month (or all time): filter, search, categorise one by one or in bulk, mark one-offs, export CSV. |
| Review | **Renewals** | Contracts and dates to act on before they roll over: insurance, energy, broadband, mobile, MOT and road tax, and the mortgage fix from Net worth. Each is due 3 months before it ends (6 for the mortgage), shows up as the sixth month-close step, and can be put off to the next close. Record each renewal's quote, any other quote and what you chose, and see what shopping around saved. Direct debits that look like contracts are suggested. |
| Understand | **Overview** | One month at a glance: spending and savings rate against typical (the average of the three complete months before), net worth, where the money went, six months, largest payments. |
| Understand | **Spending** | Averages per category over the last 3, 6 or 12 complete months against the period before, with tabs for **Categories** (small multiples, the full table, month by month), **Fixed costs** (recurring payments), **Targets** (monthly ceilings per category) and **Savings ideas**. |
| Understand | **Net worth** | What we own and owe today: account balances, the house and mortgage, ISAs, pensions and loans, loan to value, and the history as each update is kept. |
| Understand | **Projection** | Today's balance sheet run forward 1 to 10 years per scenario: growth, contributions, the mortgage paying down, spending levers that cut a category and show the effect as you drag, and what happens to the monthly surplus. Duplicate a scenario to compare. |
| Setup | **Accounts and statements** | Import statement files or everything in `sources.toml` (**Import from configured folders**), see what is imported, rename accounts, delete a statement. |
| Setup | **Categories and rules** | The category tree, and the rules that file transactions automatically (priority order, first match wins); switch a rule off without deleting it; export the rules as JSON or import a rules file. |
| Setup | **Settings** | The household (its name and the people who own accounts: each is an owner choice beside Joint and Unknown), and projection defaults: inflation, horizon, and the interest or growth rate for each kind of account and asset. |

Every chart has a **Table** button showing the same figures as a table. Deletes always ask first and
say what goes with the item; saves confirm with a short message at the bottom left.

### Keyboard shortcuts on Transactions

| Key | Does |
|---|---|
| `j` / `k` | Next / previous row |
| `c` or `Enter` | Change the category of the current row |
| `o` | Mark or unmark the row as a one-off |
| `n` | Jump to the next uncategorised row |
| `x` | Select the row (then apply a category or One-off to every selected row) |
| `u` | Undo the last filing (while its message is showing) |
| `Esc` | Cancel an edit, or close the shortcut list |
| `?` | Show or hide the shortcut list |

### How the projection works

Every holding and account compounds monthly at its growth rate and takes its monthly contribution; the
mortgage amortises with its payment and any overpayment; the property grows at its own rate. Net worth is
shown as it will be and in today's money (adjusted for inflation), with milestones at 1, 3, 5 and 10 years.
Growth defaults per asset type live on Settings; observed pot interest and average pot contributions fill
in where you have not set your own in the scenario's **Assumptions**. Lever savings, and optionally the
monthly surplus (income minus spending minus existing contributions), flow to the destination you choose;
by default the surplus stays in the current account, so the projection only counts money you deliberately
move into savings.

## How categorisation works

- Rules live in the database and are tried in priority order; the first match wins. A new database has
  none: add them as you file transactions, or import a rules file (`slopfi rules import`, **Import rules**
  on the Rules tab, or `rules_file` in `sources.toml`). Keep your own in `rules.local.json` (git-ignored).
- On the Transactions page, pick a category for a row to store a manual override.
  Tick **Make a rule** to also create a rule from the pattern shown, which categorises every
  other matching transaction now and in future imports.
- Manual overrides are never changed by rules or re-imports.
- Transfers between your own accounts are a category kind of their own and are
  excluded from income and spending.

## Supported statement formats

| Parser | Format | Account detection | Reconciliation |
|---|---|---|---|
| `hsbc_current` | HSBC UK current account PDF | sort code + account number | summary totals and running balances |
| `barclays_current` | Barclays UK current account PDF | sort code + account number | At a glance totals and daily balances |
| `amex_card` | American Express UK PDF | membership number | previous/closing balance, credits, debits |
| `monzo_pdf` | Monzo PDF statement (personal or joint), pots included | sort code + account number; each pot becomes its own savings account | per section: totals, closing balance, running balances |
| `monzo_csv` | Monzo CSV export (account or pot) | none: choose the account on import | none available; stable transaction IDs de-duplicate |

Prefer the Monzo PDF: it carries balances for the account and every pot, and one file covers
them all. Use one format per account, not both, or transactions will be duplicated.
`slopfi sync --prune` removes statements whose source file has been deleted or replaced.

New seed categories are added to an existing database on the next run; nothing
you have added or changed by hand is touched.

PDF statements are reconciled against their own summary and rejected if they do not
tie up. Monzo exports carry no totals, so they are taken as-is; Monzo's own category
is used as a fallback (shown as a **From bank** badge) when no rule matches.

Sign convention everywhere: negative = money leaving the family, including credit
card spend. A credit card balance is stored as a negative balance.

# Contribution
Please don't. Fork and extend if you want to.

# License
Do wtf you want. Rip it off, sell it for billions I really couldn't give a shit.

Officially: [WTFPL](LICENSE).
