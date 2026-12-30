# AUTODIN II TCP: Western Union revision 3 and the early-TCP branch

**Status:** partially mined, 2026-12-26. Specification, participant test report and policy clocks are separate. This extends [BBN 4473's dual-network design scope](bbn4473-parent-logical-addressing.md).

## Primary evidence

- SRC-0314: Western Union, *Computer Program Development Specification: Transmission Control Program (TCP)*, ADA081756, CDRL B006, control DIN II-F-622-13B06-1124. [National Security Archive scan](https://nsarchive.gwu.edu/sites/default/files/documents/5793287/National-Security-Archive-Western-Union.pdf). Printed page locators below; PDF page numbers are one-based. Cover and selected pages visually checked; the scan itself warns of poor reproduction. No copy in git.
- SRC-0315: [IEN 152](https://ftp.nic.ad.jp/rfc/ien/ien152.html), 1 July 1980, reproducing two signed DoD memoranda.
- SRC-0316: [IEN 98](https://ftp.belnet.be/pub/ietf-ftp/rfc/ien/ien98.html), 3 May 1979, implementation status reports by participants.
- SRC-0317: [GAO B-206979](https://www.gao.gov/products/b-206979), 22 April 1982, contract protest decision.

## Specification and field-level distinction

| Claim | Locator | Confidence / boundary |
| --- | --- | --- |
| Base issue 1979-03-05; revisions 1, 2 and 3 dated 1979-07-04, 1979-08-03 and 1980-02-08. | SRC-0314 PDF pp. 6–9, cover and change lists | High, formal document revisions. Not numbered TCP wire protocol versions. |
| SIP is the mandatory SCM access boundary; higher protocols may be community-specific, whereas CCU/TAC users require compatible SIP/TCP/THP. | SRC-0314 §1.1 pp. 2–3 (PDF pp. 11–12) | High, specification. |
| Sequence values wrap from 2,147,483,647 to zero. | SRC-0314 p. 9 (PDF p. 18), revision 1 footer | High, 31-bit numeric space, not necessarily field width; contrast RFC 793 §3.3 p. 24 (modulo 2^32). |
| Figure E-2 illustrates 128-bit BSL, 232-bit TCP header and data, with ADCCP framing outside the numbered fields; certain network components omit TCP checksum use. | SRC-0314 p. E-4 (PDF p. 162) | High for depicted format; not a capture or exhaustive interface specification. |
| References include SRI TCP and THP specifications dated 1976-07-15, plus an AUTODIN II SIP Transportable Specification. | SRC-0314 §1.2 p. 4 (PDF p. 13) | High, citation; exact SRI edition contents and SIP document not recovered. |

## Implementation and policy clocks

SRC-0316 pp. 8–10: DTI's INFE report identifies TCP v3, DEC PDP-11/70 and /45, modified UNIX V6 with IPC, 9.6K 16-bit instruction words, 4K fixed buffer/table words and 100 table words per connection (user-process buffers separate). Extensive testing was confined to identical implementations. The reported single-connection maximum through the DTI H516 IMP was 60 kbit/s; it is not an AUTODIN II backbone rate. The v4 change awaited government direction. Confidence high for participant report, no independent installation record. DTI manual lead: Healy and Buford, *Transmission Control Protocol and Pseudo Segment Interface Protocol Program Maintenance Manual*, 78020.C-INFE.3, 1978-12-18, 207 pp.

SRC-0315, 23 December 1978 memorandum: DoD explicitly identifies AUTODIN II's early-TCP ancestry and its unsuitability for internetwork operation, directs TCP/IP v4-based standards and requests transition cost analysis. The 3 April 1980 memorandum ratifies standards but schedules AUTODIN II implementation after IOC. High confidence for mandate; no upgrade execution or IOC date proved. SRC-0317 records the termination protest and GAO's characterization of DCA's internal technology comparison, not a technical verdict or precise migration date.

## Lineage

- LIN-0204: AUTODIN II TCP derived-from early TCP, confirmed by SRC-0315; exact parent version and source-code descent unresolved.
- LIN-0205–0207: revisions 1→base, 2→1, 3→2 of Western Union document, confirmed by SRC-0314 cover/change lists. The DTI v3 implementation must not be equated with Western Union document revision 3.
- No edge asserting AUTODIN II TCP directly became RFC 793, that SIP descends from 1822L, or that a TCP/IP upgrade was deployed. RFC 793 [§3.3](https://www.rfc-editor.org/rfc/rfc793.html#section-3.3) is a comparison anchor only.
- SRI 1976 reports are direct citations, not yet a verified exact-parent relationship.

## Next evidence

Recover the SRI reports, original 1978 SIP TN 78-07.2 and later SIP transportable specification, DTI maintenance manual and site acceptance/traffic records. Also pursue [THP revision 2 / ADA081757](https://ntrl.ntis.gov/NTRL/dashboard/searchResults/titleDetail/ADA081757.xhtml) (catalog only). No software or original SIP scan recovered.

For the later partial acceptance and cancellation boundary, see [AUTODIN II partial IOC and the DDN decision](autodin-ii-partial-ioc-ddn-decision.md). Program acceptance does not identify the installed TCP revision or prove the mandated upgrade.
