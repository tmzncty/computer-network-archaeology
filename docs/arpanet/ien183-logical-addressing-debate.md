# IEN 183: logical addressing at the IMP, and the 1981 debate

**Research status:** started; primary textual editions reviewed 2026-12-19. Proposal and later specification, not verified deployment. All page numbers below are printed page numbers.

## Identity and date concordance

- SRC-0295: Eric C. Rosen (BBN), [*Logical Addressing*, IEN 183](https://ftp.belnet.be/pub/ietf-ftp/rfc/ien/ien183.html), May 1981, cover and p. 1. The introduction identifies the note as an adapted excerpt from BBN Report 4473, *ARPANET Routing Algorithm Improvement*, vol. 1.
- SRC-0296: C. Sunshine, D. Cohen and J. Postel (ISI), [*Comments on Rosen's Memos*, IEN 191](https://ftp.nic.ad.jp/rfc/ien/ien191.html), July 1981, pp. 2–3, heading IEN 183.
- SRC-0297: Andrew G. Malis (BBN), [RFC 878](https://www.rfc-editor.org/rfc/rfc878.txt), December 1983, §2 p. 3 and reference [2] p. 42. Its bibliography dates the underlying report to August 1980, pp. 55–107. That is not the date of the IEN cover. The full report has not been examined; the IEN is not necessarily a verbatim copy of those pages. Text editions checked; scan retrieval unsuccessful.

## Claim-level excavation

| Claim | Primary locator | Certainty and boundary |
| --- | --- | --- |
| IEN 183 recommends choosing the physical endpoint at the originating switch for virtual circuits, fixing the choice during connection establishment. | SRC-0295 §2.2 pp. 10–11 | High, proposal; not TCP connection setup. |
| A small recent-name cache would hold references into the primary mapping table, rather than duplicate the mappings. | SRC-0295 §3 pp. 21–23 | High, proposed; size and search method undecided. |
| Administrative permission and current usability are separate: NCC controls authorization; host LAD declarations and reachability govern effectiveness. | SRC-0295 §5 pp. 30–32 | High, proposal; not cryptographic authentication. |
| Two update designs are evaluated: SPF-like flooding of state versus source-local negative feedback and later probing. The latter is recommended, to avoid requiring immediate consensus and constrain table size. | SRC-0295 §5 pp. 34–48, §6 p. 49 | High, design choice; neither is shown installed. |
| The ISI response accepts the feedback idea as worth exploring but disputes whether translation belongs in switches, host network software, or a separate service. It notes existing host-table functionality and host software modification costs. | SRC-0296 pp. 2–3 | High, documented disagreement; not a rejection of all naming mechanisms. |
| RFC 878 explicitly cites IEN 183 as rationale. It retains administrative authorization, host declaration (NDM) and deactivation on host-down; a legacy 1822 host gets its first assigned name activated on its initial NOP. | SRC-0297 §2 p. 3, §2.2.1 pp. 8–10 | High, specified behavior; not observed rollout. |
| The later specification distinguishes first reachable, minimum-delay and rotating local selection, not a global load-balancing algorithm. | SRC-0297 §2.2.2 pp. 12–13 | High, specification; no performance measurement. |

## Lineage and disagreement

- LIN-0201: IEN 183 `derived-from` BBN Report 4473 vol. 1 — confirmed/documentary; IEN 183 p. 1 explicitly identifies its origin. The parent report pages and exact edits remain unverified.
- LIN-0202: IEN 183 `influenced` RFC 878 logical-addressing design rationale — confirmed/documentary, RFC 878 §2 p. 3, §4 reference [2]; compare the authorization/effectiveness distinction above. Scope is the explicitly acknowledged design rationale, not source-code ancestry or the full internal update algorithm.
- IEN 191 directly critiques IEN 183; preserve this as a documented debate, not a formal revision or a claim that the criticism caused RFC 878. The earlier work cited by the ISI authors is a follow-up lead, not proof of Rosen's borrowing.

## Boundaries and follow-up

The 1981 proposal does not establish an operational logical-address database, particular IMP hardware/software build, or a deployment date. The 1983 specification cannot establish that either complete internal update design or cache was implemented. No lineage to DNS, IP anycast, or later identifier/locator protocols is asserted. See [1822L/C/30 evidence](1822l-rfc851-c30-logical-addressing.md) for the separate hardware constraint and [1980 routing outage](rfc789-1980-routing-outage.md) for the separate operational evidence. Retrieve Report 4473 vol. 1 pp. 55–107, C/30 IMP code and NCC/NOC rollout or mapping-table records; compare IEN 191 references [7]–[9] before making wider naming-history claims.


**2026-12-22 follow-up:** the parent report has now been identified as ADA092065 and selected passages recovered in hosted OCR. See [BBN 4473 parent-report study](bbn4473-parent-logical-addressing.md) for the dual-network scope, specific concluding paragraph absent in the accessible IEN text, and NCC table-maintenance proposal. Statements above about unavailable parent text describe the 2026-12-19 research state; scan verification is still outstanding.
