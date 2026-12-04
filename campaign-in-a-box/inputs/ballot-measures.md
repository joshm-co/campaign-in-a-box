# Ballot measures: initiatives and referendums

The kit runs a campaign **for or against a ballot measure** as well as a candidate campaign. In the app, choose “A ballot measure” on the first question. This page explains how measures work, what the app does differently, and Utah's rules. ⚖️ marks rules that vary by state and place — confirm them with your election office.

## The two kinds

- **Initiative:** voters propose a new law by gathering signatures. (Utah's are statutes, not constitutional amendments.)
- **Referendum:** voters decide whether to keep a law the city, county or state passed. If the referendum fails, the law is repealed.

Either way a campaign can be for **YES** or **NO**. Sponsors gather signatures first; opponents, and measures the government puts on the ballot itself, start with the vote.

## What the app does differently

| Part | Candidate campaign | Ballot-measure campaign |
|---|---|---|
| Questions | Name, office, bio | Kind, level, side, short name for signs, full title, committee name; what it does and three facts |
| Signatures | — | How many valid signatures (Utah: worked out from the rule; elsewhere typed), the deadline, a cushion (default 30%), the weekly pace and volunteer hours |
| Win number | Half the votes in the race plus one, plus a cushion | Half the votes cast on the measure plus one, plus a cushion. Past results use “your side on a similar measure” |
| Message box | Why you / The contrast / Their attacks / Their pitch | Why vote YES (or NO) / The contrast / Their arguments / Their case |
| Materials | Name lockup, candidate photo | “VOTE YES ON / PROP 1” lockup, optional photo of the place, petition flier while signatures are open |
| Website and emails | About the candidate | What it does, why vote YES/NO, how to find it on the ballot; welcome, petition, volunteer, donate and GOTV emails |
| Weekly numbers | Doors, conversations, supporters, money, signups | Adds signatures, paced to the petition deadline |
| Rules checklist | Filing, candidate finance | Application, signature count and spread, circulators, signature removal, committee registration, voter-guide arguments, what happens after it passes |

**Why a cushion:** some signatures are always thrown out (not registered, wrong address, signed twice) and signers can ask to be removed. In 2025, 251,274 of about 320,000 signatures on a Utah referendum were verified (78%) ([KUER](https://www.kuer.org/politics-government/2025-06-23/referendum-to-repeal-utahs-collective-bargaining-ban-heads-to-2026-ballot)). In 2026 a statewide initiative with more than 160,000 verified signatures missed the ballot after about 9,000 voters withdrew, dropping one Senate district below its requirement ([Ballotpedia News](https://news.ballotpedia.org/2026/03/28/utah-redistricting-initiative-to-repeal-proposition-4-will-not-be-on-the-2026-ballot-after-enough-voters-withdraw-their-signatures/)).

## Utah's rules (read 2026-11-25)

| Measure | Signatures (share of active voters) | Spread | Deadline |
|---|---|---|---|
| Statewide initiative | 8% (2026 ballot: 140,748; recalculated January 1, 2027) | 26 of 29 Senate districts | Earlier of 316 days after filing or February 15 of the election year; each packet within 30 days of its first signature |
| Statewide referendum | 8% | 15 of 29 Senate districts | 40 days after the Legislature adjourns |
| City initiative or referendum | 7.5% (first class) · 8.25% · 10% · 11.5% · 25% (fifth class) · 35% (town) | 75% of voter participation areas (first–fourth class) | Initiative: earlier of 316 days after filing or April 15. Referendum: apply within 7 days of the vote; 45 days after the clerk provides the petition |
| County initiative or referendum | 7.75% (first class) · 8% · 9.5% · 11.5% · 25% · 35% (sixth class) | 75% of voter participation areas (first–fourth class) | Same as city |
| Land-use referendum | Cities 15%–40%, counties 16% | Same | Same |

Other Utah rules built into the app: at least five sponsors with notarized signatures; a cost estimate and a legal review before collecting; seven public hearings for statewide initiatives; handwritten signatures from registered voters only; circulators 18 or older; paid circulators paid by the hour; signers may request removal; ballot-measure committees register within 7 days of raising or spending $750; 500-word arguments and 250-word rebuttals for the voter guide.

Sources: [statewide initiative instructions](https://vote.utah.gov/instructions-for-a-statewide-initiative/), [local initiative instructions](https://vote.utah.gov/instructions-for-a-local-initiative/), [local referendum instructions](https://vote.utah.gov/instructions-for-a-local-referendum), [Utah Code 20A-7-501](https://codes.findlaw.com/ut/title-20a-election-code/ut-code-sect-20a-7-501/), [local referendum signature table](https://vote.utah.gov/wp-content/uploads/2019/05/Local-Referendum-Signature-Requirements.pdf), [Ballotpedia: signature requirements](https://ballotpedia.org/Signature_requirements_for_ballot_measures_in_Utah), [Ballotpedia: ballot-measure campaign finance](https://ballotpedia.org/Campaign_finance_requirements_for_Utah_ballot_measures).

## What has actually happened in Utah

- **Prop 3, Medicaid expansion (2018):** passed 53% to 47%; in February 2019 the Legislature replaced it with its own version. — [Ballotpedia News](https://news.ballotpedia.org/2019/02/12/utah-governor-signs-law-changing-proposition-3-the-medicaid-expansion-initiative-approved-in-november-2018/)
- **Collective-bargaining referendum (2025):** 251,274 verified signatures; the Legislature repealed the law in December 2025, cancelling the vote. — [KPCW](https://www.kpcw.org/state-regional/2025-12-10/utah-lawmakers-repeal-anti-public-union-law-rather-than-face-november-vote-but-future-uncertain)
- **Prop 4 repeal initiative (2026):** missed the ballot after signature withdrawals in one Senate district. — [Ballotpedia News](https://news.ballotpedia.org/2026/03/28/utah-redistricting-initiative-to-repeal-proposition-4-will-not-be-on-the-2026-ballot-after-enough-voters-withdraw-their-signatures/)
- **Summit County development referendum (2025):** passed the provisional signature count, then went to court. — [TownLift](https://townlift.com/2025/07/dakota-pacific-referendum-hits-signature-threshold-in-provisional-count-judge-to-make-final-call/)
- **Orem rezone referendum (2025):** declared insufficient. — [City of Orem](https://orem.gov/referendum-petition)
- **Amendment B (2026):** voters rejected a 60% requirement for tax-raising initiatives. — [KUER](https://www.kuer.org/politics-government/2026-11-03/election-2026-utah-results-amendment-b-fails-amendment-a)

These are examples of how the process works, not positions on any measure.

## Other states

The app asks for the signature count and deadline and builds the same plan. To add a state's rules, add them to `MS.rule` and `MS.deadline` in `app/js/core.js` and the answers in `app/js/law.js`, with sources.
