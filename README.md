# An open-access EEG dataset of urination and defecation motor attempts in healthy adults and spinal cord injury patients

This dataset contains the original continuous scalp EEG recordings from the pinned Figshare release, converted from MATLAB arrays to BrainVision format. The source distinguishes these recordings from its separately supplied preprocessed arrays.

Source release: https://doi.org/10.6084/m9.figshare.35264317.v4 (Figshare version 4).
Creators: .
License: Creative Commons Attribution 4.0 International (CC-BY-4.0), verified in the versioned DOI DataCite rights record. https://creativecommons.org/licenses/by/4.0/

Scope: all 178 original MATLAB recordings from 89 participants were converted, with 32 EEG channels per recording. Each person retains one upstream participant label and has both upstream tasks. The source reports 61 healthy controls and 28 participants with spinal cord injury. The 178 preprocessed NumPy arrays, source MATLAB files, demographic and clinical tables, and analysis code are omitted. Only participant labels are retained in the participant table.

Labels: UD denotes attempted natural urination and defecation; SUD denotes pelvic-floor contraction to suppress urination and defecation (S-UD). These task labels come from the source filenames and dataset description. Each recording contains 40 consecutive 14-second trials. The events tables expand the upstream timing template: 5 seconds rest, 5 seconds motor attempt including the initial visual cue, and 4 seconds relaxation. These are protocol-derived timings, not independently measured hardware triggers.

Acquisition and deposited sampling frequency: 500 Hz, as stated in the source metadata. Every original array has 280000 samples per channel, giving 560 seconds per recording and 27.688888889 total recording hours. Channel names and microvolt units come from the source channels table and record. Conversion adds no filtering, rereferencing, resampling, or epoching. BrainVision samples were read back and compared with each source array. The EEG reference, ground, power-line frequency, and acquisition filtering are not documented in the retrieved source metadata and are marked n/a.

The MATLAB file creation timestamps are not carried into the BrainVision headers. No participant-level demographics or clinical information are included. No study-specific ethics approval statement was found in the retrieved source record and metadata. EthicsApprovals is absent; this deposit remains private pending ethics verification and independent review.
