# Private listing ledger

Use a private table, sheet or file that persists between runs. Keep one row per sellable item or bundle. A useful schema follows.

| Field | What to keep |
| --- | --- |
| id | Stable local ID allocated once, e.g. L-001 |
| source | Folder/provider plus stable file IDs, or content hashes for uploads when available |
| identity | Item type, distinctive pattern, label, size and bundle members |
| pack | Latest copy, price, currency, ordered photos and reason for price |
| status | needs-details, ready, processing, published, or verify |
| evidence | Outstanding question, confirmation, URL or submission time |
| updated | Last change and source of seller corrections |

Before allocating an ID, match source IDs and then visually compare plausible matches. Renames, re-exports and added label photos can all belong to an existing row. A similar-looking second item may be separate; ask when identity is ambiguous. With only filenames, record that matching is provisional. Import known listings before the first repeat scan.

Persist each row as its pack is produced. Run one writer at a time; when storage has revision checks, re-read and merge on conflict. For a local file, replace the file atomically. If state is missing unexpectedly or saving fails, report the gap and stop actions with side effects.

Keep unresolved items under needs-details. Apply the seller's answer to the same ID. Reuse an existing ready pack. If submission may already have occurred, set verify and reconcile seller confirmation or the wardrobe entry before any retry. Processing stays processing until fresh evidence shows it is live. Mark published only with evidence. Scanning the same unchanged input again should produce zero new rows.
