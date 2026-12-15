[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001730-blue)](https://doi.org/10.82901/nemar.nm001730)

# The somatosensory side of the affordance: How seeing an object influences touch

EEG recordings from 18 healthy adult participants performing a visual/visuotactile affordance
task. Converted from Mendeley Data version 1 (DOI 10.17632/7ftpfv9s7j.1, CC-BY-4.0) to BIDS.

## Scope

Source: 143 EEGLAB .set/.fdt file pairs for 18 subjects across up to 8 runs (blocks).
Converted: 138 recordings (all with complete .set and .fdt files present in the source).
Omitted: 6 source files absent from version 1 of the Mendeley deposit —
  sub-07 run-07 (.set header missing; only .fdt data file present),
  sub-08 runs 02, 04, 06, 07, 08 (.fdt data file missing for each; only .set header present).
No other files (trigger.rtf code list) were included in the BIDS dataset.

## Task

task-affordance: Participants viewed photographs of cups or houses in one of two colours while
receiving (or not) vibrotactile stimulation to the right palm. Responses were not collected; the
paradigm measured EEG correlates of visuotactile affordance processing.

## Event label key

| BIDS label        | Trigger code | Condition                               |
|-------------------|--------------|-----------------------------------------|
| fixation          | 1            | Fixation / rest                         |
| cup_visual_blue   | 3            | Cup, visual only, blue                  |
| house_visual_red  | 5            | House, visual only, red                 |
| house_visual_blue | 7            | House, visual only, blue                |
| cup_vistac_red    | 9            | Cup, visual + tactile, red              |
| cup_vistac_blue   | 11           | Cup, visual + tactile, blue             |
| house_vistac_red  | 13           | House, visual + tactile, red            |
| house_vistac_blue | 15           | House, visual + tactile, blue           |
| boundary          | 255          | Hardware sync pulse (not in trigger.rtf)|

## Acquisition

EEG: 32 active EEG channels + 1 EOG channel (ep1p) + 1 STIM channel (MKR), 1024 Hz.
Channel names follow standard 10–20 nomenclature after renaming from EEGLAB dot-notation
(e.g. C.3 → C3, F.Cz → FCz). No digital reference information was provided in the source.
Data format: BrainVision (.vhdr/.vmrk/.eeg), converted from EEGLAB (.set/.fdt).
Recording hours: 16.67 h measured from file headers.

## Ethics

All participants signed the informed consent, and the studied conformed to the standards
required by the Declaration of Helsinki and was approved by the Ethics Committee of the
University of Torino (prot. n. 122,572).
(Verbatim from: Galigani et al. (2025) NeuroImage, https://doi.org/10.1016/j.neuroimage.2025.121427)

## Source

Galigani M, Romeo Z, Bruno V, Forster B, Garbarini F (2025). The somatosensory side of the
affordance: How seeing an object influences touch. Mendeley Data, V1.
DOI: 10.17632/7ftpfv9s7j.1
URL: https://data.mendeley.com/datasets/7ftpfv9s7j/1
License: CC-BY-4.0

Paper: Galigani et al. (2025). NeuroImage. https://doi.org/10.1016/j.neuroimage.2025.121427

## License

CC-BY-4.0 (Creative Commons Attribution 4.0 International).
See LICENSE file.
