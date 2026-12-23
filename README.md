# Euro rates monitor

[![Tests](https://github.com/gabinebyklein/observatoire-taux/actions/workflows/tests.yml/badge.svg)](https://github.com/gabinebyklein/observatoire-taux/actions/workflows/tests.yml) · [Version française](README.fr.md)

**What money costs in the euro area, and what it changes for a trading desk and for a saver.**

**[See it live](https://observatoire-taux.vercel.app)** (interface in French) · official data, refreshed every weekday evening.

![Euro rates monitor](captures/accueil.jpg)

## What it shows

| View | Why it matters |
|---|---|
| 10-year spreads over Germany: France, Italy, Spain since 1993 | Market confidence in each country |
| AAA yield curve: today, 1 year ago, 3 years ago | The shape of the curve sums up expectations |
| 10y − 2y slope since 2004 | A signal rates desks follow closely |
| France-Germany spread trade between two dates: long OAT, short Bund, with DV01 and best and worst points | How a trader expresses a view on France |
| Bond risk: price, duration, convexity, DV01 | The basic risk measures of a rates desk |
| Real yields: 10-year OAT and Livret A savings account, after inflation | What savings really earn |

## Data: official, reusable sources

| Data | Source | Frequency |
|---|---|---|
| AAA euro area yield curve, deposit rate | European Central Bank | daily |
| 10-year yields by country | Eurostat, `irt_lt_mcby_m` | monthly, since 1993 |
| Inflation (HICP) | Eurostat, `prc_hicp_minr` | monthly |
| Livret A, euro funds, key events | Entered by hand with their source in [`reperes.py`](observatoire/reperes.py) | when they change |

## How it works

```
GitHub Actions, every weekday evening → fetch ECB and Eurostat data → tests → publish → the page reads it
```

- [`obligations.py`](observatoire/obligations.py): bond price, modified duration, convexity, DV01.
- [`analyses.py`](observatoire/analyses.py): spreads, real yields, spread trade, and the day's findings, all computed.
- The page runs **that same Python code** in the browser (Pyodide).
- [Tests](tests/test_calculs.py) on cases worked out by hand: a bond whose coupon equals its yield is worth 100; a 10-year zero-coupon at 5% is worth 100 / 1.05¹⁰.

## Run it

```bash
pip install certifi pytest
python -m observatoire.mettre_a_jour     # download the data
python -m pytest tests                   # check the calculations
python -m http.server                    # then open http://localhost:8000
```

## Limits

- The curve is the ECB's AAA curve, not a French one: no reusable daily French data was found.
- Country spreads are monthly averages.
- The spread trade is a teaching approximation, without carry or funding cost.

---

Personal project by Gabin Eby Klein, designed and directed with Claude. **Educational: not investment advice.**
