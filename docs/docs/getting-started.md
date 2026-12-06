---
description: Install imf-reader, fetch and filter a WEO release, check which release you got, fetch SDR exchange rates and holdings, and turn on progress messages.
---

# Getting started

## Install

Add imf-reader to a uv project. `uv add` runs inside a project, so run `uv init` first in a new folder:

```bash
uv add imf-reader
```

Or with pip:

```bash
pip install imf-reader
```

The package is also on conda-forge:

```bash
conda install imf-reader
```

`imf-reader` requires Python 3.12 or later.

## Fetch your first WEO release

`weo.fetch_data()` fetches the latest WEO release:

```python
from imf_reader import weo

df = weo.fetch_data()
print(df.shape)
print(df.head(3))
```

**Output:**

```
(361733, 16)
  UNIT_CODE CONCEPT_CODE REF_AREA_CODE  REF_AREA_IMF_CODE FREQ_CODE  LASTACTUALDATE  SCALE_CODE NOTES  TIME_PERIOD  OBS_VALUE UNIT_LABEL                                           CONCEPT_LABEL                     REF_AREA_LABEL FREQ_LABEL SCALE_LABEL COUNTRY_UPDATE_DATE
0       USD          BCA           ABW                314         A            2024  1000000000  <NA>         1999  -0.435363  US dollar  Current account balance (credit less debit), US dollar  Aruba, Kingdom of the Netherlands     Annual    Billions          2025-09-19
1       USD          BCA           ABW                314         A            2024  1000000000  <NA>         2000   0.212542  US dollar  Current account balance (credit less debit), US dollar  Aruba, Kingdom of the Netherlands     Annual    Billions          2025-09-19
2       USD          BCA           ABW                314         A            2024  1000000000  <NA>         2001   0.310076  US dollar  Current account balance (credit less debit), US dollar  Aruba, Kingdom of the Netherlands     Annual    Billions          2025-09-19
```

That's the April 2026 release, `TIME_PERIOD` spanning 1980-2031 (WEO releases carry projections
alongside actuals). The frame is long-format, one row per area, concept, and year, with typed
columns throughout.

## Filter to one indicator

Filter the frame with standard pandas boolean indexing. Here's Nigeria's real GDP growth
(`NGDP_RPCH`) for 2020 through 2024:

```python
from imf_reader import weo

df = weo.fetch_data()
growth = df[
    (df.REF_AREA_CODE == "NGA")
    & (df.CONCEPT_CODE == "NGDP_RPCH")
    & (df.TIME_PERIOD.between(2020, 2024))
]
print(growth[["REF_AREA_LABEL", "TIME_PERIOD", "OBS_VALUE", "UNIT_LABEL"]].to_string(index=False))
```

**Output:**

```
REF_AREA_LABEL  TIME_PERIOD  OBS_VALUE UNIT_LABEL
       Nigeria         2020  -6.368898    Percent
       Nigeria         2021   1.109253    Percent
       Nigeria         2022   4.318829    Percent
       Nigeria         2023   3.315904    Percent
       Nigeria         2024   4.071067    Percent
```

Every WEO query filters the same three columns: `REF_AREA_CODE` for a country or aggregate,
`CONCEPT_CODE` for an indicator, and `TIME_PERIOD` for a year range.

## Check which release you got

`fetch_data()` without arguments returns the latest release, and records which one it fetched on
the function itself:

```python
from imf_reader import weo

df = weo.fetch_data()
print(weo.fetch_data.last_version_fetched)
```

**Output:**

```
('April', 2026)
```

To see every release available to fetch, call `get_weo_versions()`:

```python
from imf_reader import weo

print(weo.get_weo_versions())
```

**Output:**

```
[('April', 2026), ('October', 2025), ('April', 2025), ('October', 2024), ('April', 2024), ('April', 2023), ('October', 2022), ('April', 2022), ('October', 2021), ('October', 2020), ('April', 2020), ('October', 2019), ('April', 2019)]
```

`('April', 2021)` and `('October', 2023)` are missing from that list. Both are corrupted in the
IMF's own published archive and cannot be fetched by any means, so `get_weo_versions()` leaves
them out.

## Fetch SDR data

SDR exchange rates and interest rates have no API. `imf-reader` reads SDR data from IMF web pages and returns a pandas DataFrame.

```python
from imf_reader import sdr

rates = sdr.fetch_exchange_rates()
holdings = sdr.fetch_allocations_holdings()
```

`fetch_exchange_rates()` returns two columns, `date` and `exchange_rate`, with one row per
period. It defaults to `unit_basis="SDR"`, giving 1 SDR expressed in USD. Pass
`unit_basis="USD"` for 1 USD expressed in SDR.

`fetch_allocations_holdings()` returns four columns: `entity`, `indicator` (`holdings` or
`allocations`), `value`, and `date`. Called with no argument it returns the latest month
available. Pass a specific month as a `(year, month)` tuple.

!!! warning

    SDR and WEO order their date arguments differently. `sdr.fetch_allocations_holdings((2021, 4))` takes `(year, month)` as integers, for April 2021. `weo.fetch_data(("April", 2024))` takes `(month, year)`, with the month as a name. Check which module you're calling before passing a tuple.

## See progress messages

`imf-reader` leaves logging to your application. With no configuration, only warnings and errors appear. To see progress messages, set a level on the `imf_reader` logger:

```python
import logging

logging.basicConfig()
logging.getLogger("imf_reader").setLevel(logging.INFO)
```

Use `logging.DEBUG` for more detail, such as the lookup of the latest SDR month.

WEO bulk downloads log their "Fetching" line through the caching library, under the `readerkit` logger, so set `logging.getLogger("readerkit").setLevel(logging.INFO)` as well to see it.

## Cache

`imf-reader` caches results on disk across restarts, so repeated calls skip the IMF. WEO and SDR entries last seven days, and the WEO version mapping lasts an hour. The cache sits under `readerkit/v1/imf-reader/<version>/` in the user cache directory, and `cache.get_cache_dir()` returns the path (`from imf_reader import cache`). To move the cache, set `IMF_READER_CACHE_DIR` before the first call or use `cache.set_cache_dir(path)`. `cache.clear_cache()` empties the cache. Pass `scope="weo"`, `"sdr"`, or `"http"` to clear only WEO data, SDR data, or raw HTTP responses. Editable and git-pinned installs keep the same version and directory as the code changes, so clear the cache after pulling updates.

## Next steps

- [World Economic Outlook](weo.md) - the full WEO reference, including indicator lookup and
  known data quirks
- [Special Drawing Rights](sdr.md) - the full SDR reference, including interest rates
