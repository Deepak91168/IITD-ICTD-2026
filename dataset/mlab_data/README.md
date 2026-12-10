# M-Lab India datasets

All folder date ranges are inclusive. This snapshot was assembled on 2026-11-05 and contains
measurements through 2026-11-04. The CSVs are grouped by collection period; `combined/` is the
dataset to use for analysis and cleaning.

## Folder layout

```text
mlab_data/
├── periods/
│   ├── 2026-06-18_to_2026-09-15/
│   │   ├── download.csv
│   │   └── upload.csv
│   └── 2026-09-16_to_2026-11-04/
│       ├── download.csv
│       └── upload.csv
├── combined/
│   └── 2026-06-18_to_2026-11-04/
│       ├── download.csv
│       └── upload.csv
└── archive/
    └── legacy_partial_2026-07-28_to_2026-09-15/
        ├── download.csv
        └── upload.csv
```

The archived legacy files are an older, incomplete extract and were **not** used to create the
combined data. The old download filename was misspelled `downlaod.csv`; it is named `download.csv`
here. That archive has only 2 distinct dates in its download file and 6 in its upload file.

## Coverage and row counts

| Dataset | Inclusive dates | Calendar dates present | Download rows | Upload rows | Total rows |
|---|---|---:|---:|---:|---:|
| Earlier period | 2026-06-18 to 2026-09-15 | 90 / 90 | 28,133 | 33,001 | 61,134 |
| Added period | 2026-09-16 to 2026-11-04 | 50 / 50 | 28,232 | 31,550 | 59,782 |
| Combined | 2026-06-18 to 2026-11-04 | 140 / 140 | 56,365 | 64,551 | 120,916 |

The combined files are the earlier-period rows followed by the added-period rows. No date filtering
or data cleaning was applied, and measurement IDs are unique within each combined file.

The download schemas match across periods. The earlier upload file has 19 columns and the added
upload file has 22; the combined upload file keeps the union of columns, leaving fields blank where
they were not present in the earlier source.

## Analysis input

`mlab_analysis/outlier.ipynb` reads the combined files from
`combined/2026-06-18_to_2026-11-04/`. Run that notebook to begin the cleaning workflow.
Analysis outputs are stored separately by date range under
`../outputs/analysis/2026-06-18_to_2026-09-15/` (earlier-period results) and
`../outputs/analysis/2026-06-18_to_2026-11-04/` (combined-data results).

## Public source and restoring inputs

Download or query the measurements from the [M-Lab data catalog](https://www.measurementlab.net/data/). Consult the [BigQuery QuickStart](https://www.measurementlab.net/data/docs/bq/quickstart/) and [NDT documentation](https://www.measurementlab.net/tests/ndt/) before exporting India (`IN`) download and upload measurements for the inclusive dates above.

Save the prepared CSVs as `combined/2026-06-18_to_2026-11-04/download.csv` and `upload.csv` relative to this directory. The notebooks expect these processed export column names:

- Both directions: `measurement_id`, `date`, `test_time_utc`, `min_rtt_ms`, `country_code`, `state_code`, `state`, `city`, `postal_code`, `latitude`, `longitude`, `client_asn`, `client_as_name`, `client_network_cidr`.
- Download: `download_mbps`, `loss_rate`, `loss_percent`.
- Upload: `upload_mbps`. Upload loss is unavailable for the cleaned analysis; do not infer it from download loss.
- The original exports also contain sampling metadata such as `geo_key`, `source_location_measurements`, `location_sample_rank`, and `sample_target_at_location`.

These CSVs are project-specific sampled exports, not a named downloadable M-Lab release. The original extraction SQL and complete sampling recipe are not present in this archive. A fresh export can support a new analysis but is not guaranteed to reproduce the row counts or exact original sample. Preserve your SQL, sampling policy, schema mapping, and extraction date when collecting new data. The existing notebooks implement cleaning, not the initial BigQuery extraction.

Raw CSVs and generated cleaned datasets are ignored by Git. Only this guide is tracked under `mlab_data/`.
