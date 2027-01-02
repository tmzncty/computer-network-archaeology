# AUTODIN II: partial operational acceptance and the DDN decision, 1981–1982

**Status:** partially mined, 2026-12-29. Extends [the TCP specification and implementation study](autodin-ii-tcp-revision3.md) from planned implementation to program-level acceptance and replacement. Do not conflate the network program (ART-0259) with the Western Union TCP document (ART-0257).

## Evidence and locators

- SRC-0318: Stephen T. Walker, *DoD Perspective on Computer Security*, Fifth Seminar on DoD Computer Security Initiative, 25 May 1982. [Proceedings](https://csrc.nist.gov/files/pubs/conference/1982/05/24/proceedings-5th-seminar-dod-computer-security-init/final/docs/1982-5th-seminar-proceedings.pdf); printed pp. 61, 63–64 and slide p. 84 (PDF pages 68, 70–71, 91, one-based). Original indexed page text recovered; direct PDF/image retrieval failed. The proceedings disclaimer distinguishes speakers' views from formal policy.
- SRC-0319: Defense Science Board, *Defense Data Network*, August 1985, ADA162888. [Report](https://dsb.cto.mil/wp-content/uploads/2025/11/85-2_DEFENSE-DATA-NETWORK.pdf), introduction (PDF p. 14). Near-contemporary institutional retrospective; indexed text recovered, screenshot failed.
- SRC-0320: [DSB products catalog](https://stib.cto.mil/products-dsb/), 1982 table, lists AUTODIN II, ADA127476, November 1982. Catalog evidence only; original report still missing.
- SRC-0321: National Research Council, [RFC 942](https://www.rfc-editor.org/rfc/rfc942.html), February 1985, pp. 12 n.7 and 33. Informational study, not a standards or policy mandate.

## Recovered chronology

| Event | Evidence | Confidence / boundary |
| --- | --- | --- |
| 1979 target IOC; July 1980 schedule revision to December 1980; December 1980 revision to May 1981 | SRC-0318 pp. 63, 84 | High for reported schedule, not operational dates. |
| July 1981 partial IOC: switch acceptance preceded terminal-controller readiness by months | SRC-0318 p. 63 and slide p. 84 | High for reported acceptance; no specific terminal, software build or traffic logs. |
| August 1981 alternative-network review; September 1981 DSB task force | SRC-0318 p. 84; SRC-0319 introduction | High. SRC-0318 p. 64 transcript instead says September 1982, inconsistent with slide and later report; retain discrepancy. |
| 26 February 1982 DCA selection recommendation; 9 March DSB recommendation; 10 March council briefing | SRC-0318 p. 84 | High for presentation chronology; not original signed decision papers. |
| 2 April 1982 directive ending AUTODIN II program and initiating DDN | SRC-0318 p. 64; SRC-0319 introduction confirms April | High for reported policy decision, not last service date. |

The 1985 institutional account confirms that AUTODIN II had limited operating status by September 1981 and that DDN was chosen to expand existing ARPANET technology. This corroborates the distinction between partial acceptance and program cancellation rather than demonstrating full production service. RFC 942 p. 12 n.7 lists security, architecture, survivability and cost as considerations in the decision; p. 33 identifies MILNET as formed by splitting ARPANET after cancellation. The latter is a separate network migration, not evidence that AUTODIN II switches became MILNET.

## Lineage and negative claims

- LIN-0208: ART-0259 AUTODIN II program replaced-by ART-0260 DDN program; confirmed at the institutional/program level by SRC-0318 p. 64 and SRC-0319 introduction.
- LIN-0209: ART-0260 DDN program derived-from existing ARPANET-derived designs; confirmed at architectural/program scope by SRC-0319 introduction. Not a claim of code ancestry from AUTODIN II.
- Neither the partial IOC nor cancellation establishes the actual TCP/IP upgrade required by IEN 152 (SRC-0315), software revisions installed, final cutover, individual switch acceptance dates, or operating traffic volumes. No claim that the TCP standard was the sole reason for cancellation.
- SRC-0317 (GAO protest) is legal/procurement context, not an independent engineering verdict.

## Follow-up

The [MILNET staged split study](milnet-administrative-logical-physical-split.md) separately documents the administrative, logical and physical partition of the existing ARPANET.

Obtain ADA127476 original report, signed April directive, site acceptance and terminal-controller records; investigate deployment-specific software and migration evidence separately. No document mirrors or binaries added.
