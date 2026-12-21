[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001545-blue)](https://doi.org/10.82901/nemar.nm001545)

# Resting-State EEG Dataset for Depression and Healthy Controls

This BIDS dataset was converted from the Zenodo record https://doi.org/10.5281/zenodo.16788548 (version 5). It contains 25 of the 94 MATLAB files in that record's source archive.

Source DOI/URL: https://doi.org/10.5281/zenodo.16788548
License: CC-BY-4.0
Participants: 25 subjects (sub-01 to sub-25), one recording each
EEG recordings: 25 BrainVision recordings, 23 EEG channels each
Sampling rate: 200 Hz
Total duration: 2.41 hours (1,735,200 samples at 200 Hz)

## Sampling rate

The source record reports a 200 Hz acquisition rate and a 70 Hz upper filter cutoff. Version 1.0.1 of this dataset listed 70 Hz as the sampling rate, which also gave a duration of 6.8857 hours. Version 1.0.2 corrects this. Every BrainVision header sets `SamplingInterval=5000` microseconds (200 Hz), and every `*_eeg.json` sidecar sets `SamplingFrequency` to 200.0. The 70 Hz value is the upper filter cutoff, not the sampling rate. `SoftwareFilters` remains "n/a" because no software filter was applied in this conversion. No resampling was applied: the sample counts match the source array lengths.

Duration: each recording's `.eeg` size in bytes divided by 92 (23 channels x 4 bytes per sample) gives its sample count. The counts range from 64,800 to 82,800 samples, which is 324 to 414 seconds at 200 Hz (5.4 to 6.9 minutes). The source record describes 5-minute EO and EC resting-state recordings, so the converted recordings are each longer than 5 minutes.

## Group composition of the 25 recordings

The source archive `EEG_Dataset.rar` holds 94 MATLAB files: eyes-open (EO) and eyes-closed (EC) recordings from 22 participants with depression and 25 healthy controls. This dataset converts 25 of those 94 files and omits the other 69.

The 25 recordings include both groups. Matching sample counts against the source arrays: at least one recording matches a healthy-control EO file, at least one matches a healthy-control EC file, and at least one matches a depression EC file. Each of those lengths occurs in only one source file. The other 22 recordings have sample counts shared by several source files across both groups and both conditions, so their group and condition cannot be determined from the data. The exact number of depression and control recordings in this subset is therefore not established.

`participants.tsv` lists participant IDs only. No group column, per-recording group label, or EO/EC label is included in this conversion.

## Conversion

The source MATLAB arrays (23 channels by samples) were converted to BrainVision with pybv 0.8.1. Data are stored as IEEE_FLOAT_32, multiplexed, with a channel resolution of 0.1 µV. The `.eeg` data files are git-annex content; in a clone without annex content they appear as pointers.

## Events

There are no `*_events.tsv` files. Each `.vmrk` file contains a header and no marker entries. The recordings are continuous resting-state signals, and no events are annotated.

## Ethics

The experimental protocol was approved by the Health Sciences University Scientific Research Ethics Committee (Decision File Number: 2022-366).

## Derivatives

`derivatives/neuralreport/` is an automated QC report that was generated before the sampling-rate correction. Its `summary.json` and `report.html` still state 6.8857 hours. The values in this README (2.41 hours at 200 Hz) supersede them.

## File Layout

```
README                          this file
CHANGES                         version history
LICENSE                         CC-BY-4.0 license text
dataset_description.json        BIDS dataset metadata
participants.tsv                participant IDs (participant_id column)
participants.json               description of the participants.tsv column
.bidsignore                     paths excluded from BIDS validation (.nemar/)
.gitattributes                  git-annex rules for large files
.gitignore                      ignores .nemar/
.github/workflows/              CI workflows: bids-validation.yml, pr-merge.yml, version-check.yml
.nemar/metadata.json            NEMAR platform metadata
derivatives/neuralreport/       automated QC report: README.md, dataset_description.json, report.html, summary.json
sub-01 ... sub-25/eeg/          one recording per subject, six files each:
    sub-XX_task-restingstate_run-XX_eeg.eeg          BrainVision data (git-annex content)
    sub-XX_task-restingstate_run-XX_eeg.vhdr         BrainVision header
    sub-XX_task-restingstate_run-XX_eeg.vmrk         BrainVision marker file (no markers)
    sub-XX_task-restingstate_run-XX_eeg.json         EEG sidecar
    sub-XX_task-restingstate_run-XX_channels.tsv     channel table
    sub-XX_task-restingstate_run-XX_channels.json    channel column descriptions
```
