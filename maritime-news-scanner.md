---
name: "maritime-news-scanner"
version: "1.1.0"
author: "pbenecki-code"
created: "2026-02-16"
updated: "2026-02-17"
tags:
  - "maritime"
  - "news"
  - "scanner"
  - "journalism"
  - "tme"
content_type: "skill"
output_format: "txt"
output_path: "/mnt/user-data/outputs/"
description: >
  Use this skill when Paul asks for a roundup of recent maritime news,
  a daily news scan, story leads, or anything related to finding
  breaking/recent maritime industry stories. This skill defines the
  search strategy, source list, topic taxonomy, and output format for
  scanning the web for maritime news stories from the past four days
  that align with the editorial focus of The Maritime Executive. It
  incorporates English and foreign-language sources, verifies claims,
  and flags stories by editorial relevance. Results are automatically
  exported as a timestamped text file.
---

# Maritime News Scanner

## Purpose

Perform a systematic scan of maritime industry news from the past four days (or a user-specified time window), producing a structured briefing of story leads organized by topic area. The scan should mirror the editorial priorities of **The Maritime Executive** (maritime-executive.com) and draw from both English-language and foreign-language sources to surface stories competitors may miss.

***

## When to Use This Skill

- Paul asks for "today's maritime news," "what's happened in the last few days," "any breaking maritime stories," "story leads," "news scan," or similar
- Paul asks to find stories on specific maritime topics (e.g., "anything on Navy shipbuilding today?")
- Paul asks for foreign-language maritime coverage on a topic
- Paul wants a daily briefing or story list to share with Allan or Tony

***

## Freshness Cutoff

**Only include stories published within the last four calendar days from the date the scan is run.** Stories older than four days should be excluded from the briefing unless Paul specifically asks for a longer time window. When in doubt, check the publication date in search results and drop anything outside the window.

***

## TME Deduplication Rule -- MANDATORY FOR EVERY STORY

Before including **any** story in the briefing -- regardless of size, topic, or source -- verify whether TME has already published coverage. **No story may be included without a dedup check.** To do this:

1. **During all search rounds**, note any results from maritime-executive.com that appear organically in search results.
2. **For EVERY story** that is a candidate for the briefing, run a dedicated TME site search:
   - `site:maritime-executive.com [vessel name OR company name OR key proper noun]`
   - If the first search doesn't return a clear match, try a second search with different keywords (e.g., alternate vessel name, topic keywords, or a person's name from the story).
3. **If TME has already published the story and there is no material update beyond what TME covered, EXCLUDE the story from the briefing entirely.** Do not include it even as a "TME already covered" note -- it simply should not appear.
4. If TME covered the story but there is a **material update** (new data, a follow-on event, a legal filing, a new official statement, etc.), include the story and clearly note: "TME covered [original angle] on [date] -- new development: [what changed]."

**Common dedup failure modes to avoid:**
- **Same-day coverage**: TME may publish a story the same day it breaks. Always check, even for stories that seem brand new -- TME's turnaround can be fast.
- **Keyword mismatch**: A TME article may use different keywords than the original source. Search on the most distinctive proper nouns (vessel names, company names, location names) not generic topic words.
- **Multiple TME articles on one topic**: TME may have covered the background but not the latest development. Read the TME headline/snippet carefully to see whether the specific development you found is new.

The goal is to give Paul a list of stories he hasn't already published, not a recap of his own site.

***

## Editorial Focus Areas (Topic Taxonomy)

Organize all results into these categories, which reflect TME's coverage priorities. Not every scan will have stories in every category -- only include categories with actual results.

### Tier 1 -- Core Coverage (always search)
1. **Naval / Defense** -- US Navy shipbuilding, fleet readiness, unmanned systems, naval procurement, SECNAV/CNO policy, allied naval developments, Coast Guard operations
2. **Shipping & Trade** -- Container shipping, bulk/tanker markets, freight rates, carrier alliances, blank sailings, port volumes, trade route shifts, **fuel supply chain and energy logistics** (refinery closures, fuel import patterns, bunkering)
3. **Accidents & Incidents** -- Collisions, groundings, sinkings, fires, pollution events, SAR operations, casualty investigations, NTSB/MAIB reports, **allisions (vessel strikes on fixed objects/moored vessels)**
4. **Trade Policy & Regulation** -- Tariffs, sanctions (Russia, Iran, Venezuela), IEEPA/Supreme Court developments, FMC enforcement, customs policy, USMCA, **Jones Act enforcement and workarounds** (cabotage trade routing, foreign-flag vs. Jones Act tanker economics)
5. **Geopolitical / Maritime Security** -- Red Sea/Houthi, Strait of Hormuz, South China Sea, Panama Canal politics, dark fleet/sanctions evasion, piracy, narco-trafficking at sea, **energy blockades and fuel diplomacy** (Cuba fuel crisis, Russia/Iran oil shipments under sanctions pressure, tariff threats on oil-supplying nations)

### Tier 2 -- Industry & Technology (always search at least one query per category)

**NOTE**: Every Tier 2 category should get at least one dedicated search per scan. These are not optional -- major shipbuilding orders, cruise fleet expansions, and port acquisitions are core TME stories that break outside maritime trade press (via corporate PRs, Bloomberg, financial wires).

6. **Shipbuilding & Newbuilds** -- Orders, deliveries, yard capacity, Korean/Chinese/European yards, US shipyard revitalization, Jones Act fleet, **cruise ship orders** (Fincantieri, Meyer Werft, Chantiers de l'Atlantique), **UK shipbuilding industry** (yard closures, administration, Innovate UK-backed programs, National Shipbuilding Strategy)
7. **Decarbonization & Environment** -- Alternative fuels (methanol, ammonia, LNG), emissions regulations (EU ETS, IMO), green corridors, shore power, ballast water
8. **Offshore Energy** -- Oil & gas, offshore wind, Jones Act implications for energy, BOEM permitting
9. **Maritime Technology** -- Connectivity/satcom, autonomous vessels, digital twins, AI in shipping, classification society developments
10. **Cruise & Passenger** -- Cruise industry news, ferry operations, passenger vessel safety, **fleet orders and newbuild contracts**

### Tier 3 -- Supplementary
11. **Labor & Workforce** -- Seafarer shortages, shipyard workforce, maritime training, union developments
12. **Ports & Infrastructure** -- Port investment, terminal operations, intermodal connections, dredging, **port/logistics M&A and acquisitions** (private equity, infrastructure funds buying port operators, terminal consolidation)
13. **Humanitarian / Miscellaneous** -- Naval humanitarian missions, maritime heritage, notable personalities

***

## Source List & Search Strategy

### Priority Sources

The following sources should be targeted first and given the most search attention. Structure searches to maximize coverage of these outlets:

#### Priority Maritime Trade Press
| Source | URL | Notes |
|---|---|---|
| **gCaptain** | gcaptain.com | Broad maritime coverage, strong on incidents and Navy |
| **MarineLink** | marinelink.com | Industry news, technology, shipbuilding |
| **TradeWinds** | tradewindsnews.com | Paywalled but snippets contain leads |
| **Splash 24/7** | splash247.com | Asia-weighted, good scoops, opinion |
| **USNI News** | news.usni.org | Essential for Navy/defense coverage |
| **WorkBoat** | workboat.com | US inland/coastal, Jones Act fleet |
| **Journal of Commerce** | joc.com | Ports, container shipping, trade policy |

#### Priority General News
| Source | URL | Notes |
|---|---|---|
| **BBC** | bbc.com | Breaking maritime incidents, geopolitical |
| **New York Times** | nytimes.com | Major policy, features |
| **Wall Street Journal** | wsj.com | Trade policy, business, shipping markets |
| **Washington Post** | washingtonpost.com | Policy, defense, regulation |
| **CNN** | cnn.com | Breaking news, major incidents |
| **Bloomberg** | bloomberg.com | Commodity shipping, tanker markets, energy logistics, Jones Act trade flows |
| **Reuters** | reuters.com | Wire service breaking news, often first on maritime incidents globally |

#### Priority X.com (Twitter) Accounts
Search these accounts/handles specifically for story leads and breaking commentary. Use queries like `site:x.com/[handle]` or `[handle name] maritime [topic]`:

| Handle | Who | Why |
|---|---|---|
| **@BartGonnissen** | Bart Gonnissen | Maritime industry commentary and news leads; often first to flag European vessel incidents |
| **@DeptofWar** | Department of War | Defense/naval news and maritime incidents; fast-moving source for breaking events |
| **@Michellewb_** | Michelle Bockmann | Shipping/tanker market intelligence |
| **@mercoglianos** | Sal Mercogliano | Maritime historian/analyst, strong on Navy and incidents |
| **@auonsson** | August Önnson | Scandinavian/European maritime and defense |

#### Priority Scandinavian/European
| Source | URL | Notes |
|---|---|---|
| **Swedish Coast Guard** | kustbevakningen.se | Baltic/North Sea incidents, SAR, enforcement |

### Search Sequence

Execute web searches in the following order. Each search should use short, specific queries (1-6 words) with date qualifiers where helpful. Aim for **20-30 searches minimum** across all rounds to cover the topic taxonomy, priority sources, and late-breaking stories adequately.

#### Round 1 -- Priority English-Language Sources (always do)

Run searches targeting the priority sources above. Aim for **14-18 searches** in this round. Example query patterns:

| Search Query Pattern | Target Sources |
|---|---|
| `maritime shipping news [date range]` | gcaptain.com, splash247.com, marinelink.com |
| `site:gcaptain.com [current month year]` | gCaptain latest stories |
| `site:splash247.com [current month year]` | Splash 24/7 latest |
| `US Navy shipbuilding news [month year]` | news.usni.org, defensenews.com |
| `maritime accident incident [month year]` | gcaptain.com, shipwrecklog.com |
| `trade policy tariffs shipping ports [month year]` | joc.com, wsj.com |
| `Coast Guard maritime enforcement [month year]` | news.uscg.mil, workboat.com |
| `maritime shipping site:nytimes.com OR site:wsj.com [month year]` | Major newspaper coverage |
| `Jones Act shipping fuel tanker [month year]` | **MANDATORY** -- catches cabotage workarounds, fuel trade routing stories, refinery-related shipping |
| `shipping fuel energy Bloomberg [month year]` | **MANDATORY** -- Bloomberg commodity/energy shipping coverage |
| `cruise ship order newbuild Fincantieri [month year]` | **MANDATORY** -- catches cruise fleet expansion orders, which are major shipbuilding stories often announced via corporate PR wires rather than maritime trade press |
| `shipbuilding order delivery [month year]` | **MANDATORY** -- catches newbuild contracts, yard orders, and delivery milestones across all vessel types |
| `port logistics acquisition M&A [month year]` | **MANDATORY** -- catches private equity/infrastructure fund acquisitions of port operators and logistics companies (e.g., Macquarie, Brookfield, DP World deals) |
| `Cuba oil fuel crisis shipping [month year]` | **MANDATORY** -- catches fuel diplomacy stories involving Russia, Venezuela, Cuba sanctions pressure, tanker interdiction threats |
| `Russia oil tanker port incident [month year]` | **MANDATORY** -- catches Russian port incidents, dark fleet activity, sanctions enforcement at Russian export terminals |
| `UK shipbuilding shipyard administration [month year]` | **MANDATORY** -- catches UK yard closures, Innovate UK-backed maritime programs, National Shipbuilding Strategy developments |
| `LNG terminal shipping ice port [month year]` | **MANDATORY** -- catches seasonal disruptions to energy shipping (Baltic ice, port access issues, icebreaker failures) |
| `site:kustbevakningen.se` | **MANDATORY** -- Swedish Coast Guard breaking incidents (Swedish-language; translate key findings) |
| `site:marinelink.com [current month year]` | **MANDATORY** -- MarineLink latest; fast Reuters/AP pickup for breaking port/shipping news |

Also check these X.com accounts for story leads:
- Search: `site:x.com/mercoglianos` or `Sal Mercogliano maritime`
- Search: `site:x.com/BartGonnissen` or `Bart Gonnissen shipping`
- Search: `site:x.com/DeptofWar` or `Department of War maritime`
- Search: `site:x.com/Michellewb_` or `Michelle Bockmann tanker`
- Search: `site:x.com/auonsson` or `August Önnson maritime`

Also search these additional sites when relevant:
- **eWorldship.com** (Chinese-origin maritime news in English) -- search: `eworldship maritime news`
- **VesselTracker** (vesseltracker.com) -- search: `vesseltracker vessel news`
- **Seatrade Maritime** (seatrade-maritime.com)
- **Lloyd's List** (lloydslist.com) -- paywalled but headlines useful
- **Offshore Energy** (offshore-energy.biz)
- **Hellenic Shipping News** (hellenicshippingnews.com)
- **Marine Insight** (marineinsight.com) -- strong incident/accident coverage, often picks up Reuters wire stories quickly
- **Cruise Industry News** (cruiseindustrynews.com) -- dedicated cruise fleet order and delivery tracking
- **OilPrice.com** (oilprice.com) -- energy/tanker market stories, sanctions, fuel diplomacy
- **The Loadstar** (theloadstar.com) -- container shipping, logistics, freight rates

#### Round 2 -- Foreign-Language Sources (always do at least 6-8 searches)

**CRITICAL**: Foreign-language maritime press routinely breaks stories that never reach English-language outlets, especially port incidents, allisions, and regional regulatory developments. These are high-value scoops for TME. Always run these searches -- do not skip them even when Round 1 returns many results.

| Language | Search Query Pattern | Key Sources |
|---|---|---|
| **Spanish** | `noticias marítimas [month year] buques navieras` | mundomaritimo.cl, dataportuaria.ar, globalports.com.ar, infobae.com (maritime), actualidadmp.com |
| **German** | `Schifffahrt Nachrichten [month year] Hafen Reederei` | hansa-online.de, schiffundhafen.de, binnenschifffahrt-online.de, schifffahrtundtechnik.de |
| **French** | `actualités maritimes [month year] navire port` | lemarin.fr, meretmarine.com |
| **Norwegian/Scandinavian** | `skipsfart nyheter [month year]` | sysla.no, maritimt.com, shippingwatch.com |
| **Turkish** | `deniz kazası gemi [month year]` or `denizcilik haberleri [month year]` | **MANDATORY** -- denizhaber.com, haberdenizde.com, denizhaber.net. Turkey operates one of the largest merchant fleets globally; Turkish maritime press breaks Mediterranean/Black Sea/Adriatic incidents before English-language outlets |
| **Croatian/Balkan** | `pomorska nezgoda brod [month year]` or `brodolom luka [month year]` | novilist.hr, morski.hr, hina.hr. The Adriatic is a major shipping corridor; Croatian sources break Adriatic port incidents |
| **Russian** | `танкер порт авария [month year]` or `морские новости [month year]` | **MANDATORY** -- Russian maritime/energy press covers incidents at Russian export terminals (Ust-Luga, Novorossiysk, Primorsk, Kozmino) that rarely appear in English-language outlets. Also catches dark fleet movements, sanctions evasion logistics, and Russian oil diplomacy (Cuba, India routes). Key sources: tass.ru, interfax.ru (some English editions available) |
| **Korean** | `해운 조선 뉴스 [month year]` | economy.ac (English edition), koreaherald.com (shipping) |
| **Chinese** | `航运 新闻 [month year]` | eworldship.com, cnss.com.cn |
| **Japanese** | `海運 造船 ニュース [month year]` | Available via web search |
| **Greek** | `ναυτιλία νέα [month year]` | naftemporiki.gr, capital.gr (shipping section) |
| **Hebrew/Israeli** | `ספנות ישראל חדשות [month year]` or search English: `Israel shipping news Calcalist Globes` | **MANDATORY when Israeli maritime stories are active** -- en.globes.co.il, calcalistech.com, israelhayom.com. Israeli business press breaks ZIM, port authority, and defense maritime stories before English-language outlets |
| **Italian** | `cantiere navale ordine nave [month year]` | Catches Fincantieri orders, Italian yard news from Italian business press |

**ALSO MANDATORY -- Foreign-language incident sweep**: Run at least one search specifically for maritime accidents in foreign languages:
- `gemi kazası [month year]` (Turkish -- vessel accident)
- `collision navire port [month year]` (French -- vessel collision at port)
- `танкер авария порт [month year]` (Russian -- tanker accident at port)
- `Eisbrecher Hafen LNG [month year]` (German -- icebreaker port LNG, catches Baltic energy disruptions)

**Note:** For foreign-language results, provide a brief English summary of each story's key facts. Flag the original language in parentheses.

#### Round 3 -- TME Dedup Check & Topic-Specific Deep Dives

Before finalizing the briefing:

1. **Run a TME site search for EVERY candidate story** -- For each story that emerged from Rounds 1-2, run `site:maritime-executive.com [key proper noun]`. Use vessel names, company names, or location names -- not generic topic keywords. If the first search is inconclusive, try a second search with alternate keywords. **No story may be included without at least one TME site search.**
2. **Run additional targeted searches** for any Tier 1 topics that returned thin results. For example:
   - `Red Sea Houthi shipping [month year]`
   - `Russia sanctions tanker dark fleet`
   - `Panama Canal CK Hutchison`
   - `offshore wind Jones Act`
   - `refinery closure California fuel imports shipping` (catches energy logistics/Jones Act workaround stories)
   - `port allision vessel collision museum ship` (catches unusual/colorful incident stories)
   - `Cuba oil Russia humanitarian shipping` (catches fuel diplomacy/sanctions evasion stories)
   - `Fincantieri Meyer Werft cruise ship order` (catches cruise newbuild announcements from corporate PR wires)
   - `port acquisition infrastructure fund` (catches Macquarie/Brookfield/DP World-type deals)
   - `UK shipyard closure administration innovation` (catches small UK shipbuilder failures, Innovate UK programs)
   - `Baltic LNG ice icebreaker terminal` (catches seasonal energy shipping disruptions)

#### Round 4 -- Late-Breaking Check (always do)

**Run this round last, immediately before compiling the briefing.** Its purpose is to catch same-day breaking stories that were not yet indexed during Rounds 1-3. Run 2-3 broad, time-sensitive searches:

| Search Query Pattern | What It Catches |
|---|---|
| `maritime news today` or `shipping news today` | Same-day breaking stories across all sources |
| `ship fire collision grounding today [year]` | Breaking incidents that haven't reached trade press yet |
| `port attack strike maritime today [year]` | Geopolitical/security events affecting ports or shipping |

Also re-check `site:kustbevakningen.se` and `site:marinelink.com` if the scan has been running for a while -- these sources update frequently throughout the day.

**Why this matters:** Maritime incidents (fires, groundings, drone strikes) often break on weekends or overnight via coast guard agencies, X.com accounts, and wire services (Reuters/AP) hours before the maritime trade press picks them up. Without a late-breaking pass, the scan can miss stories that are already live by the time the briefing is delivered.

***

## Output Format

Present results as a structured briefing. Use this format:

```
### [Category Name]

**[Headline/Story Summary]** ([Source], [Date]):
[2-4 sentence summary of the story with key facts, names, and figures.]
Source links:
- [URL 1]
- [URL 2] (if multiple sources)

**[Next story...]**
```

### Output Rules

1. **Lead with the most newsworthy stories** -- breaking events, accidents, major policy announcements come first
2. **Include source and date** for every item
3. **Include source URLs** for every item -- list all relevant URLs found during the scan under each story so Paul can click through. If multiple sources covered the same story, include the best 2-3 URLs.
4. **Flag foreign-language sources** with the language in parentheses: e.g., "(Turkish, *DenizHaber*)"
5. **Note when a story is only available from a single source** -- this may warrant verification
6. **Distinguish between confirmed reporting and unverified claims** -- if a striking claim (like a specific statistic) appears in only one source with no attribution, flag it
7. **Keep summaries concise** -- 2-4 sentences per story, focusing on the who/what/where/when
8. **Do NOT include stories TME has already covered** unless there is a material update (see TME Deduplication Rule)
9. **Do NOT include stories older than four days** unless Paul specifies a longer window

***

## Auto-Export

After completing the briefing, **automatically export the full briefing as a timestamped plain-text file** and present it to Paul. The process:

1. Generate the briefing content as described above.
2. Save the briefing to a `.txt` file named: `TME_News_Scan_[YYYY-MM-DD].txt` (using the scan date).
3. Save the file to `/mnt/user-data/outputs/`.
4. Use the `present_files` tool to deliver the file to Paul.
5. Do NOT ask Paul whether he wants the file -- just produce it automatically every time.

***

## Verification Protocol

When scanning produces a striking or unusual claim:

1. **Single-source claims**: Flag with "⚠️ Single source -- verify before use"
2. **Specific statistics without attribution**: Note the lack of sourcing (e.g., "The article claims X but does not cite a source for this figure")
3. **Foreign-language exclusive stories**: Note when a story has not appeared in English-language media -- this could mean it's a genuine scoop OR an unreliable report
4. **Cross-reference major breaking news** with at least one additional search to confirm

***

## Tone & Presentation

- Write in a **concise, newsroom briefing style** -- this is a working document for an editor, not a published piece
- Be direct and factual -- Paul knows the industry and doesn't need basic concepts explained
- Use natural prose, not excessive bullet points or formatting
- If a story connects to something Paul has covered or discussed before, note the connection briefly
- Maritime-specific terminology is fine -- Paul is a working maritime journalist with hands-on experience

***

## Example Invocation

**User:** "Hey Claude, can you do a quick scan of maritime news?"

**Claude's process:**
1. Read this SKILL.md
2. Execute Round 1 searches (14-18 queries targeting priority English-language sources, mandatory site searches, Jones Act/energy searches, cruise/shipbuilding orders, port M&A, Cuba energy, UK shipbuilding, Baltic LNG, Russian port incidents, and X.com accounts)
3. Execute Round 2 searches (6-8 foreign-language queries including MANDATORY Turkish, Croatian/Balkan, and Russian searches, plus foreign-language incident sweep including German icebreaker/LNG queries)
4. Execute Round 3 -- TME dedup check for EVERY candidate story (one `site:maritime-executive.com` search per story, with alternate keyword retry if inconclusive) and deep dives on thin topics
5. Execute Round 4 -- Late-breaking check (2-3 broad same-day queries)
6. Filter out stories older than four days
7. Filter out stories TME has already covered (unless material update) -- **stories that fail dedup are silently dropped, not listed**
8. Organize results by topic taxonomy
9. Present structured briefing with sources, URLs, and links under each story
10. Flag any single-source or unverified claims
11. Auto-export briefing as timestamped .txt file and present to Paul

**User:** "Anything on Navy shipbuilding today?"

**Claude's process:**
1. Read this SKILL.md
2. Execute targeted searches: `US Navy shipbuilding news [today's date]`, `SECNAV Navy budget`, `Columbia class submarine`, `shipyard workforce`
3. Check USNI News, Defense News, gCaptain defense section
4. Check Korean sources for allied shipbuilding developments
5. Check @mercoglianos and @auonsson on X for commentary
6. Filter against TME's existing Navy/shipbuilding coverage
7. Present focused briefing on Naval/Defense category only
8. Auto-export as .txt file

***

## Lessons Learned (Failure Modes from Past Scans)

This section documents known failure modes from previous scan sessions and how to avoid them. **Read these before every scan.**

### 1. TME dedup misses on same-day stories
**Problem**: TME published Hapag-Lloyd/ZIM acquisition coverage the same day the scan ran, but the scan did not detect it and included the story as "uncovered."
**Root cause**: The dedup check either wasn't run for this story or used overly generic keywords. TME can turn stories around within hours.
**Fix**: Run `site:maritime-executive.com [company name]` for EVERY story, not just ones that seem old. Use the most distinctive proper noun (company name, vessel name) as the search term. If the first search is inconclusive, try a second search with alternate keywords.

### 2. Stories already covered by TME included in briefing
**Problem**: Blue Water Autonomy Liberty Class and VLCC Veronica III seizure were included as "new leads" despite TME having published both stories days earlier.
**Root cause**: The dedup protocol was not applied rigorously to these stories. The skill said to check "major stories" -- but ALL stories need checking.
**Fix**: The dedup rule now mandates a TME site search for EVERY candidate story, with no exceptions. Stories that TME has covered are silently dropped from the briefing.

### 3. Foreign-language-only incident stories missed
**Problem**: The freighter Deniz Akay struck Tito's museum ship Galeb at Rijeka, Croatia -- a colorful, highly newsworthy incident. The story appeared only in Turkish (denizhaber.com, haberdenizde.com) and Croatian (novilist.hr, rijekadanas.com, hina.hr) media. The scan missed it because it did not search Turkish or Croatian/Balkan sources.
**Root cause**: The original foreign-language search list did not include Turkish or Croatian. Turkey and Croatia are major maritime nations (Turkey has one of the world's largest merchant fleets; Croatia borders the Adriatic shipping corridor).
**Fix**: Turkish and Croatian/Balkan sources are now MANDATORY in Round 2. A dedicated foreign-language maritime incident sweep has been added.

### 4. Business/energy press stories with maritime angles missed
**Problem**: Bloomberg's story on California importing gasoline via the Bahamas to circumvent Jones Act tanker costs -- a natural TME story touching Jones Act, tanker markets, refinery closures, and cabotage law -- was missed because the scan didn't search Bloomberg/business press for energy logistics stories.
**Root cause**: The scan focused on maritime trade press and did not have a dedicated search for energy/fuel shipping, Jones Act workarounds, or commodity trade routing.
**Fix**: Bloomberg and Reuters are now listed as priority general news sources. A mandatory `Jones Act shipping fuel tanker` search and a `shipping fuel energy Bloomberg` search have been added to Round 1. The topic taxonomy now explicitly includes fuel supply chain logistics under "Shipping & Trade" and Jones Act workarounds under "Trade Policy & Regulation."

### 5. Cruise ship orders announced via corporate PR wires missed
**Problem**: NCLH announced a three-ship order with Fincantieri (Feb 16, 2026) -- a major shipbuilding story. The scan missed it because it had no dedicated cruise/shipbuilding order search.
**Root cause**: "Cruise & Passenger" was Tier 2 (optional) and the skill had no mandatory search for cruise newbuild orders. Cruise fleet orders are often announced via GlobeNewswire/PR Newswire before maritime trade press picks them up.
**Fix**: Tier 2 categories are now all mandatory for at least one search each. A mandatory `cruise ship order newbuild Fincantieri` search has been added to Round 1. "Cruise & Passenger" now explicitly includes fleet orders and newbuild contracts.

### 6. Follow-on developments to TME-covered stories missed
**Problem**: TME covered the Hapag-Lloyd/ZIM base deal, but the Israeli political opposition, worker strikes, Transportation Ministry review, and EU antitrust scrutiny were material new developments that warranted a separate follow-up.
**Root cause**: The dedup protocol only checked whether TME covered the story at all -- not whether material new developments had occurred since TME's coverage.
**Fix**: The dedup rule already allows for "material update" inclusions, but the scan should actively search for follow-on developments to major stories TME has recently covered (worker opposition, regulatory challenges, antitrust reviews, contract updates). When TME has covered a base story, run a follow-up search: `[company/vessel name] opposition OR antitrust OR review OR strike OR update`.

### 7. German icebreaker/LNG energy infrastructure story missed
**Problem**: The icebreaker Neuwerk broke down while clearing Baltic ice for LNG tanker access to Mukran terminal (Feb 13-14), stranding the LNG tanker Minerva Amorgos and disrupting Germany's largest LNG import terminal for weeks. A major energy security story.
**Root cause**: The skill had German-language searches but no dedicated search for LNG/energy infrastructure disruptions or icebreaker operations. The story broke via NDR (German public broadcaster) and was picked up by Russian/English outlets but not mainstream maritime trade press initially.
**Fix**: A mandatory `LNG terminal shipping ice port` search has been added to Round 1. German foreign-language incident sweep now includes `Eisbrecher Hafen LNG`. The topic taxonomy already covers energy logistics under "Shipping & Trade" but the search strategy didn't operationalize it.

### 8. Russian port incidents missed
**Problem**: Tanker Tony collided with a berth wall and crane at Ust-Luga (Feb 15) -- a key Russian oil export terminal. The story was covered by Reuters and gCaptain but was not surfaced by the scan.
**Root cause**: No dedicated search for Russian port incidents. Russian export terminals (Ust-Luga, Novorossiysk, Primorsk, Kozmino) are high-traffic, sanctions-relevant facilities where incidents have geopolitical significance.
**Fix**: A mandatory `Russia oil tanker port incident` search has been added to Round 1. Russian-language maritime searches have been added to Round 2 as MANDATORY. The foreign-language incident sweep now includes `танкер авария порт`.

### 9. Cuba fuel crisis / Russia oil diplomacy missed
**Problem**: Russia announced plans to ship oil to Cuba as "humanitarian aid" (Feb 12-13) amid Cuba's worst energy crisis in years, following US seizure of Venezuela's Maduro and Trump's executive order threatening tariffs on countries supplying oil to Cuba. A major geopolitical/maritime story with sanctions, tanker routing, and dark fleet angles.
**Root cause**: No dedicated search for Cuba energy crisis or Russia-Cuba oil shipments. The geopolitical/maritime security category didn't explicitly include energy blockades or fuel diplomacy.
**Fix**: A mandatory `Cuba oil fuel crisis shipping` search has been added to Round 1. "Geopolitical / Maritime Security" now explicitly includes energy blockades and fuel diplomacy. Multiple sources cover this (Moscow Times, OilPrice, Reuters, CiberCuba).

### 10. UK small shipbuilder failure missed
**Problem**: Coastal Workboats Scotland -- an Innovate UK-backed shipyard building the UK's first all-electric workboats, with Damen contracts -- went into administration (Feb 13). Five vessels unfinished, all jobs lost.
**Root cause**: No dedicated search for UK shipbuilding industry news. Small UK yard closures are reported in Scottish/UK business press (Daily Business, STV News, Scottish Business News) rather than maritime trade press.
**Fix**: A mandatory `UK shipbuilding shipyard administration` search has been added to Round 1. "Shipbuilding & Newbuilds" now explicitly includes UK shipbuilding industry (yard closures, Innovate UK programs, National Shipbuilding Strategy).

### 11. Port/logistics M&A deals missed
**Problem**: Macquarie Asset Management's AU$11.7 billion acquisition of Qube Holdings (Feb 15-16) -- Australia's largest ports and logistics operator -- was a major maritime infrastructure deal. Missed entirely.
**Root cause**: No dedicated search for port/logistics M&A. Infrastructure fund acquisitions of port operators (Macquarie, Brookfield, DP World) are reported in financial press (Bloomberg, CNBC, Australian financial media) not maritime trade press.
**Fix**: A mandatory `port logistics acquisition M&A` search has been added to Round 1. "Ports & Infrastructure" now explicitly includes port/logistics M&A and acquisitions. Bloomberg is already a priority general news source.

***

## Maintenance Notes

- **Source list should be updated periodically** -- maritime news sites come and go; verify URLs are still active
- **X.com accounts may change handles or go inactive** -- verify periodically
- **Topic taxonomy may shift** with industry developments -- e.g., if a major new regulatory regime takes effect, it may warrant its own category
- **Foreign-language source quality varies** -- Korean and German maritime press tend to be highly reliable; Turkish maritime press (denizhaber.com, haberdenizde.com) is generally reliable for incident reporting; some Spanish-language aggregators may repackage wire stories without independent reporting
- **Paywalled sources** (Lloyd's List, TradeWinds, JoC) are still useful for headlines and snippets even if full articles aren't accessible
- **Add new failure modes to Lessons Learned** whenever a scan misses a story Paul identifies -- this section is a living document
