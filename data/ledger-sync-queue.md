# Ledger synchronization queue

This compact live queue tracks the structured-record frontier. Older inventories live in `data/batches/` and the archived queue.

## Current structured frontier

### Artifacts

Recent ranges include:

- `ART-0175..0213` — registries, Unix/Linux implementation layers, resolver/routing suites, NSS/net-tools and GNU Zebra→Quagga→FRRouting;
- `ART-0214..0224` — ifconfig/rtnetlink, proc/socket diagnostics, ss/TCP observability, Linux neighbour/ND and RPDB/ip rule;
- `ART-0225..0233` — legacy ioctl control, transitional Netlink/rtnetlink, iproute/rtmon/ip monitor, network namespaces and VRF/l3mdev;
- `ART-0234..0238` — Tahoe/Reno/NewReno/SACK and RFC 6675 loss-recovery branches;
- `ART-0239..0241` — Linux BIC→CUBIC implementation and CUBIC RFC standardization lineage;
- `ART-0242..0243` — mainline BBR and Google BBRv3 development branch;
- `ART-0244..0246` — TCP_INFO base observability plus pacing- and delivery-rate extensions;
- `ART-0247..0248` — dedicated Linux TCP metrics cache and `ip tcp_metrics` administration;
- `ART-0249` — initial Linux veth pair driver mainline implementation and stable-release boundary;
- `ART-0250` — iproute2 named/processless `ip netns` command family and first tagged-release boundary.

The 2026-09-08 BBN 1822/IMPSYS batch creates no new artifact and attaches evidence to existing `ART-0006`/`ART-0008`.

- `ART-0251..0256` — Janis, Brian, Jim, am241, VROOOM and the GoldED conversion package announcement.

- `ART-0257..0258` — AUTODIN II Western Union TCP specification and DTI INFE TCP implementation (flat ledger).

- `ART-0259..0260` — AUTODIN II network program and DDN replacement program (flat ledger).

- `ART-0261` — MILNET staged partition (flat ledger).

**Next unreserved artifact ID: `ART-0262`**, subject to merge-time verification.

### Sources

- `SRC-0166..0247` — prior registry/Unix/Linux/routing/operations/Netlink/iproute/netns/VRF evidence;
- `SRC-0248..0251` — Tahoe/Reno/NewReno/SACK recovery RFC evidence;
- `SRC-0252..0257` — Linux BIC/CUBIC source and commits plus RFC 8312/9438;
- `SRC-0258..0260` — mainline BBR merge/current source and Google BBRv3 branch source;
- `SRC-0261..0263` — early TCP_INFO snapshot and pacing/delivery-rate field additions;
- `SRC-0264..0268` — dedicated tcp_metrics cache, timestamp consolidation, Generic Netlink/userspace administration and ssthresh-cache policy;
- `SRC-0269..0270` — initial veth mainline commit and Linux v2.6.24 released source snapshot;
- `SRC-0271..0276` — September 2007 Linux network-namespace core series/status, key mainline anchors, separate clone/unshare path, and the Netlink safety boundary.
- `SRC-0277..0279` — RFC 270/271/331 evidence separating the January 1972 Report 1822 documentation correction from the IMPSYS 2513→2514 Host-up timing change and confirming a 2514 operational lower bound.
- `SRC-0280..0285` — June veth proposal/review, July v2.1 patch and v3/v4 covers, and August subsystem-acceptance reply.
- `SRC-0286..0288` — PID-selected netns administration, named/processless `ip netns` introduction, and v2.6.39→v3.0.0 tagged-release boundary.

The kernel, RFC, veth and userspace ranges above are incorporated together. The userspace ID migration in PR #21 resolved the earlier RFC collision; its commit-qualified historical mappings remain in `data/batches/2026-09-05-iproute2-ip-netns-first-tagged-release.md` and are not current ID aliases.

- `SRC-0289..0294` — already reserved in the flat source ledger by the hollow-core fibre integration; `SRC-0295..0297` — IEN 183, IEN 191 and RFC 878, flat-ledger evidence.

- `SRC-0298` — BBN Report 4473 vol. I (ADA092065), parent-report OCR evidence; page images still pending.

- `SRC-0299..0313` — Prypiat LAN map, reporting, correspondence, encoding tables and follow-up leads. Structured sources 0299, 0300, 0301, 0303 and 0304. Other entries remain in the flat ledger.

- `SRC-0314..0317` — AUTODIN II TCP scan, IEN 152 policy, IEN 98 implementation status, GAO termination protest (flat ledger).

- `SRC-0318..0321` — Walker 1982 proceedings, DSB 1985 report, 1982 DSB report catalog lead and RFC 942 (flat ledger).

- `SRC-0322..0324` — DDN Newsletter 26, UPI same-day dispatch, and NIC 50003 brochure (flat ledger).

**Next unreserved source ID: `SRC-0325`**, subject to merge-time union verification.

### Lineages

- `LIN-0125..0187` — prior registry, Unix/Linux implementation, routing-suite, operations, neighbour/RPDB/ZAPI and Netlink/iproute/netns/VRF lineages;
- `LIN-0188..0191` — Tahoe→Reno→NewReno plus SACK-based recovery and explicit NewReno/SACK coexistence;
- `LIN-0192..0194` — BIC→CUBIC implementation succession and CUBIC implementation-vs-RFC standards clock;
- `LIN-0195` — mainline BBR → Google BBRv3 development-branch relationship with explicit mainline negative claim;
- `LIN-0196..0197` — TCP_INFO append-style pacing and delivery-rate observability evolution;
- `LIN-0198..0200` — route-metrics→dedicated tcp_metrics split, `ip tcp_metrics` operational exposure, and TCP_INFO/tcp_metrics state-plane distinction.

The 2026-09-08 BBN 1822/IMPSYS batch creates no lineage edge because co-publication, cross-reference and chronology do not establish causal/descent lineage.

- `LIN-0201..0202` — IEN 183 extract provenance and explicit RFC 878 design rationale, flat-ledger edges.

- `LIN-0203` — Janis UUCP mail and online access coexist in the 1997 drawing.

- `LIN-0204..0207` — early TCP ancestry and three Western Union document revision edges (flat ledger).

- `LIN-0208..0209` — AUTODIN II program replacement and DDN architectural ancestry (flat ledger).

- `LIN-0210` — pre-partition ARPANET split into MILNET and continuing research ARPANET (flat ledger).

**Next unreserved lineage ID: `LIN-0211`**, subject to merge-time verification.

## Persistent task authority

Use `docs/methodology/root-hunting-master-worklist.md`. New work must be added there when discovered; chat reminders are not the task database.

## Latest batch manifests

- `data/batches/2026-08-29-linux-operations-roots.md`
- `data/batches/2026-08-29-netlink-iproute-netns-vrf.md`
- `data/batches/2026-08-29-tcp-recovery-congestion-observability.md`
- `data/batches/2026-09-01-veth-upstream-provenance.md`
- `data/batches/2026-09-05-linux-netns-core-merge-series.md`
- `data/batches/2026-09-05-iproute2-ip-netns-first-tagged-release.md`
- `data/batches/2026-09-08-bbn-1822-impsys-2514-timeout-distinction.md`

## Current narrative frontier

Latest additions:

- `docs/tcp/tcp-tahoe-reno-newreno-sack-recovery.md`
- `docs/tcp/linux-bic-cubic-implementation-genealogy.md`
- `docs/tcp/cubic-paper-linux-rfc-standardization.md`
- `docs/tcp/bbr-generations-pacing-observability.md`
- `docs/tcp/linux-tcp-info-field-genealogy.md`
- `docs/tcp/tcp-metrics-cache-ip-tcp-metrics.md`
- `docs/routing/linux-veth-upstream-provenance.md`
- `docs/routing/linux-network-namespace-core-merge-series.md`
- `docs/routing/iproute2-ip-netns-first-tagged-release.md`
- `docs/arpanet/bbn-1822-impsys-2514-timeout-distinction.md`

- [Janis in Prypiat](../docs/operations/prypiat-janis-olmi.md) and the [equipment inventory](prypiat-janis-1997-12-31.csv).

## Flat-ledger merge checklist

Before changing the three flat CSV ledgers:

1. fetch complete latest CSV blobs;
2. verify actual highest IDs and concurrent additions;
3. validate queued JSON records against schemas;
4. preserve reserved gaps;
5. append/promote without altering existing rows;
6. validate CSV quoting and column counts;
7. verify every structured ID is discoverable from flat ledgers;
8. synchronize human-readable indexes;
9. archive completed queue state before clearing it.

This queue is archival hygiene, not a second master database.
