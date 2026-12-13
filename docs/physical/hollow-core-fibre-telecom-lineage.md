# Hollow-core fibre: from optical confinement to a deployable network link

Status: first-pass source-driven research note, 2026-12-13. No formal lineage edge is asserted solely from chronology.

## Evidence anchors

| Date | Object | Evidence and scope |
|---|---|---|
| 1966 | Kao–Hockham dielectric-fibre paper | [DOI](https://doi.org/10.1049/piee.1966.0189); proposal for dielectric optical waveguides, not the first installed fibre network. |
| 1978 | Yeh–Yariv–Marom Bragg fibre | [Caltech record](https://authors.library.caltech.edu/records/y7pp2-4ga62); theoretical lower-index-core confinement, not deployment. |
| 1999-09-03 | Cregan et al. air-core photonic crystal fibre | [Science DOI](https://doi.org/10.1126/science.285.5433.1537), [abstract](https://pubmed.ncbi.nlm.nih.gov/10477511/); experimental guidance in selected bands. |
| 2022-12-09 | Microsoft acquires Lumenisity | [Microsoft announcement](https://blogs.microsoft.com/blog/2022/12/09/microsoft-acquires-lumenisity-an-innovator-in-hollow-core-fiber-hcf-cable/); company says spinout founded in 2017. |
| 2025-03-20 | Azure metro network case | [Operator report](https://techcommunity.microsoft.com/blog/azurenetworkingblog/the-deployment-of-hollow-core-fiber-hcf-in-azure%E2%80%99s-network/4395340); production customer traffic, vendor-reported. Updated 2025-05-28. |
| 2025-09-01 | DNANF research fibre | [Petrovich et al.](https://doi.org/10.1038/s41566-025-01747-5); 0.091 dB/km at 1550 nm; not installed-link loss. |

A useful retrospective for recovering competing optical architectures is [Russell's 2025 commentary](https://doi.org/10.1186/s43593-025-00086-w). Bragg multilayers, photonic-bandgap claddings, Kagomé structures and nested antiresonant tubes solve related confinement problems, but do not collapse them into one direct descent without explicit citations of influence.

## Reconstruct the deployed stack

The Azure operator report describes two diverse metro routes each exceeding 20 km, hybrid cables combining 32 HCF and 48 conventional SMF strands, compatible patch tails, commercial DWDM equipment, specialized splice closures and HCF-oriented OTDR testing. Mean reported splice loss was 0.16 dB; some splices reached 0.04 dB. These are site-specific vendor results, not a general qualification or independent reliability study.

    Ethernet/IP and client transport
      -> transponder / modulation / FEC
      -> DWDM and optical line system
      -> SMF-compatible patch interface
      -> HCF cable / splices / ducts / route
      -> receiving optical line system and transponder

This schematic is a reconstruction from the operator report, not a complete inventory of proprietary equipment. The physical medium changes without requiring replacement of IP or Ethernet semantics. Transport-level performance still depends on bandwidth, equipment, path length and protocol behavior. The deployment's hybrid cable preserves coexistence rather than demonstrating universal replacement.

## Propagation versus throughput

For illustrative group indices 1.468 (solid silica) and 1.02 (HCF), a 100 km route takes approximately 490 and 340 microseconds one way, respectively. This is a 30.5% propagation-time reduction, or a 43.9% increase in propagation velocity, not a 30% universal throughput improvement. Vacuum lower bound: 333.56 microseconds for 100 km.

Bandwidth-delay product for a 400 Gbit/s link and 100 km round trip, propagation only: approximately 49 MB for silica and 34 MB for HCF (decimal units). This is the data in flight over an RTT at that rate, not a measured buffer requirement. Additional equipment delay, queueing, route slack and protocol behavior are excluded.

The [2025 paper](https://doi.org/10.1038/s41566-025-01747-5) reports under 0.1 dB/km over 18 THz and a 66 THz potential low-loss window under 0.2 dB/km when gas absorption is excluded. Optical passband is not the same as an available end-to-end WDM channel plan.

## Research queue

- Recover early installed optical network milestones and pre-telecom hollow-waveguide artifacts independently.
- Recover primary Kagomé, inhibited-coupling and pressure-controlled draw papers.
- Establish cable/splice/connector/OTDR specifications and compare installed link loss against lab fibre.
- Identify independently measured high-frequency trading deployments and their actual routing distances.
- Verify AWS radius claims and Microsoft's aggregate route/strand-kilometre definitions, dates and achieved versus planned quantities before promoting them to a formal record.
- Recover named optical standards and distinguish compliance from interoperability demonstrations.
- Formal artifact and lineage JSON records remain pending; no direct influence edge is created here.

Discovery lead: Asianometry, *Hollow Core: Breakthrough Optical Fiber*, https://www.youtube.com/watch?v=g6mOO3D9Mkc (user-supplied 2026-11-29 date and translated notes; not independently verified). Companion engineering discussion: [computing-archaeology](https://github.com/tmzncty/computing-archaeology).
