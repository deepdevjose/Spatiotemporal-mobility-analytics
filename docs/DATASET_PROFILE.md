# Taxi dataset profile

## Scope and method

Profiled the local [taxi_data.csv](../data/taxi_data.csv) on 2026-12-07 using the project `.venv` (Python 3.15.2, Pandas 3.1.1, NumPy 2.5.5). The CSV was read once with `pandas.read_csv` using its default type inference. All checks used the full 1,458,644 rows; no source rows or file contents were changed, filtered out, or written back. Datetime validity checks parsed temporary in-memory values with the format `%Y-%m-%d %H:%M:%S`.

## Dataset overview and integrity

- **Records:** 1,458,644
- **Columns:** 11
- **File size:** 199,921,928 bytes (190.660 MiB)
- **CSV parse:** completed successfully; the expected header and all records were read.
- **Exact duplicate rows:** 0
- **Identifier:** `id` has 1,458,644 distinct values, no missing values, and no duplicate IDs.
- **Missing values:** none in any column.

| Column | Inferred dtype | Missing |
|---|---:|---:|
| `id` | `str` | 0 |
| `vendor_id` | `int64` | 0 |
| `pickup_datetime` | `str` | 0 |
| `dropoff_datetime` | `str` | 0 |
| `passenger_count` | `float64` | 0 |
| `pickup_longitude` | `float64` | 0 |
| `pickup_latitude` | `float64` | 0 |
| `dropoff_longitude` | `float64` | 0 |
| `dropoff_latitude` | `float64` | 0 |
| `store_and_fwd_flag` | `str` | 0 |
| `trip_duration` | `int64` | 0 |

Low-cardinality values and counts:

| Column | Values and counts |
|---|---|
| `vendor_id` | `1`: 678,342; `2`: 780,302 |
| `store_and_fwd_flag` | `N`: 1,450,599; `Y`: 8,045 |
| `id` | 1,458,644 unique identifiers (too many to enumerate usefully) |

## Numerical statistics

Statistics below use all records. Standard deviation is Pandas' sample standard deviation (`ddof=1`); Q1 and Q3 are the 25th and 75th percentiles.

| Numeric column | Mean | Median | Std. dev. | Min | Q1 | Q3 | Max |
|---|---:|---:|---:|---:|---:|---:|---:|
| `vendor_id` | 1.534950 | 2 | 0.498777 | 1 | 1 | 2 | 2 |
| `passenger_count` | 1.662141 | 1 | 1.313968 | 0 | 1 | 2 | 9 |
| `pickup_longitude` | -73.973486 | -73.981743 | 0.070902 | -121.933342 | -73.991867 | -73.967331 | -61.335529 |
| `pickup_latitude` | 40.750921 | 40.754101 | 0.032881 | 34.359695 | 40.737347 | 40.768360 | 51.881084 |
| `dropoff_longitude` | -73.973416 | -73.979752 | 0.070643 | -121.933304 | -73.991325 | -73.963013 | -61.335529 |
| `dropoff_latitude` | 40.751800 | 40.754524 | 0.035891 | 32.181141 | 40.735885 | 40.769810 | 43.921028 |
| `trip_duration` (seconds) | 959.492273 | 662 | 5,237.431724 | 1 | 397 | 1,075 | 3,526,282 |

### Passenger-count distribution

| Passenger count | Rows |
|---:|---:|
| 0 | 60 |
| 0.5 | 3,000 |
| 1 | 1,031,415 |
| 2 | 209,885 |
| 3 | 59,773 |
| 4 | 28,338 |
| 5 | 77,930 |
| 6 | 48,238 |
| 7 | 3 |
| 8 | 1 |
| 9 | 1 |

There are **3,060** counts below 1 (60 zeros and 3,000 half-passenger values), no negative values, and no missing values. These fractional values are present in the source and are important: treating only zero as missing would miss 3,000 rows.

### Trip-duration distribution

| Duration range | Rows |
|---|---:|
| 0 seconds | 0 |
| Negative | 0 |
| 1-59 seconds | 8,595 |
| 60-86,400 seconds inclusive | 1,450,045 |
| More than 86,400 seconds | 4 |

The maximum, 3,526,282 seconds, is about 40.8 days. The mean is higher than the median and the standard deviation is large, indicating a strongly right-skewed distribution.

## Data-quality findings

### Coordinates

All four coordinate columns are non-missing and finite. Every pickup/dropoff pair falls within global longitude and latitude limits (`[-180, 180]` and `[-90, 90]`), so **no coordinate pair is globally invalid**.

The coursework's New York bounding box is narrower (latitude 40.5 to 40.9, longitude -74.25 to -73.70). Against that study-area box:

- Pickup points outside: **333**
- Dropoff points outside: **1,707**
- Trips with either endpoint outside: **1,726**
- Trips with both endpoints inside: **1,456,918**

Observed coordinate ranges extend well beyond the New York area: pickup longitude -121.933342 to -61.335529, pickup latitude 34.359695 to 51.881084, dropoff longitude -121.933304 to -61.335529, and dropoff latitude 32.181141 to 43.921028. These are globally legal values but mostly outside the coursework's permitted region.

### Timestamps and duration consistency

Both timestamp columns have zero missing values and zero parse failures with the expected timestamp format. Pickup times range from `2016-01-01 00:00:17` to `2016-06-30 23:59:39`; dropoff times range from `2016-01-01 00:03:31` to `2016-07-01 23:02:03`. No trip has a dropoff earlier than its pickup. For every row, the timestamp difference in seconds exactly matches `trip_duration`.

### Potential outliers

Using the descriptive Tukey rule (outside Q1 - 1.5 IQR or Q3 + 1.5 IQR) flags:

| Column | Lower fence | Below | Upper fence | Above |
|---|---:|---:|---:|---:|
| `passenger_count` | -0.5 | 0 | 3.5 | 154,511 |
| `trip_duration` (seconds) | -620 | 0 | 2,092 | 74,220 |
| `pickup_longitude` | -74.0287 | 669 | -73.9305 | 83,653 |
| `pickup_latitude` | 40.6908 | 45,092 | 40.8149 | 7,651 |
| `dropoff_longitude` | -74.0338 | 4,504 | -73.9205 | 73,465 |
| `dropoff_latitude` | 40.6850 | 47,409 | 40.8207 | 24,581 |

Coordinate flags are especially influenced by geographic clustering and skew; this does not establish that each coordinate is erroneous.

These are statistical flags, not additional deletion criteria. In particular, do not replace the explicit coursework duration and bounding-box rules with generic outlier trimming. The task only identifies passenger counts **below 1** as missing.

## Memory and processing assessment

| Measurement | Observed |
|---|---:|
| CSV size | 190.660 MiB |
| DataFrame memory, shallow | 128,360,804 bytes (122.414 MiB) |
| DataFrame memory, deep | 437,593,332 bytes (417.322 MiB) |
| Deep DataFrame size / CSV size | 2.19x |
| Process RSS before load | 77.3 MiB |
| Process RSS after load | 593.9 MiB |
| Process peak RSS after profiling | 788.8 MiB |
| One full `read_csv` call | 2.210 seconds |
| Available host RAM before analysis | 23 GiB |

RSS includes the Python runtime, imported libraries, parsing buffers, and temporary arrays; it is not the same measure as DataFrame memory. Load time and RSS are observations from this machine and run, not portable performance guarantees.

The file is small enough for a full Pandas DataFrame in the inspected environment, with substantial available RAM. A boolean mask, filtered copy, NumPy feature arrays, or repeated row-wise operations can increase peak memory and runtime. A single full read and vectorized transformations should be practical here; chunked processing is not currently necessary, but may be appropriate on a lower-memory machine or for a much larger future dataset.

Measured per-column representation alternatives:

| Column(s) | Current deep memory | Candidate representation | Candidate memory |
|---|---:|---|---:|
| `vendor_id` | 11,669,152 bytes | `category` (2 values) | 1,458,660 bytes |
| `store_and_fwd_flag` | 72,932,200 bytes | `category` (2 values) | 1,458,744 bytes |
| Each timestamp string column | 99,187,792 bytes | parsed `datetime64` | 11,669,152 bytes |
| `id` | 84,601,352 bytes | keep as string; all values are unique | n/a |

These are measured column-storage comparisons, not a recommendation to optimize before correctness. Parse timestamps when loading or immediately after, since hourly aggregation needs datetimes. Consider compact categorical storage for the two low-cardinality fields if it remains compatible with operations and tests. Keep IDs as strings, retain coordinate precision unless accuracy is assessed, and do not coerce `passenger_count` to integer before handling its source values below 1.

## Recommendations for the next pipeline phase

1. Keep the original file local and read-only; it is excluded from Git and must not be copied into the submission archive.
2. Parse `pickup_datetime` and `dropoff_datetime` explicitly and check parse failures rather than silently accepting invalid timestamps.
3. Use a single vectorized boolean mask that checks **both** pickup and dropoff longitude/latitude against the coursework bounding box and keeps durations from 60 through 86,400 seconds inclusive.
4. Treat every `passenger_count < 1` as missing before vendor-aware median imputation; the source has 3,060 such values, including 3,000 values of 0.5. Compute imputation statistics using the filtered data as required by the task.
5. Use NumPy array operations for distance and speed calculations, while handling units carefully (seconds to hours for km/h). Verify intermediate and final values before reporting results.
6. Use the specified duration and geographic rules rather than applying the IQR outlier flags as unrequested exclusions.
7. Prefer a single in-memory read and vectorized operations for this dataset on a machine with similar resources. Avoid Python row iteration except for the explicit Part 4 benchmark; avoid introducing additional dataframe engines or dependencies without a measured need.
8. Add focused tests for boundary durations, points on each bounding-box edge, both endpoints, passenger values below 1, and datetime parsing before implementing the full workflow.

## Coursework marking risks highlighted by the profile

- Filtering only pickup coordinates misses the requirement to check dropoff coordinates too; 1,707 dropoff points are outside the study box.
- Using a zero-only passenger rule misses the 3,000 source values of 0.5 and may cost marks for the required `<1` missing-value treatment.
- The timestamps are strings under default CSV inference; hourly aggregation requires datetime parsing.
- The four trips above 24 hours and 8,595 trips under one minute are distinct from the 74,220 generic IQR duration flags. Implement the exact inclusive/exclusive boundaries in the specification.
- The spec requires a reproducible sample of exactly 2,000 trips. The profiled raw dataset is far larger than that, but ensure the sample is drawn from the cleaned dataset and document the seed.
- The row-wise benchmarking method can be expensive on over a million rows; time the required comparison without accidentally repeating the slow operation unnecessarily.
- Keep generated report text append-only as specified; the supplied [taxi_operations_summary.txt](../taxi_operations_summary.txt) must not be overwritten.
