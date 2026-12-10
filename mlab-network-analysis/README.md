# M-Lab network analysis

M-Lab network measurement analysis for the [ICTD 2026 project](../README.md), including data cleaning, exploratory plots, clustering, and percentile summaries. Raw datasets and
generated analysis outputs are intentionally excluded from Git; obtain the inputs from the public sources documented in [`mlab_data/README.md`](mlab_data/README.md).

## Setup

From the course repository root, enter this directory first:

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
