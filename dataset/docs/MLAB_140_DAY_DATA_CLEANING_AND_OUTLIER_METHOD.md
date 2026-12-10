# M-Lab India 140-Day Dataset: Data Cleaning and Outlier-Handling Method

**Dataset period:** 18 June 2026 to 4 November 2026, inclusive (140 calendar days)
**Dataset snapshot assembled:** 5 November 2026
**Document prepared from:** the implemented notebooks and saved audit outputs
**Primary implementation:** `mlab_analysis/outlier.ipynb`
**Follow-up exploration:** `mlab_analysis/main.ipynb`

## 1. Purpose

This document defines exactly how the 140-day Indian M-Lab dataset was inspected and cleaned before
network-condition analysis. It is written so that another researcher or AI system can reproduce the
same decisions without silently introducing standard but inappropriate outlier rules.

The study concerns the network conditions experienced by users of Indian public-service portals.
The intended analytical population is therefore **ordinary access-network measurements**—for
example, mobile, home broadband, and regional ISP connections—not cloud virtual machines, CDN
nodes, enterprise security gateways, data-centre uplinks, or institutional backbone networks.

The central methodological rule is:

> An extreme value is not removed merely because it is extreme. A row is removed only when it is
> physically/domain invalid or when its exact client ASN is on the reviewed non-access-network list.

This distinction protects the genuine poor-network tail, which is essential for later Mahimahi
testing.

## 2. Source data and provenance

The combined raw inputs are:

- `mlab_data/combined/2026-06-18_to_2026-11-04/download.csv`
- `mlab_data/combined/2026-06-18_to_2026-11-04/upload.csv`

The combined files concatenate two complete periods:

| Period | Days present | Download rows | Upload rows | Total rows |
|---|---:|---:|---:|---:|
| 18 Jun–15 Sep 2026 | 90/90 | 28,133 | 33,001 | 61,134 |
| 16 Sep–4 Nov 2026 | 50/50 | 28,232 | 31,550 | 59,782 |
| **Combined** | **140/140** | **56,365** | **64,551** | **120,916** |

The project specification describes these data as a deterministic 10% sample. The cleaning
notebook does **not** perform another sample and does not independently estimate the sampling
fraction, because the unsampled population is not included in this workspace. All cleaning is
performed on the already-sampled CSVs.

The archived legacy extract under `mlab_data/archive/` is incomplete and is not part of this
analysis.

## 3. Variables used in the study

### 3.1 Download

The measurement features are:

- `download_mbps`: download throughput in megabits per second
- `min_rtt_ms`: minimum round-trip time in milliseconds
- `loss_rate`: packet-loss proportion in the closed interval `[0, 1]`
- `loss_percent`: `100 * loss_rate`; this equality was verified for every raw download row

### 3.2 Upload

The measurement features are:

- `upload_mbps`: upload throughput in megabits per second
- `min_rtt_ms`: minimum round-trip time in milliseconds

The raw upload file contains `loss_rate_raw` and `loss_percent_raw`, but both columns are 100% null
(64,551 missing values each). They therefore contain no information and are dropped from the
working upload dataset and from `upload_clean.csv`. They are retained only in the raw-derived
removed-row audit file because that file preserves the original raw schema.

**Upload packet loss must not be imputed, borrowed from download, set to zero, or used for upload
clustering or Mahimahi profile estimation.** Upload loss was not measured in this extract.

### 3.3 Metadata

Both directions include metadata such as measurement ID, date/time, state, city, postal code,
latitude/longitude, client ASN, client AS name, network CIDR, and congestion-control algorithm.
These fields support audits and stratified descriptions; they are not treated as performance
features.

## 4. Three concepts that must remain separate

The analysis uses three different labels. They must not be merged into one generic “outlier” class.

1. **Domain-invalid measurement:** an impossible value, malformed required feature, known sentinel,
   or duplicated measurement identifier. These rows are measurement errors and are removed.
2. **Non-access-network policy exclusion:** a valid measurement whose exact client ASN identifies a
   reviewed cloud, hosting, proxy, enterprise, institutional, academic, or related network outside
   the target access-network population. These rows are removed because they do not match the study
   population—not because the measurement itself is invalid.
3. **Statistical-tail observation:** an unusual but domain-valid measurement from an ASN not on the
   exclusion list. These rows are reviewed and retained unless independent evidence demonstrates an
   error.

In this run, only one row was conclusively invalid as a measurement. Most removed rows were valid
measurements excluded by the target-population policy.

## 5. Reproducible cleaning workflow

### Step 1 — Load without corrupting identifiers

The notebook reads known identifier and metadata columns as pandas strings. This prevents values
such as postal codes, ASNs, network prefixes, and measurement IDs from being unintentionally
converted or rounded. Numeric features remain numeric.

No row is removed during loading. The combined files are not re-sampled.

### Step 2 — Verify temporal coverage

Dates are parsed and daily row counts are reindexed against every calendar day from the minimum to
maximum observed date. Both files contain all 140 expected days. This rules out the major coverage
problem seen in the old archived extract.

Temporal completeness does not imply population representativeness; it only confirms that no date
in the requested window is absent.

### Step 3 — Audit schema and missingness

All required measurement features are complete in both directions:

- no missing download throughput, RTT, or loss;
- no missing upload throughput or RTT.

Missingness is present in optional metadata and is not used as a reason to delete otherwise valid
measurements. Examples from the raw data are:

| Field | Download missing | Upload missing |
|---|---:|---:|
| State | 25.46% | 2.31% |
| City | 31.69% | 5.54% |
| Postal code | 31.62% | 5.45% |
| Client AS name | 5.12% | 3.13% |
| Client ASN | 0.04% | 0.01% |
| Congestion control | 0.00% | 51.12% |

Consequently, geographic summaries should report the available denominator and should not delete
rows only because a city/state label is unavailable.

### Step 4 — Apply domain-validity rules

For each direction, the code converts the required features to numeric with invalid parsing mapped
to missing and then evaluates all of the following rules:

| Rule | Removal condition |
|---|---|
| Missing/non-numeric feature | Any required measurement feature cannot be parsed or is null |
| Non-finite feature | Any required feature is `NaN`, positive infinity, or negative infinity |
| Non-positive throughput | `download_mbps <= 0` or `upload_mbps <= 0` |
| Non-positive RTT | `min_rtt_ms <= 0` |
| RTT sentinel | RTT is within 1 ms of `(2**32 - 1) / 1000 = 4,294,967.295 ms` |
| Duplicate identifier | `measurement_id` occurs more than once within that direction |
| Invalid download loss | `loss_rate < 0` or `loss_rate > 1` |

Upload loss is absent, so no upload-loss validity rule is evaluated.

Observed results:

| Validity reason | Download | Upload |
|---|---:|---:|
| Missing/non-numeric feature | 0 | 0 |
| Non-finite feature | 0 | 0 |
| Non-positive throughput | 0 | 0 |
| Non-positive RTT | 0 | 0 |
| RTT uint32 sentinel | 0 | 1 |
| Duplicate measurement ID | 0 | 0 |
| Download loss outside `[0,1]` | 0 | Not applicable |

The single upload RTT of `4,294,967.295 ms` is exactly the unsigned 32-bit maximum divided by
1,000. It corresponds to approximately 49.7 days and was about 1,400 times larger than the next
highest upload RTT. Its exact equality to a standard integer-limit sentinel, rather than its rank
alone, is conclusive evidence of an encoding/error value. It was removed.

### Step 5 — Apply the reviewed exact-ASN non-access policy

After validity checking, `client_asn` is converted to a nullable integer and compared with a
manually reviewed table of 67 exact ASN values in `non_access_asn_rules.csv`.

The matching rule is exact:

```text
remove_for_population_policy = numeric(client_asn) is in REVIEWED_NON_ACCESS_ASNS
```

No regular-expression or substring search on `client_as_name` is used to remove rows. This matters
because legitimate Indian access ISPs can contain words such as “cloud”, “network”, “technologies”,
or enterprise-sounding names.

The reviewed list was assembled over four rounds:

1. known cloud, hosting, CDN, data-centre, proxy, security, and large enterprise networks;
2. manual review of the ASNs behind very high-throughput observations, checked against RTT and
   geographic/traffic patterns;
3. additional identities found during connection-type review;
4. review of the expanded 140-day data, adding named educational institutions, enterprises, PI
   Data Centers, Software Technology Parks of India, Centre for Railway Information Systems, and
   the explicitly named IRG WIFI Service ASN.

The fourth round added 27 ASN rules and removed 125 additional rows: 96 academic, 21 enterprise,
1 data-centre, 5 government/institutional, and 2 associated with an explicitly Wi-Fi-named
operator. The operator name does not prove that either test used a public hotspot.

All exact-ASN exclusions in the final 140-day run are summarized below:

| Reviewed category | ASN rules | Download removed | Upload removed | Total removed |
|---|---:|---:|---:|---:|
| Proxy/security | 8 | 1,490 | 324 | 1,814 |
| Academic research network | 1 | 181 | 268 | 449 |
| CDN/proxy | 1 | 161 | 285 | 446 |
| Unresolved identity | 1 | 216 | 7 | 223 |
| CDN/cloud | 3 | 59 | 95 | 154 |
| Government/institutional | 7 | 105 | 44 | 149 |
| Academic institution | 16 | 74 | 53 | 127 |
| Data centre | 3 | 57 | 19 | 76 |
| Cloud/hosting | 10 | 27 | 24 | 51 |
| Enterprise | 10 | 23 | 3 | 26 |
| Cloud/enterprise | 3 | 9 | 6 | 15 |
| Unresolved extreme speed | 1 | 4 | 0 | 4 |
| Financial enterprise | 1 | 3 | 0 | 3 |
| Wi-Fi service name | 1 | 2 | 0 | 2 |
| Enterprise colocation | 1 | 0 | 0 | 0 |
| **Total exact-ASN exclusions** | **67** | **2,411** | **1,128** | **3,539** |

The categories “unresolved identity”, “unresolved extreme speed”, and “Wi-Fi service name” are
explicit policy judgments, not conclusive proof that the underlying values are erroneous. They
should remain visible in the audit rather than being described as automatically detected data
errors.

Examples explicitly reviewed and kept include:

- AS9829, National Internet Backbone/BSNL: 7,927 rows across both clean files, median RTT 25.58 ms,
  34 state labels and 438 city labels;
- AS24186, RailTel: 1,403 rows across both clean files, median RTT 24.18 ms, 14 state labels and
  44 city labels;
- regional ISPs with “Skynet” in their business names;
- AS132972, 171 Incorporation: 11 rows from Bhagalpur with RTT 56–114 ms, consistent with a small
  underserved-area ISP.

This kept list demonstrates why name-based deletion would be unsafe.

The first two row counts written into the current notebook's static `reviewed_but_kept.csv` text
(1,321 for BSNL and 319 for RailTel) were inherited from the earlier-period analysis. The figures
above were recalculated directly from the final 140-day clean files and should be used for the
combined-period report. The keep/remove decision is unchanged.

### Step 6 — Review the statistical tail without deleting it

The statistical-tail procedure runs only after domain-invalid and exact-ASN rows are excluded. It
is a review tool, not an automatic deletion rule.

For each feature `x`, the implementation computes:

```text
y = log1p(multiplier * x)
robust_z = 0.67448975 * (y - median(y)) / MAD(y)
```

The multipliers are:

- download: `1` for Mbps, `1` for RTT, and `100` for `loss_rate`;
- upload: `1` for Mbps and `1` for RTT.

The per-row joint score is the Euclidean norm of the feature-wise robust z-scores:

```text
joint_score = sqrt(sum(robust_z_feature ** 2))
```

Rows at or above the empirical 99.9th percentile of this score—the top approximately 0.1%—are
flagged for review. The flags are not removed.

**Implementation clarification:** a markdown sentence in the current notebook mentions
`|z| > 5`, and an unused helper function named `modified_z` is present. The code that generated the
saved results does not use that threshold. It uses the top-0.1% joint-score rule described above.
The executable code and saved counts are the source of truth.

Tail-review results:

| Direction | Clean rows evaluated | Review flags | Share of clean rows | Decision |
|---|---:|---:|---:|---|
| Download | 53,954 | 54 | 0.1001% | Keep |
| Upload | 63,422 | 64 | 0.1009% | Keep |

Evidence supporting retention:

- every flagged row passes the domain-validity checks;
- none matches the reviewed non-access ASN policy;
- download flags span 17 ASNs, 15 states, and 42 dates;
- upload flags span 9 ASNs, 21 states, and 47 dates;
- the median flagged download is 0.051 Mbps with 1,520 ms RTT, compared with clean-data medians of
  31.996 Mbps and 23.255 ms;
- the median flagged upload is 0.074 Mbps with 1,488 ms RTT, compared with clean-data medians of
  7.114 Mbps and 35.970 ms;
- 57.4% of flagged download rows also have loss above the clean-data median, so many show the
  internally consistent combination of low throughput, high RTT, and elevated loss.

Important limitation: the upload tail is concentrated in Reliance Jio (47 of 64 rows), and the
download tail also has substantial Jio/Airtel representation. Therefore, diversity is evidence
against a single corrupt batch, but it is not proof that every tail row is error-free. The
conservative decision is still to retain them because poor mobile/access conditions are the target
of the study and no independent invalidity evidence exists.

### Step 7 — Construct and export the cleaned datasets

For each direction:

```text
clean = raw
        minus domain-invalid rows
        minus exact-ASN non-access-policy rows
```

Statistical-tail flags remain in `clean`.

Every removed row is exported separately with `removal_reason` equal to
`domain_invalid_sentinel` or `non_access_asn`. If a row satisfies both, the domain-invalid label has
priority. No overlap affected the final counts in this run.

## 6. Final cleaning results

| Direction | Raw rows | Domain-invalid removed | Exact-ASN removed | Total removed | Clean rows | Retained |
|---|---:|---:|---:|---:|---:|---:|
| Download | 56,365 | 0 | 2,411 | 2,411 (4.277%) | 53,954 | 95.723% |
| Upload | 64,551 | 1 | 1,128 | 1,129 (1.749%) | 63,422 | 98.251% |
| **Total** | **120,916** | **1** | **3,539** | **3,540 (2.928%)** | **117,376** | **97.072%** |

The 118 statistical-tail flags are included in the 117,376 retained rows.

## 7. Before/after measurement summaries

### Download

| Feature | Raw median | Clean median | Raw maximum | Clean maximum |
|---|---:|---:|---:|---:|
| Download Mbps | 32.178 | 31.996 | 2,838.216 | 2,651.970 |
| Minimum RTT (ms) | 22.471 | 23.255 | 5,217.107 | 5,217.107 |
| Loss rate | 0.00625 | 0.00760 | 0.68431 | 0.68431 |

### Upload

| Feature | Raw median | Clean median | Raw maximum | Clean maximum |
|---|---:|---:|---:|---:|
| Upload Mbps | 7.186 | 7.114 | 2,838.296 | 2,838.296 |
| Minimum RTT (ms) | 35.584 | 35.970 | 4,294,967.295 | 2,973.307 |

The persistence of high maxima after cleaning is intentional. There is no blanket “1 Gbps” cutoff,
IQR trimming, z-score deletion, percentile clipping, or winsorization. High-speed access-network
measurements are retained unless the exact ASN policy excludes their source. Similarly, slow,
high-latency, and high-loss values remain when they are valid.

## 8. Geographic audit

Raw IP-geolocation coverage is:

| Direction | Distinct state labels | Distinct city labels | Distinct coordinate pairs | Outside broad India bounding box |
|---|---:|---:|---:|---:|
| Download | 33 | 624 | 649 | 0 |
| Upload | 34 | 1,273 | 1,322 | 0 |

Coordinates are IP-geolocation centroids, not verified device or facility addresses. Multiple rows
can share a centroid, and an apparent data-centre location is not sufficient evidence for deletion.
Location maps support review, while exact ASN policy determines non-access exclusions.

Geographic analyses must also account for the much higher missing state/city rate in download.
Counts by state describe the sample collected, not population-weighted Indian internet access.

## 9. Output and audit files

The principal outputs are under
`outputs/analysis/2026-06-18_to_2026-11-04/`:

| File | Purpose |
|---|---|
| `download_clean.csv` | Final cleaned download rows, including retained statistical tails |
| `upload_clean.csv` | Final cleaned upload rows; all-null upload-loss fields removed |
| `download_removed_outliers.csv` | Removed download rows with `removal_reason` |
| `upload_removed_outliers.csv` | Removed upload rows with `removal_reason`; raw schema preserved |
| `cleaning_summary.json` | Final row counts by removal class |
| `domain_validity_counts.csv` | Counts for every validity rule |
| `non_access_asn_rules.csv` | All 67 exact-ASN rules and reviewed identities |
| `additional_non_access_asn_review.csv` | Round-four additions and rows removed by direction |
| `reviewed_but_kept.csv` | Suspicious-sounding ASNs deliberately retained; see the stale-count note in Step 5 |
| `statistical_tail_flags.csv` | Identifiers/metadata for review-only tail rows |
| `statistical_tail_review_counts.csv` | Review-only flag counts |
| `outlier_removal_table.csv` | Presentation-ready removed-versus-kept summary |
| `schema_missingness.csv` | Column-level missing-value audit |
| `date_coverage.csv` | Daily row-count audit |
| `*_descriptive_stats_{original,clean}.csv` | Descriptive summaries before and after cleaning |

The corresponding evidence plots are under
`outputs/analysis/2026-06-18_to_2026-11-04/figures/`, particularly
`02_cleaning_evidence/`.

## 10. Reproduction order

From the project root, use the project virtual environment and run:

1. `mlab_analysis/outlier.ipynb` from top to bottom;
2. verify that `cleaning_summary.json`, both clean CSVs, and both removed-row CSVs were regenerated;
3. run `mlab_analysis/main.ipynb` for clean-data distributions, ECDFs, coverage, and geography;
4. run clustering notebooks only after reviewing the clean outputs.

The notebooks support alternate locations through:

- `MLAB_RAW_DATA_DIR`
- `MLAB_OUTPUT_DIR`

For strict reproducibility, record the input file hashes, Python/package versions, notebook version,
ASN rule-table version, and output directory. The current repository requirements file is
`mlab_analysis/requirements.txt`.

## 11. Instructions for any AI continuing this analysis

An AI system should follow these constraints:

1. Treat `download_mbps`, `min_rtt_ms`, and `loss_rate` as the download analysis features.
2. Treat `upload_mbps` and `min_rtt_ms` as the upload analysis features.
3. Never manufacture or impute upload loss.
4. Never remove a row only because it is above 1 Gbps, below a throughput percentile, above an RTT
   percentile, outside an IQR fence, or has a large z-score.
5. Preserve genuine poor-network observations; these are the conditions the ICTD study needs.
6. Keep domain-invalid errors, study-population exclusions, and review-only statistical tails as
   separate concepts in code, tables, and prose.
7. Match non-access rules by numeric ASN exactly. Do not infer removals from company-name substrings.
8. Do not describe ASN-policy rows as proven measurement errors or proven physical data-centre
   locations.
9. Save all removed rows with reasons and preserve a reviewed-but-kept audit.
10. Perform clustering only on the clean datasets, after any chosen feature transform and
    standardization.
11. For later Mahimahi profiles, derive representative settings from cleaned distributions or
    clearly defined clusters/percentiles. Do not pair arbitrary download and upload rows as though
    they were the same connection unless an explicit valid join key and test relationship are
    established.
12. Report limitations: deterministic sampling, opt-in M-Lab tests, approximate IP geolocation,
    incomplete metadata, no reliable access-technology/SSID field, and no upload loss.

## 12. Short AI-ready context block

The following can be copied into a future AI prompt:

> Use the M-Lab India combined dataset for 2026-06-18 through 2026-11-04 (140/140 days). Raw sizes
> are 56,365 download and 64,551 upload rows. Download features are download Mbps, minimum RTT, and
> loss rate; upload features are upload Mbps and minimum RTT. Upload loss columns are 100% null and
> must not be used or imputed. Cleaning removes only: (a) domain-invalid rows—missing/non-finite core
> features, non-positive throughput/RTT, download loss outside [0,1], duplicate measurement IDs, or
> the exact uint32 RTT sentinel 4,294,967.295 ms—and (b) exact numeric ASN matches from the reviewed
> non-access-network rule table. Do not use ASN-name substring matching. Final removals are 2,411
> download exact-ASN rows, 1,128 upload exact-ASN rows, and one upload sentinel row. Final clean sizes
> are 53,954 download and 63,422 upload rows. A log1p/MAD joint robust-distance review flags the top
> 0.1% (54 download and 64 upload), but these valid severe-network tail rows are retained. Do not use
> IQR trimming, winsorization, arbitrary speed caps, or z-score deletion. Preserve removed rows and
> reasons, and clearly distinguish invalid measurements from valid observations excluded by the
> study-population policy.

## 13. Interpretation boundary

This pipeline provides strong evidence for one true measurement artifact: the uint32 RTT sentinel.
It also provides a transparent and reproducible policy for excluding reviewed non-access ASNs.
However, ASN identity, company name, throughput, RTT, and IP geolocation do not individually prove
the physical origin of a test. The appropriate claim is therefore:

> The cleaned data exclude one conclusively invalid sentinel and measurements from a documented,
> exact-ASN list considered outside the target access-network population, while retaining
> extreme-but-plausible poor-network measurements.

That statement is supported by the implemented code and audit files without overstating what the
dataset can prove.
