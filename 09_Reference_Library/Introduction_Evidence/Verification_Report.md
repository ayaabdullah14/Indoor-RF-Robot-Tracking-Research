# Research verification report

Indoor RF Robot Tracking System

## Coverage

Annotated **11 available PDFs** with **59 native PDF highlights** across **41 pages**. P04 is an ITU-R recommendation. P11 is an ISO/IEC standard with restricted full text. The annotation classification totals are **18 Essential Evidence** and **41 Supporting Context**. The blueprint distinguishes published findings and methods from proposed project requirements and validation decisions.

| Source | Type used in this package | Source PDF pages | Highlights |
|---|---|---:|---:|
| P01 Huang et al. | Mobile-robot positioning review | 28 | 21 |
| P02 Zafari et al. | Indoor localization survey | 32 | 4 |
| P03 Gezici et al. | UWB theory and technical tutorial | 17 | 5 |
| P04 ITU-R | Indoor propagation recommendation | 33 | 4 |
| P05 Yu and Guo | Detector analysis and simulations | 13 | 3 |
| P06 Khoshrangbaf et al. | Comparative mobile-robot experiment | 15 | 7 |
| P07 Zhou et al. | Single-anchor UWB and odometry experiment | 11 | 3 |
| P08 Sartayeva et al. | Layered indoor positioning survey | 61 | 2 |
| P09 Deshmukh et al. | Mobile robotics review and evaluation metrics | 41 | 3 |
| P10 Van Haute et al. | RF localization benchmarking platform and experiments | 8 | 3 |
| P11 ISO/IEC | Restricted standards record | — | 0 |
| P12 Rocamora et al. | CSI fingerprinting survey | 12 | 4 |

## Checks completed

- Read the available files and matched each passage to its source text and PDF page. For tables, checked the named row, method, metric, and footnote. The evidence IDs are unique across the library.
- Reopened each annotated PDF and checked the `/Highlight` subtype, coordinates, color, Arabic comment, topic, and evidence ID. Checked all **271** source pages for unchanged PDF page counts, page boxes, rotation, content streams, and preservation of existing annotation references. The copies use incremental PDF updates. Each copy retains its original PDF bytes before the appended annotations.
- Compared the annotated and original renderings on all **41** marked pages. The expected highlight colors were present at all verified coordinates. No visible source changes were detected outside the annotation regions at the checked render resolution. Inspected the marked page previews, including the enlarged P01 passages and dense tables.
- Matched the original PDFs against the SHA-256 values recorded in `Research_Inventory.csv`. Preserved the project manuscripts, P01 pilot Markdown and JSON, and research inventory. The revised annotations are keyed by ID and location in the new evidence matrix.
- Checked the blueprint’s **28** proposed ideas, its eight synthesis themes, and the reading plan against the annotation IDs. The source type and caveats accompany any quantitative finding. Page links target the annotated file and PDF page. The visible ID and page remain usable if a local PDF reader opens the file at the cover.
- Rendered the guide and blueprint through Microsoft Word and checked the bilingual layout and pagination. Reopened the workbook and verified the evidence, blueprint links, synthesis, and source tables.

## P01 revised passages

| PDF page | Read or inspect | Evidence |
|---|---|---|
| 1 | Indoor duties, positioning as a prerequisite for navigation, indoor GNSS limits | P01-E001, P01-E002 |
| 2 | Communication infrastructure reused for positioning, RF measurements, and design criteria | P01-E004, P01-E021, P01-E011 |
| 5 | Table 1 row [31] with inputs, filter, paired RMSE, and the table footnote. The setup details needed to transfer the result are outside this review | P01-E008 |
| 11–13 | Fig. 3 panels a–d for measurement geometries, RSSI and CSI context, TOA with Eq. (4), both sides of the TDOA passage and receiver clock requirement, and the AOA passage with Eq. (6) | P01-E003, P01-E013–P01-E017, P01-E005, P01-E009 |
| 12–15 | Multipath and NLOS, Wi-Fi RSSI fluctuation, and UWB cost and deployment trade-offs | P01-E006, P01-E020, P01-E018 |
| 16 | Table 2 with its note on selected examples and approximate cost | P01-E019 |

## Version and citation checks

- **P01** gives a screening window of 2019–2021 in the abstract and 2019–2022 in §1. §3.2 mentions 29 and 31 data-fusion papers under differently phrased counts. The blueprint avoids using either count as a firm denominator. In §2.2.1, the printed TDOA Eq. (5) is dimensionally inconsistent with the given variable descriptions. Use the geometric idea and clock assumptions for the introduction. The Bluetooth paragraph names Mankotia et al. while reference [143] lists Parhi. Trace the primary source before using that comparison. [Publisher copy](https://www.mdpi.com/2218-6581/12/2/47)
- **P02** is the accepted manuscript. The matrix uses its PDF pages and manuscript folios. The published bibliographic reference has journal pages 2568–2599. **P03** has “for Future Sensor Networks” on a repository cover and “of Future Sensor Networks” on the printed article. The citation uses the article title as printed. **P04** uses the official recommendation identifier ITU-R P.1238-13. Its measurements and fitted coefficients depend on the conditions listed in the recommendation. [P02 repository](https://spiral.imperial.ac.uk/entities/publication/87314c83-2cc3-4ca5-9f58-5fcf8f9bb342) · [P03 DOI](https://doi.org/10.1109/MSP.2005.1458289) · [P04 official record](https://www.itu.int/rec/R-REC-P.1238-13-202509-I/en)
- **P05** is in the January 2009 issue, with initial publication in 2008. Its reported detection results concern probability of detection and false alarm under modeled conditions. Cite detection as a classification result. [IEEE DOI](https://doi.org/10.1109/TVT.2008.924975)
- **P06** gives **28.9 cm mean Euclidean position error** for its moving-robot UWB setup in §6 and Fig. 9b, PDF page 11. Contributions on PDF page 2 and the conclusion on page 13 give 29.9 cm with different wording. The reported percentages elsewhere also disagree with one another or use different reference values. The blueprint follows §6 and Fig. 9b, including 3.401 m for BLE and 6.087 m for Wi-Fi, and omits the percentages. The systems used different infrastructure and estimators. **P07** uses RMSE, one UWB anchor, odometry, encoders, and a different experimental setup. Its article number 7510111 is a publication identifier. Cite the two experiments independently. [P06 publisher](https://www.mdpi.com/1424-8220/25/7/2209) · [P07 DOI](https://doi.org/10.1109/TIM.2024.3481589)
- **P08** is a journal pre-proof with a cover. In the marked sections the manuscript folio is one less than the PDF page. **P10** is an institutional journal-layout copy with press marks and printed pages 126–133. **P12** is a public author manuscript with a placeholder DOI and 2015 template copyright line. Use the Wiley publication date of 2020, IET journal pagination 407–419, and DOI `10.1049/iet-spr.2020.0028`. The manuscript page locations are kept for local annotation navigation. [P08 DOI](https://doi.org/10.1016/j.comnet.2023.110042) · [P10 Ghent University copy](https://biblio.ugent.be/publication/7180262/file/7180266.pdf) · [P12 publisher](https://doi.org/10.1049/iet-spr.2020.0028)

## Restricted full text

**P11 — ISO/IEC 18305:2016.** The official catalogue identifies the 2016 first edition and its scope. Access the full text via the publisher or an institutional subscription. This package draws no evidence items or detailed evaluation requirements from that standard. [IEC Webstore](https://webstore.iec.ch/en/publication/26165) · [ISO catalogue](https://www.iso.org/standard/62090.html)

## Unresolved project questions

- The evidence supports discussing position estimation, exposure to NLOS, measurement-to-display timing, and the value of testing on shared points and trajectories. The project's RF technology, anchor placement, positioning method, update rate, target error, and acceptable latency require design and local validation.
- Direction inferred from successive position estimates describes displacement direction. Validating robot body heading would require additional measurements or assumptions. The available evidence also leaves browser latency and reliability in the target building to be measured.
- A theoretical ranging bound, a simulated detector result, and a measured robot position error support different claims. The papers establish deployment-specific trade-offs. A shared test in the intended building would address the project’s comparison question. Any broader novelty or coverage claim would require a wider review.
