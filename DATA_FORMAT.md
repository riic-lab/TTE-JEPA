# Prepared-grid input contract
The CLI reads normalized hourly grids. The `joint`, `debug10`, and `mono` profiles use the same format with different supplied directories. Preprocessing statistics and clinical current-state labels are prepared upstream.
## Schema directory
The [TTE-JEPA feature inventory in MetaICU](https://github.com/riic-lab/MetaICU/blob/a5efadc3c911e99e36377582b62cbc2c912b78b7/src/metaicu/common/grid/data/tte_jepa_features.csv) defines the final concept list. MetaICU's `icarefm_table_s3_features.csv` preserves the original ICareFM reference inventory; use the TTE-JEPA inventory when reproducing these inputs.
- `feature_schema.json`: ordered mapping of feature definitions, including `physical_columns`, `reconstruction_type`, and continuous `presence_mask_column` where applicable.
- `tte_targets.json`: ordered `targets` list of dynamic column names.
MetaICU publishes the matching [feature schema](https://github.com/riic-lab/MetaICU/blob/a5efadc3c911e99e36377582b62cbc2c912b78b7/src/metaicu/common/grid/data/feature_schema.json), [categorical encoding](https://github.com/riic-lab/MetaICU/blob/a5efadc3c911e99e36377582b62cbc2c912b78b7/src/metaicu/common/grid/data/categorical_encoding.csv) and [TTE target list](https://github.com/riic-lab/MetaICU/blob/a5efadc3c911e99e36377582b62cbc2c912b78b7/src/metaicu/common/grid/data/tte_targets.json). Use the sidecars written by the same build as the supplied grid cache; the cache hashes below identify their exact versions. The loader derives column roles from those sidecars, including the separate `adm_origin` and `adm_urgency` features.
## Cache directory
Each split contains three files:
```text
cache/
├── train/
│   ├── grid.safetensors
│   ├── admissions.parquet
│   └── manifest.json
├── val/                  # same files
└── test/                 # same files
```
The manifest declares `complete: true`, its `source.split`, and SHA-256 hashes `source.feature_schema_sha256` and `source.tte_targets_sha256` matching the supplied schema files. The manifest identifies the data during resume. The reader checks schema hashes; it does not recompute content hashes for the full grid files.

| Tensor     | Shape | Dtype   | Meaning                                                     |
| ---------- | ----- | ------- | ----------------------------------------------------------- |
| static     | [N,S] | float32 | One static vector per admission                             |
| x_dyn      | [R,C] | float32 | Concatenated hourly model inputs                            |
| m_dyn      | [R,M] | bool    | Continuous observation then categorical presence indicators |
| z_targets  | [R,K] | float32 | Standardized targets, NaN when not genuinely observed       |
| eep_states | [R,7] | int8    | Current clinical states: -1 unknown, 0 negative, 1 positive |
| starts     | [N]   | int64   | Admission start offsets in hourly arrays                    |
| lengths    | [N]   | int64   | Positive hourly lengths                                     |
`admissions.parquet` provides unique `admissionid` values in the same order as `starts`; identifiers must be consistent and non-overlapping across splits. EEP state column order is circulatory failure, respiratory failure, kidney failure, liver failure, hyperglycemia, sepsis, decompensation. The final decompensation state identifies death versus live discharge. The reader maps these source columns to heads by task name, not YAML order.
## Transformations
Per-admission reads slice hourly arrays to `[T,C]`, `[T,M]`, `[T,K]`, and `[T,7]`. EEP state -1 becomes float32 NaN for label calculation; model input values are not reimputed or renormalized. Pretraining builds histories through the largest sampled anchor and pads batches to `[B,T,C]`; anchors and future windows are padded to `[B,A]` and `[B,A,48,C]`. Labels are float32 and validity is boolean. Invalid label cells contain finite zero placeholders.
No source rows are silently removed. Admissions too short for the configured minimum context plus one future hour are excluded from that phase and counted in stdout. Missing clinical outcomes are masked, not converted to negative labels. The debug10 profile expects its own prepared dataset and does not select ten admissions from another input implicitly.
