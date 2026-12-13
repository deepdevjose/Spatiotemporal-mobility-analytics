# Coursework project specification

This project supports SOE108TC Python for AI Coursework 2. The authoritative source files in this repository are `SOE108TC-CW2.pdf` and `Submission_Structure_CW2.pdf`; consult them if a detail in this summary is unclear. The first milestone establishes infrastructure only and does not implement the coursework.

## Coursework objectives and marking

### Part 1: Data filtering and imputation using Pandas (40 marks)

- Load `taxi_data.csv` into a DataFrame and display the first five rows.
- Filter trips using vectorized Pandas boolean masks. Both pickup and dropoff coordinates must be within latitude 40.5 to 40.9 and longitude -74.25 to -73.70; trip duration must be from one minute through 24 hours.
- Treat passenger counts below one as missing and fill missing counts using a vendor-aware median with Pandas operations.
- Use NumPy operations to calculate pickup-to-dropoff great-circle distance using the Haversine formula and Earth radius 6371.0088 km. Add `distance_km` and `speed_kmh` (trip distance per trip time in hours).
- Run the three processing methods, retain the final DataFrame as `df_updated`, and display its numerical-column statistics.

### Part 2: Analytical aggregation and automated reporting (15 marks)

- Group trips by pickup hour and calculate mean trip duration, distance, and speed.
- Use readable column names and format the aggregation as a titled report containing the execution date and time.
- Append the report to `taxi_operations_summary.txt` without overwriting existing contents. Handle and report file-access errors.

### Part 3: Advanced data visualization (25 marks)

- Use Matplotlib's object-oriented API to create a two-panel, one-row dashboard and save it as a high-resolution image.
- In the first panel, plot hourly mean trip duration in minutes and its three-period rolling mean with distinct styling and readable labels.
- In the second panel, create a reproducible random sample of exactly 2,000 trips and plot distance against duration in minutes with readable formatting.

### Part 4: Big Data efficiency benchmarking (12 marks)

- Compare a row-wise Pandas fare calculation with native NumPy vectorization using `F = 2.50 + 1.50 * distance_km + 0.25 * (trip_duration / 60.0)`.
- Extract the needed columns into one-dimensional NumPy arrays for the vectorized method.
- Measure both methods with a high-resolution timer, print the timings, identify the faster approach, and explain why.

### Part 5: Critical technical reflection (8 marks)

- Explain overplotting and propose a Matplotlib technique suitable for visualizing about one million observations without sampling.
- Honestly describe AI use and how suggested approaches were verified or corrected, or explain a manual debugging approach if no AI was used. Follow the academic-integrity requirements in the official specification.

## Dataset and submission

The dataset columns are `id`, `vendor_id`, `pickup_datetime`, `dropoff_datetime`, `passenger_count`, pickup/dropoff longitude and latitude, `store_and_fwd_flag`, and `trip_duration`. The coursework says not to include `taxi_data.csv` in the code archive. Keep the local copy out of Git and out of any submission package.

The specification calls for a report PDF, a ZIP containing source code and a README, and `taxi_operations_summary.txt`. The submission-structure PDF also calls for a cover sheet and relevant code screenshots, results where available, and explanations. These are future deliverables; none are produced in this infrastructure milestone.

## Official coursework integrity constraint

The coursework permits moderate use of AI tools as coding aids but prohibits directly AI-generated runnable code snippets or complete programs. The student must independently write, understand, and verify submitted program code. Infrastructure, conceptual explanations, test planning, and feedback should not be represented as authorship of the student's assessed implementation.
