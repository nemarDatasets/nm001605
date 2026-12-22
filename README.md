[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001605-blue)](https://doi.org/10.82901/nemar.nm001605)

# An open-access EEG dataset of urination and defecation motor attempts in healthy adults and spinal cord injury patients

This dataset contains 89 subjects and 178 continuous scalp EEG recordings converted from the pinned Figshare release (version 4) to BrainVision format. Each subject has one SUD recording and one UD recording; no BIDS session entities are present. The 178 recordings comprise exactly 178 `.vhdr`, 178 `.vmrk`, and 178 `.eeg` files.

Source release: https://doi.org/10.6084/m9.figshare.35264317.v4 (Figshare version 4).

Creators: Chuan Xue, Xiangrui Cai, Ziqi Guo, Haoran Xu, Jiale Xie, Rui Ji, Lei Cao, and Jie Jia.

Related publication: “EEG Features of Cortical Intent for Urination and Defecation in Healthy Aging and Spinal Cord Injury: A Descriptive Feasibility Study for BCI Neurorehabilitation”, *Brain Sciences* (2026), https://doi.org/10.3390/brainsci16101126.

License: Creative Commons Attribution 4.0 International (CC-BY-4.0), verified in the versioned DOI DataCite rights record and the related article. https://creativecommons.org/licenses/by/4.0/

Ethics approvals reported by the related publication: Ethics Committee of Huashan Hospital affiliated with Fudan University, protocol code 2025-103, approved 17 March 2025; Ethics Committee of Shandong Provincial Third Hospital, protocol code KYLL-2024099, approved 12 September 2024; and Ethics Committee of Ninghai Second Hospital, protocol code SL2024-14, approved 14 July 2024.

Scope: the source reports 61 healthy controls and 28 participants with spinal cord injury. Only participant labels are retained in this deposit. The source MATLAB files, preprocessed NumPy arrays, demographic and clinical tables, and analysis code are omitted.

Labels: UD denotes attempted natural urination and defecation; SUD denotes pelvic-floor contraction to suppress urination and defecation (S-UD). These task labels come from the source filenames and dataset description.

Acquisition: every one of the 178 recordings has exactly 32 EEG channels and a sampling rate of exactly 500 Hz. Each recording is continuous, contains 280000 samples per channel, and lasts 560 seconds. Channel names and microvolt units come from the source channels table and record. Conversion adds no filtering, rereferencing, resampling, or epoching. BrainVision samples were read back and compared with each source array. The EEG reference, ground, power-line frequency, and acquisition filtering are not documented in the retrieved source metadata and are marked n/a.

Events: every one of the 178 `*_events.tsv` files contains 120 rows for 40 consecutive 14-second trials: 5 seconds `rest`, 5 seconds `task` (including the initial visual cue), and 4 seconds `relaxation` per trial. The event tables expand the upstream timing template and are protocol-derived timings, not independently measured hardware triggers.

## Directory layout

The repository contains only the following top-level files and directories:

```text
.
├── CHANGES
├── LICENSE
├── README.md
├── dataset_description.json
├── participants.tsv
└── sub-01/ ... sub-89/
    └── eeg/
        ├── sub-##_task-SUD_channels.tsv
        ├── sub-##_task-SUD_eeg.json
        ├── sub-##_task-SUD_eeg.vhdr
        ├── sub-##_task-SUD_eeg.vmrk
        ├── sub-##_task-SUD_events.json
        ├── sub-##_task-SUD_events.tsv
        ├── sub-##_task-UD_channels.tsv
        ├── sub-##_task-UD_eeg.json
        ├── sub-##_task-UD_eeg.vhdr
        ├── sub-##_task-UD_eeg.vmrk
        ├── sub-##_task-UD_events.json
        ├── sub-##_task-UD_events.tsv
        ├── sub-##_task-SUD_eeg.eeg
        └── sub-##_task-UD_eeg.eeg
```

Here `##` is each actual zero-padded subject number from `01` through `89`; the layout contains no `derivatives/`, `sourcedata/`, or analysis scripts directory.
