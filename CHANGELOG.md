# Changelog

All notable changes to sage-plus-waters are recorded here. Versions follow semantic versioning.

## [Unreleased]

### Added

- `WatersRawDataset::raw_points(function, scan) -> Result<RawPoints>`: one scan's points in
  storage order (stored mass, calibrated m/z, intensity, 12-byte point flags), for callers that
  apply their own lock-mass correction. `WatersRawDataset` and `RawPoints` are now documented.

- Fork of OpenReadout v0.5.0 (`f529b57`): `openreadout-waters` as `sage-plus-waters`, with the
  parts of `openreadout-core` it uses vendored as `sage_plus_waters::openreadout_core`.
