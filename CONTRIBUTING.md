# Contributing to CALMaR

## Report a problem

Open an [issue](https://github.com/micmas/calmar/issues/new/choose) with the
notebook name, the stage where the problem occurred, and the CALMaR commit.
For a processing error, include the Slurm job ID and the relevant lines from
the job log. For a report or viewer problem, include the JupyterLab and browser
versions and the steps that reproduce it.

Use a public example or synthetic input when sharing logs, screenshots or
notebook excerpts. Remove participant identifiers, access tokens and
private file paths before posting.

## Submit a change

If your Neurodesktop checkout contains an executed notebook, leave it there
and edit the source in a separate worktree. From the CALMaR directory, fetch
the current source and initialise the pinned KB in the worktree.

```bash
git fetch origin
git worktree add -b my-calmar-change ../calmar-src origin/main
git -C ../calmar-src submodule update --init
cd ../calmar-src
```

Keep the canonical notebook's cell IDs and navigation roles so the guided
notebook can still find the steps it uses. Run the checks from the repository
root.

```bash
python -m pip install -r requirements.txt
python -m pytest -q tests
```

The test suite uses the KB revision pinned by CALMaR. Describe the test or
validation run in the pull request for changes that affect the analysis or
reporting. [Validation guide](docs/RUNNING_JOBS.md)

Commit source notebook changes with execution counts, outputs and widget state
cleared. If you ran the source notebook in your worktree, this command clears
those fields while retaining cell IDs and navigation roles.

```bash
python - lesion-interpretation-pipeline.ipynb <<'PY'
from pathlib import Path
import sys
import nbformat

path = Path(sys.argv[1])
notebook = nbformat.read(path, as_version=4)
for cell in notebook.cells:
    if cell.cell_type == "code":
        cell.outputs = []
        cell.execution_count = None
notebook.metadata.pop("widgets", None)
nbformat.write(notebook, path)
PY
```

The [public demo](demo/) is a curated artifact from an open-data example run.
Keep local runs and QC records in Neurodesktop. Demo publication uses the
[packaging job](src/analysis_60_package_demo_site.sh) and the
[GitHub Pages workflow](.github/workflows/notebook-page.yml).
