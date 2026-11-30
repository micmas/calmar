# CALMaR

**Co-designed, Automated Lesion Mapping and Reporting**

CALMaR is a source-available research workflow for mapping stroke lesions,
reviewing image quality, and connecting lesion findings to cited aphasia research.
It runs in [Neurodesktop](https://www.neurodesk.org/) and generates a report for
a selected participant and lesion mask.

| Start here | What you can do |
|---|---|
| [Explore the public demo](https://calmar.aphasia-kb.app/) | Open four saved examples with interactive images, QC figures and participant reports. |
| [Run your first case](docs/SETUP.md) | Open the [guided notebook](calmar-guided.ipynb) in Neurodesktop and select a participant. |
| [Inspect the workflow](lesion-interpretation-pipeline.ipynb) | Read the detailed notebook, including the parameters and outputs for each step. |

## What the workflow produces

- **Lesion maps and QC.** Segment chronic lesions on T1 MRI with LINDA or
  SynthStroke, or acute lesions on DWI with a matching ADC map using OpenADS.
  Review the masks and registrations in the QC dashboard.
- **Lesion location and white matter.** Calculate overlap with six atlases.
  Compare BCBToolkit and DeepDisco estimates of atlas tract coverage. If
  directional diffusion MRI is available, optionally measure reconstructed
  bundles from the participant's scan. For available AutoTrack reconstructions,
  CALMaR reports lesion overlap, usable voxel coverage and FA/MD profiles for
  up to six bundles: bilateral arcuate, frontal aslant and inferior fronto-occipital.
- **Background imaging measurements and evidence.** Optionally estimate brain
  and ventricle volumes on T1 and white-matter hyperintensity burden on suitable
  FLAIR. Reports link imaging results to group-level findings from the
  [Stroke Aphasia Knowledge Base](https://github.com/micmas/stroke-aphasia-kb)
  and show the source and review status of each finding. The workflow also
  supports optional Neurosynth decoding.

## Run in Neurodesktop

Clone into persistent storage from a Neurodesktop terminal.

```bash
cd ~/neurodesktop-storage
git clone --recurse-submodules https://github.com/micmas/calmar.git
cd calmar
```

Open `calmar-guided.ipynb` in JupyterLab and run its first code cell. For a
first run, select one of the default OpenNeuro examples from `ds004884`.
The workflow retrieves the selected inputs through DataLad and submits
version-pinned imaging jobs to Slurm. The setup guide covers Python
dependencies, local inputs and the FreeSurfer licence for optional QSIRecon.
[Setup guide](docs/SETUP.md) · [Notebook guide](docs/NOTEBOOK_GUIDE.md)

GitHub holds the runnable notebooks. Keep working outputs, QC ratings and
locally generated reports in your Neurodesktop checkout. The public demo
uses its own curated run with documented data and QC status.

## Documentation and development

| Guide | Contents |
|---|---|
| [Pipeline methods](docs/PIPELINE.md) | Inputs, outputs and method choices for each stage |
| [QC rubric](docs/QC_RUBRIC.md) | Stage-by-stage criteria and issue tags |
| [Slurm and validation](docs/RUNNING_JOBS.md) | Job logs, caching, provenance and validation |
| [Repository layout](docs/REPOSITORY_LAYOUT.md) | Notebook, package, Slurm scripts and analysis records |
| [Contributing](CONTRIBUTING.md) | Reporting an issue, running tests and sharing notebook changes |
| [Changelog](docs/CHANGELOG.md) | Changes to the workflow |

The detailed and guided notebooks share the implementation in
`lesion-interpretation-pipeline.ipynb` and `calmar/`. The
[segmentation benchmark](lesion-segmentation-benchmark.ipynb) is a separate study.
Analysis specifications and validation records live under [`analyses/`](analyses/).
For the KB checkout selection order and how to pin a specific revision, see the
[KB section of the setup guide](docs/SETUP.md#the-knowledge-base).

## Citation and licence

Cite CALMaR using [`CITATION.cff`](CITATION.cff) and record the release or commit
you ran. The detailed notebook lists the citations for the individual tools and
datasets.

The [current project licence](LICENSE) permits noncommercial use of
project-owned software, documentation and website material. Third-party
material and earlier releases retain their respective terms. [Licence scope](LICENSING.md)
