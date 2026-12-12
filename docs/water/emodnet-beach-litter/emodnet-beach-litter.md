---
title: EMODnet Chemistry European beach litter surveys
author: Zuch Huang — Developer, Spreadsheet to App
date: 2026-12-12
description: Use public ERDDAP queries from R and Python to count beach-litter surveys by location.
tags:
  - water
  - human dimensions
  - tabular
  - historical
  - public access
  - subset by date
  - R example
  - Python example
source: https://doi.org/10.13120/23f2c658-6880-4429-8809-07a512dc2b00
license: CC BY 4.0 (data_policy CB)
summary: Query a small Irish subset of European beach litter surveys and check how category rows relate to surveys.
access: no-key
languages: [R, Python]
data_types: [tabular]
spatial_extent: European coastal beaches
---

# EMODnet Chemistry European beach litter surveys

## Why this dataset is useful

EMODnet Chemistry brings together beach litter observations from national and regional monitoring programmes. The data can help students and analysts see what was recorded at each survey, check the availability of measurements used for standardisation, and distinguish the number of surveys from the number of category records.

## What it contains

The cited European aggregate covers 2001–2023. The examples query the 2023 subset for Ireland, using MSFD monitoring records with the OSPAR litter reference list. Each returned row describes a litter category in a survey, with a survey code, a beach code and name, a date, an abundance field, and the reported survey length when supplied. The live service may revise records. The December 2026 example returned 2,304 category records from 18 surveys at five beaches.

## Access pattern

Both functions request a subset directly from the public [ERDDAP table](https://erddap.emodnet-chemistry.eu/erddap/tabledap/BEACH_LITTER.html). The server filters by country, survey type, reference list, date range, and the `CB` data policy before returning seven columns. The start date is included and the end date is excluded.

## Access constraints

The HTTPS endpoint requires no authentication. The `CB` filter selects records that EMODnet labels Creative Commons Attribution 4.0. Check the policy and source metadata before reusing a broader selection.

## R example

This example uses base R. It returns the original category records, with missing values represented as `NA`.

```r
get_beach_litter <- function(country = "IE", start_date = "2023-01-01",
                             end_date = "2024-01-01") {
  start <- as.Date(start_date)
  end <- as.Date(end_date)
  if (is.na(start) || is.na(end) || start >= end) {
    stop("Use dates in YYYY-MM-DD format and an end date later than the start date.")
  }
  if (!grepl("^[A-Za-z]{2}$", country)) {
    stop("Use a two-letter country code such as IE.")
  }
  country <- toupper(country)
  fields <- "location_code,location_name,survey_code,date,survey_length,type_code,abundance"
  filters <- c(
    sprintf('country_code="%s"', country),
    'data_policy="CB"',
    'survey_type="MSFD_monitoring"',
    'litter_reference_list="OSPAR"',
    paste0("date>=", start, "T00:00:00Z"),
    paste0("date<", end, "T00:00:00Z")
  )
  endpoint <- "https://erddap.emodnet-chemistry.eu/erddap/tabledap/BEACH_LITTER.csv"
  url <- paste0(endpoint, "?", fields, "&",
                paste(vapply(filters, utils::URLencode, character(1), reserved = TRUE),
                      collapse = "&"))

  lines <- readLines(url, warn = FALSE, encoding = "UTF-8")
  if (length(lines) < 3) {
    stop("No category records matched. Try another country or date range.")
  }
  # Remove the units row and preserve the original column names and identifiers.
  records <- utils::read.csv(text = paste(lines[-2], collapse = "\n"),
                             colClasses = "character", na.strings = c("", "NA", "NaN"),
                             check.names = FALSE)
  surveys <- unique(records[c("location_code", "location_name", "survey_code")])
  counts <- table(paste0(surveys$location_name, " (", surveys$location_code, ")"))
  old_par <- graphics::par(mar = c(4, 13, 3, 1))
  on.exit(graphics::par(old_par))
  graphics::barplot(counts, horiz = TRUE, las = 1,
                    xlab = "Number of surveys",
                    main = paste(country, "beach-litter surveys"))
  records
}

# records <- get_beach_litter()

```

## Python example

Install Matplotlib with `python -m pip install matplotlib`. The function returns the category records and the figure. Values are returned as strings so the source identifiers, explicit zeros, and missing values can be inspected before converting columns to numbers.

```python
import csv
from collections import Counter
from datetime import date
from io import TextIOWrapper
from urllib.parse import quote
from urllib.request import urlopen

import matplotlib.pyplot as plt


def get_beach_litter(country="IE", start_date="2023-01-01", end_date="2024-01-01"):
    """Plot surveys by beach and return the category records and the figure."""
    start, end = date.fromisoformat(start_date), date.fromisoformat(end_date)
    if start >= end:
        raise ValueError("Use an end date later than the start date.")
    if len(country) != 2 or not country.isascii() or not country.isalpha():
        raise ValueError("Use a two-letter country code such as IE.")

    fields = "location_code,location_name,survey_code,date,survey_length,type_code,abundance"
    filters = [
        f'country_code="{country.upper()}"',
        'data_policy="CB"',
        'survey_type="MSFD_monitoring"',
        'litter_reference_list="OSPAR"',
        f"date>={start.isoformat()}T00:00:00Z",
        f"date<{end.isoformat()}T00:00:00Z",
    ]
    endpoint = "https://erddap.emodnet-chemistry.eu/erddap/tabledap/BEACH_LITTER.csv"
    url = endpoint + "?" + fields + "&" + "&".join(quote(term, safe="") for term in filters)

    with urlopen(url, timeout=60) as response, TextIOWrapper(response, encoding="utf-8") as stream:
        reader = csv.DictReader(stream)
        next(reader, None)  # ERDDAP places units in the row after the column names.
        records = list(reader)
    if not records:
        raise ValueError("No category records matched. Try another country or date range.")

    # Each survey has many category rows. Count each location/survey pair once.
    surveys = {(r["location_code"], r["location_name"], r["survey_code"]) for r in records}
    counts = Counter(f"{name} ({code})" for code, name, _ in surveys)
    labels = sorted(counts)
    fig, ax = plt.subplots(figsize=(7, 3.2), layout="constrained")
    ax.barh(labels, [counts[label] for label in labels])
    ax.set(xlabel="Number of surveys", title=f"{country.upper()} beach-litter surveys")
    ax.xaxis.get_major_locator().set_params(integer=True)
    plt.show()
    return records, fig


# records, figure = get_beach_litter()

```

## Minimum viable plot

![Horizontal bars show four surveys each at Carnesore, Long Strand, and Silver Strand, and three each at Clogherhead South and Dooey Beach.](emodnet-beach-litter-surveys.png)

*The chart counts distinct location and survey pairs. It shows the number of visits at each beach in the subset.*

## Suggested uses

- Compare row counts and survey counts to check the unit of analysis.
- Change the date range within one country to see how the number of recorded surveys varies.
- Inspect the zero values and missing survey lengths before calculating a summary. The [row-level replay and archived sample](https://spreadsheettoapp.ai/case-studies/emodnet-beach-litter) let readers compare a filtered set against the same published subset. It was prepared by the contributor.

## Limitations and cautions

The survey date is the value from the source. These examples preserve it at its published precision. In the sample, 2,162 category rows contain an explicit zero and none of the 18 surveys includes a length. The plot measures survey coverage. Estimating litter density or comparing beaches by intensity would require the relevant survey lengths, sampling context, and appropriate standardisation.

## Citation

National Institute of Oceanography and Applied Geophysics – OGS, Division of Oceanography (2025). [European beach litter aggregated datasets 2001/2023 v2025](https://doi.org/10.13120/23f2c658-6880-4429-8809-07a512dc2b00), version 1.0. See the [EMODnet Chemistry data-policy vocabulary](https://vocab.nerc.ac.uk/collection/L08/current/CB/) for distribution terms and follow the dataset citation requirements.
