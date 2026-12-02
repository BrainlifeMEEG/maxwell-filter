<h1 align="center">Apply Maxwell Filtering</h1>

<p align="center">
  Apply Maxwell filtering (SSS, or tSSS) to continuous Elekta/MEGIN/Neuromag MEG data using MNE-Python.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.476"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.476-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Apply Maxwell filtering (SSS, or tSSS) to continuous Elekta/MEGIN/Neuromag MEG data using MNE-Python.**

Applies `mne.preprocessing.maxwell_filter` to continuous MEG recorded on an Elekta/MEGIN/Neuromag (or compatible) system. Maxwell filtering uses spatial signal-space separation (SSS) to suppress environmental and system noise, and temporal SSS (tSSS) when `st_duration` is set, with optional fine calibration, cross-talk correction, head-movement compensation (from a head-position `.pos` file), translation to a destination head position and extended SSS (eSSS). If a BIDS `channels.tsv` is provided, the channels it marks bad replace the recording's bad channels before filtering, are interpolated by the Maxwell filter and are marked good in the output channels file. Data that have already been Maxwell-filtered are refused. The app also writes an HTML report with before/after plots and the parameters used, and a `product.json` with processing messages. Run it on raw Elekta/MEGIN/Neuromag recordings before further MEG preprocessing.

| | |
|---|---|
| **Inputs** | `neuro/meg/fif` · `neuro/meg/fif-override` (optional) |
| **Outputs** | `neuro/meg/fif` · `neuro/meg/fif-override` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 12 GB memory · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.476](https://doi.org/10.25663/brainlife.app.476) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `fif` | `neuro/meg/fif` | yes | Continuous MEG recording to Maxwell-filter. |
| `crosstalk` | `neuro/meg/fif` | no | Cross-talk compensation file bundled with the recording (`crosstalk_meg.fif`). |
| `calibration` | `neuro/meg/fif` | no | Fine calibration file bundled with the recording (`calibration_meg.dat`). |
| `events` | `neuro/meg/fif` | no | Events file (`events.tsv`) bundled with the recording; copied to `out_dir`, not used for filtering. |
| `headshape` | `neuro/meg/fif` | no | Head-digitization points (`headshape.pos`) bundled with the recording (BIDS coregistration format). Not used for head-movement compensation, see `headshape_override`. |
| `channels` | `neuro/meg/fif` | no | BIDS-compliant `channels.tsv`; must include a `status` column. |
| `destination` | `neuro/meg/fif` | no | Destination transformation `.fif` file (`destination.fif`) to translate the head position to; mutually exclusive with `destination_coords`. Read as a file path only: it is not mapped to an input on the registered App, where `destination_override` is the way to supply it. |
| `headshape_override` | `neuro/meg/fif-override` | no | Head-position `.pos` file (e.g. computed by app-head-pos) in the quaternion-array format read by `mne.chpi.read_head_pos`; the only source of head-movement compensation. |
| `channels_override` | `neuro/meg/fif-override` | no | BIDS `channels.tsv` (e.g. computed by app-bad-channels) that overrides `channels`. |
| `events_override` | `neuro/meg/fif-override` | no | Events `events.tsv` that overrides `events`; copied to `out_dir/events.tsv`, not used for filtering. |
| `destination_override` | `neuro/meg/fif-override` | no | Destination transformation `.fif` file (e.g. computed by app-mean-transformation-matrix) that overrides `destination`. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meg/fif` | Maxwell-filtered data (`meg.fif`), plus copies of the optional input files that were provided (`crosstalk_meg.fif`, `calibration_meg.dat`, `headshape.pos`, `destination.fif`, `channels.tsv`, `events.tsv`). |
| `out_dir_channels` | `neuro/meg/fif-override` | `channels.tsv` with the previously-bad channels marked `good` (only written if a channels file was provided). |
| `out_report` | `report/html` | HTML report (`report.html`) with before/after temporal and PSD plots and a table of the parameters used. |

<details>
<summary><b>Parameters</b> (15)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `int_order` | number | `8` | Order of the internal component of the spherical expansion (integer). |
| `ext_order` | number | `3` | Order of the external component of the spherical expansion (integer). |
| `st_duration` | number | `null` | Buffer duration (seconds) for tSSS; blank or `null` skips tSSS. |
| `st_correlation` | number | `0.98` | Correlation limit between inner and outer subspaces used to reject overlapping intersecting inner/outer signals during tSSS. |
| `coord_frame` | enum | `head` | Coordinate frame that `origin` is specified in. Options: `head`, `meg`. |
| `regularize` | enum | `in` | Basis regularization. Options: `in`; blank or `null` for no regularization. |
| `ignore_ref` | boolean | `false` | If true, do not include reference channels in compensation. |
| `bad_condition` | enum | `error` | How to deal with ill-conditioned SSS matrices. Options: `error`, `warning`, `info`, `ignore`. |
| `st_fixed` | boolean | `true` | If true, do tSSS using the median head position during the `st_duration` window. |
| `st_only` | boolean | `false` | If true, only the tSSS (temporal) projection is performed on the output data. |
| `origin` | string | `auto` | Origin of the internal and external multipolar moment space, in meters: `auto`, or three numbers separated by a comma and a space (`0, 0, 0`). A list of three numbers is also accepted. |
| `skip_by_annotation` | list | `["edge", "bad_acq_skip"]` | Annotation labels; segments beginning with one of them are excluded from filtering, and the data on either side are filtered separately. Can be an empty list `[]`; a string such as `[edge, bad_acq_skip]` is also accepted. |
| `mag_scale` | number or `auto` | `100` | Magnetometer scale factor that brings magnetometers to about the same order of magnitude as gradiometers (T vs T/m). |
| `extended_proj` | list | `[]` | Empty-room projection vectors used to extend the external SSS basis (eSSS). |
| `destination_coords` | list | `null` | Destination head position as three numbers (coordinates to translate to, with no rotation), as an alternative to a `destination` file; must be blank or `null` when a destination file is provided. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.476](https://doi.org/10.25663/brainlife.app.476) (or search for "Apply Maxwell filtering" in the Apps tab).
2. Select a `neuro/meg/fif` MEG recording as input (`fif`, with its optional `crosstalk`, `calibration`, `events`, `headshape` and `channels` files). Optionally add a `neuro/meg/fif-override` dataset (`headshape_override`, `channels_override`, `events_override`, `destination_override`).
3. Set the parameters, or leave the defaults, and press **Execute**.
4. The Maxwell-filtered recording is saved to the project as `neuro/meg/fif` (tag `maxwell`), together with the updated channels file (`neuro/meg/fif-override`) when a channels file was provided. The HTML report is written to `out_report/report.html`.

### Locally

Requires Singularity/Apptainer, which `main` uses to run `brainlifemeeg/mne:1.12.1`.

1. Clone the App with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/maxwell-filter.git
   cd maxwell-filter
   ```

2. Create `config.json` with the input files and the parameters you want (leave out the optional file keys you do not need):

   ```json
   {
       "fif": "/path/to/sub-01_task-example_raw.fif",
       "calibration": "/path/to/sss_cal.dat",
       "crosstalk": "/path/to/ct_sparse.fif",
       "channels": "/path/to/sub-01_task-example_channels.tsv",
       "origin": "auto",
       "int_order": 8,
       "ext_order": 3,
       "st_duration": null,
       "st_correlation": 0.98
   }
   ```

3. Run the App:

   ```bash
   ./main
   ```

   Results are written to `out_dir/`, `out_dir_channels/` and `out_report/`, and `product.json` is written in the working directory.

## Configuration Parameters

The input files (`fif`, `crosstalk`, `calibration`, `events`, `headshape`, `channels`, `destination` and the `*_override` files, including `events_override`) are listed under Inputs above. A blank value in `config.json` is read as `null`. The defaults below are the values the code applies only when a key is absent from `config.json`: a key that is present but blank is not replaced by its default. For `st_duration`, `regularize` and `destination_coords` a blank value is meaningful (see the table), but a blank `int_order`, `ext_order`, `st_correlation`, `coord_frame`, `ignore_ref`, `bad_condition`, `st_fixed`, `st_only`, `skip_by_annotation`, `mag_scale` or `extended_proj` is passed to `maxwell_filter` as `None` instead of the default, and a blank `origin` fails the three-element check. Omit a key to get its default.

| key | type | default | description |
|---|---|---|---|
| `int_order` | number | `8` | Order of the internal component of the spherical expansion (integer). |
| `ext_order` | number | `3` | Order of the external component of the spherical expansion (integer). |
| `st_duration` | number | `null` | Buffer duration (seconds) for tSSS; blank or `null` skips tSSS. |
| `st_correlation` | number | `0.98` | Correlation limit between inner and outer subspaces used to reject overlapping intersecting inner/outer signals during tSSS. |
| `coord_frame` | enum | `head` | Coordinate frame that `origin` is specified in. Options: `head`, `meg`. |
| `regularize` | enum | `in` | Basis regularization. Options: `in`; blank or `null` for no regularization. |
| `ignore_ref` | boolean | `false` | If true, do not include reference channels in compensation. |
| `bad_condition` | enum | `error` | How to deal with ill-conditioned SSS matrices. Options: `error`, `warning`, `info`, `ignore`. |
| `st_fixed` | boolean | `true` | If true, do tSSS using the median head position during the `st_duration` window. |
| `st_only` | boolean | `false` | If true, only the tSSS (temporal) projection is performed on the output data. |
| `origin` | string | `auto` | Origin of the internal and external multipolar moment space, in meters: `auto`, or three numbers separated by a comma and a space (`0, 0, 0`). A list of three numbers is also accepted. |
| `skip_by_annotation` | list | `["edge", "bad_acq_skip"]` | Annotation labels; segments beginning with one of them are excluded from filtering, and the data on either side are filtered separately. Can be an empty list `[]`; a string such as `[edge, bad_acq_skip]` is also accepted. |
| `mag_scale` | number or `auto` | `100` | Magnetometer scale factor that brings magnetometers to about the same order of magnitude as gradiometers (T vs T/m). |
| `extended_proj` | list | `[]` | Empty-room projection vectors used to extend the external SSS basis (eSSS). |
| `destination_coords` | list | `null` | Destination head position as three numbers (coordinates to translate to, with no rotation), as an alternative to a `destination` file; must be blank or `null` when a destination file is provided. |

## Technical Details

- `headshape` (the primary MEG input's digitization points) and `headshape_override` (an app-head-pos output) are different formats: `headshape` is the BIDS coregistration point cloud, while `maxwell_filter(head_pos=...)` needs the quaternion head-position array read by `mne.chpi.read_head_pos()`. Only `headshape_override` is used for head-movement compensation.
- When a channels file is provided, the channels whose `status` is `bad` in it replace the recording's bad channels before filtering, and the output channels file marks those channels `good`, since the Maxwell filter interpolates them.
- Maxwell filtering is refused (an error is recorded in `product.json`) if the recording has already been processed with SSS or tSSS, and a warning is recorded if no channel is marked bad.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Apply Maxwell Filtering. brainlife.io App. [doi:10.25663/brainlife.app.476](https://doi.org/10.25663/brainlife.app.476)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Taulu S, Kajola M. Presentation of electromagnetic multichannel data: The signal space separation method. *Journal of Applied Physics* 97 (2005). [doi:10.1063/1.1935742](https://doi.org/10.1063/1.1935742)
- Taulu S, Simola J. Spatiotemporal signal space separation method for rejecting nearby interference in MEG measurements. *Physics in Medicine and Biology* 51 (2006). [doi:10.1088/0031-9155/51/7/008](https://doi.org/10.1088/0031-9155/51/7/008)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Aurore Bussalb (https://github.com/abussalb)
- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
