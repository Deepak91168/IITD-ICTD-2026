# IIT Delhi · ICTD 2026

Coursework, presentations, and research materials by Deepak Singh for ICTD at IIT Delhi (2026). This archive is intended to help future students understand one project’s progression, methods, and implementation. It is a student resource, not an official course website or a complete syllabus. Follow your current instructor’s assignment and collaboration rules.

## Start here

The project **How Poor Can the Network Be Before Digital Government Stops Working?** studies how constrained connectivity affects access to digital public services in India. It combines M-Lab network measurements with controlled browser and Android workflow experiments.

1. Read [Stage I](Stage%20I.pdf), [Stage II](Stage%20II.pdf), and [Stage III](Stage_III.pdf) to follow the project’s development.
2. Read the [final report](Final_Project_Report.pdf) and [final presentation](Final%20Presentation.pdf) for the final study and its interpretation.
3. Use the [M-Lab analysis guide](dataset/README.md) to explore the data cleaning and network-condition analysis.
4. Use the separate [Government Portal Network Study repository](https://github.com/Deepak91168/gov-portal-network-study) for browser workflows, Android experiments, Mahimahi configuration, tests, and detailed experiment commands.

## Course material

| Material | Description |
| --- | --- |
| [Position paper](Assignment_Position_paper.pdf) | Project motivation and research position |
| [Devil’s advocate](Devil_Advocate.pdf) | Critique of prompt-to-SQL injection research and defenses |
| [Mahimahi paper presentation](Paper_Presentation_Mahimahi.pdf) | Presentation on accurate HTTP record and replay |
| [Stage I](Stage%20I.pdf) | Initial project presentation |
| [Stage II](Stage%20II.pdf) | Intermediate project presentation |
| [Stage III](Stage_III.pdf) | Later project presentation |
| [Final presentation](Final%20Presentation.pdf) | Final project slides |
| [Final report](Final_Project_Report.pdf) | Full project report |

## Course components and evaluation

The 2026 assessment included problem discovery, methodology, implementation, final presentation and report, a paper presentation, a devil’s advocate critique, attendance, and paper reviewing. See the [component scores, final-part rubric, and verbatim project feedback](docs/COURSE_EVALUATION.md) for Deepak’s last-mile connectivity project only.

The final-part evaluation recorded **60 points across six criteria**. The instructor praised the effort and careful reworking, while recommending more focus on predictive modeling, feature aggregation, usable data retention, and the practical definition of application failure. Component maxima and the overall grading formula are not fully available, so no assumed course percentage is presented.

## Repository layout

```text
ICTD-2026/
├── README.md
├── CONTRIBUTING.md
├── docs/COURSE_EVALUATION.md  Own component scores and instructor feedback
├── *.pdf                     Course submissions and project presentations
└── dataset/                  M-Lab analysis project
    ├── README.md
    ├── docs/                 Detailed cleaning methodology
    ├── mlab_analysis/        Notebooks, percentile script, dependencies
    └── mlab_data/README.md   Data sources, expected layout and coverage
```

The local `gov-portal-network-study/` checkout is excluded here because its code is published independently. Clone it separately when needed:

```bash
git clone https://github.com/Deepak91168/IITD-ICTD-2026.git
cd IITD-ICTD-2026
git clone https://github.com/Deepak91168/gov-portal-network-study.git
```

## M-Lab analysis quick start

Use Python 3.10 or newer. Work from the analysis directory so notebook-relative paths resolve correctly:

```bash
cd dataset
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r mlab_analysis/requirements.txt
```

Obtain data using the [M-Lab data catalog](https://www.measurementlab.net/data/) and [BigQuery QuickStart](https://www.measurementlab.net/data/docs/bq/quickstart/). See [the dataset guide](dataset/mlab_data/README.md) for the expected CSV schema, dated directories, and limitations of reproducing the original extract. Raw public datasets are deliberately not re-uploaded.

Select this virtual environment as the notebook kernel. Run `mlab_analysis/outlier.ipynb` first, then `mlab_analysis/main.ipynb`. Optional `clustering.ipynb` and `gmm.ipynb` explore network profiles. Generate percentile tables after cleaning:

```bash
python -m mlab_analysis.percentile_summary
```

Generated files go under `dataset/outputs/` and remain local. The [analysis README](dataset/mlab_analysis/README.md) and [cleaning methodology](dataset/docs/MLAB_140_DAY_DATA_CLEANING_AND_OUTLIER_METHOD.md) explain the choices and output formats. Earlier-period clustering results and combined-period cleaning are distinct analyses; consult those guides before comparing them.

## Experiments and results

The [portal repository README](https://github.com/Deepak91168/gov-portal-network-study#readme) documents setup, baseline measurements, controlled Mahimahi runs, K-means profiles, adaptive throughput thresholds, Android support, and validation. Its saved report bundles and presentation figures provide study context; full packet logs and experiment output directories are excluded from routine commits.

The PDFs here preserve the submitted findings. Portal interfaces and live network conditions change, so a new run may differ from the historical study. Reproducing figures from raw experiments requires the original run outputs or newly collected batches. Web N=5 results and exploratory mobile N=1 results have different scopes and should not be treated as equally precise.

## Attribution and reuse

Please cite the report and acknowledge this repository when building on the work. Cite M-Lab separately when using its measurements, following its [data citation guidance](https://www.measurementlab.net/data/). This repository does not grant a new license to third-party papers, services, or datasets. See [CONTRIBUTING.md](CONTRIBUTING.md) for suggestions on maintaining this resource.
