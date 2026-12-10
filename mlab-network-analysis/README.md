# M-Lab network analysis

M-Lab network measurement analysis for the [ICTD 2026 project](../README.md), including data cleaning, exploratory plots, clustering, and percentile summaries. Raw datasets and
generated analysis outputs are intentionally excluded from Git; obtain the inputs from the public sources documented in [`mlab_data/README.md`](mlab_data/README.md).

## Workflow

| Step | File | Purpose |
| --- | --- | --- |
| 1 | [Input data guide](mlab_data/README.md) | Obtain public measurements and prepare the expected CSV layout |
| 2 | [Cleaning notebook](mlab_analysis/outlier.ipynb) | Apply validity checks and reviewed ASN exclusions; export cleaned measurements |
| 3 | [Exploration notebook](mlab_analysis/main.ipynb) | Explore cleaned network measurements and create summary figures |
| 4 (optional) | [K-means](mlab_analysis/clustering.ipynb), [GMM](mlab_analysis/gmm.ipynb) | Explore relative network-quality profiles |
| 5 | [Percentile script](mlab_analysis/percentile_summary.py) | Export download and upload percentile tables |

See the [cleaning methodology](docs/MLAB_140_DAY_DATA_CLEANING_AND_OUTLIER_METHOD.md) for the filtering rationale and the [experiment repository](https://github.com/Deepak91168/gov-portal-network-study) for how network profiles are used in controlled application experiments.

## Setup

From the submissions repository root, enter this directory first:

```bash
cd mlab-network-analysis
```

Then create a local environment:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r mlab_analysis/requirements.txt
```

Copy the data into the documented layout in [`mlab_data/README.md`](mlab_data/README.md).
Then run `mlab_analysis/outlier.ipynb` followed by `mlab_analysis/main.ipynb`.
The percentile tables can be generated with:

```bash
.venv/bin/python -m mlab_analysis.percentile_summary
```

See [`mlab_analysis/README.md`](mlab_analysis/README.md) for analysis details and output locations.
