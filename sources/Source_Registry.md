# Source Registry

Central registry of all source materials for the case study, with quality tier classification.

> **Note**: This file is auto-maintained by `/add-sources`. You do not need to edit it manually.
>
> If you previously used `Source_Links.md`, that file is kept for reference. This registry replaces it.

---

## Source Summary

| Tier | Count | Description |
|------|-------|-------------|
| T2 — Partial | 11 | Partial text, search-derived, or paywalled |
| T2 — Partial | 10 | Partial text, search-derived, or paywalled |
| **Total** | **18** | (16 on the Symbotic topic or its industry, of which 13 are substantive and readable; 1 duplicates the press release; 2 are unread (Reuters, Fast Company video); 2 off-topic background) |
| **Total** | **17** | (15 on the Symbotic topic, of which 12 are substantive and readable; 1 duplicates the press release; 2 are unread (Reuters, Fast Company video); 2 off-topic background) |

### Tier Definitions

- **Tier 1 (T1)**: Full-text primary source physically present in the `sources/` folder. Can be read and quoted directly. Examples: full transcript, downloaded PDF, complete article text.
- **Tier 2 (T2)**: Partial text available — extracted quotes, search snippets, or paywalled content where only key passages were captured. Source exists but cannot be fully verified.
- **Tier 3 (T3)**: Referenced only — cited in the case but the full source is not in the repository. May be from AI general knowledge, web search results, or sources that could not be downloaded. Requires verification before publication.

### Independence Classification

Tier measures **access** (do we have the full text?). Independence measures **interest** (who made this, and what do they gain?). A full-text transcript of a vendor-sponsored podcast is T1 *and* compromised — both facts must be recorded.

- **INDEPENDENT** — No commercial, employment, or personal interest in how the subject is portrayed. Example: a staff reporter at a general-interest outlet.
- **INTERESTED** — Producer has a stake: a consultancy summarizing its own report, a vendor whose product appears, a law firm selling related counsel, a podcast episode with a sponsor in the same industry, an interviewer with a long professional relationship to the subject.
- **COMPANY** — Produced or controlled by the case subject: press releases, filings, blog posts, official bios, company-supplied roadmaps.
- **UNKNOWN** — Could not establish. Treat as INTERESTED until resolved.

Record the *specific* interest, not just the label: "INTERESTED — episode sponsored by Outshift by Cisco (AI vendor)" or "INTERESTED — McKinsey partner summarizing McKinsey's own report; 18-year colleague of the protagonist."

Note: a company-produced source can be excellent evidence *of what the company says*. The classification is not a quality judgment — it is a caution about which claims the source can settle on its own.

### Processing Status

Record how the text reached its current form. This governs whether it can support verbatim quotation:

- **VERBATIM** — Official transcript, published article text, or filing. Quotable directly.
- **EDITED** — The source states it was edited (e.g., "edited for clarity and length"). **Cannot support verbatim quotation** — use indirect speech, or quote with an explicit note that the source is an edited transcript.
- **ASR** — Machine speech-to-text with no human correction and no audio available for adjudication. Expect corrupted names and terms. Quote only with the bracket convention, and never claim verbatim accuracy.
- **EXTRACTED** — Text pulled from a PDF (layout artifacts possible, content faithful). Quotable with care.

A source that is EDITED or ASR may still be T1 for access purposes, but the case must not assert that its quotations are verbatim.

---

## Primary Interviews & Transcripts

| # | Source | Tier | Date | Speakers | Independence | Local File | Key Content |
|---|--------|------|------|----------|--------------|------------|-------------|
| P1 | [The Supply Side: Supply chain innovation key to better customer service](https://talkbusiness.net/2022/05/the-supply-side-supply-chain-innovation-key-to-better-customer-service/) (Talk Business & Politics, Kim Souza) | T2 | 2022-05-21 (talk on 2022-04-26) | **David Guggina** (then SVP Innovation & Automation, Walmart U.S.); Scott Donahue | INDEPENDENT (journalist reporting a public talk) | `transcripts/2022-05-21_TalkBusiness_Souza_Guggina-supply-chain-innovation.md` | Protagonist quotes on automation ("we cannot solve them alone"), Mobius digital twin, goal of a fully automated supply chain. Does not name Symbotic. Reporter's rendering, not an official transcript. |
| P3 | [The Supply Side: Guggina brings youth, nontraditional experience to Walmart U.S. job](https://talkbusiness.net/2026/01/the-supply-side-guggina-brings-youth-nontraditional-experience-to-walmart-u-s-job/) (Talk Business & Politics, Kim Souza) | T2 | 2026-01-30 | David Guggina (podcast and LinkedIn quotes); Alan Ellstrand; Jason Goldberg | INDEPENDENT (section sponsored by HRG) | `transcripts/2026-01-30_TalkBusiness_Souza_Guggina-profile.md` | **Protagonist background:** age 40, youngest Walmart U.S. CEO; ex-Amazon (2007 to 2018); GM and Anheuser-Busch; Purdue; managed automation and robotics investments across 270 facilities; never ran a store; started Feb 1, 2026. |
| P4 | Walmart Q4 FY2026 earnings call ([Motley Fool transcript](https://www.fool.com/earnings/call-transcripts/2026/02/19/walmart-wmt-q4-2026-earnings-call-transcript)) | T2 | 2026-02-19 | John Furner, John David Rainey, **David Guggina** | COMPANY (management statements) | `transcripts/2026-02-19_Walmart_Q4-FY26-earnings-call_excerpts.md` | Capex ~3.5% of sales in FY27, automation spend at peak; ~60% of U.S. stores get some freight from automated DCs; ~50% of e-com FC volume automated; Guggina "investing with confidence in automation." **ASR transcript** (spells Guggina "Gagina"; speaker labels unreliable). Official corrected transcript returned 403. |
| P2 | [How Walmart is rewriting what retail can be](https://www.fastcompany.com/video/91608772/how-walmart-is-rewriting-what-retail-can-be) (Fast Company video) | T3 | 2026-09-16 | **David Guggina** (Walmart U.S. CEO) | INDEPENDENT host | `transcripts/2026-09-16_FastCompany_Guggina-video_PENDING-TRANSCRIPT.md` | **Not usable yet:** video only, no transcript; Claude cannot watch video. Needs Shy's transcript or timestamped quotes. |

---

## Financial Sources

| # | Source | Tier | Date | Type | Independence | Local File | Key Data |
|---|--------|------|------|------|--------------|------------|----------|
| F2 | [Symbotic Inc. Form 10-K, FY ended Sep 26, 2026](https://www.sec.gov/Archives/edgar/data/0001837240/000183724026000049/sym-20260926.htm) | T1 (excerpts) | 2026-11-23 | SEC Form 10-K | COMPANY (Symbotic; legally required disclosure) | `financial/2026-11-23_Symbotic_10-K_FY2026_excerpts.md` | Walmart ~87% of FY26 revenue and ~47% of $22.3B backlog; relationship since 2015, MAA 2017, amended Apr 2021 (25 of 42 RDCs), A&R 2022 (all 42); ASR acquired from Walmart Jan 2025; 400 micro-fulfillment systems; 84 systems in deployment (50 prior year); revenue $2.805B (FY25 $2.247B); operating income $100.2M (FY25 loss $80.8M). |
| F1 | [Symbotic Inc. Form 8-K: Enterprise Master Automation Agreement with Walmart](https://www.sec.gov/Archives/edgar/data/1837240/000119312526437874/d182210d8k.htm) | T1 | 2026-10-29 | SEC Form 8-K (Item 1.01) | COMPANY (Symbotic; legally required disclosure) | `financial/2026-10-29_Symbotic_8-K_Walmart-Enterprise-Master-Automation-Agreement.md` | ~$6B initial additional commitment (not reducible without mutual consent); $125M R&D (DPA); U.S. + select Americas markets; backlog up to $6.92B; **in addition to** the May 2022 and Jan 2025 agreements; board recommendation right (>5% equity) and two observers (>50% of revenue); restriction on selling to a "specified company"; termination terms. VERBATIM. |

---

## News Coverage

| # | Source | Tier | Date | Publication | Author | Independence | Key Content |
|---|--------|------|------|-------------|--------|--------------|-------------|
| N2 | [Walmart and Symbotic Expand Commercial Agreement to Support Supply Chain Transformation](https://www.symbotic.com/news/walmart-and-symbotic-expand-commercial-agreement-to-support-supply-chain-transformation/) (full text: `news/2026-10-29_Symbotic-PR_Walmart-expanded-agreement.md`) | T1 | 2026-10-29 | Symbotic press release (joint with Walmart) | Symbotic Inc. | COMPANY (Symbotic and Walmart) | Expanded agreement: 25 U.S. RDCs, initial commitment of about $6B over several years, BreakPack and SymMicro. Quotes from Rick Cohen (Symbotic CEO) and Rob Montgomery (Walmart EVP, U.S. Supply Chain Ops). VERBATIM. |
| N3 | [Walmart Expands Symbotic Automation Use In Ecommerce Sites](https://supplychaindigital.com/news/walmart-expands-symbotic-ai-robotics-use-in-e-commerce-sites) (notes: `news/2026-11-06_SupplyChainDigital_Edstrom_Walmart-expands-Symbotic.md`) | T2 | 2026-11-06 | Supply Chain Digital (trade press) | Nick Edstrom | INDEPENDENT (trade press; quotes reused from N2) | Adds $125M development commitment, board observer rights at >50% revenue, Jan 2025 ASR sale to Symbotic, 42-DC 2030 target, cellumation acquisition. **Subtitle says 42 DCs, body says 25** (internal contradiction). New figures need SEC confirmation. |
| N4 | [Chain Reaction: We're Partnering with Symbotic to Bring High-Tech Automation to Our Supply Chain](https://corporate.walmart.com/news/2021/07/14/chain-reaction-were-partnering-with-symbotic-to-bring-high-tech-automation-to-our-supply-chain) (full text: `news/2021-07-14_Walmart_Metzger_Chain-Reaction-Symbotic.md`) | T1 | 2021-07-14 | Walmart corporate site | Joe Metzger, EVP Supply Chain Ops, Walmart U.S. | COMPANY | Original rollout: testing since 2017 in Brooksville, Fla.; plan for 25 of 42 RDCs; editor's note: expanded to all 42 on May 23, 2022. Walmart's stated rationale (capacity, accuracy, store-ready pallets, associate work). VERBATIM. |
| N5 | [Walmart commits $6B to up distribution center automation with Symbotic](https://www.supplychaindive.com/news/walmart-commits-6b-to-up-distribution-center-automation-with-symbotic/873356/) (notes: `news/2026-11-02_SupplyChainDive_Garland_Walmart-commits-6B.md`) | T2 | 2026-11-02 | Supply Chain Dive | Max Garland (Lead Reporter) | INDEPENDENT | Confirms N2 terms; cites a securities filing for $125M R&D commitment and purchase scope (U.S. and select Americas markets); Furner (Feb 2026) said supply-chain capex likely to peak within two years; SymMicro store install (Aug 2026). |
| N6 | [Walmart, Symbotic Expand Automation Capabilities To Distribution Centers](https://www.retailtouchpoints.com/news/walmart-symbotic-expand-automation-capabilities-to-distribution-centers/622084/) (notes: `news/2026-11-16_RetailTouchPoints_Hickey_Walmart-Symbotic-expand.md`) | T2 | 2026-11-16 | Retail TouchPoints | James Hickey | INDEPENDENT publisher, but **rewrite of N2 press release** | No new facts. Duplicate of N2; does not count as a separate substantive source. |
| N7 | [Walmart commits $6 billion to expand Symbotic deal](https://www.reuters.com/technology/walmart-commits-6-billion-expand-symbotic-deal-2026-10-29/) | T3 | 2026-10-29 (from URL) | Reuters | Unknown | INDEPENDENT (wire service) | **Could not be read:** Reuters showed a bot check (HTTP 401) that Claude cannot pass. Needs the text saved by Shy before it can be used. |
| N8 | [Walmart's troubles with automation](https://www.supermarketnews.com/grocery-technology/walmart-s-troubles-with-automation) (notes: `news/2026-10-09_SupermarketNews_Hamstra_Walmart-troubles-with-automation.md`) | T2 | 2026-10-09 | Supermarket News | Mark Hamstra | INDEPENDENT (secondary account of the WSJ report) | **Critical view:** WSJ reported "problems have multiplied" (oversized boxes, robot breakdowns, retrofitting 1980s-90s buildings, many vendors); higher engineer and electricity costs ($800K vs. $250K/month at an automated grocery DC); ~$1B on store e-com automation since 2016; Walmart statement "New technology is never perfect on day one." Dates Alert Innovation sale to 2023, **conflicting with Symbotic 10-K (Jan 2025)**. |
| N1 | **(Off-topic: Walmart AI and OpenAI, not Symbotic)** [What Does Walmart's Partnership With OpenAI Mean For Retail](https://www.forbes.com/sites/arafatkabir/2025/10/22/what-does-walmarts-partnership-with-openai-mean-for-retail/) (notes: `news/2025-10-22_Forbes_Kabir_Walmart-OpenAI-partnership.md`) | T2 | 2025-10-22 | Forbes (contributor post) | Arafat Kabir | INDEPENDENT (opinion/analysis by a contributor, not staff reporting) | Walmart and OpenAI ChatGPT shopping partnership; analyst quotes (Mizuho's David Bellinger, Optimal Advisory's David Schick); data-sharing tension (author's speculation); associate AI training. Several figures unsourced. Not about Symbotic. |

---

## Industry & Analyst Reports

| # | Source | Tier | Date | Publisher | Independence | Local File | Key Data |
|---|--------|------|------|-----------|--------------|------------|----------|
| R1 | [Interact Analysis bumps up its warehouse automation market forecast](https://www.mmh.com/article/interact_analysis_bumps_up_its_warehouse_automation_market_forecast/Technology) (Roberto Michel) | T2 | 2026-01-13 | Modern Materials Handling, reporting Interact Analysis | INDEPENDENT publication; Interact Analysis sells research | `reports/2026-01-13_MMH_Interact-Analysis-warehouse-automation-forecast.md` | 2024 revenue +1%; grocery +~20%, parcel -~15%; 2025 orders +7%; U.S. 2025 orders +12% (6 pts price/tariffs); 2026 orders +6%; greenfield projects drive the market. |
| R2 | [Amazon launches a new AI foundation model to power its robotic fleet and deploys its 1 millionth robot](https://www.aboutamazon.com/news/operations/amazon-million-robots-ai-foundation-model) | T2 | ~2025-07-01 (TechCrunch coverage date) | Amazon | COMPANY (competitor) | `reports/2025-07_Amazon_million-robots-DeepFleet.md` | 1M robots across 300+ facilities; robotics since 2012; DeepFleet improves fleet travel time 10%; 700K+ employees upskilled since 2019; Shreveport next-gen FC needs 30% more maintenance/engineering staff. |
| R3 | [Robotic picking market to reach $4.6 billion in 2030](https://www.mmh.com/article/robotic_picking_market_to_reach_4.6_billion_in_2030/Technology) | T2 | 2026-09-08 | Modern Materials Handling (reporting Interact Analysis) | INDEPENDENT publication; analyst firm is INTERESTED | `reports/2026-09-08_MMH_Interact-Analysis-robotic-picking-market.md` | Robotic picking $1.7B in 2025 (5% of total warehouse automation market, implying roughly $34B total, our arithmetic); $4.6B by 2030. Added after the independent verifier flagged an unsourced market-size range. |

---

## Other Sources

| # | Source | Tier | Date | Type | Independence | URL/File | Key Content |
|---|--------|------|------|------|--------------|----------|-------------|
| O1 | **(Off-topic background)** 5 Ways Walmart is using AI [Case Studies] [2026] | T3 | Undated | Blog explainer (no author, no citations) | INTERESTED (DigitalDefynd sells online courses; page links to its course listings) | [digitaldefynd.com](https://digitaldefynd.com/IQ/walmart-using-ai-case-studies/); notes: `reports/DigitalDefynd_5-Ways-Walmart-is-using-AI.md` | Generic overview of five Walmart AI uses (forecasting, shelf vision, routing, recommendations, pricing). No figures, names, dates or sources. Background only; not citable for facts. Not about Symbotic. |

---

## Source Credibility Notes

| Source Type | Typical Credibility | Typical Tier | Notes |
|-------------|-------------------|--------------|-------|
| SEC Filings | Highest | T1 | Legally required accuracy |
| Direct Interviews | High | T1 | First-hand accounts, verify transcript accuracy |
| Earnings Calls | High | T1-T2 | Official statements; T1 if full transcript available |
| Major Publications | Medium-High | T1-T2 | T1 if full text downloaded; T2 if paywalled |
| Company Blog/PR | Medium | T1-T2 | Self-reported; useful for quotes and dates |
| Industry Reports | Medium-High | T1-T2 | T1 if full report; T2 if excerpts only |
| Social Media | Low | T3 | Verify independently before citing |
| AI-generated claims | Unverified | T3 | Must be sourced before publication |
| Sponsored podcasts/webinars | Medium | T1-T2 | Check for a sponsor read; classify INTERESTED and name the sponsor |
| Consultancy interviews/reports | Medium-High | T1-T2 | INTERESTED when the firm summarizes its own research or sells related services |
| Vendor technical content | Medium | T2-T3 | INTERESTED by construction; useful for product facts, not for market claims |

---

*Updated by `/add-sources`. Last updated: 2026-12-15.*
