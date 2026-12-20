## **Usage Example**

This guide demonstrates `master_orchestrator_task_19`, the end-to-end interface of the Python reproduction of *Bank Earnings, Credit Supply & the Macroeconomy: Evidence from Canada* (Camara and Latif, 2026, [arXiv:2606.30381](https://arxiv.org/abs/2606.30381)). Python implementation author: **CS Chirinda**.

One call runs Tasks 1 to 18 in order:

1. **Ingestion (Tasks 1–2).** Validate seven data feeds against 24 assertions, then cleanse them.
2. **Events (Tasks 3–6).** Classify each earnings release by its time, compute the timing-adjusted return $\Delta p_{i,t}^{ER}$, align the corporate spread change $\Delta OAS_{t}$, and form the common sample.
3. **Validation (Tasks 7–9).** Tables 1 to 3 and the earnings-surprise regression.
4. **Shock (Tasks 10–13).** Weight the returns by lagged market value, purge the raw shock with the sign restrictions, build the poor man's version, and sum to months.
5. **External gate (Task 14).** Test whether past U.S. bank news predicts the shock (Table 5).
6. **Estimation (Tasks 15–18).** Assemble the macroeconomic panel, then estimate the local projections and their instrumental-variable version.

```text
seven synthetic feeds (Faker + seeded NumPy) -> synth_feeds --+
                                                              |
config.yaml -> load_study_config -> config -------------------+
                                                              |
overrides (None = the paper's benchmark) ---------------------+
                                                              v
                          master_orchestrator_task_19(...)
                                                              |
                          study_results["Task_01"] ... ["Task_18"]
                          usage_example_outputs/{derived,estimates,logs}
```

The example has four steps:

1. Synthesise the seven feeds.
2. Read `config.yaml` into the dictionary `config`.
3. Run the benchmark and read its results.
4. Run one variant through the `overrides` argument.

**Assumptions and execution requirements.**

1. **Every callable lives in one Jupyter notebook.** All functions and classes are defined in `bank_earnings_credit_supply_and_the_macro_economy_draft.ipynb`. There is no folder of `.py` modules, and nothing is imported from one.
   - Run the notebook's *Import Essential Modules* cell, its *Supporting Definitions* cell and the cells *Task 1* to *Task 25*. Then add the cells below and run them in order.
   - Skip the *Study Inputs* and *Study Execution* cells. They build the notebook's own synthetic feeds and run the whole study. This example replaces both.
   - The example's names do not overwrite any notebook name.
2. **`config.yaml` is in the working directory.** The example reads it and never changes it.
3. **Environment.** Python 3.14.6, NumPy 2.4.6, pandas 3.0.3, SciPy 1.18.0, statsmodels 0.14.6, PyArrow 23.0.1, PyYAML 6.0.3 and Faker 40.83.0. PyYAML and Faker are needed by this example only.
4. **The data are synthetic.** The paper uses Bloomberg data, the March 2026 vintage of the LCDMA database, and the U.S. bank surprises of Ottonello and Song (2025). None of these is distributed with this project. The synthetic feeds have the right schema, sample sizes and orders of magnitude, with known responses planted in them. **No number below is an estimate for Canada or a replication of the paper.**

### **The Study Interface: `master_orchestrator_task_19`**

```python
def master_orchestrator_task_19(
    feeds: Mapping[str, pd.DataFrame],
    config: Mapping[str, Any],
    overrides: Mapping[str, Any] | None = None,
    *,
    output_root: Path | str,
) -> Mapping[str, Any]: ...
```

| Parameter | Data structure | What it carries | Value in this example |
|---|---|---|---|
| `feeds` | mapping of `str` to `pd.DataFrame` | the seven raw feeds, keyed `df_f1` to `df_f7` | `synth_feeds` (Step 1) |
| `config` | nested mapping | the complete study configuration: 20 sections, from the schemas to the verification targets | `config`, read from `config.yaml` (Step 2) |
| `overrides` | mapping or `None` | departures from the benchmark; `None` runs the paper's benchmark | `None` (Step 3), then a variant (Step 4) |
| `output_root` | `Path` or `str`, keyword only | the folder that receives `derived`, `estimates` and `logs` | `Path("usage_example_outputs")` |

**The seven feeds.** Task 1 rejects missing or extra columns, duplicate keys and wrong counts.

| Key | Content | Primary key | Other columns | Size the pipeline requires |
|---|---|---|---|---|
| `df_f1` | daily equity prices (CAD per share) | `bank_id`, `date` | `ticker_ca`, `PX_OPEN`, `PX_CLOSE`, `PX_PREV_CLOSE`, `is_session`, `session_flag`, `PX_VOLUME` | 34,056 rows (6 banks, 5,676 sessions) |
| `df_f2` | earnings releases | `event_id` | `ticker_ca`, `event_type`, `ann_date`, `ann_time`, `time_missing`, `bbg_before_open_flag`, `bbg_after_close_flag`, `eps_actual`, `eps_consensus`, `earnings_surprise`, `fiscal_period` | 543 rows, with the bank counts of Table 2 |
| `df_f3` | daily market values (CAD million) | `bank_id`, `date` | `ticker_ca`, `CUR_MKT_CAP_CADmm`, `aggregate_mc_nominal`, `cpi_deflator` | 34,056 rows |
| `df_f4` | Canadian corporate option-adjusted spread (basis points) | `date` | `CA_CORP_OAS_BP`, `oas_index_candidate_id`, `oas_available` | starts on or after 2002-10-01 |
| `df_f5` | monthly macroeconomic series | `date` | 5 named LCDMA codes and 21 placeholder codes | at least 270 months |
| `df_f6` | U.S. bank surprises, raw and purged | `us_event_date` | `s_US_raw`, `s_US_purged`, `s_US_raw_vintage`, `s_US_purged_vintage` | at least 828 dates before 2020-10-01 |
| `df_f7` | Toronto trading calendar | `date` | `session_type`, `open_time`, `close_time`, `is_session` | 5,676 sessions |

**The override keys.** `overrides` accepts the twelve keys below and rejects any other key. A key that is left out, or set to `None`, takes its default.

| Key | Default | Meaning |
|---|---|---|
| `rotation_w` | `0.5` | position of the rotation angle in the admissible range; 0.5 is the median angle |
| `control_lags` | `6` | monthly lags of the control variables |
| `add_trend` | `False` | add a lagged linear trend to the controls |
| `include_covid` | `True` | include the lagged COVID-19 indicator |
| `sample_start`, `sample_end` | `None` | ISO dates that restrict the sample |
| `excluded_banks` | `None` | bank codes to leave out; the shock is rebuilt from the remaining banks |
| `outcome_list` | `None` | outcomes to estimate; `None` means all 28 |
| `add_own_lags` | `0` | extra lags of each extended outcome |
| `checkpoint_from` | `"raw"` | where to start: `"raw"`, `"cleanse"` or `"common_sample"` |
| `exit_after` | `"iv"` | where to stop: `"cleanse"`, `"common_sample"`, `"shock"`, `"lp"`, `"iv"` or `"extended"` |
| `output_subdir` | `"benchmark"` | folder under `estimates` for the run |

The function returns a read-only mapping with one entry for each executed task. With `exit_after="extended"` it also runs the rotation ladder of Figures 17 and 18.

Tasks 20 to 25 are separate functions that call this one: specification, sample and bank-exclusion robustness, the extended outcomes, the verification report and the figures. The notebook's *Study Execution* cell runs them.

### **Step 1: Synthetic Data Generation (the seven feeds)**

Faker supplies the event identifiers and release times. A seeded NumPy generator supplies every other draw, so the example gives the same data on each run.

The data follow the structure of the paper's problem. Each earnings release carries two hidden pieces of news, one about credit supply and one about everything else. The pipeline sees only their sum, in the share price. Step 3 checks how well it recovers the hidden part.

#### **Step 1.1: Imports, constants and two small helpers**

The constants fix the study window, the six banks with their Table 2 announcement counts, and the seed. The prices, weights and earnings are round, plausible starting values. They are not market data.

```python
# =============================================================================
# Step 1.1: imports, data-generating constants and helpers
# =============================================================================
# Import hashlib to compare output files before and after a run.
import hashlib
# Import json to read the provenance ledger the pipeline writes.
import json
# Import logging to send the pipeline's log records to a file.
import logging
# Import time (the clock type) for the announcement and session times.
from datetime import time as clock_time
# Import Path for the configuration file and the output folder.
from pathlib import Path
# Import the typing names used in the signatures below.
from typing import Any, Mapping

# Import NumPy for the seeded data-generating process.
import numpy as np
# Import pandas for the seven DataFrames.
import pandas as pd
# Import PyYAML to read config.yaml.
import yaml
# Import the Monday rule used by movable holidays.
from dateutil.relativedelta import MO
# Import Faker for identifiers and release times.
from faker import Faker
# Import the holiday tools that build the Toronto trading calendar.
from pandas.tseries.holiday import (
    AbstractHolidayCalendar,
    GoodFriday,
    Holiday,
    next_monday,
    next_monday_or_tuesday,
)
# Import the offset that applies a weekday rule to a holiday.
from pandas.tseries.offsets import DateOffset

# Fix the seed of every random draw in the synthetic world.
SYNTH_SEED = 20260630
# Fix the first day of the sample window (2002:Q4).
SYNTH_START = pd.Timestamp("2002-10-01")
# Fix the last day of the sample window (2026:Q1).
SYNTH_END = pd.Timestamp("2026-03-31")
# Fix the number of sessions per bank: 6 x 5,676 = 34,056 bank-days.
SYNTH_N_SESSIONS = 5676
# Fix the six banks: ticker, Table 2 announcement count, starting price
# (CAD), starting share of aggregate market value and quarterly EPS (CAD).
SYNTH_BANKS = pd.DataFrame(
    {
        "ticker_ca": ["RY CN", "TD CN", "BMO CN",
                      "BNS CN", "CM CN", "NA CN"],
        "n_events": [94, 94, 90, 80, 94, 91],
        "price0": [53.0, 31.0, 38.0, 47.0, 41.0, 30.0],
        "share0": [0.30, 0.25, 0.12, 0.16, 0.11, 0.06],
        "eps0": [1.10, 0.95, 0.75, 0.85, 1.00, 0.60],
    },
    index=pd.Index(["RBC", "TD", "BMO", "BNS", "CM", "NA"], name="bank_id"),
)
# Seed Faker's class-level generator so identifiers are reproducible.
Faker.seed(SYNTH_SEED)
# Create one Canadian-locale Faker instance for the whole example.
synth_fake = Faker("en_CA")
# Create the seeded NumPy generator used by every numeric draw.
synth_rng = np.random.default_rng(SYNTH_SEED)


def require_synth(condition: bool, message: str) -> None:
    """
    Stop the example when a property of the synthetic data fails.

    Parameters
    ----------
    condition : bool
        The property that must hold.
    message : str
        The explanation raised when it does not.

    Raises
    ------
    ValueError
        If ``condition`` is false.
    """
    # Test the property.
    if not condition:
        # Name the failed property.
        raise ValueError(f"synthetic data check failed: {message}")


def synth_stress(dates: pd.DatetimeIndex) -> np.ndarray:
    """
    Return a smooth stress index with two episodes.

    The index is a sum of two bell curves, centred on December 2008
    and April 2020, each with a height of about one. It moves spreads,
    equity prices and activity together, as in a financial crisis.

    Parameters
    ----------
    dates : pd.DatetimeIndex
        Dates at which the index is evaluated.

    Returns
    -------
    np.ndarray
        One non-negative float64 value per date.

    Raises
    ------
    TypeError
        If ``dates`` is not a DatetimeIndex.
    """
    # Reject anything that is not a date index.
    if not isinstance(dates, pd.DatetimeIndex):
        # Report the type that was received.
        raise TypeError(f"dates must be a DatetimeIndex, got {type(dates)}")
    # Measure the distance to December 2008 in days.
    gap_2008 = (dates - pd.Timestamp("2008-12-01")).days.to_numpy()
    # Measure the distance to April 2020 in days.
    gap_2020 = (dates - pd.Timestamp("2020-04-01")).days.to_numpy()
    # Add the long 2008 episode and the short 2020 episode.
    return (np.exp(-0.5 * (gap_2008 / 120.0) ** 2)
            + np.exp(-0.5 * (gap_2020 / 45.0) ** 2))


# Report the size of the synthetic world.
print(f"banks: {len(SYNTH_BANKS)} | announcements: "
      f"{SYNTH_BANKS['n_events'].sum()} | bank-days: "
      f"{len(SYNTH_BANKS) * SYNTH_N_SESSIONS:,}")
```

**Output:**

```text
banks: 6 | announcements: 543 | bank-days: 34,056
```

#### **Step 1.2: `df_f7`, the Toronto trading calendar**

`df_f7` has one row per calendar day. A `REGULAR` session runs from 09:30 to 16:00 Eastern Time, an `EARLY_CLOSE` session ends at 13:00, and a `CLOSED` day has no hours.

The paper's counts imply 5,676 sessions per bank. A calendar built only from the standing exchange holidays has more sessions than that, so the function closes the surplus days. It takes them from January, April, July and October, when the banks do not report. This is a device to reach the published count, not a feature of the real calendar.

```python
# =============================================================================
# Step 1.2: df_f7 (one row per calendar day, 2002-10-01 to 2026-03-31)
# =============================================================================
class SynthTorontoHolidays(AbstractHolidayCalendar):
    """Standing holidays of the Toronto Stock Exchange."""

    # List the holiday rules, with weekend dates moved to a weekday.
    rules = [
        Holiday("New Year", month=1, day=1, observance=next_monday),
        Holiday("Family Day", month=2, day=1, start_date="2008-01-01",
                offset=DateOffset(weekday=MO(3))),
        GoodFriday,
        Holiday("Victoria Day", month=5, day=24,
                offset=DateOffset(weekday=MO(-1))),
        Holiday("Canada Day", month=7, day=1, observance=next_monday),
        Holiday("Civic Holiday", month=8, day=1,
                offset=DateOffset(weekday=MO(1))),
        Holiday("Labour Day", month=9, day=1,
                offset=DateOffset(weekday=MO(1))),
        Holiday("Thanksgiving", month=10, day=1,
                offset=DateOffset(weekday=MO(2))),
        Holiday("Christmas Day", month=12, day=25, observance=next_monday),
        Holiday("Boxing Day", month=12, day=26,
                observance=next_monday_or_tuesday),
    ]


def make_synth_calendar(rng: np.random.Generator) -> pd.DataFrame:
    """
    Build ``df_f7``, the trading calendar with exactly 5,676 sessions.

    Weekdays that are not exchange holidays are sessions. Surplus
    sessions are closed at random in January, April, July and October,
    outside the banks' reporting seasons. 24 December closes early.

    Parameters
    ----------
    rng : np.random.Generator
        Seeded generator that selects the surplus closures.

    Returns
    -------
    pd.DataFrame
        Columns ``date``, ``session_type``, ``open_time``,
        ``close_time`` and ``is_session``, one row per calendar day.

    Raises
    ------
    ValueError
        If the session count differs from ``SYNTH_N_SESSIONS``.
    """
    # List every calendar day of the window.
    days = pd.date_range(SYNTH_START, SYNTH_END, freq="D")
    # List the exchange holidays inside the window.
    holidays = SynthTorontoHolidays().holidays(SYNTH_START, SYNTH_END)
    # Mark weekdays that are not holidays as sessions.
    is_open = (days.dayofweek < 5) & ~days.isin(holidays)
    # Count the sessions above the published number.
    surplus = int(is_open.sum()) - SYNTH_N_SESSIONS
    # Confirm that days must be closed, not added.
    require_synth(surplus >= 0, "too few sessions before thinning")
    # Find the sessions that may be closed (first day of the window kept).
    removable = np.flatnonzero(
        is_open & days.month.isin([1, 4, 7, 10]) & (days > SYNTH_START)
    )
    # Close the surplus sessions.
    is_open[rng.choice(removable, size=surplus, replace=False)] = False
    # Mark 24 December as an early close when it is a session.
    is_early = is_open & (days.month == 12) & (days.day == 24)
    # Assemble the calendar with the specified columns.
    calendar = pd.DataFrame(
        {
            "date": days.astype("datetime64[ns]"),
            "session_type": np.select(
                [is_early, is_open], ["EARLY_CLOSE", "REGULAR"], "CLOSED"
            ),
            "open_time": [clock_time(9, 30) if o else None for o in is_open],
            "close_time": [
                clock_time(13, 0) if e else clock_time(16, 0) if o else None
                for e, o in zip(is_early, is_open)
            ],
            "is_session": is_open.astype("int8"),
        }
    )
    # Enforce the identity 5,676 x 6 = 34,056.
    require_synth(int(calendar["is_session"].sum()) == SYNTH_N_SESSIONS,
                  "session count must be 5,676")
    # Return the calendar.
    return calendar


# Build the calendar.
df_f7 = make_synth_calendar(synth_rng)
# Keep the open days as the date grid of the daily feeds.
synth_sessions = pd.DatetimeIndex(df_f7.loc[df_f7["is_session"] == 1, "date"])
# Report the calendar's composition.
print(df_f7["session_type"].value_counts().to_string())
```

**Output:**

```text
session_type
REGULAR        5659
CLOSED         2907
EARLY_CLOSE      17
```

#### **Step 1.3: `df_f6`, the U.S. bank surprises**

`df_f6` stands in for the Ottonello and Song (2025) series. Each raw surprise is the sum of a credit-supply part and a global part, and the purged surprise keeps only the first. The global part will also enter the Canadian news in Step 1.4. This gives the external-information gate of Appendix B.4 something to detect.

```python
# =============================================================================
# Step 1.3: df_f6 (U.S. bank announcement surprises, log points x 100)
# =============================================================================
def make_synth_us_surprises(
    rng: np.random.Generator,
) -> tuple[pd.DataFrame, np.ndarray]:
    """
    Build ``df_f6`` and return its hidden global component.

    Twelve distinct weekdays are drawn in the middle of every quarter
    from 2000:Q1 to 2025:Q4, the U.S. bank reporting season.

    Parameters
    ----------
    rng : np.random.Generator
        Seeded generator for dates and surprises.

    Returns
    -------
    tuple[pd.DataFrame, np.ndarray]
        The feed, and the global component of each raw surprise.

    Raises
    ------
    ValueError
        If fewer than 828 dates precede 1 October 2020.
    """
    # Collect the event dates of every quarter.
    dates: list[pd.Timestamp] = []
    # Visit the first day of each quarter.
    for start in pd.date_range("2000-01-01", "2025-10-01", freq="QS"):
        # List the weekdays of the reporting season.
        season = pd.bdate_range(start + pd.Timedelta(days=11), periods=20)
        # Draw twelve distinct days.
        picks = np.sort(rng.choice(20, size=12, replace=False))
        # Store them in chronological order.
        dates.extend(season[picks])
    # Draw the credit-supply component.
    supply = rng.normal(0.0, 0.45, len(dates))
    # Draw the global component.
    global_part = rng.normal(0.0, 0.45, len(dates))
    # Assemble the feed with the specified columns.
    feed = pd.DataFrame(
        {
            "us_event_date": pd.DatetimeIndex(dates).astype("datetime64[ns]"),
            "s_US_raw": supply + global_part,
            "s_US_purged": supply,
            "s_US_raw_vintage": "SYNTHETIC-ueaf119-layout",
            "s_US_purged_vintage": "SYNTHETIC-ueaf119-layout",
        }
    )
    # Count the dates before the Table 5 cut-off.
    n_early = int((feed["us_event_date"] < "2020-10-01").sum())
    # Enforce the minimum of 276 x 3 = 828 earlier dates.
    require_synth(n_early >= 828, "df_f6 needs 828 dates before 2020-10")
    # Return the feed and its hidden component.
    return feed, global_part


# Build the U.S. feed and keep its global component.
df_f6, synth_us_global = make_synth_us_surprises(synth_rng)
# Report the feed's size and reach.
print(f"U.S. surprises: {len(df_f6)} | before 2020-10-01: "
      f"{(df_f6['us_event_date'] < '2020-10-01').sum()} | last date: "
      f"{df_f6['us_event_date'].max():%Y-%m-%d}")
```

**Output:**

```text
U.S. surprises: 1248 | before 2020-10-01: 996 | last date: 2025-11-06
```

#### **Step 1.4: `df_f2`, the earnings announcements**

This step decides what the pipeline should later find. Each announcement carries two hidden pieces of news, both in log points × 100:

- **credit-supply news** $c$, which raises the bank's share price and lowers the corporate spread;
- **other news** $k$, which raises the share price and the spread together. It includes the global part of the last U.S. surprise.

The announcement return is $c+k$. Neither piece is passed to the pipeline.

The release times follow the paper's three classes. Most releases come before the open, some have no timestamp, and a few arrive during the session or after the close. The earnings surprise is in CAD per share and is only loosely related to the return. One CIBC record has a deliberate scale error of CAD 150, which is the single event the figures trim.

```python
# =============================================================================
# Step 1.4: df_f2 (543 earnings releases) and the hidden news
# =============================================================================
def centre_synth(draws: np.ndarray, target_sd: float) -> np.ndarray:
    """
    Rescale draws to mean zero and a chosen standard deviation.

    Parameters
    ----------
    draws : np.ndarray
        One-dimensional finite sample.
    target_sd : float
        Positive standard deviation of the result.

    Returns
    -------
    np.ndarray
        The rescaled sample.

    Raises
    ------
    ValueError
        If the sample is constant or ``target_sd`` is not positive.
    """
    # Reject a sample that cannot be rescaled.
    require_synth(target_sd > 0 and draws.std(ddof=1) > 0, "constant draws")
    # Remove the mean and set the standard deviation.
    return (draws - draws.mean()) / draws.std(ddof=1) * target_sd


def make_synth_schedule(
    sessions: pd.DatetimeIndex, rng: np.random.Generator
) -> pd.DataFrame:
    """
    Schedule one release per bank and quarter, with the Table 2 gaps.

    The banks report in late February, May and August and around the
    turn of November. A bank with fewer than 94 announcements misses
    randomly chosen quarters.

    Parameters
    ----------
    sessions : pd.DatetimeIndex
        Trading sessions on which a release may fall.
    rng : np.random.Generator
        Seeded generator for dates and gaps.

    Returns
    -------
    pd.DataFrame
        Columns ``bank_id``, ``ann_date`` and ``fiscal_period``.

    Raises
    ------
    ValueError
        If the schedule does not hold 543 releases.
    """
    # Give the first day of each reporting season by calendar quarter.
    season_start = {1: (2, 22), 2: (5, 22), 3: (8, 22), 4: (11, 25)}
    # List the 94 quarters of the window.
    quarters = pd.period_range("2002Q4", "2026Q1", freq="Q")
    # Collect one record per release.
    records: list[dict[str, Any]] = []
    # Visit each bank.
    for bank, row in SYNTH_BANKS.iterrows():
        # Draw the quarters in which the bank has a record.
        kept = rng.choice(len(quarters), int(row["n_events"]), replace=False)
        # Visit those quarters in chronological order.
        for quarter in quarters[np.sort(kept)]:
            # Read the season's first month and day.
            month, day = season_start[quarter.quarter]
            # Build the season's first date.
            first = pd.Timestamp(quarter.year, month, day)
            # List the sessions of the eleven-day season.
            season = sessions[(sessions >= first)
                              & (sessions <= first + pd.Timedelta(days=10))]
            # Store the release on a random session of the season.
            records.append(
                {
                    "bank_id": bank,
                    "ann_date": season[rng.integers(len(season))],
                    # The banks' fiscal quarters share these numbers.
                    "fiscal_period": f"{quarter.year}Q{quarter.quarter}",
                }
            )
    # Order the releases by date, then by bank.
    schedule = pd.DataFrame(records).sort_values(
        ["ann_date", "bank_id"], ignore_index=True
    )
    # Enforce the Table 1 count.
    require_synth(len(schedule) == 543, "543 announcements are required")
    # Return the schedule.
    return schedule


def make_synth_events(
    sessions: pd.DatetimeIndex,
    us_feed: pd.DataFrame,
    us_global: np.ndarray,
    fake: Faker,
    rng: np.random.Generator,
) -> tuple[pd.DataFrame, pd.DataFrame]:
    """
    Build ``df_f2`` and the hidden news behind each release.

    Parameters
    ----------
    sessions : pd.DatetimeIndex
        Trading sessions.
    us_feed : pd.DataFrame
        The feed ``df_f6``.
    us_global : np.ndarray
        Global component of each U.S. surprise.
    fake : Faker
        Seeded Faker instance for identifiers and release minutes.
    rng : np.random.Generator
        Seeded generator for news, timing and earnings.

    Returns
    -------
    tuple[pd.DataFrame, pd.DataFrame]
        The feed ``df_f2`` and a frame with ``bank_id``, ``ann_date``,
        ``timing``, ``supply`` and ``other`` for every release.

    Raises
    ------
    ValueError
        If the schedule or the trimmed record is not as specified.
    """
    # Schedule the releases.
    news = make_synth_schedule(sessions, rng)
    # Store the number of releases.
    n_events = len(news)
    # Draw the credit-supply news c.
    news["supply"] = centre_synth(rng.normal(size=n_events), 1.25)
    # Locate the last U.S. surprise strictly before each release.
    last_us = np.searchsorted(us_feed["us_event_date"].to_numpy(),
                              news["ann_date"].to_numpy(), side="left") - 1
    # Draw the other news k, which loads on the global component.
    news["other"] = centre_synth(
        rng.normal(0.0, 1.1, n_events) + 0.9 * us_global[last_us], 1.25
    )
    # Draw the timing class of each release.
    news["timing"] = rng.choice(["PRE", "MISSING", "INTRADAY", "POST"],
                                size=n_events, p=[0.74, 0.12, 0.06, 0.08])
    # Give each class its first release minute and its width in minutes.
    minutes = {"PRE": (330, 150), "INTRADAY": (660, 90), "POST": (975, 60)}
    # Draw a release time on a five-minute grid, or None when missing.
    ann_time = [
        None if kind == "MISSING" else clock_time(*divmod(
            minutes[kind][0]
            + fake.random_int(0, minutes[kind][1], step=5), 60))
        for kind in news["timing"]
    ]
    # Draw which records carry the vendor's own timing flags.
    flagged = (rng.random(n_events) < 0.85) & (news["timing"] != "MISSING")
    # Compute the years since the start of the sample.
    years = (news["ann_date"] - SYNTH_START).dt.days / 365.25
    # Let consensus earnings grow by six percent a year, in cents.
    consensus = (news["bank_id"].map(SYNTH_BANKS["eps0"]).astype("float64")
                 * 1.06 ** years).round(2)
    # Relate the surprise weakly to the news (R-squared of about 0.2).
    surprise = (0.02 * (news["supply"] + news["other"])
                + rng.normal(0.0, 0.07, n_events)).round(2)
    # Choose the middle CIBC release for the scale error.
    cibc = np.flatnonzero(news["bank_id"] == "CM")
    # Record its surprise as CAD 150 per share.
    surprise.iloc[cibc[len(cibc) // 2]] = 150.0
    # Compute realised earnings.
    actual = (consensus + surprise).round(2)
    # Assemble the feed with the specified columns.
    feed = pd.DataFrame(
        {
            "event_id": [fake.unique.numerify("ER-########")
                         for _ in range(n_events)],
            "ticker_ca": news["bank_id"].map(SYNTH_BANKS["ticker_ca"]),
            "event_type": "ER",
            "ann_date": news["ann_date"].astype("datetime64[ns]"),
            "ann_time": ann_time,
            "time_missing": (news["timing"] == "MISSING").astype("int8"),
            "bbg_before_open_flag": (news["timing"] == "PRE")
            .astype("Int8").where(flagged),
            "bbg_after_close_flag": (news["timing"] == "POST")
            .astype("Int8").where(flagged),
            "eps_actual": actual,
            "eps_consensus": consensus,
            "earnings_surprise": actual - consensus,
            "fiscal_period": news["fiscal_period"],
        }
    )
    # Enforce the single trimmed record of Figure 3.
    require_synth(int((feed["earnings_surprise"].abs() > 100).sum()) == 1,
                  "exactly one surprise must exceed 100")
    # Treat a missing timestamp as before the open, as the paper does.
    news["timing"] = news["timing"].replace("MISSING", "PRE")
    # Return the feed and the hidden news.
    return feed, news


# Build the announcements and the hidden news.
df_f2, synth_news = make_synth_events(
    synth_sessions, df_f6, synth_us_global, synth_fake, synth_rng
)
# Show three releases.
print(df_f2[["event_id", "ticker_ca", "ann_date", "ann_time", "eps_actual",
             "eps_consensus", "earnings_surprise"]].head(3).to_string())
# Report the counts per bank.
print(df_f2["ticker_ca"].value_counts().to_dict())
# Report how many dates carry more than one release.
print("dates with several releases:",
      int((df_f2.groupby("ann_date").size() > 1).sum()))
```

**Output:**

```text
      event_id ticker_ca   ann_date  ann_time  eps_actual  eps_consensus  earnings_surprise
0  ER-42736889    BMO CN 2002-11-26      None        0.70           0.76              -0.06
1  ER-22836483     NA CN 2002-11-29  06:25:00        0.61           0.61               0.00
2  ER-05926752     CM CN 2002-12-02  06:40:00        0.90           1.01              -0.11
{'CM CN': 94, 'RY CN': 94, 'TD CN': 94, 'NA CN': 91, 'BMO CN': 90, 'BNS CN': 80}
dates with several releases: 127
```

#### **Step 1.5: `df_f1` and `df_f3`, prices and market values**

Each session return has an overnight part (previous close to open) and an intraday part (open to close). Both combine a market factor with noise specific to the bank. On an announcement, the part that contains the release is replaced by the hidden news $c+k$:

- before the open: the overnight part of the same session;
- during the session: the intraday part of the same session;
- after the close: the overnight part of the next session.

Market value is price times a fixed number of shares. The bank-specific price level reverts slowly to the market. This keeps the combined share of RBC and TD inside the paper's range of 45 to 62 percent.

```python
# =============================================================================
# Step 1.5: df_f1 (daily prices) and df_f3 (daily market values)
# =============================================================================
def make_synth_prices(
    sessions: pd.DatetimeIndex,
    news: pd.DataFrame,
    rng: np.random.Generator,
) -> tuple[pd.DataFrame, pd.DataFrame, np.ndarray]:
    """
    Build ``df_f1``, ``df_f3`` (without the deflator) and the market.

    Parameters
    ----------
    sessions : pd.DatetimeIndex
        Trading sessions.
    news : pd.DataFrame
        Hidden news from ``make_synth_events``.
    rng : np.random.Generator
        Seeded generator for returns and volumes.

    Returns
    -------
    tuple[pd.DataFrame, pd.DataFrame, np.ndarray]
        The price feed, the market-value feed, and the daily market
        return in log points x 100.

    Raises
    ------
    ValueError
        If a price is not positive or the top-two share leaves its range.
    """
    # Store the numbers of sessions and banks.
    n_days, n_banks = len(sessions), len(SYNTH_BANKS)
    # Make a crisis lower prices by 35 log points at its peak.
    crisis = -35.0 * np.diff(synth_stress(sessions), prepend=0.0)
    # Draw the overnight market factor.
    market_on = rng.normal(0.01, 0.40, n_days)
    # Draw the intraday market factor and add the crisis.
    market_id = rng.normal(0.01, 0.65, n_days) + crisis
    # Draw the bank-specific overnight returns.
    own_on = rng.normal(0.0, 0.35, (n_days, n_banks))
    # Draw the bank-specific intraday returns.
    own_id = rng.normal(0.0, 0.60, (n_days, n_banks))
    # Add the market factor to the overnight returns.
    overnight = market_on[:, None] + own_on
    # Add the market factor to the intraday returns.
    intraday = market_id[:, None] + own_id
    # Locate each release on the session grid.
    day = sessions.get_indexer(pd.DatetimeIndex(news["ann_date"]))
    # Locate each bank in the column order.
    bank = SYNTH_BANKS.index.get_indexer(news["bank_id"])
    # Compute the announcement return c + k.
    reaction = (news["supply"] + news["other"]).to_numpy()
    # Read the timing classes.
    timing = news["timing"].to_numpy()
    # Put news released before the open into the overnight return.
    pre = timing == "PRE"
    overnight[day[pre], bank[pre]] = reaction[pre]
    # Put news released in the session into the intraday return.
    mid = timing == "INTRADAY"
    intraday[day[mid], bank[mid]] = reaction[mid]
    # Put news released after the close into the next overnight return.
    post = timing == "POST"
    overnight[day[post] + 1, bank[post]] = reaction[post]
    # Start the bank-specific price level at zero.
    deviation = np.zeros(n_banks)
    # Visit the sessions in order.
    for t in range(n_days):
        # Pull the level back by 0.4 percent of its size each session.
        intraday[t] -= 0.004 * deviation
        # Update it with the part of the return not due to the market.
        deviation += overnight[t] + intraday[t] - market_on[t] - market_id[t]
    # Accumulate the close-to-close returns into log prices.
    log_close = (np.log(SYNTH_BANKS["price0"].to_numpy())
                 + np.cumsum(overnight + intraday, axis=0) / 100.0)
    # Convert to closing prices.
    close = np.exp(log_close)
    # Recover the previous close from the two returns.
    previous = np.exp(log_close - (overnight + intraday) / 100.0)
    # Recover the open from the previous close.
    opening = previous * np.exp(overnight / 100.0)
    # Draw trading volumes.
    volume = np.round(rng.lognormal(15.0, 0.35, (n_days, n_banks)))
    # Double the volume on announcement days.
    volume[day, bank] *= 2.0
    # Repeat the bank codes once per session.
    bank_ids = np.repeat(SYNTH_BANKS.index.to_numpy(), n_days)
    # Build the columns shared by both feeds.
    keys = {
        "bank_id": bank_ids,
        "ticker_ca": SYNTH_BANKS["ticker_ca"].loc[bank_ids].to_numpy(),
        "date": np.tile(sessions.to_numpy(), n_banks),
    }
    # Assemble the price feed with the specified columns.
    prices = pd.DataFrame(
        {
            **keys,
            "PX_OPEN": opening.ravel("F"),
            "PX_CLOSE": close.ravel("F"),
            "PX_PREV_CLOSE": previous.ravel("F"),
            "is_session": np.ones(n_days * n_banks, dtype="int8"),
            "session_flag": np.ones(n_days * n_banks, dtype="int8"),
            "PX_VOLUME": volume.ravel("F"),
        }
    )
    # Require positive prices.
    require_synth(bool((prices[["PX_OPEN", "PX_CLOSE"]] > 0).all(axis=None)),
                  "prices must be positive")
    # Set share counts so that the starting total is CAD 170 billion.
    shares = 170_000.0 * SYNTH_BANKS["share0"] / SYNTH_BANKS["price0"]
    # Compute market values in CAD millions.
    value = close * shares.to_numpy()
    # Compute the joint share of RBC and TD (columns 0 and 1).
    top_two = value[:, :2].sum(axis=1) / value.sum(axis=1)
    # Require the range stated in the paper's introduction.
    require_synth(0.45 <= top_two.min() and top_two.max() <= 0.62,
                  f"top-two share {top_two.min():.2f}-{top_two.max():.2f}")
    # Assemble the market-value feed.
    caps = pd.DataFrame(
        {
            **keys,
            "CUR_MKT_CAP_CADmm": value.ravel("F"),
            "aggregate_mc_nominal": np.tile(value.sum(axis=1), n_banks),
        }
    )
    # Return both feeds and the market return.
    return prices, caps, market_on + market_id


# Build the two feeds and keep the market return.
df_f1, df_f3, synth_market = make_synth_prices(
    synth_sessions, synth_news, synth_rng
)
# Show the first two price rows.
print(df_f1.head(2).to_string(float_format="{:.3f}".format))
# Report the size of both feeds.
print(f"df_f1: {df_f1.shape} | df_f3 before the deflator: {df_f3.shape}")
```

**Output:**

```text
  bank_id ticker_ca       date  PX_OPEN  PX_CLOSE  PX_PREV_CLOSE  is_session  session_flag   PX_VOLUME
0     RBC     RY CN 2002-10-01   52.938    53.647         53.000           1             1 3579527.000
1     RBC     RY CN 2002-10-02   53.393    53.408         53.647           1             1 3823554.000
df_f1: (34056, 9) | df_f3 before the deflator: (34056, 5)
```

#### **Step 1.6: `df_f4`, the corporate spread**

The spread moves with the market, reverts slowly to its mean and rises in the two stress episodes. The hidden news enters with opposite signs: one log point of weighted credit-supply news lowers the spread by 8 basis points, and one log point of weighted other news raises it by 6.5. These are the two sign restrictions of Section 3, $\operatorname{cov}(v_{t}^{CS},\Delta OAS_{t})\lt 0$ and $\operatorname{cov}(v_{t}^{C},\Delta OAS_{t})\gt 0$.

Three announcement dates have no quote. Removing them takes the sample from 543 to 540 events.

```python
# =============================================================================
# Step 1.6: df_f4 (daily corporate option-adjusted spread, basis points)
# =============================================================================
def make_synth_spread(
    sessions: pd.DatetimeIndex,
    news: pd.DataFrame,
    market: np.ndarray,
    rng: np.random.Generator,
) -> pd.DataFrame:
    """
    Build ``df_f4`` with three announcement dates unquoted.

    Parameters
    ----------
    sessions : pd.DatetimeIndex
        Trading sessions.
    news : pd.DataFrame
        Hidden news from ``make_synth_events``.
    market : np.ndarray
        Daily market return in log points x 100.
    rng : np.random.Generator
        Seeded generator for spread noise and the unquoted dates.

    Returns
    -------
    pd.DataFrame
        Columns ``date``, ``CA_CORP_OAS_BP``,
        ``oas_index_candidate_id`` and ``oas_available``.

    Raises
    ------
    ValueError
        If a spread is not positive.
    """
    # Draw daily noise, minus a quarter basis point per market point.
    shock = rng.normal(0.0, 1.5, len(sessions)) - 0.25 * market
    # Locate the session whose spread change contains each release.
    day = (sessions.get_indexer(pd.DatetimeIndex(news["ann_date"]))
           + (news["timing"] == "POST").to_numpy())
    # Read each bank's weight.
    weight = news["bank_id"].map(SYNTH_BANKS["share0"]).astype("float64")
    # Combine the two kinds of news with opposite signs.
    effect = weight * (-8.0 * news["supply"] + 6.5 * news["other"])
    # Add the news to the daily shocks.
    np.add.at(shock, day, effect.to_numpy())
    # Let a crisis raise the mean spread by 130 basis points.
    mean = 130.0 + 130.0 * synth_stress(sessions)
    # Start the series at its mean.
    level = np.empty(len(sessions))
    level[0] = mean[0]
    # Visit the remaining sessions in order.
    for t in range(1, len(sessions)):
        # Revert by 0.8 percent of the gap, follow the mean, add the shock.
        level[t] = (level[t - 1] + mean[t] - mean[t - 1]
                    - 0.008 * (level[t - 1] - mean[t - 1]) + shock[t])
    # Require a positive spread on every date.
    require_synth(bool(level.min() > 0), "spreads must be positive")
    # Count the releases on each date.
    per_date = news.groupby("ann_date").size()
    # Draw three dates that carry exactly one release.
    unquoted = rng.choice(per_date.index[per_date == 1], 3, replace=False)
    # Assemble the feed with the specified columns.
    feed = pd.DataFrame(
        {
            "date": sessions.astype("datetime64[ns]"),
            "CA_CORP_OAS_BP": level.round(2),
            "oas_index_candidate_id": "CA-CORP-IG-AGGREGATE",
            "oas_available": np.ones(len(sessions), dtype="int8"),
        }
    )
    # Drop the unquoted dates: a missing quote is an absent row.
    return feed[~feed["date"].isin(unquoted)].reset_index(drop=True)


# Build the spread feed.
df_f4 = make_synth_spread(synth_sessions, synth_news, synth_market, synth_rng)
# Summarise the spread.
print(df_f4["CA_CORP_OAS_BP"].describe()[["count", "mean", "min", "max"]]
      .round(1).to_dict())
```

**Output:**

```text
{'count': 5673.0, 'mean': 132.0, 'min': 89.5, 'max': 276.1}
```

#### **Step 1.7: `df_f5`, the monthly macroeconomic panel**

`df_f5` has 282 months and 26 series. Every series has a starting level, a trend and noise. It also has a planted response to the monthly credit-supply news: a hump that peaks after a chosen number of months and is followed by a partial reversal. The peaks are close to the sizes the paper reports in Figures 6 to 8 and 26 to 28, for example a GDP peak of 0.4 percent after 13 months.

The five named LCDMA codes come first. The other 21 column names are placeholders, because the paper does not print those codes (gap GAP-G9). Three sector series end in December 2025, so the panel is unbalanced, as the real database is.

```python
# =============================================================================
# Step 1.7: df_f5 (monthly macroeconomic panel) and the df_f3 deflator
# =============================================================================
# Describe the growing series: starting level, annual growth (percent),
# monthly noise (percent), peak response (percent), peak month, and the
# fall at the height of a crisis (percent).
SYNTH_GROWTH = {
    "GDP_NEW": (1.45e6, 1.9, 0.20, 0.40, 13, 5.0),
    "CPI_ALL_CAN": (100.0, 2.1, 0.12, -0.15, 30, 0.8),
    "BUSINESS_LOANS_NEW": (2.8e5, 5.0, 0.35, 0.75, 18, 2.0),
    "PERSONAL_LOANS_NEW": (2.1e5, 4.5, 0.30, 0.05, 12, 1.0),
    "RES_MORTGAGES_NEW": (4.9e5, 6.5, 0.30, 0.80, 10, 1.0),
    "TOTAL_LOANS_NEW": (9.8e5, 5.5, 0.25, 0.50, 9, 1.2),
    "SECTOR_DURABLE_NEW": (9.5e4, 0.8, 0.80, 0.70, 12, 14.0),
    "SECTOR_NONDURABLE_NEW": (8.2e4, 0.6, 0.45, 0.30, 12, 5.0),
    "SECTOR_SERVICES_NEW": (9.6e5, 2.3, 0.18, 0.20, 13, 5.0),
    "IND_PROD_NEW": (100.0, 0.7, 0.55, 0.60, 14, 9.0),
    "OIL_MINING_PETROLEUM_GAS_NEW": (9.0e4, 1.6, 1.10, 1.00, 15, 8.0),
    "CONSTRUCTION_NEW": (9.8e4, 2.0, 0.60, 0.50, 14, 8.0),
    "RETAIL_TRADE_NEW": (7.0e4, 2.2, 0.65, 0.50, 13, 10.0),
    "WHOLESALE_TRADE_NEW": (7.4e4, 2.1, 0.70, 0.40, 13, 9.0),
    "FIN_INSURANCE_NEW": (9.3e4, 2.9, 0.30, 0.20, 12, 1.0),
    "EMPLOYMENT_NEW": (1.54e4, 1.3, 0.16, 0.35, 14, 6.0),
    "HOURS_WORKED_NEW": (5.4e2, 1.2, 0.35, 0.60, 14, 9.0),
}
# Describe the rates: mean level (percentage points), monthly noise, peak
# response, peak month, and the rise at the height of a crisis.
SYNTH_RATES = {
    "GOVT_SPREAD_1_3Y": (0.30, 0.06, -0.05, 12, -0.4),
    "GOVT_SPREAD_3_5Y": (0.55, 0.06, -0.07, 12, -0.2),
    "GOVT_SPREAD_5_10Y": (0.90, 0.06, -0.10, 12, 0.3),
    "MORTGAGE_SPREAD_1Y": (1.60, 0.07, -0.05, 12, 0.5),
    "MORTGAGE_SPREAD_5Y": (2.90, 0.07, -0.09, 12, 0.7),
    "UNEMP_RATE_NEW": (7.00, 0.12, -0.25, 14, 3.0),
}


def spread_synth_response(
    monthly_news: np.ndarray, peak: float, peak_month: int
) -> np.ndarray:
    """
    Spread each month's news over the following 48 months.

    The response is a bell curve around ``peak_month`` followed by a
    reversal of half its size eighteen months later.

    Parameters
    ----------
    monthly_news : np.ndarray
        Standardised monthly credit-supply news.
    peak : float
        Height of the response at ``peak_month``.
    peak_month : int
        Months from the news to the peak.

    Returns
    -------
    np.ndarray
        The accumulated response in each month.

    Raises
    ------
    ValueError
        If ``peak_month`` is not positive.
    """
    # Require a peak after the news.
    require_synth(peak_month > 0, "peak_month must be positive")
    # List the horizons.
    h = np.arange(49)
    # Build the main response.
    main = np.exp(-0.5 * ((h - peak_month) / 6.0) ** 2)
    # Build the later reversal.
    reversal = 0.5 * np.exp(-0.5 * ((h - peak_month - 18) / 5.0) ** 2)
    # Convolve the news with the response and keep the sample months.
    return np.convolve(monthly_news, peak * (main - reversal))[
        :len(monthly_news)]


def make_synth_macro(
    sessions: pd.DatetimeIndex,
    news: pd.DataFrame,
    market: np.ndarray,
    rng: np.random.Generator,
) -> pd.DataFrame:
    """
    Build ``df_f5`` with planted responses to credit-supply news.

    Parameters
    ----------
    sessions : pd.DatetimeIndex
        Trading sessions.
    news : pd.DataFrame
        Hidden news from ``make_synth_events``.
    market : np.ndarray
        Daily market return in log points x 100.
    rng : np.random.Generator
        Seeded generator for the monthly noise.

    Returns
    -------
    pd.DataFrame
        The month-start ``date`` column and 26 float64 series.

    Raises
    ------
    ValueError
        If the panel does not have 282 months.
    """
    # List the month starts of the estimation grid.
    months = pd.date_range(SYNTH_START, SYNTH_END, freq="MS")
    # Enforce the size of the grid.
    require_synth(len(months) == 282, "282 months are required")
    # Number the months.
    t = np.arange(len(months), dtype="float64")
    # Evaluate the stress index in each month.
    stress = synth_stress(months)
    # Weight the credit-supply news by bank.
    weighted = (news["supply"]
                * news["bank_id"].map(SYNTH_BANKS["share0"]).astype(float))
    # Sum the weighted news within each month, with zero when there is none.
    monthly = weighted.groupby(
        news["ann_date"].dt.to_period("M").dt.to_timestamp()
    ).sum().reindex(months, fill_value=0.0).to_numpy()
    # Express it in standard deviations.
    monthly = monthly / monthly.std(ddof=1)
    # Start the panel with the month column.
    panel: dict[str, Any] = {"date": months.astype("datetime64[ns]")}
    # Build each growing series in logs.
    for name, spec in SYNTH_GROWTH.items():
        # Unpack the description.
        start, growth, noise, peak, month, fall = spec
        # Add trend, random walk, planted response and crisis (percent).
        log_path = (growth * t / 12.0
                    + np.cumsum(rng.normal(0.0, noise, len(t)))
                    + spread_synth_response(monthly, peak, month)
                    - fall * stress)
        # Convert to a level.
        panel[name] = start * np.exp(log_path / 100.0)
    # Accumulate the daily market return at each month's last session.
    market_level = pd.Series(np.cumsum(market), index=sessions).groupby(
        sessions.to_period("M").to_timestamp()).last().to_numpy()
    # Build the equity index from the market and the planted response.
    panel["TSX_CLO"] = 6200.0 * np.exp(
        (0.8 * market_level + spread_synth_response(monthly, 1.75, 12)) / 100)
    # Interpolate the exchange rate between rounded anchor years.
    years = 2002.75 + t / 12.0
    anchor = np.interp(years, [2002.75, 2008, 2009.2, 2011.5, 2016, 2026.25],
                       [1.58, 1.00, 1.24, 0.98, 1.38, 1.40])
    # Add noise and the planted appreciation of the Canadian dollar.
    panel["USCAD_NEW"] = anchor * np.exp(
        (np.cumsum(rng.normal(0.0, 0.5, len(t)))
         + spread_synth_response(monthly, -0.65, 10)) / 100)
    # Interpolate the policy rate between rounded anchor years.
    policy = np.interp(
        years,
        [2002.75, 2007.9, 2009.3, 2010.4, 2015, 2019, 2020.3, 2022.2,
         2023.6, 2024.4, 2026.25],
        [3.00, 4.50, 0.60, 0.60, 1.00, 2.00, 0.60, 0.60, 5.25, 5.25, 2.50])
    # Add noise and the planted hump, with a floor of 0.25 percent.
    panel["BANK_RATE_L"] = np.maximum(
        policy + rng.normal(0.0, 0.05, len(t))
        + spread_synth_response(monthly, 0.15, 15), 0.25)
    # Build each rate in percentage points.
    for name, spec in SYNTH_RATES.items():
        # Unpack the description.
        mean, noise, peak, month, rise = spec
        # Create persistent noise with a monthly autocorrelation of 0.8.
        persistent = pd.Series(rng.normal(0.0, noise, len(t))).ewm(
            alpha=0.2, adjust=False).mean().to_numpy() * 5.0
        # Add the mean, the planted response and the crisis.
        panel[name] = (mean + persistent + rise * stress
                       + spread_synth_response(monthly, peak, month))
    # Assemble the panel.
    feed = pd.DataFrame(panel)
    # End three sector series in December 2025.
    feed.loc[feed["date"] > "2025-12-01",
             ["CONSTRUCTION_NEW", "RETAIL_TRADE_NEW",
              "WHOLESALE_TRADE_NEW"]] = np.nan
    # Put the five named codes first, then the 21 placeholders.
    named = ["date", "GDP_NEW", "USCAD_NEW", "CPI_ALL_CAN", "TSX_CLO",
             "BANK_RATE_L"]
    # Return the columns in that order.
    return feed[named + [c for c in feed.columns if c not in named]]


# Build the monthly panel.
df_f5 = make_synth_macro(synth_sessions, synth_news, synth_market, synth_rng)
# Express consumer prices relative to October 2002.
synth_deflator = (df_f5["CPI_ALL_CAN"] / df_f5["CPI_ALL_CAN"].iloc[0]).rename(
    index=df_f5["date"])
# Carry each month's deflator to the sessions of that month.
df_f3["cpi_deflator"] = df_f3["date"].dt.to_period("M").dt.to_timestamp().map(
    synth_deflator)
# Report the panel's size and its shortest series.
print(f"df_f5: {df_f5.shape} | shortest series: "
      f"{df_f5.drop(columns='date').notna().sum().min()} months")
# Show the first and last month of the five named series.
print(df_f5.iloc[[0, -1], :6].to_string(
    index=False, float_format="{:.2f}".format))
```

**Output:**

```text
df_f5: (282, 27) | shortest series: 279 months
      date    GDP_NEW  USCAD_NEW  CPI_ALL_CAN  TSX_CLO  BANK_RATE_L
2002-10-01 1451416.46       1.60        99.97  6354.00         2.98
2026-03-01 2420313.16       1.35       166.56 18264.30         3.07
```

#### **Step 1.8: Assemble the seven feeds**

The orchestrator takes one mapping with the keys `df_f1` to `df_f7`. Task 1 also reads the time zone and the data vintage from each frame's `attrs`. The marker `data_origin` records that the data are synthetic.

```python
# =============================================================================
# Step 1.8: the feeds mapping passed to the orchestrator
# =============================================================================
# Give the time zone of each feed.
SYNTH_ZONES = {
    "df_f1": "America/Toronto",
    "df_f2": "America/Toronto",
    "df_f3": "America/Toronto",
    "df_f4": "America/Toronto",
    "df_f5": "UTC",
    "df_f6": "America/New_York",
    "df_f7": "America/Toronto",
}
# Collect the seven feeds under the keys the orchestrator expects.
synth_feeds = {
    "df_f1": df_f1, "df_f2": df_f2, "df_f3": df_f3, "df_f4": df_f4,
    "df_f5": df_f5, "df_f6": df_f6, "df_f7": df_f7,
}
# Visit each feed.
for synth_key, synth_frame in synth_feeds.items():
    # Attach the time zone, the vintage and the synthetic marker.
    synth_frame.attrs.update(
        {
            "tz": SYNTH_ZONES[synth_key],
            "timezone": SYNTH_ZONES[synth_key],
            "vintage": "March 2026",
            "data_origin": "synthetic",
        }
    )
    # Report the feed's shape.
    print(f"{synth_key}: {synth_frame.shape[0]:>6,} rows x "
          f"{synth_frame.shape[1]:>2} columns | {SYNTH_ZONES[synth_key]}")
```

**Output:**

```text
df_f1: 34,056 rows x  9 columns | America/Toronto
df_f2:    543 rows x 12 columns | America/Toronto
df_f3: 34,056 rows x  6 columns | America/Toronto
df_f4:  5,673 rows x  4 columns | America/Toronto
df_f5:    282 rows x 27 columns | UTC
df_f6:  1,248 rows x  5 columns | America/New_York
df_f7:  8,583 rows x  5 columns | America/Toronto
```


### **Step 2: Loading the Configuration (`config.yaml`)**

The loader stops with a clear message when the file is missing, is not valid YAML, or lacks a section. `yaml.safe_load` is used because it builds plain Python objects only.

YAML has no tuple type, so tuples in the notebook's `STUDY_CONFIG` come back as lists. The pipeline accepts both. The second function compares the two configurations value by value and treats a tuple and a list with the same items as equal.

```python
# =============================================================================
# Step 2: read config.yaml into the dictionary `config`
# =============================================================================
def load_study_config(path: Path, required: list[str]) -> dict[str, Any]:
    """
    Read the study configuration from a YAML file.

    Parameters
    ----------
    path : Path
        Location of ``config.yaml``.
    required : list[str]
        Section names the file must contain.

    Returns
    -------
    dict[str, Any]
        The configuration as nested dictionaries, lists and scalars.

    Raises
    ------
    FileNotFoundError
        If ``path`` is not a file.
    ValueError
        If the file is not valid YAML, is not a mapping, or lacks a
        required section.
    """
    # Stop when the file is absent.
    if not path.is_file():
        # Name the location that was searched.
        raise FileNotFoundError(f"no configuration at {path.resolve()}")
    # Parse the file, turning a syntax error into a clear message.
    try:
        # Build plain Python objects only.
        loaded = yaml.safe_load(path.read_text(encoding="utf-8"))
    # Catch every YAML syntax error.
    except yaml.YAMLError as exc:
        # Keep the parser's message, which holds the line number.
        raise ValueError(f"{path} is not valid YAML: {exc}") from exc
    # Require a mapping at the top level.
    if not isinstance(loaded, dict):
        # Report the type that was found.
        raise ValueError(f"{path} holds a {type(loaded).__name__}")
    # List the sections that are missing.
    missing = [name for name in required if name not in loaded]
    # Stop when any section is missing.
    if missing:
        # Name the missing sections.
        raise ValueError(f"{path} lacks the sections {missing}")
    # Return the validated configuration.
    return loaded


def list_config_leaves(node: Any, path: str = "") -> dict[str, Any]:
    """
    Flatten a nested configuration to one entry per value.

    Parameters
    ----------
    node : Any
        A mapping, a list, a tuple or a single value.
    path : str, optional
        Location of ``node`` in the configuration.

    Returns
    -------
    dict[str, Any]
        Each value keyed by its location. An empty container counts as
        one value.
    """
    # Pair each child of a mapping with its key.
    if isinstance(node, Mapping) and node:
        # Read the mapping's items.
        children = list(node.items())
    # Pair each child of a sequence with its position.
    elif isinstance(node, (list, tuple)) and node:
        # Number the items, so a list and a tuple compare equal.
        children = list(enumerate(node))
    # Treat everything else as a value.
    else:
        # Compare empty sequences of either type as equal.
        return {path: [] if node == () else node}
    # Collect the values of every child.
    leaves: dict[str, Any] = {}
    # Visit the children in order.
    for key, child in children:
        # Add the child's values under its own location.
        leaves.update(list_config_leaves(child, f"{path}/{key}"))
    # Return every value below this node.
    return leaves


# Read the configuration and require every section of STUDY_CONFIG.
config = load_study_config(Path("config.yaml"), list(STUDY_CONFIG))
# Flatten the file and the notebook's dictionary.
file_leaves = list_config_leaves(config)
# Flatten the notebook's dictionary in the same way.
notebook_leaves = list_config_leaves(STUDY_CONFIG)
# Report the size of the configuration and the comparison.
print(f"sections: {len(config)} | values: {len(file_leaves):,} | "
      f"equal to STUDY_CONFIG: {file_leaves == notebook_leaves}")
# Show the benchmark settings the pipeline will use.
print(resolve_overrides_task_19(None, config))
```

**Output:**

```text
sections: 20 | values: 1,064 | equal to STUDY_CONFIG: True
{'rotation_w': 0.5, 'control_lags': 6, 'add_trend': False, 'sample_start': None, 'sample_end': None, 'include_covid': True, 'excluded_banks': None, 'outcome_list': None, 'exit_after': 'iv', 'checkpoint_from': 'raw', 'add_own_lags': 0, 'output_subdir': 'benchmark'}
```

The last line shows the default value of every override, as the pipeline resolves it.

### **Step 3: Running the Benchmark and Reading the Results**

#### **Step 3.1: The call**

The pipeline writes many log records, so the cell sends them to a file. Records that begin with `[DRIFT]` mark a value that differs from the paper's. Many are expected here, because the data are synthetic. Records that begin with `[UNSPECIFIED IN MANUSCRIPT]` mark a choice the paper does not state.

```python
# =============================================================================
# Step 3.1: run Tasks 1 to 18 with the benchmark settings
# =============================================================================
# Send the pipeline's log records to a file.
usage_log = logging.FileHandler(
    "usage_example.log", mode="w", encoding="utf-8")
# Select the pipeline's logger.
usage_logger = logging.getLogger("bank_earnings_credit_supply")
# Attach the file.
usage_logger.addHandler(usage_log)
# Keep the records out of the notebook's output.
usage_logger.propagate = False
# Name the folder that receives every result.
USAGE_OUTPUT_ROOT = Path("usage_example_outputs")
# Run the benchmark: no overrides.
study_results = master_orchestrator_task_19(
    feeds=synth_feeds,
    config=config,
    overrides=None,
    output_root=USAGE_OUTPUT_ROOT,
)
# List the tasks that ran.
print(f"tasks returned: {len(study_results)} "
      f"({min(study_results)} to {max(study_results)})")
# Count the drift records in the log.
print("drift records:", sum(
    line.startswith("[DRIFT]") for line in
    Path("usage_example.log").read_text(encoding="utf-8").splitlines()))
```

**Output:**

```text
tasks returned: 18 (Task_01 to Task_18)
drift records: 83
```

On pandas 3 the run also prints deprecation warnings about the `copy` keyword. They do not affect the results.

#### **Step 3.2: The sample**

The paper's sample sizes are strict checks. The pipeline stops if any of them fails, so a completed run has met them all.

```python
# =============================================================================
# Step 3.2: the sample counts, from Task 3 (timing) and Task 6 (checkpoints)
# =============================================================================
# Read the checkpoint ledger.
checkpoints = study_results["Task_06"]["checkpoint_ledger"]
# Print the chain from bank-days to the display sample.
print(f"bank-days {checkpoints['total_bank_days']:,} = "
      f"{checkpoints['non_announcement_days']:,} + "
      f"{checkpoints['n_announcements']} announcements")
# Print the common sample and the display sample.
print(f"common sample {checkpoints['n_common_sample']} | "
      f"display sample {checkpoints['n_display_sample']} | trimmed "
      f"surprise CAD {checkpoints['display_trimmed_earnings_surprise']}")
# Count the events in each timing class.
print(study_results["Task_03"]["df_events_classified"]["timing_class"]
      .value_counts().to_dict())
# Show the pooled close-to-close moments of Table 1.
print(study_results["Task_07"]["table1"]["summary"]
      .to_string(float_format="{:.3f}".format))
```

**Output:**

```text
bank-days 34,056 = 33,513 + 543 announcements
common sample 540 | display sample 539 | trimmed surprise CAD 150.0
{'PRE_OPEN': 470, 'POST_CLOSE': 38, 'INTRADAY': 35}
                       N  mean  median    sd
transform group                             
raw       ann        543 0.042   0.108 1.973
          non_ann  33513 0.023   0.016 1.030
absolute  ann        543 1.560   1.300 1.207
          non_ann  33513 0.823   0.694 0.620
squared   ann        543 3.889   1.690 5.703
          non_ann  33513 1.061   0.482 1.505
```

The three events without a spread quote leave the common sample. The one earnings surprise with a scale error leaves the display sample only. It stays in the shock and in every regression.

#### **Step 3.3: The purged shock**

Task 10 weights each return by the bank's share of market value in the previous quarter, which gives the raw shock $v_{t}$. The first quarter has no earlier weights, so its six events drop out and 534 remain. Task 11 then splits the raw shock into two uncorrelated parts:

$$v_{t}=v_{t}^{CS}+v_{t}^{C},\quad \operatorname{cov}(v_{t}^{CS},\Delta OAS_{t})\lt 0,\quad \operatorname{cov}(v_{t}^{C},\Delta OAS_{t})\gt 0$$

A whole range of rotation angles satisfies these restrictions. The benchmark takes the middle of that range, following Jarociński (2022).

In this example the true credit-supply news is known, so the cell also measures how close each version of the shock comes to it. Real data do not allow this check.

```python
# =============================================================================
# Step 3.3: the rotation (Table 4) and the comparison with the hidden news
# =============================================================================
# Read the purged events and the rotation diagnostics.
purged = study_results["Task_12"]["df_events_final"]
# Read the diagnostics of the benchmark rotation.
rotation = study_results["Task_11"]["table4_diagnostics"]
# Print the admissible range and the selected angle.
print(f"events {rotation['n_events']} | admissible angles "
      f"{rotation['theta_min_deg']:.2f} to {rotation['theta_max_deg']:.2f} "
      f"degrees | median {rotation['theta_median_deg']:.2f}")
# Print the five-point ladder of Table 4.
print(pd.DataFrame(rotation["ladder"]).drop(columns="corr_vcs_vpm")
      .to_string(index=False, float_format="{:.2f}".format))
# Read the two parts of the raw shock.
parts = study_results["Task_11"]["events"]
# Confirm that they add up to the raw shock.
print("largest split error below 1e-12:", bool(
    (parts["v_cs"] + parts["v_c"] - parts["v_t"]).abs().max() < 1e-12))
# Weight the hidden credit-supply news by each bank's lagged share.
hidden_supply = (synth_news["supply"].set_axis(df_f2["event_id"])
                 .reindex(purged.index) * purged["omega_used"])
# Correlate each version of the shock with the hidden news.
print("correlation with the hidden credit-supply news:", {
    name: round(float(purged[name].corr(hidden_supply)), 2)
    for name in ("v_t", "v_cs", "v_pm_event")})
```

**Output:**

```text
events 534 | admissible angles 0.00 to 86.62 degrees | median 43.31
   w  theta_deg  corr_vcs_vt  corr_vcs_dOAS  oas_effect_cs  oas_effect_c
0.01       0.87         1.00          -0.07          -0.77        686.98
0.25      21.66         0.93          -0.42          -4.74         25.57
0.50      43.31         0.73          -0.73         -10.41         10.42
0.75      64.97         0.42          -0.93         -22.87          4.24
0.99      85.75         0.07          -1.00        -140.63          0.16
largest split error below 1e-12: True
correlation with the hidden credit-supply news: {'v_t': 0.72, 'v_cs': 0.84, 'v_pm_event': 0.79}
```

- **Angles.** The admissible range runs from 0 to 86.62 degrees. The paper reports 0 to 86.8 degrees. The two are close because the synthetic return and spread change have almost the same weak correlation as the paper's data.
- **Ladder.** A small angle leaves the raw shock almost unchanged. A large angle turns it into the spread change with its sign reversed. The median angle weighs the two equally.
- **Recovery.** Purging raises the correlation with the hidden credit-supply news from 0.72 to 0.84. The poor man's rule reaches 0.79. The purged shock is a better measure than the raw shock, but it is not the hidden news itself.

#### **Step 3.4: The external-information gate (Table 5)**

Task 14 regresses each shock on the last three U.S. bank surprises dated strictly before the announcement.

```python
# =============================================================================
# Step 3.4: predictability from past U.S. bank news (Table 5)
# =============================================================================
# Put the statistics of the three columns side by side.
gate = study_results["Task_14"]["fit_results"]["value"].unstack("column_id")
# Label the columns by dependent variable and predictor.
gate.columns = ["raw on U.S. raw", "purged on U.S. raw",
                "purged on U.S. purged"]
# Show the sample size and the joint test of the three lags.
print(gate.loc[["nobs", "joint_F", "joint_p", "adj_R2"]]
      .to_string(float_format="{:.3f}".format))
```

**Output:**

```text
           raw on U.S. raw  purged on U.S. raw  purged on U.S. purged
statistic                                                            
nobs               408.000             408.000                408.000
joint_F              2.585               2.254                  1.271
joint_p              0.053               0.082                  0.284
adj_R2               0.014               0.009                  0.001
```

The paper uses 276 events before October 2020. A regular quarterly calendar for six banks has more events than that, so this example has 408. The pipeline records the difference as drift and estimates the table on the events it observes.

The raw shock is close to predictable at the 5 percent level ($p=0.053$), because Step 1.4 put a global part into the bank news. Purging weakens the link ($p=0.082$), and the purged U.S. series has no detectable predictive power ($p=0.284$). A high $p$-value here shows low power as well as independence. It does not prove that the shock is free of foreign news.

#### **Step 3.5: The local projections**

For each outcome and each horizon $h=0,\dots,36$, Task 17 estimates

$$Y_{t+h}^{(h)}=\alpha_{h}+\beta_{h}v_{t}^{CS}+\Gamma_{h}'X_{t-1}+u_{t+h}^{(h)}$$

with Newey–West standard errors. The shock is in standard deviations. Step 1.7 planted a known response in each series, so the cell sets the estimate beside the planted value at the month of the planted peak.

```python
# =============================================================================
# Step 3.5: estimated against planted responses at the planted peak month
# =============================================================================
# Read the 28 x 37 coefficient table and its checks.
lp_table, lp_checks = study_results["Task_17"]
# Give the planted peak and its month for six outcomes (Step 1.7).
planted_peaks = {
    "GDP_NEW": SYNTH_GROWTH["GDP_NEW"][3:5],
    "BUSINESS_LOANS_NEW": SYNTH_GROWTH["BUSINESS_LOANS_NEW"][3:5],
    "UNEMP_RATE_NEW": SYNTH_RATES["UNEMP_RATE_NEW"][2:4],
    "BANK_RATE_L": (0.15, 15),
    "TSX_CLO": (1.75, 12),
    "USCAD_NEW": (-0.65, 10),
}
# Collect one row for each outcome.
lp_rows = []
# Visit the outcomes.
for outcome, (peak, month) in planted_peaks.items():
    # Read the estimate at the planted peak month.
    row = lp_table.loc[(outcome, month)]
    # Record the planted value, the estimate and its 90 percent band.
    lp_rows.append({
        "outcome": outcome, "month": month, "planted": peak,
        "estimate": row["beta"], "band90_lo": row["band90_lo"],
        "band90_hi": row["band90_hi"], "n_obs": int(row["n_obs"])})
# Show the comparison.
print(pd.DataFrame(lp_rows).to_string(
    index=False, float_format="{:.2f}".format))
# Show the rise and the reversal of output.
reversal = lp_checks["gdp_reversal"]
# Print the peak month, its size and the first later negative month.
print(f"GDP peaks at month {reversal['peak_horizon']} "
      f"({reversal['peak_beta']:.2f} percent) and is negative at month "
      f"{reversal['post_peak_negative_horizon']}")
```

**Output:**

```text
           outcome  month  planted  estimate  band90_lo  band90_hi  n_obs
           GDP_NEW     13     0.40      0.26       0.18       0.34    263
BUSINESS_LOANS_NEW     18     0.75      0.44       0.20       0.68    258
    UNEMP_RATE_NEW     14    -0.25     -0.14      -0.19      -0.08    262
       BANK_RATE_L     15     0.15      0.12       0.07       0.18    261
           TSX_CLO     12     1.75     -0.00      -0.75       0.74    264
         USCAD_NEW     10    -0.65     -0.03      -0.23       0.18    266
GDP peaks at month 15 (0.28 percent) and is negative at month 30
```

- **What is recovered.** The first four rows have the planted sign, with a band that excludes zero. Output rises, peaks at month 15 and then reverses, as planted.
- **What is too small.** All four estimates are below the planted size, and only the band for the policy rate contains it. The purged shock measures the hidden news with error, and the news itself is slightly correlated over time in a finite sample. Both effects shrink the estimates.
- **What is missed.** The equity index and the exchange rate show no response, although one was planted in each. These series are volatile. In a separate check, the random part of the synthetic equity index alone moved the month-12 coefficient by about one percentage point in the wrong direction. The reported bands exclude the planted values, so they are too narrow here.

The seed was not changed to hide this. One sample of 282 months can miss a true response in a volatile series, and the same caution applies to real data.

#### **Step 3.6: The instrumental-variable version**

Task 18 uses the purged shock as an instrument for the corporate spread. Each coefficient $\theta_{h}$ is the response to a spread that is one basis point **higher**, so its sign is the opposite of Step 3.5.

```python
# =============================================================================
# Step 3.6: first-stage strength and the response to a higher spread
# =============================================================================
# Read the Task 18 results.
iv_stage = study_results["Task_18"]
# Summarise the first-stage F statistics over the 37 horizons.
first_stage = iv_stage["df_first_stage"]
# Print their range and the sign of the first stage.
print(f"first-stage F: {first_stage['F_stat'].min():.1f} to "
      f"{first_stage['F_stat'].max():.1f} | every first-stage "
      f"coefficient negative: {bool((first_stage['pi_hat'] < 0).all())}")
# Show the output response with its weak-instrument-robust interval.
print(iv_stage["df_iv_results"].loc["GDP_NEW"].loc[
    [0, 6, 12, 18], ["theta", "se", "ar_lo", "ar_hi", "n_obs"]]
    .to_string(float_format="{:.3f}".format))
```

**Output:**

```text
first-stage F: 34.8 to 53.3 | every first-stage coefficient negative: True
         theta    se  ar_lo  ar_hi  n_obs
horizon                                  
0       -0.018 0.004 -0.024 -0.012    276
6       -0.044 0.012 -0.067 -0.025    270
12      -0.074 0.021 -0.116 -0.043    264
18      -0.069 0.022 -0.111 -0.037    258
```

Output falls when the spread rises: by 0.074 percent at month 12 for each basis point. The last columns give the Anderson–Rubin interval, which stays valid when the instrument is weak.

The first stage is much stronger here than in the paper, which reports $F$ statistics from 10.18 to 13.15. That strength comes from the synthetic data. The instrument is also the same shock that Step 3.5 uses, so this step restates those results in units of the spread. It is not independent evidence.

#### **Step 3.7: The audit trail**

```python
# =============================================================================
# Step 3.7: the provenance ledger and the files on disk
# =============================================================================
# Read the ledger, which holds one JSON record per line.
ledger = pd.DataFrame(
    json.loads(line) for line in
    (USAGE_OUTPUT_ROOT / "logs" / "task_ledger.jsonl")
    .read_text(encoding="utf-8").splitlines())
# Count the distinct tasks and list the recorded statuses.
print(f"tasks in the ledger: {ledger['task_id'].nunique()} | statuses: "
      f"{sorted(ledger['status'].unique())}")
# Count the files in each output folder.
print({folder: sum(p.is_file() for p in
                   (USAGE_OUTPUT_ROOT / folder).rglob("*"))
       for folder in ("derived", "estimates", "logs")})
```

**Output:**

```text
tasks in the ledger: 18 | statuses: ['done']
{'derived': 24, 'estimates': 19, 'logs': 21}
```

Each ledger record holds the SHA-256 digests of the task's inputs and outputs, the gap tags it used and its number of drift records. The ledger is append-only. Use a new `output_root` for each study, or delete the old folder first.

### **Step 4: Running a Variant with `overrides`**

The variant repeats the benchmark with the rotation at a quarter of the admissible range, as in Figure 17. It starts from the saved common sample, stops after the local projections, and writes to its own folder.

Some stages of a variant still write to the shared folders. The cell therefore compares the digest of every benchmark file before and after the run.

```python
# =============================================================================
# Step 4: the rotation variant of Figure 17
# =============================================================================
def digest_files(root: Path) -> dict[str, str]:
    """
    Compute the SHA-256 digest of every file below a folder.

    Parameters
    ----------
    root : Path
        Folder to search.

    Returns
    -------
    dict[str, str]
        Digest of each file, keyed by its relative path.
    """
    # Read and hash every file in a fixed order.
    return {p.relative_to(root).as_posix():
            hashlib.sha256(p.read_bytes()).hexdigest()
            for p in sorted(root.rglob("*")) if p.is_file()}


# Record the benchmark files.
files_before = digest_files(USAGE_OUTPUT_ROOT)
# Describe the variant; every other key keeps its default.
variant_overrides = {
    "rotation_w": 0.25,
    "checkpoint_from": "common_sample",
    "exit_after": "lp",
    "output_subdir": "rotation_w0.25",
}
# Run the variant from the saved common sample.
variant_results = master_orchestrator_task_19(
    feeds=synth_feeds,
    config=config,
    overrides=variant_overrides,
    output_root=USAGE_OUTPUT_ROOT,
)
# Record the files again.
files_after = digest_files(USAGE_OUTPUT_ROOT)
# List the tasks that ran.
print("tasks run:", ", ".join(sorted(variant_results)))
# List the benchmark files whose content changed.
print("benchmark files changed:", [
    name for name, digest in files_before.items()
    if files_after.get(name) != digest])
# Read the variant's coefficients.
variant_table = variant_results["Task_17"][0]
# Compare the two runs at the planted peak months.
print(pd.DataFrame({
    "benchmark (w=0.50)": [lp_table.loc[(name, month), "beta"]
                           for name, (_, month) in planted_peaks.items()],
    "variant (w=0.25)": [variant_table.loc[(name, month), "beta"]
                         for name, (_, month) in planted_peaks.items()],
}, index=list(planted_peaks)).to_string(float_format="{:.2f}".format))
# Detach and close the log file.
usage_logger.removeHandler(usage_log)
# Release the file.
usage_log.close()
```

**Output:**

```text
tasks run: Task_10, Task_11, Task_12, Task_13, Task_15, Task_16, Task_17
benchmark files changed: ['logs/task_ledger.jsonl']
                    benchmark (w=0.50)  variant (w=0.25)
GDP_NEW                           0.26              0.22
BUSINESS_LOANS_NEW                0.44              0.37
UNEMP_RATE_NEW                   -0.14             -0.11
BANK_RATE_L                       0.12              0.09
TSX_CLO                          -0.00             -0.27
USCAD_NEW                        -0.03              0.18
```

The stages that ran are Tasks 10 to 13 and 15 to 17. Tasks 1 to 6 are read from disk, and the validation tables and the external gate apply to the benchmark only. The only earlier file that changed is the append-only ledger, so the benchmark results are intact.

The first four responses keep their sign and become smaller. With a lower $w$ the shock is closer to the raw shock, which contains more of the other news. The equity and exchange-rate estimates are noise in both runs.

Other studies in the paper use the same argument, for example `{"control_lags": 2}` for Figure 19 or `{"excluded_banks": ["RBC"]}` for Figure 23. The notebook's Tasks 20 to 23 set the matching checkpoint, exit stage and output folder for each one.

### **Verification Record**

- **Execution.** The notebook's import cell, its supporting definitions and Tasks 1 to 25 were run first, in a folder that holds `config.yaml`. The 17 code cells above were then run in order in the same process. The function signature in the interface section is shown for reference and was not run.
- **Outputs.** Every **Output** block is the printed output of its cell, unedited.
- **Style.** Every cell passes `pycodestyle` at 79 columns.
- **Notebook.** The example changes no notebook function. No example name replaces a notebook name.

### **Summary of the Execution Flow**

1. **Synthetic data.** Faker and a seeded NumPy generator build `df_f1` to `df_f7`. They meet the paper's sample sizes (34,056 bank-days, 543 announcements) and carry hidden credit-supply news with known effects.
2. **Configuration.** `load_study_config` reads `config.yaml` into `config`. All 1,064 values equal those of the notebook's `STUDY_CONFIG`.
3. **Benchmark run.** `master_orchestrator_task_19` runs Tasks 1 to 18 in one call:
   - 543 announcements become 540 events with a spread change, and 534 after the weights are lagged by one quarter;
   - the median rotation, at 43.31 degrees, splits the raw shock into a credit-supply part and a remainder;
   - the events are summed to 282 months and scaled to one standard deviation;
   - the local projections cover 28 outcomes and 37 horizons, and the instrumental-variable version covers seven outcomes.
4. **Results.** The purged shock is closer to the hidden news than the raw shock is. The estimates find the planted rise and reversal of output, loans, unemployment and the policy rate in sign, but understate their size. They miss the planted equity and exchange-rate responses.
5. **Variant.** One `overrides` dictionary reruns the affected tasks at another rotation angle and leaves the benchmark results intact.
6. **Real data.** To run the study itself, replace `synth_feeds` with licensed extracts that have the same columns. Nothing else in Steps 2 to 4 changes.
