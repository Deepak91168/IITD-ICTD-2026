# Contributing

Corrections, clearer reproduction instructions, and links useful to future ICTD students are welcome. Describe the change and how you checked it in a pull request.

- Keep portal automation changes in [gov-portal-network-study](https://github.com/Deepak91168/gov-portal-network-study).
- Keep reusable M-Lab code and methodology here; link public datasets instead of uploading copies.
- Do not commit virtual environments, raw measurement exports, credentials, browser profiles, or generated experiment logs.
- Preserve historical submissions. Label new findings with their dates, dataset range, configuration, repetition count, and limitations.
- For notebook changes, clear execution outputs before committing and verify that paths work from `mlab-network-analysis/`.
- Check `git status` and the staged diff before committing. Keep small configuration CSVs; do not blanket-ignore all CSV files.

For the percentile script, a basic check from `mlab-network-analysis/` is `python -m mlab_analysis.percentile_summary --help`. Executing the notebooks requires the documented input CSVs. Portal tests and installation instructions are maintained in the separate portal repository.
