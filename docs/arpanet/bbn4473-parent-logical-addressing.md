# BBN Report 4473 vol. I: recovering the 1980 parent of IEN 183

**Research status:** started; checked 2026-12-22 against a hosted OCR transcription of the original report and a textual IEN edition. Not a scan-verified diplomatic transcription.

## Bibliographic identity and access

SRC-0298: E. C. Rosen et al., *ARPANET Routing Algorithm Improvements*, Volume I, BBN Report 4473, August 1980; defense accession ADA092065, ARPA Order 3491. The cover and report documentation page in the [hosted OCR](https://www.academia.edu/97878381/ARPANET_Routing_Algorithm_Improvements_Volume_1) identify the report and chapter 2 (printed pp. 55–107). DOI reported by the host: [10.21236/ADA092065](https://doi.org/10.21236/ADA092065). The [Internet Archive DTIC item](https://archive.org/details/DTIC_ADA092065) is independently identified in [John Gilmore's 2019-02-13 Internet-history list message](https://elists.isoc.org/pipermail/internet-history/2019-February/004934.html), an access lead rather than technical evidence. DOI, DTIC and Internet Archive retrieval did not yield readable page images during this pass. No scan or checksum is claimed; no document copied into git.

## New evidence

All report locators use printed pagination, not PDF offsets. Confidence concerns the documentary statements, not implementation; the noisy OCR lowers confidence in exact typography.

| Claim | Primary locator | Certainty / limit |
| --- | --- | --- |
| Chapter 2 was framed as a design applicable to both ARPANET and AUTODIN II, not solely a proposal for 1822L. | SRC-0298 abstract, introduction (p. vi), §2.7 p. 106 | High for stated scope; no adoption claim. |
| The parent chapter closes by deferring detailed modifications to AUTODIN II's SIP and ARPANET's 1822 until implementation is considered. The corresponding IEN text ends after the port-selection discussion. | SRC-0298 §2.7 p. 106; SRC-0295 [IEN 183 text](https://ftp.nic.ad.jp/rfc/ien/ien183.html) §7 p. 54, references p. 55 | High for the difference between accessible texts; scan concordance pending. |
| The shared mapping-table design was motivated in part by simpler node reload and reduced site-specific state. | SRC-0298 §2.6 pp. 101–102; compare IEN 183 §6 | High, proposed operational benefit; not measured repair time. |
| The report proposes sequencing incremental NCC add/delete commands and periodically reporting the last completed sequence number. | SRC-0298 §2.6 p. 102 | High, proposal; no actual NCC command log recovered. |
| Its storage estimate is two or three 16-bit words per mapping entry, with a proposed 16-bit logical identifier and an 8-bit node identifier. | SRC-0298 §2.6 p. 103 | Medium-high (OCR numeric fields); not an implemented C/30 memory layout or total table size. |

## Lineage and negative claims

- Existing LIN-0201 (IEN 183 `derived-from` BBN Report 4473 vol. I): confirmed documentary relationship; the parent text now provides an additional witness. The matching ending and omitted closing paragraph support adaptation, not a verbatim reprint. No duplicate edge.
- Existing LIN-0202 (IEN 183 `influenced` RFC 878): unchanged; the earlier report's dual-network remit adds context, not a new independent proof of protocol descent.
- Candidate cross-network design applicability: high certainty at proposal level (Report 4473 p. 106). Do not encode AUTODIN II SIP as a descendant of 1822 or 1822L, nor claim that either network deployed the 1980 scheme.

See [IEN 183 / IEN 191 debate](ien183-logical-addressing-debate.md) and [1822L/C/30 constraint](1822l-rfc851-c30-logical-addressing.md). Next: verify report scans, recover the cited Western Union SIP specification (Report 4473 ch. 5 references [7], Technical Note 78-07.2, October 1978), and locate IMP software and actual NOC/NCC rollout evidence. The SIP reference is a bibliographic lead only.
