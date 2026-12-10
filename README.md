# ICTD 2026 · Deepak Singh’s submissions

My submissions for ICTD at IIT Delhi (2026): the position paper, presentations, final project report, and supporting analysis and code. Shared to help future students follow the development of my last-mile connectivity project.

For **official course materials**, visit the [ICTD 2026 course website](https://act4d.iitd.ac.in/ictd-2026/index.html). This repository contains my own submissions and project work. Follow the instructor’s current assignment and collaboration requirements.

## What to expect from the course

Based on the 2026 offering, ICTD is heavily presentation-oriented: almost every activity involves presenting your work and discussing it in class. Expect to explain the problem you are addressing, defend your methodological choices, show progress, and respond to feedback throughout the semester. The stage presentations in this archive show how one project developed over time; the paper presentation and devil’s advocate slides illustrate the research-paper activities.

The **position paper is the submitted assignment**. It sets out the problem you intend to solve during the semester, why that problem matters, and your proposed direction. It is tied to your semester project. Here, that problem concerns rural and last-mile connectivity and whether critical digital public services remain usable under poor network conditions.

For future students, prepare for repeated presentations and revisions as well as implementation and the final report. Use my submissions as examples of the process, and confirm the current requirements with the instructor because the format may change between offerings.

## Start here

The project **How Poor Can the Network Be Before Digital Government Stops Working?** studies how constrained connectivity affects access to digital public services in India. It combines M-Lab network measurements with controlled browser and Android workflow experiments.

1. Read [Stage I](submissions/project/presentations/stage-1.pdf), [Stage II](submissions/project/presentations/stage-2.pdf), and [Stage III](submissions/project/presentations/stage-3.pdf) to follow the project’s development.
2. Read the [final report](submissions/project/reports/final-report.pdf) and [final presentation](submissions/project/presentations/final-presentation.pdf) for the final study and its interpretation.
3. Use the [M-Lab analysis guide](mlab-network-analysis/README.md) to explore the data cleaning and network-condition analysis.
4. Use the separate [Government Portal Network Study repository](https://github.com/Deepak91168/gov-portal-network-study) for browser workflows, Android experiments, Mahimahi configuration, tests, and detailed experiment commands.

## My submissions

| Submission | Description |
| --- | --- |
| [Position paper](submissions/assignment/position-paper.pdf) | Submitted assignment defining the problem to address over the semester |
| [Devil’s advocate](submissions/presentations/devils-advocate.pdf) | Presentation critiquing prompt-to-SQL injection research and defenses |
| [Mahimahi paper presentation](submissions/presentations/mahimahi-paper-presentation.pdf) | Presentation on accurate HTTP record and replay |
| [Stage I](submissions/project/presentations/stage-1.pdf) | Initial project presentation |
| [Stage II](submissions/project/presentations/stage-2.pdf) | Intermediate project presentation |
| [Stage III](submissions/project/presentations/stage-3.pdf) | Later project presentation |
| [Final presentation](submissions/project/presentations/final-presentation.pdf) | Final project slides |
| [Final report](submissions/project/reports/final-report.pdf) | Full project report |

## Course components and evaluation

The 2026 assessment included problem discovery, methodology, implementation, final presentation and report, a paper presentation, a devil’s advocate critique, attendance, and paper reviewing. See the [component scores, final-part rubric, and verbatim project feedback](docs/COURSE_EVALUATION.md) for Deepak’s last-mile connectivity project only.

The final-part evaluation recorded **60 points across six criteria**. The instructor praised the effort and careful reworking, while recommending more focus on predictive modeling, feature aggregation, usable data retention, and the practical definition of application failure. Component maxima and the overall grading formula are not fully available, so no assumed course percentage is presented.

## Repository layout

```text
IITD-ICTD-2026/
├── README.md
├── CONTRIBUTING.md
├── docs/
│   └── COURSE_EVALUATION.md       Component scores and project feedback
├── submissions/
│   ├── assignment/               Position paper
│   ├── presentations/            Mahimahi and devil’s advocate slides
│   └── project/
│       ├── presentations/        Stage 1–3 and final slides
│       └── reports/              Final project report
└── mlab-network-analysis/
    ├── README.md
    ├── docs/                     Cleaning methodology
    ├── mlab_analysis/            Analysis notebooks and percentile script
    └── mlab_data/README.md        Public sources and input layout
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
cd mlab-network-analysis
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r mlab_analysis/requirements.txt
```

Obtain data using the [M-Lab data catalog](https://www.measurementlab.net/data/) and [BigQuery QuickStart](https://www.measurementlab.net/data/docs/bq/quickstart/). See [the dataset guide](mlab-network-analysis/mlab_data/README.md) for the expected CSV schema, dated directories, and limitations of reproducing the original extract. Raw public datasets are deliberately not re-uploaded.

Select this virtual environment as the notebook kernel. Run `mlab_analysis/outlier.ipynb` first, then `mlab_analysis/main.ipynb`. Optional `clustering.ipynb` and `gmm.ipynb` explore network profiles. Generate percentile tables after cleaning:

```bash
python -m mlab_analysis.percentile_summary
```

Generated files go under `mlab-network-analysis/outputs/` and remain local. The [analysis README](mlab-network-analysis/mlab_analysis/README.md) and [cleaning methodology](mlab-network-analysis/docs/MLAB_140_DAY_DATA_CLEANING_AND_OUTLIER_METHOD.md) explain the choices and output formats. Earlier-period clustering results and combined-period cleaning are distinct analyses; consult those guides before comparing them.

## Experiments and results

The [portal repository README](https://github.com/Deepak91168/gov-portal-network-study#readme) documents setup, baseline measurements, controlled Mahimahi runs, K-means profiles, adaptive throughput thresholds, Android support, and validation. Its saved report bundles and presentation figures provide study context; full packet logs and experiment output directories are excluded from routine commits.

The PDFs here preserve the submitted findings. Portal interfaces and live network conditions change, so a new run may differ from the historical study. Reproducing figures from raw experiments requires the original run outputs or newly collected batches. Web N=5 results and exploratory mobile N=1 results have different scopes and should not be treated as equally precise.

## Attribution and reuse

Please cite the report and acknowledge this repository when building on the work. Cite M-Lab separately when using its measurements, following its [data citation guidance](https://www.measurementlab.net/data/). This repository does not grant a new license to third-party papers, services, or datasets. See [CONTRIBUTING.md](CONTRIBUTING.md) for suggestions on maintaining this resource.
