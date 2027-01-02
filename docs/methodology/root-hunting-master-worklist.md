# Root-Hunting Master Worklist

This file is the persistent execution list for the repository's **寻根活动 / root-hunting** work. It exists so research does not depend on a chat reminder.

Status vocabulary:

- `[x]` completed to narrative + evidence-bearing structured-record level;
- `[~]` started/substantial, but an explicitly named primary-source/provenance gap remains;
- `[ ]` queued.

## 2026-08-29 Linux operations pass — completed

- [x] `ifconfig` / network-device ioctls → rtnetlink → `ip addr` / `ip link`.
- [x] `/proc/net/tcp` and `/proc/net/tcp6` → `tcp_diag` / `inet_diag` / `sock_diag`.
- [x] `ss -ti` as an operational window into RTO, RTT, MSS, cwnd, ssthresh, PMTU and congestion-control state.
- [x] ARP + IPv6 Neighbor Discovery/NUD → Linux neighbour object → `ip neigh`, with explicit negative lineage: ND is not “ARPv6”.
- [x] classic destination-only routing → Linux RPDB / multiple FIB tables → `ip rule`.
- [x] GNU Zebra/Quagga/FRR ZAPI versions 0–6, field-level revision matrix.

## Kernel/user-space interface archaeology

- [x] BSD PF_ROUTE versus Linux rtnetlink as parallel kernel-routing control families.
- [x] net-tools role migration into iproute2.
- [x] BPF → libpcap → tcpdump.
- [x] `/etc/services`, `/etc/protocols`, netdb, inetd.
- [x] `/etc/hosts`, resolver, NSS, `getaddrinfo`.
- [x] exact major Linux network-device ioctl families used by historical `ifconfig`-style administration, plus the 2.1.68 compatibility bridge translating legacy route ioctls into rtnetlink/FIB operations.
- [x] earliest currently recovered Linux Netlink/rtnetlink design provenance: 2.1.15 character-device + `nlmsghdr` transitional source, 2.1.68 socket/object-model patch, and participant retrospective in RFC 3549.
- [~] first iproute/iproute2 releases and command-syntax diffs. **Confirmed:** Kuznetsov authorship/development lower bound in the 1996 era, Linux 2.2 stable-generation association, object grammar, and surviving INR mirror snapshots from 1999 onward. **Still missing:** proof of the exact first public tarball and exact project-name transition to `iproute2`.
- [x] `ip monitor` / `rtmon` / asynchronous rtnetlink notification lineage, including early `RTMGRP_*` multicast groups and binary event-log replay.
- [x] network namespaces and VRF: CLONE_NEWNET broad stack isolation versus VRF/l3mdev L3 domains; pre-4.8 per-VRF iif/oif rules → Linux 4.8 generic l3mdev FIB rule; explicit composition with RPDB/multiple tables.
- [ ] recover pre-2.1.15 SKIPLINK/Netlink source and exact first AF_NETLINK socket-family merge commit.
- [ ] recover the exact first public iproute/iproute2 source distribution and earliest command-reference document.
- [ ] `ip monitor` event-loss/resync semantics and routing-daemon snapshot+watch patterns from primary implementation sources.
- [~] network namespace merge series, veth merge provenance, and `ip netns` first-release archaeology.
  - **Completed — veth:** exact initial mainline commit `e314dbdc1c0dc6a548ecf0afce28ecfd538ff568`, initial pair/namespace intent, and first stable mainline presence in Linux 2.6.24; the bounded [public proposal/revision/acceptance slice](../routing/linux-veth-upstream-provenance.md) distinguishes June 6 proposal/review, July v2.1 patch and v3/v4 cover reports, August 8 local / August 9 UTC subsystem statement, and the preserved commit's separate author/committer dates (`SRC-0280..0285`, `SRC-0269`).
  - **Completed — kernel core:** the [September 2007 00/16 series plus 17/16 safety follow-up](../routing/linux-network-namespace-core-merge-series.md), contemporary partial/core-merge status, exact mainline anchors `5f256becd868bf63b70da8f2769033d6734670e9` (basic infrastructure), `ce286d327341295f58d89864d746a524287cfdf9` (device movement), and separate `9dd776b6d7b0b85966b6ddd03e2b2aae59012ab1` (CLONE_NEWNET clone/unshare).
  - **Completed — userspace:** the earlier 2008 PID-selected `ip link ... netns PID` interface; exact named/processless `ip netns` introduction commit `0dc34c7713bb7055378fe5cbc720d63d0db572a1` (2011-07-13); and the [first tagged release/source snapshot boundary](../routing/iproute2-ip-netns-first-tagged-release.md) at iproute2 v3.0.0, with v2.6.39 as the immediately preceding tag lacking `ip/ipnetns.c`.
  - **Still missing:** complete intermediate veth subpatches and earliest-prototype/first-deployment evidence; specific OpenVZ descent and Linus first-parent integration are not established. The kernel study still lacks a full numbered-patch Torvalds-tree SHA concordance; trace later protocol-family completion only where needed for operational claims. The stronger iproute2 first-public-distribution claim still needs a contemporary v3.0.0 announcement or original distribution artifact. These completed slices do not establish full-stack maturity or first deployment.
- [~] VRF device initial merge, netdev discussion, l3mdev abstraction/rule chronology and deployment evidence. **Completed:** [exact chronology](../routing/linux-vrf-l3mdev-mainline-chronology.md) now pins the 2015-02-04 public RFC, July device-model patch, initial mainline VRF commit `193125dbd8eb292d88feb201f030889b488b0a02` with v4.2→v4.3 tag boundary, explicit l3mdev generalization commit `1b69c6d0ae90b7f1a4f61d5c8209d5cb7a55f849` with v4.3→v4.4 boundary, and `FRA_L3MDEV`/automatic-rule commits `96c63fa7393d0a346acfe5a91e0c7d4c7782641b` + `1aa6c4f6b8cd84b8b36ebf43c6861ca87eab4da0` with v4.7→v4.8 boundary. Cumulus Linux 3.0 provides a June 2016 vendor-shipping lower bound. **Still missing:** the older out-of-tree VRF patch's exact identity/ancestry and the first named customer/site production deployment; vendor availability must not be rewritten as first real deployment.

## TCP implementation/observability archaeology

- [x] RFC 793 → RFC 9293 base-standard continuity.
- [x] Nagle versus Jacobson congestion work kept as different branches.
- [x] Window Scale/Timestamps and SACK option branches.
- [x] `/proc/net/tcp` → diag interfaces → `ss`.
- [x] `ss -i/-t -i` observable metrics map.
- [~] Tahoe / Reno / NewReno / SACK recovery version-by-version. **Completed:** RFC-level recovery genealogy and explicit NewReno-vs-SACK parallel-branch model. **Still missing:** period 4.3BSD Tahoe/Reno source distributions and function-level source diff.
- [x] BIC → CUBIC Linux implementation genealogy, including Linux v2.6.13 BIC source, the CUBIC 2.0 replacement/rework commit, the 2006 default switch, and later CUBIC 2.3/HyStart evolution.
- [x] CUBIC RFC standardization versus Linux code history: implementation/deployment clock is explicitly separated from RFC 8312 Experimental and RFC 9438 Standards Track document history.
- [~] BBR generations and pacing observability. **Completed:** 2016 mainline BBR merge/model, current mainline source, Google BBRv3 branch identity, pacing/delivery-rate observability linkage and explicit negative claim that current mainline is not simply “BBRv3”. **Still missing:** exact BBRv2→v3 branch/commit chronology and deployment timeline.
- [~] `tcp_info` struct field/version genealogy by Linux release. **Completed:** Linux 2.4-era provenance bound, v2.6.12 early struct snapshot, 2014 pacing fields, 2016 delivery-rate/app-limited fields. **Still missing:** exact pre-git introduction patch and exhaustive every-field release matrix.
- [x] TCP metrics cache and `ip tcp_metrics` history. **Recovered:** the exact v2.3.14→v2.3.15 source boundary for dynamic TCP-learned per-destination route/cache writeback and reuse (`tcp_update_metrics()` + `tcp_init_metrics()`), while preserving the negative boundary that v2.3.14 already had FIB-seeded route RTT; the 2012 dedicated cache and timestamp migration; Generic Netlink administration; iproute2 v3.7.0 as the first tagged release carrying `ip tcp_metrics`; and the 2019 ssthresh-cache policy change. The 2012 commit explicitly describes the storage migration out of route metrics, but this does not establish causality with IPv4 route-cache removal.
- [ ] packet captures paired with `ss -ti` output and RFC-variable concordance.
- [ ] recover Tahoe and Reno BSD source snapshots and build a loss-recovery code diff.
- [ ] trace NewReno implementation adoption in BSD/Linux before and after the RFC lineage.
- [ ] map Linux SACK scoreboard/recovery generations through RFC 3517, RFC 6675, PRR and RACK.
- [ ] reconstruct BBRv1→v2→v3 branch history from commit/patch-series evidence and preserve mainline-versus-Google-branch state per date.
- [ ] machine-generate a complete `struct tcp_info` field-addition table from kernel history, including field, units, commit, release and `ss` rendering.
- [x] trace TCP destination metrics before the 2012 dedicated cache split and recover the first `ip tcp_metrics` userspace release. **Closed:** Linux 2.3.15 (released 1999-08-25) is the exact recovered adjacent-version boundary introducing the dynamic per-dst TCP feedback loop; iproute2 v3.7.0 (2012-12-11) is the first tagged userspace release carrying the command. Neither boundary is rewritten as first private prototype or first production deployment.

## Neighbour/address-resolution archaeology

- [x] ARP and Proxy ARP.
- [x] IPv6 ND/NUD distinction from ARP.
- [x] Linux unified neighbour object and `ip neigh`.
- [ ] NUD state transitions mapped to Linux neighbour timer/code paths.
- [ ] IPv4 ARP cache state handling versus IPv6 NUD state handling in shared neighbour core.
- [ ] gratuitous ARP / unsolicited NA operational branches.
- [ ] proxy neighbour / proxy ARP / ND proxy comparison.
- [ ] MAC randomization and locally-administered-address interaction with neighbour caches.

## Routing-policy/FIB archaeology

- [x] `route(8)`, `routed`, RIP and PF_ROUTE history.
- [x] GateD multiprotocol routing role.
- [x] GNU Zebra → Quagga → FRRouting real fork chain.
- [x] Linux rtnetlink/iproute2 route control.
- [x] Linux RPDB / `ip rule` / multiple tables.
- [ ] Linux FIB trie/hash implementation generations.
- [ ] policy-routing introduction commits and early HOWTO/deployment evidence.
- [ ] source routing, fwmark routing, VRF/l3mdev and namespaces as RPDB branches.
- [ ] `ip route get` lookup behavior genealogy.
- [ ] route cache removal and modern lookup architecture.

## Zebra / routing-suite internals

- [x] GateD role versus Zebra architecture kept separate from code ancestry.
- [x] GNU Zebra → Quagga fork.
- [x] Quagga → FRRouting fork.
- [x] ZAPI v0→v6 header/command revision matrix.
- [ ] earliest GNU Zebra/Zserv source snapshot and message layouts.
- [ ] exact Quagga 0.98/0.99 transition commits for ZAPI v0→v1.
- [ ] v1→v2 command/layout diff.
- [ ] v2→v3 VRF-ID introduction diff.
- [ ] v3→v4 marker 255→254 fork boundary.
- [ ] v4→v5 16→32-bit VRF ID diff.
- [ ] v5→v6 route-command consolidation diff.
- [ ] current FRR ZAPI beyond v6 and dataplane API separation.

## Number/registry archaeology

- [x] EtherType registry.
- [x] IP Protocol/Next Header registry.
- [x] service/port registry.
- [x] Assigned Numbers RFC snapshots → online IANA.
- [x] ASN 16→32-bit and private/documentation ranges.
- [x] IEEE OUI/MA-L/MA-M/MA-S.
- [x] IPv4 special-purpose/private/documentation/shared address spaces.
- [ ] `/etc/services` snapshot diffs against Assigned Numbers RFCs.
- [ ] `/etc/protocols` snapshot diffs.
- [ ] surviving historical values still compiled into kernels/dissectors.

## ARPANET Host–IMP revision archaeology

- [~] dated BBN Report 1822 / IMP-software timing genealogy. **Completed:** RFC 270's 1 January 1972 correction establishes that the relevant Host output-queue/interface timeout was 30 rather than 40 seconds and that the Host was not marked dead under those conditions; RFC 271 separately recovers the real IMPSYS 2513→2514 Host-up second-packet delay change and explicitly says the queue timeout and Host-up delay are not synchronized; RFC 331 confirms IMPSYS 2514 as the current system by 19 April 1972. **Still missing:** full dated Report 1822 revision scans/packets for 1969–1975, page-level pre/post-correction concordance, surviving IMPSYS 2513/2514 code or release media, and exact site-level 2514 cutover chronology.

- [~] IEN 183 logical addressing design and IEN 191 contemporary critique. **Completed:** primary texts, date distinction from BBN Report 4473, authorization/effectiveness and update alternatives, explicit RFC 878 rationale citation; see [research note](../arpanet/ien183-logical-addressing-debate.md). **Parent report now located:** [BBN 4473 vol. I / ADA092065](../arpanet/bbn4473-parent-logical-addressing.md), selected passages of ch. 2 recovered via hosted OCR; scope includes AUTODIN II SIP and ARPANET 1822, with detailed protocol design deferred. **Still missing:** scan-level concordance for Report 4473 and IEN originals, complete chapter diff, C/30 source and operational mapping records, earlier naming work cited by IEN 191, and Western Union SIP Technical Note 78-07.2 (bibliographic lead only).

- [~] [AUTODIN II TCP revision 3 and early-TCP branch](../arpanet/autodin-ii-tcp-revision3.md): scan-checked Western Union document revisions and SIP boundary, explicit early-TCP ancestry in IEN 152, and DTI PDP-11 implementation/test report in IEN 98. Still missing exact SRI parent edition, original SIP specification, DTI manual and site acceptance/upgrade evidence.

## Prypiat and Chornobyl

- [~] [Janis, OLMI and node 2:463/327](../operations/prypiat-janis-olmi.md). The 1997 drawing, 1998 interviews and operator signatures are linked. Seek the UUCP peer and schedule, a service inventory distinguishing Brian, Jim and am241, and the print edition plus line records for the disputed rate.
- [ ] Compare dated net 463 nodelists with the Pripyat and Kyiv Origin labels. Seek separate plant BBS evidence with station name, operator and site. Keep personal telephone numbers out of the public record.
- [ ] Verify dated OLMI and InfoCenter captures and original redirects. Recover `ged-chsw.zip` and compare its README, six conversion files and version labels with SRC-0303. Check the original R46.SYSOP draft against SRC-0312 before assigning a date.

## Packet-capture concordance

- [ ] create reproducible present-day capture fixtures for IPv4/TCP/UDP/ICMP/ARP/DNS/SMTP.
- [ ] annotate each byte/field with earliest recognizable standard ancestor.
- [ ] run period-appropriate tcpdump where surviving source builds permit it.
- [ ] compare modern dissector output with historical protocol diagrams.

## Rule

When a new excavation is proposed, add it here immediately. A chat message is not the task database. The repository is.

Research and initial drafting: **GPT-5.6 Sol (OpenAI), August–September 2026**.
- [~] [AUTODIN II partial IOC and DDN decision](../arpanet/autodin-ii-partial-ioc-ddn-decision.md): recovered 1981-07 switch acceptance and 1982-04-02 program replacement from contemporary proceedings, corroborated by DSB 1985; still missing site acceptance records, exact software deployment and original DSB report ADA127476.
- [~] [MILNET staged split](../arpanet/milnet-administrative-logical-physical-split.md): recovered administrative establishment, logical partition, and reported September 1984 physical completion; still missing original brochure scans, facility lists, circuit orders and site acceptance records.
