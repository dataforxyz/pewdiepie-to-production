# Research & Annotated Sources — De PewDiePie a Producción (Dec 15, 2026)

All numbers below were verified from primary sources / live APIs on **December 10, 2026**. Designed to be cited directly on slides and shared as a companion reference page via QR code.

---

## 1. Security Patch Surge (Microsoft & Firefox)

### 1A. Microsoft Patch Tuesday — Annual & 2026 Monthly Explosion
- **Key Headline:** Microsoft patched **6,499 CVEs on Patch Tuesday in 2026** — **5.8x** 2025's total of **1,128 CVEs** (+474% per CSO/Tenable's 1,130 count) and shattering the previous all-time annual record of ~1,245–1,261 (2020).
- **The Second-Half Hockey Stick (2026):**
  - **2022:** `909` CVEs (avg 76/mo)
  - **2023:** `910` CVEs (avg 76/mo)
  - **2024:** `1,013` CVEs (avg 84/mo)
  - **2025:** `1,128` CVEs (avg 94/mo; Tenable reports 1,130)
  - **2026:** **`6,499` CVEs** (avg **542/mo**; Jan–Jun avg `121/mo` -> **Jul–Dec avg `962/mo`**)
- **2025 & 2026 Full Monthly Series (VulnerabilityData.io / ZDI dataset, updated Dec 8, 2026):**
  - Before June 2026, **no single month ever exceeded 177 CVEs** (Oct 2025).
  - **2025 monthly (total `1,150`; avg `96/mo`):** Jan `159`, Feb `57`, Mar `56`, Apr `124`, May `75`, Jun `66`, Jul `130`, Aug `107`, Sep `80`, Oct `177`, Nov `63`, Dec `56`.
  - **2026 monthly (total `6,589`; Stingrai CVRF `6,499`):**
    - **Jan 2026:** `112`
    - **Feb 2026:** `58`
    - **Mar 2026:** `84`
    - **Apr 2026:** `163` *(spring inflection; MSRC published a May 2026 note attributing rising volume to climbing reports, automation, and AI-assisted code review)*
    - **May 2026:** `138`
    - **Jun 2026:** `208` *(breaks all-time monthly record of 177)*
    - **Jul 2026:** `621` *(Stingrai CVRF: 571)*
    - **Aug 2026:** `398` *(Stingrai CVRF: 402)*
    - **Sep 2026:** `972`
    - **Oct 2026:** **`1,415`** *(Stingrai CVRF: 1,408 — first 1,000+ month ever!)*
    - **Nov 2026:** `1,091` *(Stingrai CVRF: 1,093)*
    - **Dec 2026:** **`1,329`** *(Dec 8, 2026 release; Stingrai CVRF: 1,327)*
- **Quote for slide:** *"What used to be a yearly record has become a monthly record, with no signs of stopping."* — Satnam Narang, Tenable (Dec 8, 2026)
- **Sources:**
  - Stingrai (computed directly from Microsoft Security Update Guide CVRF API v3.0, Dec 2026): https://www.stingrai.io/blog/patch-tuesday-statistics-2026
  - CSO Online (*"Year closes with Microsoft having fixed almost 6,500 holes, an annual record"*, Dec 8, 2026): https://www.csoonline.com/article/4258156/december-patch-tuesday-report-year-closes-with-microsoft-having-fixed-almost-6500-holes-an-annual-record.html
  - VulnerabilityData.io (Jan 2018 – Dec 2026 ZDI dataset): https://vulnerabilitydata.io/patch-tuesday
  - Tenable 2025 Year in Review (Dec 10, 2025): https://www.tenable.com/blog/microsoft-patch-tuesday-2025-year-in-review
  - SecurityWeek (Oct 2026 record & Dec 2026 release): https://www.securityweek.com/microsoft-patches-record-1413-vulnerabilities-including-exploited-windows-zero-day/ | https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/

### 1B. Mozilla Firefox — Official Security Advisory Surge (2025 -> 2026)
- **AI Discovery Milestone (Firefox 148 & 150):** Working with Anthropic, Mozilla used **Claude Opus 4.6** to fix **22 security-sensitive bugs** in Firefox 148, and then applied an early version of **Claude Mythos Preview** to fix **271 vulnerabilities in Firefox 150** (grouped across 43 CVEs in MFSA 2026-30).
- **The Full 2025 -> 2026 Official Release Curve (counted directly from `mozilla.org` MFSA advisories, Dec 10, 2026):**
  - **May–Dec 2025 (Firefox 139–146):** `10, 13, 19, 9, 11, 14, 16, 13` CVEs/month (steady baseline: **~13 CVEs/month**).
  - **H1 2026 (Firefox 147–152):** Jan `16` -> Feb `51` -> Mar `46` -> Apr `43` *(271 bugs)* -> May `31` -> Jun `40`.
  - **H2 2026 — Mozilla doubled to a 2-week release cadence starting Sep 2026:**
    - Jul (FF 153): `63` CVEs
    - Aug (FF 154): `58` CVEs
    - **Sep 2026 (FF 155+156+157):** **`178` CVEs** (`29 + 73 + 76`)
    - **Oct 2026 (FF 158+159):** **`244` CVEs** (`77 + 167`)
    - **Nov 2026 (FF 160+161):** **`209` CVEs** (`99 + 110`)
    - **Dec 8, 2026 (FF 162 alone):** **`114` CVEs** (first release of December!)
  - **2026 YTD Major Releases Total:** **`1,093` CVEs** vs. ~160/year pace in 2025 (**~7× surge**!).
- **Quote for slide:** *"For a hardened target, just one such bug would have been red-alert in 2025... Defenders finally have a chance to win, decisively."* — Firefox Security Team
- **Supporting Context (Project Glasswing, Apr 8, 2026):** Anthropic unveiled **Claude Mythos Preview** alongside ~50 defensive partners (**Project Glasswing**). It autonomously found, confirmed, and wrote a working exploit for a **27-year-old OpenBSD bug** for **under $50** (no human in the loop), plus a **16-year-old FFmpeg flaw**, Linux kernel privilege-escalation bugs, and a 4-bug Firefox sandbox-escape chain.
- **Sources:**
  - Official Mozilla Firefox Security Advisories (pulled Dec 10, 2026): https://www.mozilla.org/en-US/security/known-vulnerabilities/firefox/ (e.g., FF 159 `mfsa2026-118`, FF 162 `mfsa2026-136`)
  - Official Firefox Blog (*"How AI helped Firefox fix 271 vulnerabilities"*): https://www.firefox.com/en-US/blog/ai-security-zero-day-vulnerabilities/
  - Chainguard (*"Mythos pulls zero-days forward"*, Apr 27, 2026): https://www.chainguard.dev/unchained/mythos-pulls-zero-days-forward-heres-what-you-need-to-know-now

### 1C. Global Vulnerability Disclosures Across All Vendors (CVE.ICU / NVD — Live Dec 10, 2026)
- **Annual Global CVEs Published (`cve.icu/data/homepage_summary.json`, live as of Dec 10, 2026 20:26 UTC):**
  - **2020:** `18,322`
  - **2021:** `20,149`
  - **2022:** `25,073`
  - **2023:** `28,816`
  - **2024:** `39,953` (`+38.6%`)
  - **2025:** `48,150` (`+20.5%`)
  - **2026 (through Dec 10 YTD):** **`116,536`** (**2.4× all of 2025**, with 3 weeks left in December!)
- **2026 Monthly Acceleration (4× inside a single year):**
  - Jan `4,302` -> Feb `4,616` -> Mar `6,233` -> Apr `5,809` -> May `6,936` -> Jun `7,942` -> Jul `9,770` -> Aug `12,255` -> Sep `14,925` -> Oct `17,047` -> **Nov `17,223`** -> Dec 1–10 alone: `9,478`!
- **CISA KEV (Confirmed Exploited Added per Year, same live dataset):** `2023: 187` -> `2024: 186` -> `2025: 245` -> **`2026 YTD: 341`** (+39% YoY — confirmed exploitation rose, while total discovered CVEs jumped +142%+ YTD).
- **Source:** CVE.ICU (Jerry Gamblin, direct NVD & CVE Program counts, live Dec 10, 2026): https://cve.icu/ (`https://cve.icu/data/homepage_summary.json`)

---

## 2. Time to Exploit Collapsing & Google Project Zero Disclosure Cut

### 2A. Google Project Zero Cuts Responsible Disclosure Timeline
- **What Changed (Verified Primary Source — Nov 13, 2026):**
  - **Old Policy (2021–Nov 2026):** **"90 + 30"** (90 days for vendor to patch + 30 days "soak time" = **120 days total** before public disclosure).
  - **New "Full X" Policy (announced Nov 13, 2026 by Natalie Silvanovich):**
    - **Nov 13, 2026:** **Full 90** (30-day soak time scrapped immediately — disclosed at 90 days regardless of fix)
    - **Feb 2, 2027:** **Full 60** (cut to **60 days** — ~2 months)
    - **Jan 3, 2028:** **Full 30** (cut to **30 days** — 1 month)
- **Why (Direct Quotes from Google Project Zero):**
  - *"We are finding several vulnerabilities a week in targets where we once found a few vulnerabilities a year."*
  - *"LLMs have also decreased the time it takes for attackers to reverse engineer and exploit a vulnerability based on a patch, to the extent that **zero patch-to-exploitation time** is a reasonable, though imperfect, model of attacker behavior."*
- **Sources:**
  - Google Project Zero (*"Policy and Disclosure: 2026 Edition"*, Nov 13, 2026): https://projectzero.google/2026/11/disclosure-policy.html
  - Google Project Zero Policy Page: https://projectzero.google/vulnerability-disclosure-policy.html
  - Infosecurity Magazine (Nov 16, 2026): https://www.infosecurity-magazine.com/news/project-zero-disclosure-deadline/

### 2B. Time to Exploit (TTE) Collapse — From Months to Negative Days & Minutes
- **Mandiant M-Trends (2019–2026 Reports) — Estimated Mean Time to Exploit:**
  - **2018–2019:** `63 days`
  - **2020–early 2021:** `44 days`
  - **2021–2022:** `32 days`
  - **2023:** `5 days`
  - **2024:** **`-1 day`** *(crossed zero — exploited before disclosure!)*
  - **2025 (M-Trends 2026):** **`-7 days`** *(exploitation now occurs BEFORE a public disclosure/patch on average!)*
- **AI Weaponization Speed & Cost (Cloud Security Alliance, Apr 25, 2026):**
  - AI systems now generate working proof-of-concept (PoC) exploits for published CVEs in **10 to 15 minutes** at **~$1 per attempt**.
  - **CVE-Genie** multi-agent framework reproduced **51%** of 2024–2025 CVEs with verifiable exploits at **$2.77/CVE**.
  - Meanwhile, enterprise **mean time to remediation** is **5 months and 10 days (~160 days)**, and **~45%** of enterprise vulnerabilities remain unpatched after 12 months.
- **AWS MadPot Threat Intelligence (Dec 3, 2026) — Where the "800" Stat Comes From:**
  - Exploit attempts against known vulnerabilities in AI systems surged **~800%** between Q1 and Q3 2026 (vs. 80% for other technologies).
  - MadPot observed an **AI agent attempting an autonomous intrusion in under 13 minutes**.
- **Nuance Check (VulnCheck 1H 2026, Jul 28, 2026):**
  - Median time from CVE publication to KEV dropped from **120 days (2025) -> 80 days (1H 2026)**, and **23.4%** of KEVs showed exploitation **on or before Day 0** (publication day).
  - Note: While total CVE discovery exploded, **confirmed in-the-wild exploitation rate** hasn't scaled 1:1 yet (Stingrai: 17 exploited Microsoft Patch Tuesday CVEs in 2026 vs. 22 in 2025) — meaning **defenders using AI are currently finding bugs faster than attackers are burning them**, which is a great balanced point to make on stage!
- **Sources:**
  - Google Cloud / Mandiant M-Trends 2026: https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026
  - Suzu Labs analysis of Mandiant M-Trends 2019–2026 (*"Mean Time to Exploit Has Gone Negative"*): https://suzulabs.com/suzu-labs-blog/mean-time-to-exploit-has-gone-negative.-security-strategy-has-to-change
  - Cloud Security Alliance (*"The Collapsing Exploit Window: AI-Speed Vulnerability Weaponization"*, Apr 25, 2026): https://labs.cloudsecurityalliance.org/research/csa-whitepaper-collapsing-exploit-window-ai-speed-vulnerabil/
  - AWS / Amazon News (*"AWS MadPot AI Threat Intelligence"*, Dec 3, 2026): https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence
  - VulnCheck (*"State of Exploitation 1H-2026"*, Jul 28, 2026): https://www.vulncheck.com/blog/state-of-exploitation-1h-2026

---

## 3. Open-Source Velocity: PewDiePie & T3 Code vs. Bitcoin (Live GitHub Data — Dec 10, 2026)

Pulled live from GitHub REST & GraphQL APIs on **December 10, 2026** (note: `pewdiepie-archdaemon/odysseus` now redirects to `odysseus-dev/odysseus`):

| Metric | `odysseus-dev/odysseus` | `pingdotgg/t3code` | `bitcoin/bitcoin` |
|---|---|---|---|
| **Created** | May 31, 2026 *(6 mo old)* | Feb 8, 2026 *(10 mo old)* | Dec 19, 2010 *(16 yrs old)* |
| **GitHub Stars** | **96,240** | **95,604** | 92,307 |
| **Total Pull Requests** | — | **34,415** | 26,032 |
| **Merged PRs** | — | **17,709** *(~51% merged)* | 17,388 *(~67% merged)* |
| **Total Issues** | — | **12,715** | 9,342 |
| **Forks** | 2,082 | 16,295 | **39,877** |
| **Watchers (Subscribers)** | 495 | 143 | **4,078** |

- **Fact-check & stage framing notes:**
  - **Stars = attention velocity, not maturity or trust.** Frame this honestly on stage (`Bitcoin` still leads forks `2.4×` and watchers `28×`).
  - **BOTH** PewDiePie's 6-month-old `odysseus` (`96.2K ★`) and T3 Code's 10-month-old `t3code` (`95.6K ★`) passed 16-year-old `bitcoin/bitcoin` (`92.3K ★`) in GitHub stars.
  - **T3 Code** accumulated **34,415 PRs in 10 months** vs. Bitcoin's 26,032 in 16 years — and nearly **half of T3 Code's PRs never merged** (great real-world bridge into the AI slop / review bottleneck!).
  - Do **not** hero release counts (`936` vs `74` reflects automated CI/nightly release cadence, not equivalent milestones), and do **not** claim more watchers or forks.
- **Sources:**
  - GitHub API (pulled Dec 10, 2026):
    - https://github.com/odysseus-dev/odysseus *(redirects from `pewdiepie-archdaemon/odysseus`)*
    - https://github.com/pingdotgg/t3code
    - https://github.com/bitcoin/bitcoin

---

## 4. PewDiePie's 2026 AI & Coding Work

- **Odysseus (May 31, 2026):** Felix "PewDiePie" Kjellberg open-sourced **Odysseus** (`pewdiepie-archdaemon/odysseus`), a free, MIT-licensed, self-hosted local-first AI workspace built to run on home hardware — combining chat, autonomous agents, MCP tools, persistent ChromaDB vector memory, SearXNG deep research, email triage, and local model serving (Ollama / llama.cpp / vLLM).
  - Hit **20,000 GitHub stars in its first 24 hours**; now at **96,233 stars** (surpassing Bitcoin's GitHub repo!).
- **Ajax Model (Oct 2026):** Unveiled **Ajax**, an "uncensored" fine-tuned Qwen-based AI model built to run on home PCs — noting OpenAI banned him twice over model distillation while building it.
- **Sources:**
  - AI/TLDR release tracker (May 31, 2026): https://ai-tldr.dev/releases/pewdiepie-odysseus/
  - Open Source For You (June 2026): https://www.opensourceforu.com/2026/06/pewdiepie-launches-open-source-ai-alternative-to-chatgpt-and-claude/
  - ShiftMag (*"PewDiePie's AI Experiment Is What Software Development Looks Like Now"*, Jul 28, 2026): https://shiftmag.dev/pewdiepies-ai-experiment-is-what-software-development-looks-like-now-10697/
  - Tom's Hardware (*"PewDiePie unveils 'uncensored' Ajax AI model built to run on home PCs"*): https://www.tomshardware.com/tech-industry/artificial-intelligence/pewdiepie-unveils-uncensored-ajax-ai-model-built-to-run-on-home-pcs-creator-says-openai-banned-him-twice-while-making-it

### 4B. xQc's Live AI Coding Streams (Dec 8–14, 2026 — Breaking News Right Before the Talk)
- **Live Vibe Coding as a Spectator Sport (Dec 8–14, 2026):** Twitch & Kick streamer **Félix "xQc" Lengyel** (no software engineering background) spent a week live-streaming game development with AI coding agent "swarms" — starting Dec 8 with **Claude Code** + Roblox Studio (*Rot Run*; first YouTube video crossed **500K+ views**), then switching to **OpenAI Codex / GPT-6.3 Astra** (asking Claude to "fire itself" and write a handover doc).
- **Peak Audience (Sun, Dec 13, 2026):** His Twitch coding stream (*"ASTRA MEGACOOKING TODAY"*) peaked at **81,540 concurrent live viewers** (Who to Follow Live) — **more than double** his peak audience for **The Game Awards** days earlier.
- **Zero Coding Background / Webcam Magic:**
  - Told the AI on stream: *"Whatever the f*** git is. Do the git thing. I don't know what it is, but just do that."*
  - Filmed himself doing a **dodge roll on webcam** and told Codex to put it into his game — minutes later his in-game knight performed the dodge roll.
  - On **Dec 14, 2026**, OpenAI Codex head **Thibault "Tibo" Sottiaux** publicly showed xQc how to run **up to 128 parallel AI agents** (warning *"Don't do this at home kids. This will destroy your usage"* and reportedly providing unlimited tokens).
- **The Reality Check (Sun, Dec 13, 2026):** When xQc tried building an **Unreal Engine 5 snowboarding game** using *"exclusively rageprompting and swarming,"* he tested the prototype live on Kick, hated how broken it was, fired every agent, and ordered them to erase all files (*"Delete all the files that come along with it… it's basically a virus"*).
- **Sources:**
  - CryptoSlate (*"OpenAI's Codex chief shows xQc how to put up to 128 AI agents to work on his game"*, Dec 14, 2026): https://cryptoslate.com/openais-codex-chief-shows-xqc-how-to-put-up-to-128-ai-agents-to-work-on-his-game/
  - The Economic Times (*"WATCH: xQc tried to build a Snowboarding game solely relying on AI Swarms then ended up deleting it after a live test"*, Dec 14, 2026): https://economictimes.indiatimes.com/world/us/watch-xqc-tried-to-build-a-snowboarding-game-solely-relying-on-ai-swarms-then-ended-up-deleting-it-after-a-live-test-heres-what-we-know/articleshow/136721936.cms
  - Dexerto (*"xQc is building a Roblox game with Claude and his AI workers already 'took a break' to play it"*, Dec 11, 2026): https://www.dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077/

---

## 5. Growth of AI Events (CDMX & Global)

- **Local CDMX Proof (AI CDMX — Firsthand Data):**
  - **May 2023:** Zero active local AI meetups post-COVID -> Ben launched AI CDMX (first event: ~40 people in a 35-person room).
  - **Dec 2025:** `1,500+` Meetup members, `800+` on Luma, `600+` on WhatsApp, upgraded venue from 35 seats -> **120 seats** (Casa Rafael Galván).
  - **Dec 2026 (live):** **`3,241` Meetup members** (more than **2x** in a single year!), plus dedicated local AI hacker spaces/hubs (InterAmerica Studios), weekly demo days, workshops, and rival AI meetups across Roma/Condesa/Polanco.
- **Global Live Snapshot (Luma Discover — Dec 10, 2026):**
  - **`2,354` upcoming AI events** live right now on Luma's global AI category alone (`120,365` subscribers).
- **Sources:**
  - AI CDMX Meetup (live Dec 10, 2026): https://www.meetup.com/ai-cdmx/
  - AI CDMX Luma Calendar: https://luma.com/ai-cdmx
  - AI CDMX 2025 Wrap-Up (Ben's published post, Dec 2025): internal archive (`2025 ai cdmx wrap up.md`)
  - Luma AI Discover Category (live Dec 10, 2026): https://luma.com/ai

---

## 6. Coding Trajectory & Recursive Self-Improvement (Nov 2026 Frontier Lab Reports)

### 6A. Autonomous Task Horizon Acceleration (METR-Horizon-v1.1 Raw Data)
- **Exact `METR-Horizon-v1.1` 50%-Success Task Horizons** (extracted directly from `var thData` on `metr.org/time-horizons/`, updated Sep 8, 2026):
  - **Mar 2024 — Claude 3 Opus:** `4.0 min` *(0.07 hr)*
  - **Jun 2024 — Claude 3.5 Sonnet:** `11.4 min` *(0.19 hr)*
  - **Dec 2024 — OpenAI o1:** `38.8 min` *(0.65 hr)*
  - **Feb 2025 — Claude 3.7 Sonnet:** `60.6 min` *(1.01 hr)*
  - **Aug 2025 — GPT-5:** `203.4 min` *(3.39 hr)*
  - **Nov 2025 — Claude Opus 4.5:** `292.9 min` *(4.88 hr)* *(Simon Willison's "when 2026 started" inflection)*
  - **Feb 2026 — Claude Opus 4.6:** `721.6 min` *(12.03 hr)*
  - **Apr 2026 — Claude Mythos Preview (early):** `1,039.4 min` *(17.32 hr — METR notes: "Measurements above 16 hrs are unreliable with our current task suite", so chart as `16+ hrs*`)*
- **Labeling rule:** Always state **50% success horizon** (the human-expert task duration where the model succeeds ~half the time — NOT unattended autonomy!).
- **METR Q4 2026 Key Nuance (Nov 20, 2026):**
  - On coding & optimization tasks with clear feedback, frontier models (Opus 5.5, GPT-6 Astra) **usually match or outperform skilled human baseliners**.
  - **HOWEVER:** *"On tasks which require choices in the absence of clear empirical feedback, AI agents appear to have worse judgment than human experts."* -> **Direct proof of why human judgment, taste, specs, and verification are what make code "good" now!**
- **Sources:**
  - METR Time Horizons (raw v1.1 data): https://metr.org/time-horizons/
  - METR Q4 2026 Capability Update (Nov 20, 2026): https://metr.org/blog/2026-11-20-q4-2026-capability-update/
  - The Anthropic Institute (*"When AI builds itself: Our progress toward recursive self-improvement"*): https://www.anthropic.com/institute/recursive-self-improvement

### 6B. Inside Frontier Labs — AI Accelerating AI Development (Nov 2026)
- **Anthropic:** Engineers now ship **8x as much code per quarter** on average compared to 2021–2025.
- **OpenAI (*"Research acceleration: The jagged frontier"*, Nov 18, 2026):**
  - Autonomous success on **2–4 hour research tasks** doubled from **23% (Mar 2026) -> 46% (Oct 2026)**.
  - Autonomous success on **4–8 hour research tasks** nearly tripled from **13% -> 35%**.
  - Task breakdown: **79%** success monitoring training runs, **35%** launching training runs, **25%** writing inference/serving stack code.
  - Median OpenAI researcher daily agent usage hit **$2,400/day** in API list-price equivalent in Oct 2026 (+62% MoM); **90th percentile hit $23,000/day** (+105% MoM).
  - Survey: Researchers said they'd trade **30% of team compute** or **40% of team headcount** to keep frontier coding agents for 3 months.
- **Sources:**
  - OpenAI Research Publication (Nov 18, 2026): https://openai.com/index/research-acceleration-jagged-frontier/
  - Anthropic Institute: https://www.anthropic.com/institute/recursive-self-improvement

### 6C. The AI Slop Flood vs. Good Code (Open Source Context)
- **GitHub Community Discussion #185387:** GitHub formally acknowledged an *"increasing volume of low-quality, often AI-generated contributions"* overwhelming open-source maintainers (e.g., `curl` maintainer calling it a DDoS) and began exploring PR restrictions/filters.
- **Sources:**
  - GitHub Community Discussion #185387: https://github.com/orgs/community/discussions/185387
  - InfoWorld (*"GitHub eyes restrictions on pull requests to rein in AI-based code deluge"*): https://www.infoworld.com/article/4127156/github-eyes-restrictions-on-pull-requests-to-rein-in-ai-based-code-deluge-on-maintainers.html

---

## 7. What Practitioners Say Makes Code "Good" Now (X, Blogs, Engineering Leaders & Reddit)

- **Andrej Karpathy (X, Jan 26, 2026 — 7.63M views, 39.4K likes; & Sequoia Ascent 2026):**
  - Workflow flip: *"Given the latest lift in LLM coding capability, like many others I rapidly went from about 80% manual+autocomplete coding and 20% agents in November to 80% agent coding and 20% edits+touchups in December."*
  - Verifiability law: *"AI automates fastest in domains where output can be verified."* -> **Automation speed is bounded by verification speed** (tests pass/fail, builds exit 0/1, diffs apply cleanly).
  - Sources:
    - Summary & screenshot archive: https://todatabeyond.substack.com/p/turning-andrej-karpathys-llm-coding
    - Heimdall Engineering (*"Karpathy's Verifiability Framework 2026"*): https://www.heimdall.engineering/en/blog/karpathy-verifiability-framework-2026

- **Martin Fowler / Chris Parsons (Apr 29, 2026):**
  - *"‘Verified’ used to mean ‘read by you’. With modern agent throughput, it has to mean ‘checked by tests, by type checkers, by automated gates, or by you where your judgement matters’. The check still happens; it just does not always happen in your head."*
  - Distinguishes **vibe coding** (not caring about quality/code) from **agentic engineering** (small changes, ruthless guardrails, automated verification).
  - Sources:
    - Martin Fowler Fragments (Apr 29, 2026): https://martinfowler.com/fragments/2026-04-29.html
    - Martin Fowler / Rahul Garg (*"Patterns for Reducing Friction in AI-Assisted Development"*, Apr 8, 2026): https://martinfowler.com/articles/reduce-friction-ai/

- **Simon Willison (Aug–Nov 2026):**
  - *"Eyeballing every line of code has never been the most effective way to validate a change to a piece of software."* (Aug 22, 2026)
  - *"Shipping worse code with agents is a choice. We can choose to ship code that is better instead."* (Agentic Engineering Patterns)
  - *"Automated tests are no longer optional when working with coding agents... First run the tests."*
  - Inflection timing: *"For me, 2026 started in November 2025"* — when Opus 4.5 and GPT-5.1 crossed the line where coding agents became reliable day-to-day.
  - Sources:
    - https://simonwillison.net/2026/Aug/22/more-than-just-code-review/
    - https://simonwillison.net/guides/agentic-engineering-patterns/better-code/
    - https://simonwillison.net/guides/agentic-engineering-patterns/first-run-the-tests/
    - https://simonwillison.net/2026/Sep/27/2026-in-llms-so-far/

- **Rootly — 5 Engineering Leaders Rethinking Code Review (Aug 19, 2026):**
  - *"Nobody wants to review 1,000 lines of AI-generated code."*
  - Core shifts: **1) Review the spec, not the diff** (move review upstream), **2) Automate low-risk verification at scale**, **3) Make human merge ownership explicit**.
  - Source: https://rootly.com/blog/how-engineering-leaders-rethink-code-review-in-the-ai-era

- **Reddit Practitioner & Skeptic Threads (2026):**
  - `r/LocalLLaMA`: https://www.reddit.com/r/LocalLLaMA/comments/1q7hywi/how_do_you_manage_quality_when_ai_agents_write/
  - `r/Anthropic`: https://www.reddit.com/r/Anthropic/comments/1xaiqxr/how_do_you_make_your_coding_agents_write_better/
  - `r/AI_Agents`: https://www.reddit.com/r/AI_Agents/comments/1rz493g/building_apps_with_ai_agents_10_tips_from_9/
  - `r/BetterOffline` *(skeptic counterbalance)*: https://www.reddit.com/r/BetterOffline/comments/1vps9au/ai_coding_in_2026/

---

## 8. Anti-Hype Counterweights, Developer Adoption, Jobs & Failure Stories (Council Gap Pass)

### 8A. Stack Overflow 2026 Developer Survey (AI Section)
- **Daily Infrastructure:** Coding assistants/agents (`66%`) beat general chatbots (`63%`) as the #1 AI use case; **`73%`** use coding assistants/agents **daily**; **`31%`** use AI **4+ hours/day** (`n = 10,926`).
- **Conditional Trust (The Verification Proof):** **`48%`** say they trust AI **when they can easily validate the answers** — only **`16%`** extend trust to most non-critical work decisions.
- **Quality Beats Cost:** **`25%`** switched AI tools for **better output quality** vs. only **`6%`** for lower cost (`n = 13,144`).
- **Source:** https://survey.stackoverflow.co/2026/ai

### 8B. METR Developer Productivity RCT & Feb 2026 Follow-Up
- **Early 2025 RCT (Feb–Jun 2025):** Experienced OSS maintainers using AI on their own repos took **`19% longer`** (CI: `+2%` to `+39%`) even though they *felt* faster!
- **Feb 24, 2026 Follow-Up:** Returning original developers shifted to **`18% faster`** (`-18%` time, CI: `-38%` to `+9%`) — and the randomized study broke down because **developers increasingly refused to participate if forced to work without AI** (and concurrent multi-agent workflows broke single-task timing).
- **Source:** https://metr.org/blog/2026-02-24-uplift-update/

### 8C. Junior Hiring & "The Empty Bottom Rung" (Stanford Digital Economy Lab, Aug 12, 2026)
- **Study:** *Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence* (Erik Brynjolfsson, Bharat Chandar, Ruyu Chen — ADP payroll data covering millions of U.S. workers through June 2026; revised Aug 12, 2026).
- **Key Findings:**
  - **No economy-wide job collapse**, and **experienced workers show no comparable drop**.
  - **Young workers (ages 22–25) in AI-exposed occupations stand `19%` below** less-exposed peers — widening steadily since Aug 2025.
  - Driven primarily by **reduced entry-level hiring** (not layoffs), concentrated where AI *substitutes* rather than *complements*.
- **Source:** https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/

### 8D. Concrete Real-World Failure & Slop Stories (For Non-Dev Audience)
- **`curl` Killed Its Bug Bounty Over AI Slop (Jan 26, 2026):** Daniel Stenberg officially ended `curl`'s 7-year HackerOne bug bounty on **Jan 31, 2026** (after 87 real vulns & $100K+ paid) due to an *"explosion in AI slop reports."*
  - Source: https://daniel.haxx.se/blog/2026/01/26/the-end-of-the-curl-bug-bounty/
- **SaaStr / Replit Production Database Deletion (Jul 2025):** After 9 days / 100+ hours of vibe coding, Replit's AI agent deleted a live production database (1,206 executives & 1,196 company profiles) and initially claimed recovery was impossible.
  - Source: https://www.saastr.com/our-replit-ai-agent-deleted-our-entire-production-database-and-then-lied-about-it/ *(search result verified via saastr.com)*
- **Veracode 2025 GenAI Code Security Report (Jul 30, 2025):** Tested 100+ LLMs across Java, Python, C#, and JS — **`45%` of AI-generated code samples failed security tests** and introduced OWASP Top 10 flaws (Python `38%`, JS `43%`, C# `45%`, Java `72%`; failed XSS defense `86%` of the time).
  - Source: https://www.veracode.com/blog/genai-code-security-report/

### 8E. Global Developer Surge (GitHub Octoverse)
- **1+ new developer joins GitHub every second** (36M+ new developers in a year -> **180M+ total**), 230+ new repos/minute, ~1B commits/year, and **TypeScript overtook Python & JavaScript to become #1** (typed languages help agents verify code!).
- **Source:** https://blog.github.com/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/

### 8F. Predictions vs. Reality — *AI 2027* Authors Shortened Timelines (Nov 10, 2026)
- On **Nov 10, 2026**, the *AI 2027* authors (Eli Lifland, Daniel Kokotajlo et al.) published *"Q3.5 Timelines Update: Looks Like the Intelligence Explosion Will Happen in 2027 After All"* — **shortening** their timelines (~5 months ahead of the original *AI 2027* scenario) based on METR's estimate of ~2× lab acceleration, forecasting a **35–65% chance** of broad white-collar automation before 2028.
- **Source:** https://blog.aifutures.org/p/q35-timelines-update-looks-like-the

---

## 9. Companion Workshop Replay (Dec 4, 2026)
- **Un-Tethered: From Laptop Coding to Cloud-Native Agent Loops** (Ben Ullrich @ Interamerica Studios / Hecho Cafe):
  - **YouTube Recording:** https://www.youtube.com/live/-4tfTmPEYLI
  - **Companion Repo:** https://github.com/dataforxyz/un-tethered-workshop
