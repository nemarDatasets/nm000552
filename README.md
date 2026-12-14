[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000552-blue)](https://doi.org/10.82901/nemar.nm000552)

# ExperimentalData (Matsumoto et al., fNIRS study)

**Descriptive Study Title:** *Distinct bilateral prefrontal activity patterns associated with the qualitative aspect of working memory characterized by individual sensory modality dominance* (Matsumoto, Sakurada, & Yamamoto, 2020, *PLOS ONE*, https://doi.org/10.1371/journal.pone.0238235).

Source: https://doi.org/10.6084/m9.figshare.12480314.v1 (Figshare v1, `CC-BY-4.0`). Authors as listed by the source record: Mayuko Matsumoto, Takeshi Sakurada, Shin-ichiroh Yamamoto.

Prefrontal fNIRS (Hitachi ETG-7100, 3x5 holder at Fpz) during a cognitive-motor dual task in 24 healthy adults; block-averaged z-score time courses per participant, channel and session pair.

This BIDS-NIRS conversion holds 48 recording(s) (`0.466667` header-measured hours) from 24 participant label(s). Dataset type: `derivative`.

## What the data are
- Two recordings per participant (`48` SNIRF files total): `run-1` = mean profile over sessions 1-2, `run-2` = mean profile over sessions 7-8 (`scans.tsv` column `upstream_sessions_averaged`).
- `350` frames per profile at `10.0 Hz` (`35.0 s` nominal window; `34.9 s` `RecordingDuration` from sample `0.0` to `34.9 s`). Channels `1-15` (`15` HbO + `15` HbR = `30` channels per file) as numbered in the paper's Table 1; HbO and HbR values are dimensionless z-scores (after multi-distance ICA in the upstream source).
- Each session had seven 15-s rest/task block pairs (paper, Procedure).

## Conversion and omitted files/signals
- **Converted**: `Prefrontal_Z_profile.mat` (`OxyZ_Profile`, `DeoxyZ_Profile`; frame x channel x session pair x participant) from `ExperimentalData.zip` (`doi:10.6084/m9.figshare.12480314.v1`), written as one SNIRF file per participant and session pair (`48` files). All numerical z-score arrays were copied unchanged from `Prefrontal_Z_profile.mat` without filtering, resampling, or rescaling, with a `10.0 Hz` time axis matching the sampling rate stated in the paper.
- **Omitted files**: `SearchingCost.mat` from `ExperimentalData.zip` (behavioral searching-cost arrays per trial, Tactile/Visual condition, and participant) is omitted because it contains behavioral trial outcomes rather than fNIRS time series.
- **Omitted signals**: Un-averaged continuous/raw light-intensity recordings and the `7` remaining channels of the 22-channel 3x5 Hitachi ETG-7100 holder removed by the original authors' multi-distance ICA are not present in the upstream Figshare v1 release.

## Not stated by the source (left n/a, NaN or nominal)
- Where the task onset falls within the 35-s profile (no events written).
- Optode positions per channel (`NaN`; the paper gives channel localisation probabilities, Table 1, not coordinates).
- Source/detector identity of each channel: nominal `S<k>_D<k>` pairs, one per retained recording channel.

## Reading the files
The SNIRF files open with `mne.io.read_raw_snirf` as `hbo`/`hbr` channels (numerical values are dimensionless z-scores, not molar concentrations).

## Ethics
Ethics statement, verbatim from `10.1371/journal.pone.0238235` (`PMC7449398`):

> This study was conducted in accordance with the Declaration of Helsinki and approved by the Institutional Review Board at Jichi Medical University.

## Citation and contact

Mayuko Matsumoto, Takeshi Sakurada, Shin-ichiroh Yamamoto (2020). "ExperimentalData (Matsumoto et al., fNIRS study)". Figshare Dataset (version 1). https://doi.org/10.6084/m9.figshare.12480314.v1. Companion paper: "Distinct bilateral prefrontal activity patterns associated with the qualitative aspect of working memory characterized by individual sensory modality dominance", *PLOS ONE*, https://doi.org/10.1371/journal.pone.0238235.

## Licence and ethics status (2026-12-14)

- Licence recorded for this deposit: `CC-BY-4.0` (matching the open licence stated by the Figshare v1 source record).
- Ethics approvals recorded in `dataset_description.json`: `This study was conducted in accordance with the Declaration of Helsinki and approved by the Institutional Review Board at Jichi Medical University.`

## At a glance

- 24 participant(s); 48 SNIRF recording(s); `0.466667` h; task(s): `dualtask`; device (sidecar): Hitachi; sampling `10.0 Hz` (`OxyZ_Profile`/`DeoxyZ_Profile` copied unchanged).
