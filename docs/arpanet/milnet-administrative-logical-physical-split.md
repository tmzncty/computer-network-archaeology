# MILNET: administrative establishment, logical partition and physical split (1983–1984)

**Status:** partially mined, 2027-01-02. Network ART-0261. This follows the [AUTODIN II/DDN program decision](autodin-ii-partial-ioc-ddn-decision.md) but examines an actual partition of the existing ARPANET, not the earlier program substitution.

## Identity and evidence

MILNET was the unclassified operational component of DDN, administered by DCA; the remaining ARPANET retained its experimental role. Neither was a clean-sheet installation. The scope here is the 1983–1984 migration, with a December 1985 operational-document snapshot; no complete site inventory, hardware revision list or traffic trace has been recovered.

- SRC-0322: DDN NIC, [DDN-NEWS 26](https://www.rfc-editor.org/rfc/museum/ddn-news/ddn-news.n26.1), issue dated 6 May 1983 (mail dated 10 May), official section I, numbered paragraphs 1–3 and Figure 1. Original archived plain text.
- SRC-0323: [UPI dispatch, 4 October 1983](https://www.upi.com/Archives/1983/10/04/The-Defense-Department-electronically-separated-its-nationwide-computer-network/8814434088000/). Contemporary press account citing a Pentagon spokesman.
- SRC-0324: Dennett, Feinler and Perillo (eds.), *ARPANET Information Brochure*, NIC 50003 / ADA164353, December 1985, prepared by DDN NIC for DARPA and DCA PMO. [DOI](https://doi.org/10.21236/ADA164353); [hosted OCR](https://www.scribd.com/document/767531850/ARPANET-Information-Brochure), section 2.1 pp. 3–4; pp. 8–9; section 5 pp. 25–26. OCR checked, original scan unavailable. [Columbia collection inventory](https://www.columbia.edu/cu/computinghistory/books/index.html), box 9(a), supplies a physical-copy lead.
- SRC-0321: [RFC 942](https://www.rfc-editor.org/rfc/rfc942.html), February 1985, printed p. 33, independently describes the division and transfer of most ARPANET capacity to MILNET.

## Recovered chronology

| Date | Evidence and locator | Confidence / limit |
| --- | --- | --- |
| 1983-04-04 | SRC-0322 §1: formal establishment and cessation of CSIF billing for designated DoD nodes and TACs | High for administrative and billing event; not a separate physical network yet. |
| 1983-09-08 and 09-15 | SRC-0323, last paragraph: two full-scale separation tests reported | Medium-high for contemporary reported tests; no test logs or results. |
| 1983-10-04 | SRC-0322 §1 planned software partition; SRC-0323 confirms reported execution on the day | High for logical partition; circuit work remained pending. |
| 1984 Q1 | SRC-0322 §1: planned completion of circuit reconfiguration; dependent on circuit-order lead times | High as a target only. |
| 1984-09 | SRC-0324 §2.1 p. 4: physical separation completed in September 1984 | Medium-high for month, based on near-contemporary official brochure OCR; not an exact day or site-level transfer history. |

The initial software phase used existing IMP facilities to separate host and terminal-access communities while the physical infrastructure was still shared. Network identifiers were planned as ARPANET 10 and MILNET 26; host tables required updating. The planned interconnection preserved mail and authorized additional services. Figure 1 distinguishes a two-backbone architecture from three user communities; it is a design schematic, not a verified installation map. The target for the TAC access-control system was 1 December 1983, not a demonstrated commissioning date. [SRC-0322, §§1–3.]

The brochure (§2.1) reports that each network had a separate backbone by the completed physical partition, with administratively restricted interconnection. Its later operational sections describe independent TAC user registration in the two networks (pp. 8–9) and differentiated host versus node change authority (§5, p. 25). These are documented administrative practices as of 1985, not evidence that every earlier practice had already been implemented in 1983.

## Lineage

- LIN-0210: pre-partition ARPANET splits-into MILNET (ART-0261); confirmed at network/institutional scope. The research ARPANET continued as the other branch. SRC-0322 and SRC-0323 distinguish the planned and reported logical split; SRC-0324 and SRC-0321 substantiate the later partition. This is separate from AUTODIN II replaced-by DDN (LIN-0208).
- The documents do not demonstrate that AUTODIN II equipment or software became MILNET, exact IMP hardware/software revisions used during partition, final site transfer dates, actual mailbox/gateway deployment counts, or an influence relationship with later VLANs. No edge is added for such analogies.

## Remaining work

Obtain original ADA164353 page scans, DDN-NEWS 27 and TCP-IP Digest vol. 2 no. 18 (archive index located, individual retrieval failed), the dated facility assignment list MILNET-ARPANET.LIST, circuit orders, and installation/acceptance records. Keep the May schedule distinct from actual completion. No source documents or binaries mirrored.
