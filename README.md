# PFSA Week 2 – File Metadata Examination

## Project overview
A training exercise in Computer and Cyber Forensics focused on comparing a supplied file inventory with an activity log and documenting evidence-based observations.

## Work included
- Metadata comparison of eight inventory records and eight activity records.
- Record matching using `file_inventory.record_id = activity.file_record`.
- Evidence observations with exact row references and confidence.
- Timestamp and file-size pattern analysis.
- Independent recheck of F1/A1.
- Examination notes and limitations.

## Files
- `analysis/metadata_comparison.csv` – readable metadata comparison summary.
- `analysis/Evidence_Observations.csv` – corrected evidence observations.
- `report/examination_notes.pdf` – examination notes.

## Key findings
- Eight inventory records were matched to eight activity records.
- F1–F4 are associated with `analyst-A`; F5–F8 are associated with `service-B`.
- Each activity timestamp is one minute later than its paired inventory timestamp.
- File sizes increase by 17 bytes between successive records.

## Limitations
The supplied dataset does not establish original report contents, account-user identities, or whether a recorded save action changed file contents.

## Note
This repository is a learning portfolio artifact. Do not publish original case files, personal identifiers, or restricted training materials unless the training provider permits public sharing.
