# GargoyleCert — Compliance Matrix
**Jurisdiction → Inspection Intervals → Disclosure Deadlines → Remediation SLAs**

last updated: 2026-05-24 (me, 2am, coffee #4, do not @ me)
canonical source: this file. not the wiki. the wiki is wrong and has been wrong since November.
questions → rafael or ping #cert-compliance on slack

---

> NOTE: "inspection interval" = how often a full facade/ornamental inspection must occur per local code
> "disclosure deadline" = how long after a defect is *identified* before you must notify the relevant authority
> "remediation SLA" = how long you get to actually fix it before you're in violation
>
> these are NOT the same thing. i spent 3 hours explaining this to the sales team last Tuesday. tres horas. never again.

---

## Status Key

| Code | Meaning |
|------|---------|
| ✅ | Verified against current code, citation included |
| ⚠️ | Probably right but needs re-check (see notes) |
| ❌ | Known gap — do not rely on this row in production |
| 🔄 | Under active review (blocked on legal sign-off) |

---

## United States

| Jurisdiction | Inspection Interval | Disclosure Deadline | Remediation SLA | Status | Notes |
|---|---|---|---|---|---|
| New York City, NY | 5 years (FISP cycle) | 60 days from report | 90 days critical / 365 days safe | ✅ | Local Law 11/98, superseded by LL 126/2021. gargoyles specifically fall under "appurtenances" per §28-302.1. citation confirmed. |
| Chicago, IL | 4 years (high-rise) / 6 years (mid-rise) | 30 days | 180 days | ✅ | Municipal Code §13-196-070. Rafał pulled this in March, looked good. |
| Los Angeles, CA | 5 years | 45 days | 270 days | ⚠️ | LAMC §91.1705. needs re-check post SB-721 amendments — Yuki flagged this in JIRA-8827, still open |
| San Francisco, CA | 3 years (unreinforced masonry priority) | 30 days | 120 days | ✅ | SF Building Code §604A. earthquake retrofit overlap complicates gargoyle SLA — see ticket #441 |
| Boston, MA | 6 years | 60 days | 365 days | ⚠️ | Waiting on Dmitri to confirm amendment from Jan 2026. last I checked 780 CMR still said 6yr but I could be wrong |
| Seattle, WA | 5 years | 45 days | 180 days | ✅ | SMC 22.100A.010. ornamental masonry explicitly included since 2019 amendment |
| Philadelphia, PA | 4 years | 30 days | 90 days critical / 180 days non-critical | ✅ | Philly Code §A-602.3. they are STRICT about the 30-day window, do not let clients miss this |
| Miami, FL | 10 years (hurricane inspection supersedes) | 60 days | 365 days | ⚠️ | FL Statute §553.899. hurricane season creates weird overlapping obligations. haven't fully mapped this yet |
| Houston, TX | None mandated at state level | N/A | N/A | ❌ | Texas preempts local facade ordinances in most cases. this is a mess. do not use for compliance purposes without calling a TX attorney first. todo: ask Marcus |
| Portland, OR | 5 years | 45 days | 180 days | ✅ | ORS §455 + Portland City Code §24.55.180 |
| Denver, CO | 5 years | 45 days | 180 days | ⚠️ | Denver Building Code §1601. think this is right but altitude/freeze-thaw notes need separate addendum |
| Washington, DC | 4 years | 30 days | 120 days | ✅ | DC Municipal Regulations Title 12. federal buildings EXEMPT — do not confuse clients about this |
| New Orleans, LA | 5 years | 60 days | 365 days | ❌ | Historic District overlay totally changes the calculus. Fatima was mapping this but I don't think she finished. CR-2291 |

---

## Canada

| Jurisdiction | Inspection Interval | Disclosure Deadline | Remediation SLA | Status | Notes |
|---|---|---|---|---|---|
| Toronto, ON | 5 years (Property Standards By-law 629) | 60 days | 120 days | ✅ | ornamental stone explicitly covered. confirmed with city hall contact March 2026 |
| Vancouver, BC | 5 years | 30 days | 90 days critical / 180 days non-critical | ✅ | BC Building Code + Vancouver Charter. seismic category D adds complexity for ornamental facades |
| Montréal, QC | 4 years | 45 jours | 180 jours | ⚠️ | Règlement 01-277. french-language submissions required for disclosure docs — we are NOT handling translation, clients need to know this upfront |
| Calgary, AB | 6 years | 60 days | 365 days | ⚠️ | Alberta Safety Codes Act. freeze-thaw cycle language is interesting, might shorten effective SLA in practice |
| Ottawa, ON | 5 years | 60 days | 180 days | ✅ | same provincial code as Toronto but federal building stock creates exemptions similar to DC situation |

---

## United Kingdom

| Jurisdiction | Inspection Interval | Disclosure Deadline | Remediation SLA | Status | Notes |
|---|---|---|---|---|---|
| England & Wales (general) | 5 years / "periodically" per BS 8298 | 28 days (HSE notification) | 90 days | ✅ | Building Safety Act 2022 radically changed this. pre-BSA citations are almost all wrong now. use 2022 Act only |
| Scotland | 5 years | 28 days | 90 days | ⚠️ | Technical Handbooks (Domestic + Non-Domestic). Scotland opted out of some BSA provisions so it's not identical to E&W. need James to review |
| London (GLA overlay) | 5 years + additional BSRA requirements for 18m+ buildings | 14 days | 60 days | ✅ | stricter than base E&W because of Grenfell-era reforms. the 18m threshold matters a lot for gargoyle cases — gothic revival buildings often hit it |
| Northern Ireland | 5 years | 28 days | 90 days | ❌ | still running on pre-BSA framework as of this writing. somebody needs to track devolved legislature. not it |

---

## European Union

> heads up: EU has the facade inspection directive (FID) being phased in through 2027. some of these will change.
> I've noted where FID transition is imminent. — Kenji was tracking this for us but he left in April so... 🙃

| Jurisdiction | Inspection Interval | Disclosure Deadline | Remediation SLA | Status | Notes |
|---|---|---|---|---|---|
| Germany (federal baseline) | 4 years (Landesbauordnungen vary) | 30 Tage | 180 Tage | ✅ | Bayern is 3 years. NRW is 5. this table shows federal floor only. for state-specific see `/docs/germany_lander_detail.md` (TODO: this file does not exist yet, Rafael said he'd write it by end of month) |
| France | 10 years (ravalement obligatoire) | 60 jours | 365 jours | ⚠️ | Code de la Construction et de l'Habitation art. L. 132-1 ff. The 10-year cycle sounds lenient but the ravalement obligation is expensive. Paris has stricter local enforcement. |
| Netherlands | 5 jaar | 30 dagen | 180 dagen | ✅ | Bouwbesluit 2012, art. 1.16. VvE (owner association) situations create weird liability splits — not mapped here |
| Spain | 10 years (ITE inspection) | 30 días | 180 días | ⚠️ | Inspección Técnica de Edificios. varies a lot by comunidad autónoma. Madrid vs Barcelona can be different. ugh |
| Italy | Not uniformly mandated federally | varies by comune | varies | ❌ | ogni comune fa quello che vuole. Milan, Rome, Florence all different. do not use this row. stiamo lavorando su un documento separato |
| Belgium | 10 years | 60 dagen / jours | 365 days | ⚠️ | dual community system (Flemish/Walloon) means technically two regulatory frameworks. Bruxelles-Capitale is its own thing on top of that. ik ben hier moe van |
| Poland | 5 lat | 30 dni | 180 dni | ✅ | Prawo budowlane art. 62. post-EU accession updates are well-documented. probably the cleanest citation in this table honestly |
| Portugal | 8 years (RJUE) | 30 dias | 180 dias | ⚠️ | Lisbon historic centre has tighter windows. FID transition expected 2027 will probably change the base interval |

---

## Australia & New Zealand

| Jurisdiction | Inspection Interval | Disclosure Deadline | Remediation SLA | Status | Notes |
|---|---|---|---|---|---|
| New South Wales, AU | 5 years (strata + commercial) | 60 days | 180 days | ✅ | Environmental Planning and Assessment Act 1979 + Building Products (Safety) Act 2017. gargoyles treated as "external cladding elements" since 2018 amendment following Lacrosse fire precedent |
| Victoria, AU | 5 years | 30 days | 90 days | ✅ | Building Act 1993 + Victorian Cladding Taskforce recommendations. VCAT case law extends this to ornamental masonry explicitly |
| Queensland, AU | 6 years | 60 days | 365 days | ⚠️ | Building Act 1975. cyclone overlay complicates things (similar to Miami situation) |
| New Zealand (national) | 5 years | 45 days | 180 days | ✅ | Building Act 2004 + MBIE guidance. Canterbury earthquake rebuild changed the ornamental masonry jurisprudence significantly — see MBIE 2016 guidance |

---

## Special / Edge Cases

these are situations that cut across jurisdictions and i keep having to explain from scratch. documenting here so i stop having to.

**Historic/Heritage Overlay**
Almost every jurisdiction has a heritage carve-out that either (a) shortens inspection intervals because the building is considered at-risk, or (b) lengthens remediation SLAs because you can't just slap modern repairs on a listed building. GargoyleCert should flag heritage status at intake. currently we don't. see #553.

**Seismic Zones**
San Francisco, Seattle, Vancouver, Christchurch — all of them have seismic considerations that either mandate more frequent inspection or impose faster remediation on cracked masonry. the base intervals in this table are minimums. clients in seismic zones should be warned.

**Height Thresholds**
Some jurisdictions (London GLA, parts of Germany) have tiered requirements based on building height. Gargoyles on a 4-story building vs a 25-story building may have entirely different compliance regimes even in the same city. our intake form asks for height. make sure it populates correctly into the report. it was broken as of last week (Amara was looking at it).

**Insurance Trigger Clauses**
This is NOT a compliance deadline per se but several jurisdictions (NY, CA, IL) have statutes where failure to inspect within the required interval voids certain insurance coverage. clients need to understand this. it's in the ToS but nobody reads the ToS.

---

## Pending / TODO

- [ ] Germany Länder detail doc (Rafael, end of May — reminder sent)
- [ ] Italy comune-by-comune breakdown (nobody owns this, this is a problem)
- [ ] Texas legal review (Marcus, no deadline set yet, CR-2291 adjacent)
- [ ] Florida hurricane overlay mapping (started, not finished)
- [ ] Northern Ireland devolved legislature tracking (unassigned)
- [ ] FID transition impact analysis for all EU rows (Kenji left, unassigned — 🙃)
- [ ] Montréal French-language disclosure workflow (translation partner needed)
- [ ] Heritage overlay handling in intake form (#553)
- [ ] Verify LA rows post SB-721 (JIRA-8827)
- [ ] Dmitri to confirm Boston amendment

---

*this document does not constitute legal advice. if a gargoyle falls on someone and your client asks why the SLA table said 180 days, that is between them and their attorney. we just made the software.*