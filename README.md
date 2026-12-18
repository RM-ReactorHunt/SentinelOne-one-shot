# One Shot

**Behavior-Based Detection Rules — SentinelOne STAR Custom Rules & Power Query for Hunting**

A community research library maintained by [RM-ReactorHunt](https://github.com/RM-ReactorHunt). Original development: NeverOff Technology Threat Detection Engineering Division.

![SentinelOne STAR Custom Rules — S1QL Detection Engineering & Threat Hunting](star-custom-rules-s1ql.webp)

## Browse

Browse the catalog at https://rm-reactorhunt.github.io/SentinelOne-one-shot/. Search by entry ID, name, description, query, category, severity, and source-provided MITRE ATT&CK technique. Open any entry to copy its S1QL query or download its JSON. The Power Query chapter contains analyst-driven, on-demand searches for AI SIEM / Singularity Data Lake rather than active STAR rules.

## Current release — v1.1.0 (18 December 2026)

| Research chapter | Entries |
| --- | ---: |
| Exploit & Payload | 316 |
| Web Browsing | 25 |
| Application Control | 30 |
| Network Monitoring | 24 |
| User Behavior | 38 |
| Power Query for Hunting | 106 |
| **Total** | **539** |

Batch 01 retains 433 distinct STAR rule IDs and 431 exact distinct original query strings; repeated queries are retained for traceability. The original source marks 354 High, 57 Medium, and 22 Low. The 316 Exploit & Payload entries carry source-provided ATT&CK mappings (123 distinct technique or sub-technique IDs across the batch); missing mappings were not fabricated.

The site publishes selected catalog fields from the supplied Batch 01 workbook, not the full workbook, operational action policy, private introduction, staff credentials, or scope notes. Source ID, name, description, query, severity, category, mapping and source row are retained. Line breaks outside quoted strings are replaced with spaces where safe; entries that cannot safely be normalized retain original formatting. The QH chapter preserves supplied hunting hypotheses, categories and query text, separates the two examples in QH-09, and flags QH-04–QH-08 for syntax review. No severity or ATT&CK mapping is inferred for hunting entries.

## What’s new

- Added 106 on-demand hunting queries for baselining, anomaly discovery, incident scoping and detection validation.
- Added Maintenance with dated release history and Exclusion with illustrative S1QL filters and AI-agent tuning guidance.
- Corrected the title/description of UB-W03 and UB-W04 without changing their detection logic.
- Simplified the detail view and added white NeverOff Technology footer branding.

## Safety and validation

This is an independent community contribution, not an official SentinelOne publication or product endorsement. Source severity and technique mappings are research metadata and are not proof of a threat. The initial release is statically extracted and not independently validated in a live SentinelOne tenant. Review every query for supported syntax, data field availability, behavior, false positives, performance, and tenant compatibility. Start with alert-only pilots at an authorized narrow scope; never enable automatic remediation solely because an entry is High. Refer to the site methodology.

The project does not grant a blanket license to third-party material. No open-source license has been selected; consult the maintainer before redistribution beyond what the rights holder authorizes.

## Local preview

From this folder run `python3 -m http.server 8080` and open http://localhost:8080. The site is self-contained and has no external runtime dependencies. You can also open index.html directly. 

## GitHub Pages deployment

Create the repository as `RM-ReactorHunt/SentinelOne-one-shot`, upload the contents of this directory preserving paths, and select **Settings → Pages → Deploy from a branch → main → /(root)**. Save and wait for the Pages deployment. All files in a public repository are visible. Do not commit the source workbook.

## Contributing

Report a rule by stable ID. Include a reproducible sanitized event, expected result, query compatibility evidence and false-positive considerations. Never include credentials, client telemetry, production exceptions or confidential incident details. Contributions and licensing require maintainer review.
