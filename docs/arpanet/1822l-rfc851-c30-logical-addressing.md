# 1822L logical addressing and the C/30 boundary

## Identity and scope
Andrew G. Malis (BBN), [RFC 851](https://datatracker.ietf.org/doc/html/rfc851), April 1983, explicitly supersedes [RFC 802](https://datatracker.ietf.org/doc/html/rfc802). [RFC 878](https://www.rfc-editor.org/rfc/rfc878.html), December 1983, explicitly obsoletes both. This is a host-access specification genealogy, not an IMP software release chronology.

## Evidence package

| Claim | Printed locator | Certainty / limitation |
|---|---|---|
| 1822L is described as the successor to the access protocol in BBN 1822 §§3.3–3.4; IMP translation permits coexistence with old hosts. | RFC 851 p. 1, §1; pp. 4–5, §2 | High for specification; no observed interoperability test. |
| Implementation is restricted to C/30 because Honeywell and Pluribus lack memory for the additional code and tables. | RFC 851 p. 1 | High for stated engineering constraint; exact RAM and board revisions unknown. |
| The author reports ARPANET as exclusively C/30 at the time, while distinguishing mixed-IMP networks. | RFC 851 p. 1 | Medium-high contemporary deployment report, not a site inventory or replacement chronology. |
| Physical 1822 addresses use 8 host bits and 16 IMP bits; 1822L uses a 16-bit identifier, with leading 00 distinguishing physical addresses (6 host bits, 8 IMP bits). | RFC 851 §2.1, figs. 1–3, pp. 6–8 | High specification; not an IP address format. |
| RFC 802 describes directly addressable host numbers 0–59; RFC 851 describes 0–63, reserving 57–63 for seven internal fake hosts at the time. | RFC 802 §2.1 p. 8; RFC 851 §2.1 pp. 7–8 | High document-level difference; no evidence of additional physical connectors. |
| Administrator authorizes names at particular ports; NOC distributes database changes; hosts declare names via NDM and receive authorization results. | RFC 851 §2.2 pp. 9–10 | High specified control procedure; no surviving operational database established. |
| RFC 851 separates short blocking into RFC 852, adds selection/error policies, revises uncontrolled service, adds RFNM guidance and name-server messages. | RFC 851 pp. 2–3 | High explicit revision summary; no release date inferred. |

## Candidate lineage (not allocated formal IDs)
- RFC 851 revision-of RFC 802: high, explicit obsolescence and change list, pp. 2–3.
- RFC 878 revision-of RFC 851 and RFC 802: high, explicit cover metadata.
- 1822L successor-of 1822 host access: high as design relationship, RFC 851 §1; coexistence is explicitly preserved.
- C/30 supports planned 1822L implementation: high as specification constraint, not verified installation.
- No edge from 1980 outage to 1822L or from 1822L to DNS, IP mobility or modern anycast: no direct influence evidence here.

## Integration and next evidence
Cross-link docs/arpanet/rfc789-1980-routing-outage.md (C30 design intent) and docs/arpanet/rfc660-1974-imp-host-interface-changes.md (uncontrolled service). Candidate source ledger entries: RFC 802, 851, 878; candidate artifact: 1822L host access protocol; candidate lineage entries above. No formal IDs allocated pending ledger reconciliation. Retrieve IEN 183 / BBN Report 4473 (cited by RFC 851 §2), C/30 inventory and software release records to distinguish installed hardware from enabled logical addressing. The RFC 851 report does not establish that the C/30 fault-recovery features proposed in RFC 789 were deployed.

Reviewed 2026-12-05; started, primary specification verified.
