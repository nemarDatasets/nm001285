[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001285-blue)](https://doi.org/10.82901/nemar.nm001285)

# Comprehensive Human Locomotion and Electromyography Dataset: Gait120

## Overview

Continuous 2,000 Hz 12-channel wireless surface electromyography (`sEMG`) of the right lower limb recorded from all 120 healthy adult male participants (`sub-S001` through `sub-S120`; age `20–59` years, `35.4 ± 12.8` years) performing five-stage maximum voluntary contractions (`task-mvc`) and seven daily locomotion and stool-transition tasks (`task-levelwalking`, `task-stairascent`, `task-stairdescent`, `task-slopeascent`, `task-slopedescent`, `task-sittostand`, `task-standtosit`), converted from upstream raw MATLAB v5 `table` recordings (`S001/EMG/RawData.mat` .. `S120/EMG/RawData.mat`) to 24-bit BioSemi Data Format (`BDF`) BIDS-EMG from version-pinned Figshare v1 (`10.6084/m9.figshare.27677016.v1`; Koo et al., *Scientific Data*, 2025, `10.1038/s41597-025-05391-0`).

## Scope and Repository Provenance

All 120 participants in Figshare v1 (`sub-S001` through `sub-S120`, matching upstream folders `S001` through `S120` 1-to-1) are present in this BIDS dataset (`4730` 24-bit BDF recordings totaling `5.0354` hours: `4125` locomotion/transition trial recordings containing `6880` movement cycles plus `605` unique maximum voluntary contraction recordings; one upstream-flatline trial, `S058` `SlopeAscent` `Trial05` containing two step cycles where all 12 EMG channels were constant zero variance in `RawData.mat`, was omitted during quality control).

- **Raw sEMG selection and MVC deduplication**: Only the raw unprocessed sEMG voltage waveforms (`EMG/RawData.mat` `EMGs_raw`, originally recorded in Volts at `2,000 Hz` and stored in `uV` in 24-bit BDF with zero sample padding) were converted; the pre-filtered/rectified/normalized `EMG/ProcessedData.mat` envelopes and the optical motion-capture / OpenSim biomechanics files (`MotionCapture/*.trc`, `MotionCapture/*.mot`, `JointAngle/*.mot`, which are kinematic/kinetic modalities rather than electrophysiological time series) were not converted. Upstream `RawData.mat` repeats the five-stage baseline `MVC_raw` tables (`Trial01`..`Trial05`) inside each of the seven task structs unless MVC measurements were repeated mid-session following sensor reattachment (Koo et al., 2025, Technical Validation); deduplicating identical `MVC_raw` tables per participant by exact `float64` SHA-1 retains every distinct raw MVC recording without multi-task duplication.
- **Participant demographics and anthropometrics**: `participants.tsv` merges `Subject_Demographics.xlsx` (`age`, `sex`, `height_m`, `body_mass_kg`) and `Anthropometric_Data_Participants.xlsx` primary `Sheet1` (`height_mm`, `leg_length_mm`, `knee_width_mm`, `ankle_width_mm`, `shoulder_offset_mm`, `elbow_width_mm`, `wrist_width_mm`, `hand_thickness_mm`), which match across all 120 participants `S001`..`S120` (a 2-row auxiliary `Sheet2` in `Anthropometric_Data_Participants.xlsx` was not used).

## Acquisition, Muscle Channels, and Task Structure

- **Sensors and Synchronization** (Koo et al., 2025, Methods): Twelve wireless `Delsys Avanti` bipolar surface EMG sensors (`SamplingFrequency = 2000 Hz`, `PowerLineFrequency = 60 Hz` at KAIST, South Korea; `SoftwareFilters = "n/a"`, `HardwareFilters = "n/a"`) were placed on twelve muscles of the right lower limb according to SENIAM guidelines and recorded synchronously with a 13-camera 100 Hz Vicon optical motion-capture system and two 1,000 Hz AMTI force plates via Vicon Nexus v2.10.
- **Twelve Right-Leg Muscle Channels** (`*_channels.tsv` 2-letter abbreviations verbatim from Koo et al., 2025, mapped 1-to-1 to upstream `EMGs_raw` table columns):
  - `VL` (`VastusLateralis`): right vastus lateralis
  - `RF` (`RectusFemoris`): right rectus femoris
  - `VM` (`VastusMedialis`): right vastus medialis
  - `TA` (`TibialisAnterior`): right tibialis anterior
  - `BF` (`BicepsFemoris`): right biceps femoris
  - `ST` (`Semitendinosus`): right semitendinosus
  - `GM` (`GastrocnemuisMedialis`, upstream column spelling): right gastrocnemius medialis
  - `GL` (`GastrocnemiusLateralis`): right gastrocnemius lateralis
  - `SM` (`SoleusMedialis`): right soleus medialis
  - `SL` (`SoleusLateralis`): right soleus lateralis
  - `PL` (`PeroneusLongus`): right peroneus longus
  - `PB` (`PeroneusBrevis`): right peroneus brevis
- **Tasks and Event Provenance (`*_events.tsv` / `events.json`)**:
  - `task-mvc` (`605` runs): Five-stage 5-second maximum voluntary contractions (`mvc_stage_1` seated knee extension for `VL, RF, VM`; `mvc_stage_2` seated ankle dorsiflexion for `TA`; `mvc_stage_3` prone knee flexion for `BF, ST`; `mvc_stage_4` standing heel raises for `GM, GL`; `mvc_stage_5` seated resistance-band plantarflexion and eversion for `SM, SL, PL, PB`).
  - `task-levelwalking` (`600` runs), `task-stairascent` (`599` runs, 10 cm step height), `task-stairdescent` (`600` runs, 10 cm step height), `task-slopeascent` (`599` runs, 10.1° incline), `task-slopedescent` (`600` runs, 10.1° incline): `gait_cycle` events mark exact complete right-foot step cycles (right-foot heel-strike to next right-foot heel-strike) computed from `(StepXX.TargetFrame - TotalFrame[0]) / 100.0` in `RawData.mat`.
  - `task-sittostand` (`558` runs, 490 mm stool) and `task-standtosit` (`569` runs, 490 mm stool): `sit_to_stand_cycle` and `stand_to_sit_cycle` events mark movement start and end computed from `(Step01.TargetFrame - TotalFrame[0]) / 100.0` in `RawData.mat`.

## Ethics and Source Provenance

- **Ethics Approval** (`10.1038/s41597-025-05391-0`, Methods — Participants): "This study was approved by the Institutional Review Board (IRB No. KH2023-053) at Korea Advanced Institute of Science and Technology (KAIST) to conduct the study and publicly share the anonymized data. Written informed consent was obtained from all participants prior to their participation in the experiment."
- **Source Dataset (version-pinned)**: https://figshare.com/articles/dataset/27677016/1 (`10.6084/m9.figshare.27677016.v1`, `CC-BY-4.0`)
- **Companion Publication**: https://doi.org/10.1038/s41597-025-05391-0

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by `nemar-digest neural-report` (`NeuralReport`).

