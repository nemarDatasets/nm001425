[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001425-blue)](https://doi.org/10.82901/nemar.nm001425)

# Data from: A mosaic of whole-body representations on the human precentral gyrus

## What this dataset is

This BIDS `ieeg` derivative dataset contains intracortical neural recordings (`20 ms` binned threshold crossings and sorted single-unit features at `50 Hz`) from six BrainGate2 pilot clinical trial (NCT00912041) participants (`sub-T5`, `sub-T11`, `sub-T12`, `sub-T15`, `sub-T16`, `sub-T17`) performing an instructed-delay attempted whole-body movement mosaic task (face, head, upper limbs, lower limbs, speech/vocal tract), released on Dryad alongside Deo et al. (2026, *Nature*, doi:10.1038/s41586-026-10653-x). Note that participants C1 and C2 from the companion paper are hosted separately on DABI and are not part of this Dryad release.

## Source and license

- **Upstream source**: https://datadryad.org/dataset/doi:10.5061/dryad.mpg4f4rg5 (`doi:10.5061/dryad.mpg4f4rg5`, version `5`)
- **License**: `CC0-1.0`
- **Companion publication**: Deo, D., Okorokova, E., Pritchard, A., et al. (2026). *A mosaic of whole-body representations on the human precentral gyrus*. Nature, doi:10.1038/s41586-026-10653-x (preprint: doi:10.1101/2024.09.14.613041).

## Converted vs. omitted upstream files

- **Converted**: All 7 `.mat` files in the Dryad release (`T5.mat`, `T11.mat`, `T12.mat`, `T12_control.mat`, `T15.mat`, `T16.mat`, `T17.mat`) were converted into 7 `50 Hz` `IEEE_FLOAT_32` BrainVision `ieeg` recordings across 6 participants (totaling **7.7416 hours**), with instructed movement cue events in `*_events.tsv`.
- **Omitted**: The original `.mat` containers, derived block-mean-subtracted matrix `tx_blkMeanSub`, and `T12_control` video `opticalFlow` features (sampled at a different video frame rate) were omitted.

## Contents

- **Participants**: `6` (`sub-T5`, `sub-T11`, `sub-T12`, `sub-T15`, `sub-T16`, `sub-T17`; `age` and `sex` set to `n/a` in `participants.tsv`).
- **Sessions & recordings**: `7` sessions (`2` for `sub-T12`, `1` each for the other 5 participants), totaling **7.7416 hours** at `50 Hz`.

## Ethics

> This pilot clinical trial was approved under an Investigational Device Exemption (IDE) by the US Food and Drug Administration (FDA; Investigational Device Exemption #G090003). Permission was also granted by the Stanford University Institutional Review Board (IRB; protocol #20804), the Mass General Brigham IRB (protocol #2009P000505), the University of California, Davis IRB (protocol #1843264), the Emory University IRB (protocol #00003070) and the Providence VA Healthcare IRB.

Source: Deo et al. (2026), *Nature*, doi:10.1038/s41586-026-10653-x.
