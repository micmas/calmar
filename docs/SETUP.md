# Setting up CALMaR

## Install

CALMaR runs inside [Neurodesktop](https://www.neurodesk.org/) (Play or
local), which provides the neuroimaging tools that the Slurm scripts in
`src/` load with pinned `module load` versions: LINDA, HD-BET,
SynthStrip, SynthStroke, BCBToolkit, DeepDisco, DeepWMH, SynthSeg, ANTs,
FSL, FreeSurfer, OpenADS, QSIPrep and QSIRecon. Clone
into persistent Neurodesktop storage and open the notebooks from the
repository root:

```bash
cd ~/neurodesktop-storage
git clone --recurse-submodules https://github.com/micmas/calmar.git
cd calmar
```

`--recurse-submodules` also fetches the aphasia knowledge base, a
separate repository
([micmas/stroke-aphasia-kb](https://github.com/micmas/stroke-aphasia-kb))
pinned here as the submodule `stroke-aphasia-kb/`. A copy made without it
(a plain `git clone`, or the "launch in Neurodesk Play" buttons on
[calmar.aphasia-kb.app](https://calmar.aphasia-kb.app), which copy the
repository for you) fetches the knowledge base by itself the first time
a notebook's Setup runs; `git submodule update --init` does the same by
hand.

Python helpers live in the local `calmar/` package; no editable install
is needed. Python dependencies are in `requirements.txt` (mostly
pre-installed in Neurodesktop; the notebook's Setup cell installs what
is missing with `pip install --user` and prints instructions for
anything it cannot install). It also lists the test tools. The notebook loads explicit module
versions; follow its setup sequence rather than inferring a tool
version from an older notebook's outputs.

Keep `nilearn<0.14` in this Neurodesk environment: Nilearn 0.14 requires
`packaging>=26`, while the installed Snakemake requires `packaging<26`.
The September 29 setup repair verified imports with Nilearn 0.13.1,
ipylab 1.0.0, SimpleITK 2.5.6 and packaging 25.0. The continuation
buttons need `ipylab==1.0.0` and `anywidget`; after installing them,
reload JupyterLab (restart the server if the ipylab frontend is still
not registered).

Then open `calmar-guided.ipynb` (form-based) or
`lesion-interpretation-pipeline.ipynb` (detailed), run Setup, and wait
for **CALMaR setup imports completed.** How the notebooks behave from
there is in [NOTEBOOK_GUIDE.md](NOTEBOOK_GUIDE.md).

Optional inputs: a FreeSurfer licence at `~/license.txt` or in
`FS_LICENSE` for the QSIRecon route, and a local copy of ISLES 2022 for
the acute DWI route (see the notebook guide).

## Updating an existing checkout

Preserve local edits before updating. After pulling a change to the
repository layout, restart the notebook kernel and rerun Setup: live
viewer state cannot safely be mixed across layouts. Pulling CALMaR does
not move the submodule by itself; use `git pull --recurse-submodules`
(or `git submodule update` after a pull).

`main` contains the whole workflow. The `ollama-local-models` branch,
which added local-model KB extraction and review, was merged; it had
its history rebased in September 2026, so preserve local work before
synchronising a checkout that still has the old history.

## The knowledge base

`stroke-aphasia-kb/` is a git submodule checkout of
[micmas/stroke-aphasia-kb](https://github.com/micmas/stroke-aphasia-kb)
at the commit CALMaR was last tested with (`git submodule status` shows
which). The committed pointer remains the reproducible fallback for a
CALMaR release. The participant report settings update the selected
checkout to current KB `origin/main` before importing it.

For notebook work, `calmar/kb_location.py` resolves the KB in this order:

1. `CALMAR_KB_ROOT`, when set;
2. a sibling working copy at `<calmar checkout>/../stroke-aphasia-kb`;
3. the CALMaR submodule at `<calmar checkout>/stroke-aphasia-kb`.

A candidate must contain `scripts/aphasia_kb.py` and `regions/`. The
report settings fetch `origin/main` and fast-forward a clean main
checkout or move the detached submodule before loading it. A checkout that
already contains current main may also contain local commits or
uncommitted drafts. The report settings refuse to overwrite a stale dirty,
divergent or stale feature-branch checkout. If GitHub is unreachable, they
keep the local checkout and prominently report that latest was not verified.
Imaging, QC and atlas results can run independently of the KB. Report setup
prints the selected absolute path, why it was selected, its full Git
commit, and whether it has uncommitted changes; for dirty content it also
records a SHA-256 digest and the changed paths. Participant reports record
the same facts.

During development the report's **Evidence** setting defaults to **All,
including unreviewed drafts**. Review status remains visible on the
evidence rather than removing it. Set `CALMAR_KB_UPDATE=off` before
starting JupyterLab only when a pinned/offline run is intentional; the
selected commit is still recorded.

Set the override before starting JupyterLab to force the submodule or a
different checkout:

```bash
CALMAR_KB_ROOT="$PWD/stroke-aphasia-kb" jupyter lab
CALMAR_KB_ROOT="$HOME/GITHUB/stroke-aphasia-kb" jupyter lab
```

CALMaR imports modules from the selected checkout's `scripts/` folder
and reads entries from that same root. After changing `CALMAR_KB_ROOT`,
rerun the participant report settings in a kernel with that environment.
You can run KB commands from the CALMaR root.

```bash
python stroke-aphasia-kb/scripts/kb_status.py
```

Edits to KB entries or scripts are commits in the KB repository, not in
CALMaR. `.gitmodules` declares `main` as the branch used by
`git submodule update --remote`. Once a KB version is final, update the release pointer with
`git submodule update --remote stroke-aphasia-kb`, then commit
`stroke-aphasia-kb` in CALMaR. Source PDFs under
`stroke-aphasia-kb/papers/` are local files, never committed. See the
KB's [README](../stroke-aphasia-kb/README.md) and
[docs/HOWTO.md](../stroke-aphasia-kb/docs/HOWTO.md) for extraction and
review.

## What travels through Git

| Content | In Git? |
|---|---|
| Notebook sources, `calmar/`, retained source scripts, tests, documentation | Yes, when committed |
| Saved cell outputs and widget state from your CALMaR run | Local working copy |
| Curated public example outputs | Yes, under `demo/` |
| KB code, curated entries and tracked review records | Yes, in the KB repository; CALMaR tracks only the submodule commit |
| Datasets and derivatives under `data/` | No |
| QC sidecars stored alongside those derivatives | No |
| Reports, QC summaries, cached atlases and `qc_edits/` | No |
| Source paper PDFs and generated Neurosynth caches | No |
| Local handoffs, recovery snapshots and cleanup archives under `notes/` | No |

Copy scientific results, ratings, manual edits and provenance
separately when moving machines. Re-running segmentation does not
restore a manually edited mask or its QC history; preserve the mask and
its sidecar together, since edit logs do not automatically replay
edits. Review `git status` and stage intended source paths explicitly
when sharing changes: an untracked analysis script or specification can
still be important unfinished work.

## Checking the install

```bash
python -m pip install -r requirements.txt
python -m pytest -q tests
```

No imaging jobs or downloads are run. Heavier validation (Slurm
verification, browser suite, notebook smoke test) is described in
[RUNNING_JOBS.md](RUNNING_JOBS.md).


### Demo KB snapshot

The four-case demo uses KB commit
[`3de528c`](https://github.com/micmas/stroke-aphasia-kb/tree/3de528cf647b86812da702dd73b213c0bebfc4cc),
the source of the November 5 export with digest `8f31b590da5e004e`.
It contains 605 findings across approved, in-review, and draft entries.

From the CALMaR repository root, set up the dedicated checkout once:

```bash
demo_kb_revision=3de528cf647b86812da702dd73b213c0bebfc4cc
demo_kb_dir="data/kb-pins/$demo_kb_revision"
git init "$demo_kb_dir"
git -C "$demo_kb_dir" fetch --depth=1 https://github.com/micmas/stroke-aphasia-kb.git "$demo_kb_revision"
git -C "$demo_kb_dir" checkout --detach FETCH_HEAD
```

Run the four-case demo with `sbatch src/analysis_58_unattended_demo.sh`.
To use the same snapshot in the normal notebook, start its kernel with
`CALMAR_KB_ROOT` set to the absolute path of that checkout and
`CALMAR_KB_UPDATE=off`. In the report settings, select **All, including unreviewed drafts**.
