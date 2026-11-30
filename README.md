# CJCA reproducibility package (version 1.0.0)

## Scope

This package accompanies the manuscript on joint contribution-bound calibration and workload-aware budget allocation (CJCA) for differentially private spatiotemporal traffic statistics.

It contains:
- the available Python/Go source snapshot and run scripts from the supplied V3/V3.2 project;
- the corrected primary-experiment result archive and its extracted aggregate CSV/JSON/log files;
- the V4.2 demand-weighted extension result archive and its extracted aggregate CSV/JSON/log files;
- selected textual evidence from the four-process localhost ledger prototype;
- source documentation and reproducibility notes.

The package does **not** contain the original UCI Porto `train.csv`, trajectory caches, or any private/raw trajectory data. Users must obtain the public dataset directly from UCI and follow its terms.

## Dataset

The UCI Taxi Service Trajectory dataset is available at:
https://archive.ics.uci.edu/dataset/339/taxi+service+trajectory+prediction+challenge+ecml+pkdd+2015

Dataset DOI: https://doi.org/10.24432/C55W25

The source project README records the expected SHA-256 of the full `train.csv` as:
`2891d03ea99ce0fc203daedd434848a1a8baa7a8fb6da10f8d7ff26559efff6d`

The source notes state that the original full data file was not included in the supplied source bundle. The README also flags unresolved details in exact preprocessing reproduction, including the timezone used to derive the hour, projection/grid origin/boundary rounding, quantile implementation, and the order of filtering relative to row-window selection. A matching retained-trajectory count alone does not establish exact reproduction of the reported cell-hour counts or MAE.

## Code and execution scope

The source snapshot contains the V3/V3.2 Python and Go code, scripts, tests, dependency specification, and documentation. See:
`source/ccpe_experiment_project/README.md`
`source/ccpe_experiment_project/REPRODUCIBILITY_GAPS.md`

The Go ledger is a custom four-process prototype running on one host through localhost. It uses a fixed leader and demonstration signing keys; it has no leader-election/view-change protocol and does not claim Byzantine fault tolerance. It is not Hyperledger Fabric or a production blockchain.

The worker-scaling experiment is single-host multiprocessing, not a multi-host cluster experiment.

## V4.2 extension: important reproducibility limitation

The V4.2 archive contains its manifest, run log, raw metric CSV files, split means, summaries, selected-alpha records, paired contrasts, and a control-reproduction check. These artifacts allow numerical inspection and consistency checks.

**The V4.2-specific sampling runner is not present in the supplied source project or in the V4.2 result archive.** Therefore, the V4.2 archived outputs cannot currently be independently regenerated end to end from this package. The manuscript must retain this limitation unless the missing runner is recovered, added, and tested.

The V4.2 extension retains the three radial tiers and frozen CJCA caps and changes within-tier sampling priorities; it does not implement a nine-stratum distance-demand partition or re-optimize the cap vector.

## Privacy and security boundaries

- The formal privacy unit is one complete trip under add/remove-one-trip adjacency, not a person with multiple trips.
- Public calibration data are used in the benchmark. Sensitive calibration data in deployment would require privacy accounting or a separate public calibration source.
- Seeded NumPy noise is for public-benchmark reproducibility only. A real release requires fresh, independent cryptographically secure noise.
- The four-process ledger is an audit prototype with fixed leader and demonstration keys, not a production consensus service.
- No raw Porto trajectories or trajectory caches are included.

## Package layout

- `source/ccpe_experiment_project/`: source code, scripts, tests, documentation, and data acquisition notes.
- `results/primary/`: corrected primary experiment archive and extracted results.
- `results/v4_2/`: V4.2 extension archive and extracted results.
- `results/ledger/`: selected text-based ledger audit artifacts.
- `metadata/CITATION.cff`: citation metadata.
- `metadata/zenodo_metadata_template.json`: deposit metadata template.
- `SHA256SUMS.txt`: integrity checksums for package files.

## Citation and public deposit status

The public GitHub repository is available at:
https://github.com/yaphe6/CCPE-CJCA-Reproducibility

The version-specific Zenodo DOI for v1.0.0 has **not yet been minted**. Do not cite or invent a DOI until Zenodo has processed and published the release. After publication, the actual DOI and record URL should be added to the manuscript.

## License

This is a mixed-license package:
- **MIT License:** the authors' original source-code files and executable scripts under `source/ccpe_experiment_project/`, only to the extent the authors hold the necessary rights.
- **CC BY 4.0:** the authors' original documentation and original experiment-result materials, only to the extent the authors hold the necessary rights.
- The UCI dataset, external dependencies, and other third-party materials are excluded and retain their own terms.

See `LICENSES.md` and the files in `LICENSES/`. In the Zenodo record, declare both licenses using the multiple-license option. Do not apply either license to excluded third-party materials.
