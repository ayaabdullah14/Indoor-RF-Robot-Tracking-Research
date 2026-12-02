# Repository update verification

[Research index](Research_Index.md) · [Core inventory](Research_Inventory.csv) · [PDF provenance](../02_Research_Papers/PDFs/README.md)

## Reading levels update

- The [Level 1 guide](../01_Learning_and_Fundamentals/Foundational_Reading.md) assigns selected portions of the three original repository PDFs. Section, figure, equation, and table locators were checked against those files. P01 covers geometry and fusion, P02 covers radio and architecture choices, and P09 covers benchmarks and changing conditions. P02 page numbers follow the accepted manuscript.
- The [member workspaces](../08_Team_Workspace/README.md) each link to all three Level 1 excerpts and the seven existing Level 2 papers. Nine notes and all 21 experimental analyses are pending. The four experimental guides, all paper PDFs, and the historical research and academic files are unchanged. Updated relative links and heading targets were checked.
- The [weekly plan](../08_Team_Workspace/Reading_Plan.md#time-budget) estimates 10½–14½ hours per person, with a second-week option for unfinished analyses and synthesis. The estimate assumes targeted reading and a first analysis. Lab setup and optional resource reading are outside that estimate. The [Level 3 guide](Supporting_Research.md) explains when and why to use each supporting item.

## Numbered layout verification

The notes in this section describe the previous layout update.

- All 15 approved papers retain their DOI and identifiers, including the P06, P07 and P10 aliases. Eleven have an unchanged repository PDF. C2, R1, R3 and E2 use external full text. The TyrLoc PDF was confirmed through the indexed copy. A direct automated request did not resolve.
- The [introduction evidence package](Introduction_Evidence/README.md) contains 32 unchanged historical files. The 77 local Word link targets resolve within it. All 19 inventory PDF checksums match.
- The README leads directly to each member page, its seven assigned paper records, its weekly schedule, and 21 individual analyses marked pending. Local Markdown paths and heading links were checked.

## Earlier library update

The sections below record the source checks made before the numbered reorganization.

### Source basis and scope

- The engineering synthesis supplied for the update was available under its exact filename. The reading plan with the requested `(2)` suffix was not present in the supplied files or the checked locations. The available `Practical_RF_Robot_Tracking_Reading_Plan_AR.md` matched the copy in Downloads and contained the same approved 15 papers, including E2 Biswas and Veloso. The English library uses that plan and the supplied synthesis. The source documents were not added as duplicate Arabic documentation.
- Working baseline for preservation is `ad600205fd68214377806991f34fc96f155aa360`. The legacy research PDFs, marked copies, extracted data, analyses, guides, writing blueprint, workbook and earlier verification record retained their original paths in that update. The root README and inventory were updated.
- The new engineering records are desk review and design proposals. The schedule starts with pending student work, and the radio and validation experiments remain planned.

### Coverage and preservation

| Check | Result |
|---|---|
| Approved readings | 15 linked core records in the 3+4+4+4 allocation, with 21 tracked member-paper assignments. |
| Canonical publication records | 24 rows for 12 historic entries and 12 additional core works. The 15 core records include the P06 → C3, P07 → T3 and P10 → E3 aliases. DOI values are unique after case and whitespace normalization. Existing inventory fields were carried forward. |
| Original source PDFs | Eight unmodified new PDFs checked for valid PDF structure, accessible pages, first-page DOI and SHA-256. C3, T3 and E3 reference their preserved originals. C2, R1, R3 and E2 have external full-text links. |
| Engineering material | Thirteen linked knowledge sections, a 15-paper comparison, problem–cause–solution matrix, decision procedure, provisional system model and the six proposed validation experiments. |
| Code and data | Nine practical resource records with reviewed links, scope, dependencies, limitations and inspection status. No replay, rebuild or field test is marked complete. |
| Internal navigation | Checked 386 relative links and Markdown anchors across 24 files. Verified 19 PDF checksums against the inventory. |

### Access and interpretation notes

- Publisher and DOI redirects can be restricted by automated clients. The core records pair official identifiers with publisher, author or institutional full-text routes. T1's Hindawi download returned HTTP 403 in the update environment; the repository copy retains the Hindawi copyright and Creative Commons Attribution notice and was retrieved from the indexed mirror. The E4 author-hosted version of record was checked against the publisher's DOI and CC BY-NC notice. See [PDF provenance](../02_Research_Papers/PDFs/README.md).
- Direct HTTP checks received 2xx/3xx for 62 of 84 distinct URLs in the initial pass. Some DOI redirects, journal pages, and institutional hosts reject automated clients or time out. Bibliographic corroboration and available full-text alternatives were checked separately. The official Analog Devices driver page is linked in place of the legacy driver wiki endpoint. The author-hosted TyrLoc PDF was available through publication search; the direct scripted check timed out. The RWTH indoor demo and AGILOX data record were also confirmed through publication search, with code or paper alternatives recorded where available.
- E3 reuses the P10 original and provides an institutional full-text link. The continued operation of EVARILOS services and raw-data hosting was not established. C2's external ETH record and arXiv manuscript are linked; the use/redistribution terms of a public repository copy were not established.
- GROF Table 3 labels the 0.087 m value as RMSE, while adjacent prose describes it as a mean error. C3 reports two moving UWB values, and the library cites the 0.289 m value from §6 and Fig. 9(b). The records keep the published discrepancies visible.
- P11 is still restricted as documented in the [earlier verification report](Introduction_Evidence/Verification_Report.md). Several papers lack a verified public author code/data release. The practical resource records identify which data paths and source files were inspected.

## Remaining team work

Fill in member-specific reading and evidence status, link analyses from the template, capture or replay a controlled RF trace, and set acceptance criteria before held-out evaluation. Review conflicting and nonreproduced claims before using them as graduation-project requirements. The final architecture and technology remain open decisions.
