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

Use a branch or a clean Git worktree for source edits if your usual Neurodesktop
checkout contains an executed notebook. Keep the canonical notebook's cell IDs
and navigation roles so the guided notebook can still find the steps it uses.

Run the checks from the repository root.

```bash
python -m pip install -r requirements.txt
python -m pytest -q tests
```

The test suite uses the KB revision pinned by CALMaR. Describe the test or
validation run in the pull request for changes that affect the analysis or
reporting. [Validation guide](docs/RUNNING_JOBS.md)

Commit source notebook changes with their outputs and widget state cleared.
Keep local runs and QC records in Neurodesktop, and use the documented
publication workflow for the [curated public demo](demo/).
