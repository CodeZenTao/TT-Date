# Anonymized TTE Message-Plan Dataset

Public, **anonymized** derivative of an engineering TTE message-planning spreadsheet.
Intended for research reproducibility (e.g., CDMDeep scheduling experiments).

Repository: https://github.com/CodeZenTao/TT-Date

## ID scheme

All IDs are **dense ranks** within each table: sorted unique values are remapped to
`PREFIX_0000`, `PREFIX_0001`, … (no gaps, no original ordinals). Rows are sorted by `vl_id`.

## What this is / is not

- **Is:** traffic class, periods/bandwidth, frame lengths, abstract ES/SW/VL/SVC IDs, and a coarse abstract topology for the released subset.
- **Is not:** a flight-certified avionics dump; device names, IPs, vendors, organizations, product identifiers, or original VLID/device ordinals are **not** included.

## Files (public release pack)

| File | Content |
|------|---------|
| `flows_tt_subset100_anon.csv` | 100 TT VLs (period-stratified sample) |
| `nodes_subset100_anon.csv` | End-systems / switches appearing in the subset |
| `edges_subset100_anon.csv` | Undirected abstract links for the subset |
| `summary_stats.json` | Aggregate statistics |
| `README.md` | This note |

Full proprietary planning sheets and full-network flow dumps are **not** released.

## Suggested citation

> Anonymized TTE message-plan dataset (public derivative; identifying fields removed):
> https://github.com/CodeZenTao/TT-Date/tree/main/public_tte_plan_anon

## License

CC BY 4.0 (anonymized derived tables only).
