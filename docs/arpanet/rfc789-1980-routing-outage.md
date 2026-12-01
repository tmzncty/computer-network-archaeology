# 1980 ARPANET routing outage: control-plane resource exhaustion

Primary source: Eric C. Rosen (BBN), [RFC 789, Vulnerabilities of Network Control Protocols: An Example](https://www.rfc-editor.org/rfc/rfc789.html), 1981; incident 1980-10-27. Page references are printed page numbers. This is a participant's postmortem, not the original dumps.

| Claim | Locator | Confidence and boundary |
|---|---|---|
| Network-wide service disruption on 1980-10-27; dial-up TIP access remained possible at sampled sites, but inter-IMP communication failed. | pp. 1–3 | High, reported observation; not every physical circuit failed. |
| Routing advertisements used six-bit cyclic sequence numbers and advertised neighboring IMPs and delay. | pp. 4–7 | High, deployed algorithm description; exact IMPSYS build unknown. |
| Dumps showed persistent competing updates attributed to IMP 50; IMP 29 also had hardware trouble. | pp. 8–10 | High for reported observations; exact faulty component unknown. |
| Corruption of stored sequence information before packet reconstruction was the proposed explanation. | pp. 10–12 | Medium-high, diagnosis rather than direct observation of each corruption. |
| NCC restored service with a patch excluding IMP 50 updates; remote control depended on the impaired network. | p. 9, p. 14 | High, reported intervention; no patch listing or per-site rollout log. |
| Existing hardware parity checking was disabled because of false alarms and halts requiring local intervention. | p. 12 | High for reported practice; not proof of every hardware revision's configuration. |
| C30 error correction and remote-recoverable loader/dumper behavior were described prospectively. | p. 12 | High as stated design intent; deployment not established. |
| A comparison-rule change and resource alarms were proposed. | pp. 13–14 | High as proposals; no evidence here of released implementation. |

## Interpretation and candidate relationships

The failure crossed hardware, routing state, shared CPU/buffer resources and management reachability. Packet checksums did not guarantee integrity of the internal state used to regenerate packets.

- Incident → prompted proposed routing comparison change: high, explicit pp. 12–13; not a released-version succession edge.
- Incident → prompted proposed resource alarm/recovery mechanism: high, pp. 13–14; not proof of implementation.
- C30 → proposed hardware reliability improvement over then-current IMP hardware: high for stated intent, unresolved for installed succession.
- No direct influence edge to OSPF, IS-IS or later serial-number arithmetic standards is established.

## Source leads

RFC 789 p. 15 cites J. M. McQuillan, I. Richer and E. C. Rosen, *The New Routing Algorithm for the ARPANET*, IEEE Transactions on Communications, May 1980; and E. C. Rosen, *The Updating Protocol of ARPANET's New Routing Algorithm*, Computer Networks, February 1980. Retrieve these papers, C30 hardware documentation, and NCC patch/release records before promoting candidate relationships. Source ledger candidate: RFC 789, BBN, 1981, primary operational report, canonical URL above. No structured IDs reserved in this batch.
