# Dataset package

Fully synthetic Middle East banking-style records for the Microsoft Fabric capstone. Generated with a fixed seed by `scripts/generate_dataset.py`; no real bank or customer data is included.

## Contents

- `source/`: 33 mixed-format source files, including 16 quarterly transaction extracts for 2022–2025 and 17 customer, account, card, merchant, loan, servicing, risk, and reference files.
- `consolidated/transactions_2022_2025_consolidated_raw.csv`: one raw four-year transaction CSV of about 1 GiB. It intentionally retains nulls, duplicates, conflicting transaction IDs, invalid dates, and unsupported currency codes so learners can clean it in Fabric.
- `manifest.csv`: relative path, format, byte size, row count, and SHA-256 for each source file and the consolidated CSV.
- `generation_summary.json`: dataset year range, byte size, source row totals, and intentional duplicate/conflict counts.
- `data_dictionary.md`: entity grains, fields, and defect rules.

Upload `source/` and the manifest/summary files to the Landing Lakehouse. Keep the consolidated CSV local for size checks; the pipeline and notebook consolidate the separate source extracts in Fabric.

Recreate the full dataset with `python scripts/generate_dataset.py --output dataset`. PyArrow is required for Parquet support. A smaller 32 MiB exercise is available with `--small --output dataset-small`.
