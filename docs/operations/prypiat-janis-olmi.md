# Mail before the dedicated line | Janis in Prypiat, 1997–2000

**Snapshot** · OLMI, the laboratory methods department of RADEK in Prypiat (Pripyat, Припять), Ukraine. The LAN drawing is dated 31 December 1997. The field report covers April 1998. Later messages trace names through February 2000. Research started, reviewed 2026-12-22.

In April 1998 Andriy Porokhnyak told journalist Egor Egorov that the lab had opened a dedicated line to the Chornobyl information centre about a month earlier. Staff had already grown accustomed to email over roughly a year and a half. When replies stopped arriving, they asked him what had gone wrong. How had they exchanged mail before the new line? [Egorov, RADEK interview, opening and last three answers][300]

A drawing published with the report supplies part of the answer. In the bottom row of the first building, **Brian** handles UUCP mail. Beside it **Jim** carries the online Internet label. Queued mail could travel when two systems made contact. The diagram identifies the application and its host but leaves the peer, circuit and call schedule blank. It documents an arrangement by the end of 1997. The earlier start of mail remains an estimate from testimony. [Janis drawing, upper panel][299] · [How UUCP queues work](../uucp/usenet-store-and-forward-world.md)

## Reading the drawing from the laboratory outward

[Open the original diagram][299] · [Inspect all 24 equipment labels as CSV](../../data/prypiat-janis-1997-12-31.csv)

Egorov's illustration link describes a Zone network. The title inside the image narrows its scope to the **Janis LAN**. The date at upper right reads `31.12.97`. The following reconstruction separates that drawing from the later interview. Arrows in the second panel describe connectivity reported in April. Neither panel specifies packet routes.

```mermaid
flowchart TD
  subgraph dec["31 Dec 1997 · Janis drawing"]
    b["Brian · UUCP mail"] --- a["ЛВД-1 · lab LAN"]
    j["Jim · online access"] --- a
    e["Eric · file server"] --- a
    a ---|overhead line| h["ЛВД-2 · Active Hub"]
    h --- p["Branch toward ОИП LAN · Prosignia"]
    h --- w["Workstations in ЛВД-2"]
  end
  subgraph apr["April 1998 · interview"]
    r["RADEK · Prypiat"] ---|dedicated line| c["InfoCenter · Chornobyl"]
    c ---|limited capacity| k["Kyiv"]
  end
```

| Where to look | What the source records | What remains open |
|---|---|---|
| [ЛВД-1, rows 1–4][299] | Workstations for sample preparation, measurement, documents and software development share a drawing with the file server Eric and the two communications hosts. | Cable type, adapters, link framing and server operating systems on that date. |
| [Left margin between buildings][299] | An overhead line (`воздушная линия`) reaches an Active Hub marked II-10 in ЛВД-2. | Medium, signalling and port speeds. The bus-like drawing alone cannot identify 10BASE2. |
| [ЛВД-2, bottom centre][299] | A branch points toward the ОИП LAN. Prosignia appears as a file server in a shaded box. | Its administrative owner and whether the lab counted it in its inventory. |
| [InfoCenter to RADEK][300] | Egorov describes available copper pairs, lines in poor condition and a dedicated connection to the laboratory. Porokhnyak reports a further bottleneck on the Kyiv link. | Carrier, tariff, modem, line coding, Internet provider and actual throughput on either leg. |

**The count is reproducible.** Count the computer symbols in horizontal bands, left to right. ЛВД-1 gives 5 + 1 + 5 + 5 = 16. ЛВД-2 gives 4 + 3 = 7, counting Prosignia and excluding the hub. That gives **23 computers and one hub**. Removing the two explicitly labelled file servers leaves 21, the number of stations Porokhnyak said he serviced in April. This is one possible reconciliation. It still counts the mail server, spans different dates and assumes a maintenance boundary the drawing never defines. The CSV uses editorial row numbers and short functional glosses. [Drawing][299] · [Interview, first answer][300]

**Rate unresolved.** The archived text prints `19200 кбит/с` on the Prypiat–Chornobyl leg. Read literally that is 19.2 Mbit/s. Substituting bit/s would give 19.2 kbit/s, a factor of 1,000 lower. The LAN drawing supplies no WAN rate. Both the printed magazine and a line or modem record would be useful here. No normalized speed enters the inventory. [Interview, last answer before the server photograph][300]

## What changed by April 1998?

The reporter dates his [photographic series][311] to 20–25 April. His [article archive][300] displays 26 April and retains a reference to the magazine's `issue/6-98` web path. These dates refer to fieldwork and publication history. They cannot date commissioning.

Porokhnyak describes a Linux machine providing files, FTP, Web and mail. The reporter then identifies a lab server as `am241`, gives the historical URL `http://am241.ic-chernobyl.kiev.ua` and associates it with FidoNet `2:463/327`. The [photograph](https://egorfine.com/ru/articles/chernobyl/am241.jpg) is linked at this transition. The interview and caption support a server identification. They leave open how the services on Eric, Brian and Jim related to that machine. DNS aliases, moved services and distinct hosts would each leave different records. [Interview and paragraph below the photograph][300]

### Information services on each side of the line

At **Chornobyl**, the InfoCenter offered intranet subscribers a VINITI abstract database covering 1995–97 with over 1.3 million entries. Its staff also searched on request, delivered material on paper and emailed urgent legal information to the administration. A separate GIS discussion names MapInfo, ArcInfo and Postgres. The interview gives no database engine for the abstract collection. [Ponomarev, opening answers and GIS discussion, then Sidletsky on document requests][300]

At **Prypiat**, scientific staff wanted dependable correspondence. Reports still needed paper duplicates. Porokhnyak described distributing non-restricted annual reports in PDF over FTP or HTTP as a plan. The [restored OLMI home page][309] labels a documentation section for intranet use. Its counter label gives 1 March 1998 and its footer gives 2 March 2001 as an update. Only indexed text of the restoration was available for this check. Neither label dates the first public response. A dated Wayback capture and its original host and redirect chain remain to be verified. [RADEK interview on reporting and publication][300]

The [enterprise history][313] dates RADEK to 1996 and the formation of Ecocenter from two organizations to 2000. Those organizational changes supply no retirement date for Janis.

## Following one address through four messages

| Date and evidence layer | Reproducible locator | Observation |
|---|---|---|
| 1998-10-08 · [kiev.netters reply][301] | Second message, below the Linux course recommendation | Andrew Porokhnyak signs as postmaster. His signature pairs `2:463/327@fidonet` with `brian.olmi.kiev.ua` and Pripyat. |
| February 1999 · [ukr.nodes discussion][302] | Search `LC_TIME`, then the postmaster signature in the 24 February exchange | The same pair reappears in a discussion about Ukrainian localization. |
| 1999-09-01 · [R46.SYSOP message forwarded on 3 September][303] | Embedded `MSGID` ending `37cd10d7`, tearline, Origin and PATH | GoldED/386 3.0.1, VROOOM Node, Pripyat, `2:463/327`. The preserved PATH begins `463/327 666 68 465/204`. |
| 2000-02-01 · [netmail forwarded on 2 February][304] | Embedded sender and date, then the lines immediately below the signature | GoldED/LNX 3.0.1, VROOOM, **Kyiv**, same node address. Surrounding text shows encoding damage. |

The October signature connects the diagram's Brian label to a later host name by spelling, role and location. A signature cannot prove what machine transported the message. Likewise the February 2000 material changes both the city label and the editor build. A physical relocation would require stronger evidence, such as dated nodelists and an operator account. The September PATH follows message distribution through FidoNet. It gives no IP routing data. [October reply][301] · [September forward][303] · [February forward][304]

### What the operator distributed

The September message includes an extract from the README for `ged-chsw.zip`. Its file list dates six conversion tables to 31 August. Three handle Windows input and three handle text that had already passed through a conversion step. The author lists copies on the InfoCenter user site, GeoCities and Tripod. The archive itself and these copies have yet to be compared. The similarly named `ged-chsu.zip` is described as the base set. [Announcement, supported charsets through mirror list][303]

One byte shows why that work mattered. In the [April 1998 Windows table, row BF][306], `0xBF` means **ї** (U+0457). In [RFC 2319, row 191 and Appendix A][305], the same byte means **©** and **ї** belongs at `0xA7`. An intermediary reading Windows bytes as KOI8-U would change the letter even if it delivered every byte intact. The README describes the author's observations of gateway conversions. The tables explain the ambiguity without proving that any particular gateway ran at RADEK.

There is a second dating trap. A [March 2000 discussion][312] quotes a July 1999 post containing an embedded draft dated July 1997. The placeholder identifier `FSCU-xxx` and conditional approval language leave adoption unresolved. A later [Linux Cyrillic HOWTO, v2.4, bibliography under Porokhnyak][307] independently lists his InfoCenter page, OLMI mail domain and FidoNet address as resources on Ukrainian encodings.

## The power plant BBS remains a separate question

The [2026 episode listing][310] separates the plant website at 13:30 from the FidoNet chapter at 15:48. The reported plant BBS is a research lead. The episode description and chapter list alone do not identify its operator. [FidoNet's joining instructions, step 2][308] distinguish running a mailer from running a BBS. No item above places an interactive board at the plant or ties one to node `2:463/327`. A period board listing, welcome screen, sysop account or call log identifying the site would advance that question.

## Sources and next checks

[Artifact ledger](../../data/artifact-ledger.csv) · [Source ledger](../../data/source-ledger.csv) · [Coexistence record](../../records/lineages/LIN-0203.json) · [Open work](../methodology/root-hunting-master-worklist.md#prypiat-and-chornobyl)

The source IDs below preserve the distinction between a drawing, an interview, forwarded text and later reconstructions. The map and photograph are linked at their hosts. No original message packets or web captures are held here.

- [SRC-0299][299] · Схема ЛВС “Janis” (1997-12-31)
- [SRC-0300][300] · Зона повышенной плотности информационных технологий (1998-04-26)
- [SRC-0301][301] · Курсы (1998-10-08)
- [SRC-0302][302] · RFD: KOI8-U localization (1999-02)
- [SRC-0303][303] · New GoldED \*.chs for [forwarded announcement] (1999-09-01)
- [SRC-0304][304] · charset (2000-02-01)
- [SRC-0305][305] · Ukrainian Character Set KOI8-U (1998-04)
- [SRC-0306][306] · cp1251 to Unicode table (1998-04-15)
- [SRC-0307][307] · The Linux Cyrillic HOWTO (russian) (2003-09-09)
- [SRC-0308][308] · About Joining FidoNet (undated)
- [SRC-0309][309] · OLMI Home page [ru] (2001-03-02 (displayed update))
- [SRC-0310][310] · Chernobyl’s Forgotten Internet | Chornobyl Uncharted Ep 33 (2026-06-21)
- [SRC-0311][311] · Chernobyl pictures by Egor Egorov (1998-04-20 to 1998-04-25)
- [SRC-0312][312] · GoldEd [quoted R46.SYSOP discussion draft] (2000-03-24)
- [SRC-0313][313] · About the company (undated)

[299]: https://egorfine.com/ru/articles/chernobyl/schema.gif
[300]: https://egorfine.com/ru/articles/chernobyl/
[301]: https://groups.google.com/g/kiev.netters/c/m7OfT-5WSug
[302]: https://groups.google.com/g/ukr.nodes/c/5mpoNp4BUWc
[303]: https://groups.google.com/g/fido7.ru.golded/c/WdjBs1zCHFM
[304]: https://groups.google.com/g/fido7.ru.echoprocessors/c/067psMCR_Ac
[305]: https://www.rfc-editor.org/rfc/rfc2319.txt
[306]: https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/WINDOWS/CP1251.TXT
[307]: https://www.inp.nsk.su/~baldin/Cyrillic-HOWTO-russian.html
[308]: https://www.fidonet.org/joinfido.html
[309]: https://olmi.kiev.ua/
[310]: https://www.youtube.com/watch?v=iZKw2H6d1SU
[311]: https://chernobyl.kiev.ua/
[312]: https://groups.google.com/g/fido7.kiev.chainik.fido/c/7UJojpCityw
[313]: https://eco-centre.com.ua/en/about-the-company/
