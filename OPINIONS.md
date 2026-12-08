# OPINIONS

Operator opinions distilled from Cody’s labeled public interviews (Napier/Swell, Minter Dialogue, Open Market, START/SGP transcript, In the Pit Ep.67 show notes) and first-party X @codyschneider. Not private advice. Prefer his frames: distribution/digital gravity, GTM engineering, transactional → compounding channels, human-sourced context for AI, brand as compounding moat.

## Distribution / digital gravity / brand
- In digital products, as build cost collapses, feature parity becomes common; better distribution wins. Classic example he uses: NetSuite — widely hated product that still wins on distribution + switching costs (Minter).
- Brand / branded search volume is the durable moat he tracks (e.g. Graphed branded searches via Search Console). Mantra: patience, persistence, compound interest (Minter).
- “Digital gravity”: grow digital mass (content engines, owned media) so you catch more demand into orbit around the brand (Minter). Owned media also creates negotiation leverage (Rupa sponsorships / media packages vs larger labs).
- Content marketing fights the “law of shitty click-throughs” — rising CPCs as categories saturate; organic/education offsets paid inflation (Minter; START).
- a16z / Arrow Electronics-style owned media networks as templates for commodity or competitive markets (Minter).

## GTM engineering / AI agents
- GTM engineering = software engineering applied to go-to-market systems (prospecting, enrichment, ads, outreach, analytics). Rare, high-leverage hire in 2026 (X; Open Market; Zero to Umm topics).
- Agents need orchestration, APIs, data pipelines, warehouses, semantic/ontology layers — not “just give an agent a task” (Open Market; Zero to Umm topic list; X on pipeline/warehouse/server).
- Prefers code over brittle no-code workflow theater for malleable GTM systems (“friends don’t let friends do n8n” — Open Market). Ship fixes from feedback in hours.
- Willing to run messy agent experiments (podcast booking agent: 2k outreach → 112 positives → 35 booked; agent bought books, replied too fast) if EV-positive and learnable (Open Market).
- Cost of intelligence → 0; hard problem becomes choosing the *right* thing to build under token abundance (Minter).
- Graphed delivery frame: forward-deployed engineers implement marketing agents in ~5 business days; grow without increasing headcount via virtual employees / agents on paid ads, outbound, SEO with pipeline + warehouse + cloud host (X promos 2026-09-09).
- Bottom-up AI: give ICs tools to automate hated work; share internal wins; avoid token-quota theater and blanket “AI transformation” mandates (Minter).
- Software buying criterion for agent-driven teams: **API completeness** — “can i do everything through the API that i can do in the UI”; if no, off the list regardless of how good the product looks. Frames “bloated” Salesforce (CLI + legacy endpoints/docs/metadata) as *arbitrage* for coding agents vs nicer UIs (e.g. HubSpot) that wall you when the API can’t match the app (X note_tweet 2026-09-10 promoting In the Pit / Benyamin Holley episode).
- When cost of code ≈ 0: skip Zapier/n8n middle layer and go straight to code; build the exact internal UI/view just-in-time instead of buying a widget for every process; if you miss flowcharts, ask for a Mermaid chart from the repo; code/repo becomes the durable log of GTM work and a hiring portfolio signal (X 2026-09-10; In the Pit Ep.67 show notes 2026-09-08).

## Paid creative / brand systems for agents
- After Meta Andromeda, interest targeting is dead; creative *is* the targeting signal — you need high volume (e.g. ~50 ads/week across angles/personas), not hand-design theater (X note_tweet 2026-09-09).
- Before generating ads/landing pages/thumbnails with a coding agent, build a short brand style guide (colors/hex, fonts, logo clearspace, photo vibe, product language, never-do rules) and point the generator at it as visual identity — without it generations drift and you spend more fixing in Figma than designing (X).
- Practical loop he runs: Meta Ad Library competitor creative still running months → Nano Banana structural reference + style guide identity → kie.ai API at 1080x1080 → paused drafts into Ads Manager via FB Marketing API (X).
- Facebook ads is **sequencing**: ship a multi-ad ad group spanning awareness → consideration → conversion; ads 4–5 may take spend while ad 1 closes — turning off 4/5 can raise CPA of the closer, turning them back on can drop it (X note_tweet 2026-09-10).

## Growth loops / channels
- Early stage: transactional marketing first (paid ads, cold email/DMs) for revenue tomorrow; delay long-horizon SEO until short-term stack feeds you (START).
- Layer S-curves: focus until channel ceiling, then stack the next before plateau (START; Napier layering).
- Hunt underpriced / illiquid attention (creator CPMs, streaming TV, early platform inventory) before arbitrage evaporates (START; X on Facebook ads arbitrage).
- For You-page world = volume of at-bats; creative volume is targeting (Napier; START). Prefer more swings than perfect one-offs.
- Podcasts as B2B sales-in-disguise + content factory (clips, blogs, newsletters); high reply rates when inviting ICP guests (Napier).
- Don’t start campaigns that aren’t indefinitely repeatable (Napier — best marketing advice).
- High-volume clipping / posting systems are not only for recognizable faces — he says the same motion “is working for no face youtube channels also” (X reply 2026-09-10).

## AI content / data quality
- LLMs default to internet average; top outputs need walled-garden source material — transcripts, expert talk, scraped SERP context, reports (Napier). Thought leaders more valuable, not less.
- “I don’t think anybody actually wants to chat with AI” as the product — chat is a sandbox to find prompt chains; productize templates/workflows (Napier, Swell era).
- Data quality / warehouse / semantic layer as the hidden killer of AI analytics; Graphed thesis: connect sources, manage warehouse, chat for charts/insights (START; X; site).
- Prompting: specify top-1% role + editor pass + domain vocabulary; acquire vocabulary to drive agents (Minter).
- Agents need marketing *data* as much as prompts: “give your coding agent the marketing data it needs to do your marketing” (X 2026-09-10; quote-tweet context on bad data → bad agents).

## Career / builder stance
- Path: e-com / print-on-demand scraping → B2B agency (YC-indoctrinated boss) → Rupa growth → Swell/Drafthorse → Graphed with Max (Napier; Minter; START).
- Practitioner over courses; get technical as a marketer (Python via AI, scraping; historically Zapier — now prefers code/API-complete stacks) (Napier; X 2026-09-10).
- Bootstrap/self-fund bias at Swell era; later Graphed pre-seed / growth cycles discussed publicly (Napier; Open Market).

## Andromeda-era Facebook ads for SaaS (X 2026-09-11)
- Research pain points and desired outcomes first.
- Optimize conversion events as deep in the funnel as budget allows; if volume is too low for deep events, use **proxy qualification data in real time** (zip/income, similar web traffic via Apify, business age via Exa, location count, employee count) for a binary yes/no.
- Run CBO; upload ~5 new creatives/day as ad sets (~150/month); turn off losers; let winners compete; make more ads like winners.
- Script structure: hook + {desired outcome}; prefer curiosity/confession hooks ("this feels illegal to know", "ok this is lowkey a cheat code", etc.).

## Franchise / location-level ad agents (X 2026-09-14)
- Franchise case: 200+ locations; Facebook CPL from ~$70 → ~$16 in 4 weeks via Apify category-ad scrape + Gemini multimodal analysis into Postgres the coding agent can query; cohorts of 5 ads every 3 days as learning cycles; then turn the process into an agent.
- Agent definition: **code with a thinking loop on a live data stream** making decisions (repeated as the core definition).
- Run campaigns **per location** with dedicated budget/outcomes; learning can be cross-location so cycles speed up (reply).

## Marketing-engineering stacks (X 2026-09-14)
- Marketing agents need infra: data pipeline, warehouse, cloud server, media storage, Postgres, cron, app auth, shareable links, git multiplayer, API gateway (Apify, Apollo, Seed Dance, etc.).
- Channel playbooks he publishes for coding agents: Google Ads (keyword families / deep conversion / LLM search-intent negatives), Facebook (desired-outcomes scrape → statics+UGC → Advantage+ CBO deep event ~50/week + creative volume), LinkedIn (remix creator content → thought-leadership ads → engagers to outbound), SEO (bottom-funnel X vs Y / alternative / review; refresh monthly; AI search ≈ SEO on p1–3), link building (better version of heavily-linked stale content + outbound), cold outbound (LinkedIn engagers → waterfall enrichment → Million Verifier → Instantly; ~10k emails/~$100 via hypertide-class inbox infra).
- **300 AI UGC Seed Dance ads/mo** pipeline: FB Ad Library desired outcomes + case-study corpus → hook+outcome scripts → Seed Audio 1.0 → Seed Dance 2.5 (~$2.50/30s) → FB Marketing API upload; kill losers, promote winners, winners seed next rounds.
- DaVinci Resolve Studio MCP + GPT-6 Astra / Codex can replace a ~$1600/mo editor for a lot of cuts (transcribe, tracks, dead-air, b-roll, titles, grade, loudness, 4k render); last ~5% timing still needs a human ear; save prompts as a reusable skill.
- Claude Code on GSC+GA4 in a warehouse: page-2 keyword wins, refresh/title fixes, conversion mapping, Monday Slack WoW, orphan/money-page link gaps — framed vs ~$60k/yr SEO agencies that do nothing.

## TAM as a living database (X 2026-09-14)
- TAM is not a pitch-deck number — it's a **domain-keyed database** with enrichment, ICP fit scores, people, and an **event log** (funding, job posts, BuiltWith changes, LinkedIn engagers, pricing visits) instead of overwriting rows.
- Nightly cron: new signal + fit >7 → Instantly with the signal as the first line ("saw you just posted for a head of growth" beats "hope this finds you well").
- Catch-alls wreck sender reputation — keep only Million Verifier "ok".

## Outbound signals / compounding (X 2026-09-14)
- **Best cold email signal is hiring**: job post = budget + problem + tools in public; watch titles, Claude-read descriptions, enrich buyer (not recruiter), Instantly with post-derived first lines; re-check at 30 days if still open.
- Guess emails with an LLM (not only shared databases), cheap verify then expensive verify.
- Compounding marketing: 100+ new ad formats/mo; remarket site-touchers everywhere; cold email site visitors + ICP monthly; 100 new articles/mo refreshed every 30 days off live data — relentlessly stay in front of buyers.
- Capital allocators filter via long-form listen/read; AI made long-form content cheap so **long-form conversations** (podcasts hosting industry people) remain scarce; back catalogs (fireside/podcast/live) become the asset for an AI-powered media company.

## Warehouse-first agent ads ops (X 2026-09-15)
- Meta Ads MCP / marketing API share the same rate limits — broad scans, parallel agent calls, bulk changes, and retry loops exhaust quotas.
- Fix: **warehouse for all reads/analytics**; API only for account updates (upload/on/off/budget). Same pattern for Google Ads: agent writes software + daily cron rewrite from live warehouse stream; claimed CPL $1100→$250.
- Open-source path: **Airbyte + ClickHouse**; otherwise Graphed-style unified pipeline.

## Tooling the coding agent into a growth org (X 2026-09-15)
- Give Claude Code marketing tools end-to-end: Seed Dance 2.5/Higgsfield ads, waterfall email enrich (Findymail/Lead Magic/Apollo), Serper keyword research, Apify creator scrapes, DataForSEO link research — then it is the growth org.
- Without unified marketing data, agent decisions are assumptions.

## Lookalike UGC creative volume (X 2026-09-15)
- Ads that **look and sound like the buyer** outperform. Stack: ElevenLabs voice + ChatGPT image of ICP + hook/outcome script → Seed Dance 2.5 (~$2.50/30s) → 50 creatives into one FB CBO/open-targeting ad set → Andromeda finds winners → prune inefficient spenders.

## Implement → train → hand keys (X 2026-09-15)
- Demand pattern: speedrun agent implementation, train the team on marketing engineering, then hand keys. Skill gap is massive vs what’s possible; budgets push AI over headcount.

## Job-listing outbound engine (X 2026-09-15)
- Apify monitors LinkedIn/Indeed for new roles matching titles → ICP filter → map decision-makers → waterfall email → Instantly cold email → agent circles leads into SVP. Extends hiring-signal outbound already on file.

## Marketing engineering day-in-a-day stack (X 2026-09-16)
- Thesis: give Claude Code/Codex a full stack (data pipeline, warehouse, cloud server, media storage, Postgres for agents, cron, auth, sharable links, git, tools API gateway) and **you can do in a day what a Fortune 500 would do in a year**.
- Concrete daily volume he lists as now-possible: ~40 FB ads (Seed Dance 2.5), ~30 Google Ads ad groups via API, ~100 landing pages, guest posts for backlinks, podcast-host cold email → booked pods, vlog edit via Astra + DaVinci Resolve MCP, ~25 tweets across accounts, LinkedIn lead-magnet scripts.
- **"All marketing is going to code"** / build a **coding factory for marketing**: UGC = Seed Dance JSON; static ad = ChatGPT image JSON; analytics = SQL; cold email inbox = webhook; waterfall enrichment = API calls.
- Coding agent is the best marketer **if** it has access to everything it needs (same stack list).
- Optimize ads to **qualified demos booked via server-side conversion events** — not junk form fills (reply clarifying CPL drops).
- Prefers a **Notion doc over a sales deck**; SEO: publish enough good content and you just get links.
- Light PMax tip: target converting keyword as audience signal + CPA max so CAC:LTV works.

## Pay-per-lead Google Ads agent (X 2026-09-17)
- Offer: manage Google Ads for local services **for free**; client pays only on leads (pay-per-lead). Client funds ad spend (≥$1k/mo) and owns the Google account; Graphed does media buying. Labor cost framed as $0 because the **ads agent** researches keywords, writes ads, optimizes bidding, builds landing pages, and learns from results autonomously.

## AI media / LinkedIn volume GTM (X 2026-09-17)
- Totally AI podcasts can get listeners if content is good: niche → research growing brands (Exa) → monologue script → ElevenLabs audio → Transistor API host → social/email list → ads on newsletter/podcast for your brand.
- LinkedIn volume playbook (podcast): open profiles to skip InMail credits; Apify to find them; stack Sales Nav licenses; Fiverr licenses ~5× cheaper; target active 30–45d; calendar in first InMail; LinkedIn ~3× cold-email reply rate; power-responder lists (~9%); MCP for internal tools; Cursor+Lambda over Zapier.

## Conversion instrumentation as code (X 2026-09-17)
- Day-one growth engineering: conversion actions used to be painful UI work; now **Claude Code + GTM API + Google Ads API** scripts dataLayer events, GA4/Ads/Meta tags, enhanced conversions, publish workspace — rerunnable per site. Without conversion events, Ads/Meta optimize by guessing.

## AI search / ChatGPT Labrador index (X 2026-09-17)
- Ranking map: **Claude ≈ Brave Search**; **Gemini/AI Overviews ≈ Google**; **ChatGPT = Bing + own Labrador index + scrapers + partners** (low overlap across engines).
- Labrador: free Instant mostly cached ~200-char snippets from H1/nearby text (ignores meta description; no JS); Paid Thinking more Google-scrape + page reads. Allow OAI-SearchBot; server-render; answer in first paragraph; brand mentions + structured pages; track Brave separately for Claude citations.

## Vertical AI assistants + job-signal outbound (X 2026-09-17)
- Pick a vertical (tattoo removal, med spas, etc.) and ship an AI personal assistant (site, forms, chat, Maps, scheduling, calls, invoices) — frames each as easy **~$80k MRR** businesses.
- Cold email ~100k/mo to people who **just listed a job posting** as buying-intent signal for your pain/outcome.
- Prerequisite: give Claude/Codex **real-time unified marketing data** first or they hallucinate; solve data, then agent growth systems.

## Waterfall enrichment via agent APIs (X 2026-09-18)
- Run **waterfall enrichment** across providers (Findymail, People Data Labs, Prospeo, Leadmagic, Apollo, Leadmarina, etc.) from the coding agent, paying **per API call** instead of stacking full SaaS subscriptions — same stack for pennies / pay-as-you-go. Frames as GTM outbound unlock.

## Coding agent as marketer stack (X 2026-09-18)
- Coding agent is the best marketer **if** it has the full stack: data pipeline, warehouse, cloud server, media storage, Postgres for agents, cron, app auth, artifacts canvas, git, API gateway (enrichment/scrapers/creative tools). Without that access it cannot market; with it, treat it as the marketer.

## Ad-agent cohort loop / unit economics (X 2026-09-18)
- Case: prosumer AI — thousands of signups via finding winning creative + activation/conversion work; down-funnel ~**$200 cost per subscription** vs ~**$1000 CLV** with expansion rising weekly.
- Ops loop: weekly **cohorts of ads**; winners influence next creative round; Facebook ad agent runs the media-buying process end-to-end.

## Agent-run creator programs / SideShift (X 2026-09-19)
- Coding agents can run creator ops end-to-end via marketplace APIs (SideShift cited): post brief, inbox, review submissions (watch files), push on-brief ads into Meta — without a creator-ops hire. Early result: **~$100 cost per demo**.
- **Marketplace volume is a trap**: hundreds of applicants ≠ a program (523 applied → 13 accepted → 5 live). Optimize for producing creators, not applicant count.
- Platform queues lie: applications / campaign joins / contracts can all look like progress while **zero videos** ship. "Accepted" ≠ producing.
- **Watch the files** — API "pending" only means upload. Reject editor-screen recordings, recycled desk cuts with VO swaps; only run on-brief finished posts.
- Connected TikTok ≠ they posted your content; campaign-tracked posts are often their old organic. Don't pay on "posts attached to campaign."
- **Pay for the asset, not the views**: flat per unique finished video (example $40) + bonuses on hits; gating base rate on reach invites recycled caption-changed content.
- **The brief is the product**; reject same-day in-thread with reason + reshoot ask. Agents need an explicit reject rule.
- Ops *is* the program (scripts, "not finished," "sign the contract") — agent work; humans still sample taste.
- One on-brief clip in the CBO is enough to learn CPA; don't wait for contracted volume to know if it works.

## Vertical AI assistants demand surge (X 2026-09-21)
- Every **"AI personal assistant for X business"** Graphed is working with is growing extremely fast — market demand framed as unprecedented. Hero-section wireframes that say what the product does are working. Extends the ~$80k MRR vertical-assistant thesis already on file.

## $29/mo hate-automation micro-SaaS (X 2026-09-21)
- Playbook: find something people **hate doing** → build software that automates it → charge **$29/mo** → pay rent. Micro-SaaS simplicity over complex stacks when the pain is clear.

## Start-a-business simplicity (X 2026-09-21)
- How to start a business: find what the market wants → build → sell. **So simple / so hard.** Prefer this blunt loop over elaborate strategy theater.

## Marketing-eng before/after creative loop (X 2026-09-21)
- Today-doable Marketing Engineering for SaaS statics: **Exa** scrape Reddit pain/desired-outcome threads → before/after template + brand style guide → **ChatGPT image 2.5** creatives → store every ad JSON + pain/outcome vars in **Postgres** → bulk upload to FB Ads API single ad set → prune losers / let winners spend → next creative round **influenced by winners** (recursive). Buildable in ~an hour with Graphed CLI + Claude/Codex.

## Hiring-signal outbound 101 (X 2026-09-21)
- GTM engineering 101: hiring signal (e.g. bookkeeping software → company hiring a bookkeeper) → **Apify** job listings → **Exa** company research → **Apollo** org/titles → AI picks decision-maker → waterfall email → **Million Verifier** → Postgres TAM map → **Instantly** campaign. Copy: **3-word subject**, ≤160 char body, sell the **desired outcome**. Positive replies influence next research round.

## Google Ads agency Claude Code case (X 2026-09-21)
- Case: Google Ads agency cut **labor ~90% in 30 days**; 23 clients managed entirely through Claude Code; $1,500/client/mo → ~$34.5k revenue / ~$2k costs; margin **30% → 94%**. Stack: Ads + GA + CRM → warehouse; Claude Code reads warehouse / writes via Ads API; testing + winners campaigns; winning keywords → own ad set + dedicated Claude-built LP; keywords tied to CRM converting deals. Operate without living in the Ads UI.

## Keep-it-simple reply automations (X 2026-09-22)
- Over-engineered reply systems lose to: Instantly **positive-reply webhook** → LLM responds from an **md file** → check scheduling API whether lead booked → follow up if not. **Do simple things.**

## Homepage H1 / CRM lead-quality ranking (X 2026-09-21 replies)
- Homepage: if visitors don’t know what the product does, rewrite the **H1** so it says what it does (reposition).
- Lead quality: from CRM, map good-customer shape (SimilarWeb, branded search, employees, etc.) → **server-side conversion event** that ranks inbound leads against that shape — best/fastest way to teach ads who to optimize for.

## Anti-slop prompting (X 2026-09-22)
- When AI output would "slop bomb" a coworker, prompt for **extreme concision** and **economy of words** — his stated fix that "works every time." Prefer tight operator prose over padded LLM paste.

## Data-scraping GTM stack / analysis moat (X + In the Pit podcast 2026-09-23)
- **Scraping is solved**; the moat is the **math/analysis layer** on top (rank by views/followers, transcript outliers, hook patterns → next scripts). Selling rows alone is not the business.
- Ship internal tools (or a company) without writing code: **RapidAPI docs URL → Perplexity Python script → Lovable/Replit web app** one-shot. Framed as the actual unlock on the pod with Adrian.
- **Google Maps → cold email** is ~four API calls: Targetron (bulk category) or Serper.dev (per-credit) → Hunter/Anymailfinder enrich → PhantomBuster crawl for contact-page Gmail → n8n/python → Sheet → Instantly. Used to need an engineer.
- Emails behind login are not a dead end: **Hiker API** (Instagram user endpoint) returns email + followers/stories via logged-in mobile session tunneling; "looks sketchy… it works."
- **Twitter/X data** cheaper than people think via Old Bird v2 on RapidAPI ($50/100k, $200/1M); prefer over twitterapi.io (Adrian: likely shut in ~6 months). Use the search Elon removed from UI sorted by top (e.g. "i built a") → copy what worked → ship.
- **Influencer outreach without agency**: category → YouTube channel email finder on RapidAPI ($120/10k) → Instantly; offer = three-video package + affiliate; emails only if in channel description; still cheaper than ~$959/mo influencer search platforms.

## Parasite SEO / trusted-domain publishing (X 2026-09-23)
- **Parasite SEO**: publish on a domain Google already trusts so that domain's authority ranks your page (Gamma docs example: open publish, high organic, spam keywords gamblers wouldn't put on own domain). Platforms tolerate spam while growth-loop signups outweigh reputation cost; AI engines cite the same trusted domains. Edge = **finding the next Gamma** before everyone else does (list dated Sept 2026 as platforms catch up).

## Backlinks-on-autopilot directory outreach (X 2026-09-23)
- Marketing engineering today: scrape AI-tools directory sitemap → **Exa** find tool site URLs → waterfall email enrich → guest-blog ask; **agent** manages inbox and writes the guest post text.

## Google Ads agent productized for agencies (X 2026-09-25)
- Frame: agencies can have an **AI agent run Google Ads** end-to-end — keyword research, campaign build, optimization, negative matching, LPs from converting keywords — cloud 24/7, set up via **Claude Code / Codex** prompt, then let it run.
- Claimed operator outcome (same case family as prior Claude Code agency note): **~90% labor cut**, more clients, one shop managing **23 clients** and cutting offshore labor. Prefer agent-run Ads ops over headcount for media buying grunt work.
- Light ops: when asked about auto-spend comfort, answer that **spend doesn’t change** / the agent isn’t touching spend — guardrails are the point (reply 2026-09-25).

## Eric Siu live / LinkedIn engagers → cold email + seed dance (X 2026-09-24)
- On Eric Siu’s live: demoed **LinkedIn parasite SEO** blog ranking live; **waterfall email + letter** from LinkedIn post engagers into cold email; process for **seed dance ads at scale**. Extends parasite-SEO + engagers-as-outbound-signal theses.

## Data-scraping stack specifics (In the Pit ep promo note 2026-09-24)
- Public data is often public but **not exposed** via clean APIs — pull it anyway.
- Named stack (extends prior scraping moat): RapidAPI Real-Time LinkedIn Scraper (+ scrapin.io backup), Hiker API (IG behind login), YT Contact Finder ~$120/10k, Old Bird V2 ($50/100k; prefer over twitterapi.io), Serper.dev Maps (pay-as-you-go), Targetron bulk lists, Hunter/AnyMailFinder enrich, PhantomBuster contact crawl → n8n/python → Sheet → Instantly.
- Creator intel: Influencers Club / InfluencerMarketing.ai; short-form track Viral.app / Shortimize / Groi.io; "i built a" top search → rebuild viral formats; rank creator catalogs → transcripts → hooks.
- No-code ship loop restated: **API docs URL → Perplexity Python → vibe coding tool** one-shots the app.

## Marketing-engineering stack for agent teams (X 2026-09-26)
- To make a Grok/Claude marketing team run SEO, GEO, paid ads, cold email: give it a **data warehouse**, **cloud server**, **media storage**, **Postgres for agents**, **cron/recurring tasks**, plus tool access — not just channel API pulls (rate limits + hard unify).
- Plead: give Claude Code **all the tools** for marketing — Seedance 2.5 ads (Higgsfield), waterfall email enrichments (Findymail / LeadMagic / Apollo), blog research, etc. Prefer tool-complete agents over chat-only assistants.

## Seedance 2.5 SaaS ads workflow (X 2026-09-26)
- Claims Seedance 2.5 makes the best SaaS ads right now. DIY: find a real creator in-category → extract a frame → **ChatGPT image 2.5** remix (vary age/gender/background). Extends prior seed-dance-at-scale thesis with a concrete remix loop.

## Agents as SOP software (not god-in-a-box) (X 2026-09-26)
- If a human can do it on a computer, an agent can — marketing is seeing this first (research, launch, media buying, growth loops).
- When the agent has **all the data and tools**, he frames it as **better than any human**.
- Lived case: agent = software + thinking loop + live data stream running a Google Ads account **~6 months**; doing what a human media buyer would. Not "god in a box" — **discrete SOP** the agent executes.
- Architecture: **data pipeline + warehouse for reads; API key only for writes**. "Your SOP can be software."

## SEO-for-SaaS via Claude + DataForSEO (X 2026-09-25)
- SEO for SaaS framed as straightforward with Claude Code + DataForSEO API: keyword research on product-related terms, content gap / Search Console as ongoing data. Prefer agentized SEO ops over manual grind.

## Media as bridge to outcome (X 2026-09-26)
- People care about the **outcome**, not the media — media is just a bridge. Make ads targeting every ICP that look/talk for that segment (reply framing).
## Creative-is-targeting / Andromeda FB (X 2026-09-28)
- Interest targeting is dead; **creative is the targeting**. Andromeda decides who sees the ad from script / person on screen / setting.
- Default: target **all of Facebook** unless account-based marketing; make **5 versions** of each ad with avatars of different ages/backgrounds. Sell to mountain bikers by making the ad speak to them — don't pick the interest.

## Marketing-engineer build-first checklist (X 2026-09-28)
- **Google Ads**: bottom-of-funnel keywords via DataForSEO; deepest conversion; ad sets = keyword families; keywords+ads+LPs match; LLM negative-match non-buying intent.
- **Facebook Ads**: scrape social for desired outcomes; statics + UGC; one Advantage+ broad CBO; optimize deepest event ~50/week; spend time on creative.
- **LinkedIn Ads**: remix viral category posts → thought-leadership ad → save engagers for outbound.
- **SEO**: X vs Y / alternative / review / how-to; write off page-1 + POV transcript; refresh monthly.
- **AI search**: "it's just SEO" — best-X-for-Y from pages 1–3 gets cited.
- **Link building**: better version of stale linked content → email the linkers.
- **Cold email**: LinkedIn engagers → waterfall → MillionVerifier → Instantly on Hypertide; ~10k emails/mo ≈ $100.

## Claude Code Max = 25-person marketing team (X 2026-09-28)
- One person + Claude Code Max does former 25-person marketing work = **marketing engineering**: creative research, making creative, media buying, keyword research/writing/publishing, list building/outreach.
- Operator role: give coding agent **tools + data**; **you decide what to build and check that it's working**.

## Exact-match domain + one-shot directory (X 2026-09-28)
- Cheapest traffic: buy exact-match domain for customer search → Claude Code one-shots directory site → Vercel → Search Console index → free traffic → run "ads" on it promoting product.

## Cold-email infra economics (X 2026-09-28)
- ~$125/mo infra → ~10k cold emails/mo; Hypertide inboxes + Instantly; ~1,000 inboxes connected. At that volume cold email becomes **one-to-one marketing at scale**, not a blast channel.
- Microsoft spam: tenants pool senders — bad tenant kills deliverability. Hypertide: ~100 inboxes/domain, 2 domains/tenant so burn doesn't kill the rest. Inbox Kit = more self-service; Instantly pre-warmed domains = great deliverability, not branded.

## Paid ads SaaS playbook + unit economics (X 2026-09-28)
- Google: BOFU product keywords, phrase match, keyword in LP H1 + first paragraph, conversion = signup + payment.
- Facebook: all-of-FB, 20 new creatives/week, winners → own campaign dedicated spend, LP matches ad, same conversion events.
- One dashboard; judge on **CAC vs LTV vs payback**; **$1 in → $5 LTV** = good.

## What a marketing engineer does (X 2026-09-28)
- Definitional list: write copy AND scripts for 200 variations; Seedance→ffmpeg→json2video→FB Ads API; 500 long-tail LPs from Search Console page-2 keywords; server-side conversion tracking; offline conversions from closed-won; auto-kill ad sets at CPA +30%; Meta Ad Library scrape/cluster; podcast→15 clips; free "[x] generator" tools; blog + Google Indexing API same hour; track ChatGPT/Perplexity citations; agent drafts from top 50 posts; UTM hygiene; CRM customer match; pricing-page webhook emails; ship LP without eng ticket; Stripe+HubSpot+Google Ads CAC; hourly spend-vs-pipeline dashboard; Claude Code morning Ads audit. Job = agency + marketing ops + freelance dev.

## FB ad generator via Claude Code (X 2026-09-28)
- Loop: Claude finds ICP pain/desired outcomes → ad copy variations → ad template in code → brand fonts/colors → PNG export → bulk upload via FB Ads API → track winners in warehouse. "All of it is api calls. you come up with the ideas and polish the output."

## Build-internally then subscribe (X 2026-09-28)
- Case pattern: prospects say they'll build marketing-engineering cloud internally → months later burn ~$30k tokens maintaining it + core product → subscribe, onboard whole team in a day, first marketing agent from template in 24h. Prefer buy/subscribe over DIY ME cloud when core product is the real job.

## $1M ARR channel pick (transactional first) (X 2026-09-29)
- Most startups can hit **$1M ARR with just two channels** from: paid ads, cold email, cold DMs, founder-led social — **not** from SEO, email newsletter, podcast guesting, YouTube.
- First list = revenue tomorrow; second pays off ~12 months. Personal-finance analogy: young company = 80% surviving / 20% investing; flip later. Extends early-stage transactional-first thesis with an explicit channel menu.

## Own your waterfall enrichment (X 2026-09-29)
- Stop paying VC-backed tools a huge markup for waterfall enrichment — it's **API calls + CPU** on a server.
- Chain: getleads → icypeas → prospeo → leadmagic → fullenrich → findymail → bettercontact → datagma → apollo; only call next if prior found nothing. One Python script from a coding agent; store TAM/SAM/SOM in Postgres; **own your own data**.

## LinkedIn parasite SEO ranked live (X 2026-09-29)
- Claimed: LinkedIn article **#1 on Google in 38 minutes** (keyword: facebook ads for kitchen remodeling), demoed live on a podcast.
- Loop: Serper.dev page-1 scrape → Exa/Firecrawl full text → Claude article off what's ranking → publish as LinkedIn company-page article (free) with keyword as exact title/URL → Prime Indexer submit; LinkedIn's domain does the ranking. Concrete parasite-SEO playbook.

## One-person ME day ship list (X 2026-09-29)
- One person + Claude Code can ship in a day: 40 FB ads, 30 Google ad groups, 100 LPs, 3 guest posts, 4 podcast bookings, 5 help-desk articles, 2 edited vlogs, 25 scheduled tweets across 3 accounts, 2 free tools.
- Stack: Claude Code + data pipeline + warehouse + server + GitHub repo + skill files — "what a Fortune 500 marketing team does in a year."

## Cold email to LinkedIn engagers (template) (X 2026-09-29)
- Subject: saw your comment on my linkedin. Body: saw the comment → checked their FB ads library (handful of creative) → offer **80 new creatives/month + agent media buying** → ask for a call. Short, specific, one offer. Prompt: "extremely concise" / economy of words.

## Claude Code + Keywords Everywhere + DataForSEO = SEO team (X 2026-09-29)
- Two API keys in `.env` beat most SEO agencies for SaaS: keyword universe (related + PASF) → DataForSEO SERP → content calendar; programmatic LPs per vertical with schema; domain-intersection link gaps → scrape contacts → page-specific outreach; topical-cluster internal links; on-page API audits that write the fix.

## Marketing is turning into code (X 2026-09-29)
- Seedance video = JSON to a GPU API; uploading to Facebook = software publishing; results analysis = SQL against the warehouse. If the work is code, a coding agent can do it — that's where marketing is going.

## Free AI training as B2B lead magnet (X 2026-09-29)
- Best B2B lead magnet now: free AI training that gets the buyer **one specific outcome**. Training = product demo in disguise (classic VSL). You become the bridge from wanting AI to actually doing it.

## Meta Ad Library creative research loop (X 2026-09-29)
- Mapped every US car-detailing ad via FB Ad Library → multimodal model describes each image/video → find angles that recur across cities → those are starting creatives before spending a dollar. Prefer competitor-angle frequency over inventing cold.

## Influencer live-class cold outbound (X 2026-09-29)
- Best cold outbound offer currently: find category influencer → record a live class with them → email engagers on their posts offering the recording → recording is a **demo of your product in disguise**.

## Category Facebook Ad Library map → gap ads (X 2026-09-30)
- Before making ads: pull every competitor's **Facebook Ad Library** (Apify), have Gemini describe images/videos (angles/promises/outcomes), map how the category talks about itself.
- Have Claude find **gaps nobody is claiming**; validate gaps via Reddit (Exa); make ads for gaps (nano banana / seed dance); upload via Facebook Ads API; next day warehouse read → kill losers, promote winners to own ad sets; deploy the loop to a server. Extends Ad Library creative map.

## TAM-map outbound / signal watch (X 2026-09-30)
- Best outbound teams **watch a map**, don't blast lists: TAM map (every company, size, headcount, DM) + signals (category content engagement, site visit / Leadpipe de-anon, job change) → outbound when someone lights up. Was a technical team; now Claude Code + a few APIs.

## Keyboard marketing → Claude Code closed loop (X 2026-09-30)
- Every marketing task where you touch a keyboard can be Claude Code + APIs; the whole loop can run without you. Example: ad generator → bulk upload → AI analyst warehouse winners/losers → kill losers / scale winners → winners shape next batch. Apply to SEO, cold email, social, PR, help docs, prospecting. Extends marketing→code.

## Creative test budget / loops (X 2026-09-30)
- Start most software cos at **$100/day Facebook + $100/day Google**. Trust data by week 6 (sometimes week 1). Run **2–3 creative loops/week**; once CAC trusted → CAC vs LTV.

## SEO + AI-search dashboard (X 2026-09-30)
- Most companies miss that **AI search already sends traffic**. Claude Code dashboard off GA4 + Search Console (~5 min): AI search tab (ChatGPT/Perplexity/Gemini), paid ads tab (keywords already top-3 organic — cut paid), organic tab (sessions/conversions/landings). Drives what content to write and where budget goes.

## n8n → Claude Code (X 2026-09-30)
- Friends don't let friends build lead workflows in **n8n** node-wrestling. Describe the workflow to Claude Code; code is more discrete/flexible; change any part in one sentence.

## B2B ad formats that don't look like ads (X 2026-09-30)
- Best B2B formats now: **iMessage conversation screenshots, Slack thread screenshots, Apple Notes, AI UGC** — none look like ads.

## AI articles that sound like the company (X 2026-09-30)
- Record ~30 min founder conversation (market + differentiation), transcribe; give model **page-1 ranking articles + transcript**. Page 1 = what Google wants; transcript = voice.

## Cold-call LinkedIn engagers (X 2026-09-30)
- Cold call ~1,000/month who engaged with LinkedIn posts about your product → discovery calls → buy. Blocker is **ego** — pick up the phone. Pairs with LinkedIn engager cold email template.

## AI UGC fakeness = audio mismatch (X 2026-09-30)
- Fake AI UGC usually fails on **audio**: voice that sounds real + avatar that fits voice + audio that fits the room (car must sound like a car). Uses Natasha voice on ElevenLabs and builds avatar around it.

## Lean marketing team / style-guide gate (X 2026-10-01)
- Small team (founders + forward-deployed engineers + sales) can ship thousands of ads/month if every creative passes a **brand style guide gate** — volume without slop. This is what a modern marketing team looks like.

## Own-data agents beat SaaS SEO tools (X 2026-10-01)
- Warehouse Search Console + GA4; give Claude Code access → page-2→1 keyword pushes, title/heading rewrites, search mapping. Subscription SEO tools do less than an agent on your data.
- Daily SEO agent loop: target keywords → scrape page 1 → write in brand voice → publish via CMS API (Strapi) → 30-day Search Console refresh.

## Creative telemetry / LinkedIn engagers (X 2026-10-01)
- Persist prompt/script/avatar/settings JSON for every generated ad; join to Facebook Ads data to learn which inputs win; daily ~10 new ads into CBO.
- Competitors' LinkedIn ads = free lead list: listen on ad URLs; likers/commenters are category hand-raisers; scrape engagers → email/phone daily.

## Token maxing vs software agents (X 2026-10-01)
- Don't pay a frontier model every time you schedule a social post — have the coding agent **write software** (thinking loop + live data stream) that does the job. Google Ads agent as software, not "god in a box."

## Low-IQ simplicity vs midwit complexity (X 2026-10-01)
- Cold email: list + four sentences + one offer + volume beats 40 domains/120 mailboxes/warmup theater.
- Facebook ads: one broad USA campaign, lots of ads, kill losers — beats 14 interest/LAL ad sets and ABO learning traps.


## MATG live demo / agent cadence (2026-09-24)
- An agent is **software + thinking loop + live data stream** making decisions — not “God in a box” left unsupervised on an ad account. Prefer deterministic software for the cheap path; use LLM inference only where you need judgment (MATG; also X “token maxing is dumb”).
- Creative volume under Andromeda-class targeting: ship **~10 new ads/day** so learning loops can run (2–3 cycles/week → ~300/mo). Dumping hundreds at once stalls the learning phase unless budget is huge. Tag each static as a JSON/SKU in Postgres and join warehouse FB performance so the coding agent sees which inputs win (MATG).
- **Persona matrix / field of view**: iterate emotional triggers + situations until the market response narrows — same marketing logic, higher velocity (MATG).
- Case he cites: PE portfolio ~250 physical locations — Google CPL ~$70→$35 and FB CPL ~$80→$15 in ~4 weeks on the same budget via creative volume + negative-match agents; frames ops as **day-trading ad channels** / a quant layer on the stack (MATG).
- Trust before volume: front-load brand style guides, historical ads, and human-in-the-loop gates (esp. regulated language). “No human can look at a thousand ads a month” and still do their other job — so encode brand/pain-point rules into the system (MATG).
- Google Ads agent pattern: daily Ads+GA feedback that **rewrites its own deterministic software**; SEO agent researches bottom-funnel → writes → CMS API publish → refresh (the refresh is what teams miss) (MATG).
- Start small: put platform API keys in a local env file and make your daily-driver coding agent do a real manual task (HubSpot cleanup, etc.), then turn the working conversation into a scheduled coded agent (MATG).

## Post-signup nurture sequence (X 2026-10-04/06)
- Default lifecycle email after signup is deliberately simple: welcome immediately → product how-to/quickstart at 1 hour → day 1 why we built it (for you) → day 2 what it is → day 3 founder check-in / any questions? → days 4–5 case studies. "simple and it works" — he jokes it "will be studied by future generations."

## Task → agent workflow, chat log as spec (X 2026-10-05/06)
- Do the marketing task once with Claude Code as a co-worker, iterate ("massaging it… specific delicate encouragement") until the output is right; the chat log becomes the spec; have it write a repeatable script; deploy it to a server on a schedule. Same co-worker → process → code pattern as MATG, now his standard recipe.

## Rage bait is a losing long game (X 2026-10-05)
- Sarcastic dunk on rage-bait marketing: it "totally works in the long run" when people hate the brand and pick a worse competitor out of spite. Prefers brand goodwill over outrage engagement.

## Creator UGC at scale / paid pipeline cases (X 2026-10-05)
- Startups get creator UGC via marketplaces (SideShift, Tribe): pay per video (~$40/video on one campaign) or a % of ad spend on that video (e.g. 3% of $1,000) so you only pay for winners; SideShift has an API so agents can run it.
- Cases he cites: AI startup **102 demos booked from Facebook ads** in a month with creative from SideShift UGC + AI-avatar UGC, winners from each informing the other; 100+ location franchise **349 leads** for corporate locations in 60 days, ~40 new statics/week by demographic, now rolling out to other locations.
- Pattern he sees "everywhere": a 200-person software company with 2 growth people, told no new hires and to use AI for marketing ops — the demand behind marketing engineering. Getting all GTM data into one place (pipeline, warehouse, ontology, self-checks for false positives, charting tools) is "the most impactful thing a GTM team can do this year."
- LinkedIn creator listener: pick 10 creators your customer follows, pull the 50–100 engagers per new post daily, waterfall-enrich emails, validate (MillionVerifier), load into outbound. Extends competitor-engager lead lists.

### From public writing (2026-10-16 incremental)
- Run paid ads to the same emails you cold email — lifts reply rates (X 2026-10-15).
- Marketing agencies can replace labor cost with Claude/agent cost on Google Ads ops (X 2026-10-15).
- Marketing engineering becomes multiplayer via a shared git repo (X 2026-10-15).
- If a human can do it on a computer, an agent can; marketing is ahead on this (X 2026-10-14).
- Coding agents outperform human media buyers when given warehouse-backed Ads/SEO/analytics tools (X 2026-10-14).
- Give Claude Code the full marketing tool surface (ad gen, waterfall enrichment, research) (X 2026-10-14).

### From public writing (2026-10-17 incremental)
- Replace expensive DAMs (Bynder): S3 + Postgres + a cheap vision model tagging every asset, searchable from Claude Code, multiplayer (X 2026-10-16).
- Agencies should arrive at discovery calls with competitor ad-library research, a brand style guide, preview static ads and an AI-avatar ad already made (X 2026-10-16).
- SaaS paid ads stay simple; ROI test is CAC vs LTV vs payback — $1 in, $5 LTV out is good (X 2026-10-16; reinforces existing Google/Facebook SaaS playbook).
- AI avatar UGC: 480p Seedance output + AI upscalers look "plastic"; test blends of AI upscale + plain resize + phone grain side by side; the face, not cost, is the constraint (X 2026-10-16).
- Marketing engineering architecture: data pipeline → warehouse is the agent's read source of truth; platform APIs only for writes (avoids rate limits/ToS bans, bad joins, context blowup); plus server, S3, Postgres, cron, artifact hosting with auth, git for multiplayer, API gateway (YT 2026-10-14).
- Marketing engineering pays $150k+ and is how marketers keep a job in two years (YT 2026-10-14).

### From public writing (2026-10-18 incremental)
- SaaS SEO, blogs: target bottom-of-funnel keywords (X vs Y, X alternative, X review, best X for Y, how to X), scrape what ranks on page one (Serper) and write from it, publish via CMS API (e.g. Strapi), refresh every 30 days from Search Console/GA/content-gap data (X 2026-10-17).
- SaaS SEO, generic product-intent keywords ("AI transcription software"): these should be landing pages, not blog posts — one ~5-section template, bulk-generated, plus backlinks because they're more competitive (same).
- AI ad creative auditing for regulated markets (e.g. financial): markdown rule files before generation, then a multimodal model in iterative loops to fix and flag what needs a human; 100+ on-brand ads/month — volume no junior agency employee matches (X 2026-10-17).
- Render/upscale cost is irrelevant at 10 ads and matters at 1,000 (reply 2026-10-17).

### From public writing (2026-10-20 incremental)
- AEO/GEO is just SEO across 3 engines: ChatGPT, Gemini and Claude run web searches rather than holding their own copy of the internet (his map: Gemini/AI Overviews = Google index; ChatGPT mostly Bing + OpenAI crawler; Copilot = Bing; Claude = Brave). Set up Bing Webmaster Tools, ping IndexNow, get into Brave, write long-tail pages for fan-out, answer in the first 2 sentences under every H2 — ranking is still the job (X 2026-10-19).
- Fastest SEO win: keywords ranking 11–20 with 50+ searches; cross-check Search Console impressions, group by page, have Claude audit live pages (H1 count, ~155-char meta, real search words) and rewrite title/meta/H1. Use Search Console's new generative-AI report (impressions not clicks) joined to GA4 and tagged by buying stage to find missing pricing/comparison pages (X 2026-10-19).
- Link building should be an agent, not a template-blaster: competitor backlinks (DataForSEO) → waterfall enrichment → score → Claude finds where your link adds value → 3-line email → 3-step Instantly sequence → auto-classify replies to CRM, weekly on cron for ~$50/month in API costs (X 2026-10-19).
- Google Ads: PMax on defaults looks mid — prune assets per type, bid on conversion value (upload top 10–20% customers as high value), mine search-term insights, fill every format, derive budget from data. Small-budget local ads: one goal, track leads (calls >60s), search only, run ads when someone answers, 3–5 tight ad groups, weekly negatives/challenger ads, max clicks with CPC cap until 15–30 conversions. AI Mode ads are written live by Gemini from your feed/assets/landing page, need AI Max or PMax — feed quality and answer-first landing pages are the whole game (X 2026-10-19).
- AI UGC: a Seedance 2.5 talking-head workflow (hook/pain/outcome script → TTS ad read → avatar + script + MP3 → 480p → Whisper word-timestamp check and splice → upscale to 1080p) makes SaaS UGC ads for about $4 each (X 2026-10-19).

### From public writing (2026-10-21 incremental)
- SEO refresh first: pull Search Console keywords each page ranks 11–20 for, pull the article from the CMS API into an LLM, add a how-to section (or rewrite one) for that keyword, publish back via API, log article/date/change in Postgres and dashboard it — judge only by new clicks and new leads to those pages (X 2026-10-20).
- Google Ads → Salesforce attribution without another tool: UTMs + auto-tagging (gclid); a first-party cookie storing first/last touch UTMs, gclid, referrer, landing page; hidden form fields mapped to lead fields and carried to contact and opportunity on conversion (the step everyone forgets); send closed-won back to Google as offline conversions with gclid and deal value; one report of spend vs pipeline/revenue by campaign — usually 2–3 campaigns drive all revenue (X 2026-10-20).
- ABM with AI ads: build a TAM map (accounts + people with business email, personal email, personal phone), upload as customer match on Meta/Google/LinkedIn, ship new creative weekly so novelty beats frequency fatigue, target the same accounts sales is outbounding, de-anonymize site traffic and rank-stack accounts by signals (X 2026-10-20).
- B2B Facebook ads are his best channel now: ad and landing page on the same pain/outcome, cohorts for awareness/consideration/conversion, server-side Conversions API, send back only ICP-matching conversions; opt out of Meta's product-browsing default (Advantage+ creative → destination settings) before Oct 28 for lead gen (X 2026-10-20).

### From public writing (2026-10-22 incremental)
- GTM engineering stack is simple: Postgres with 3 tables (accounts, people, signals); waterfall enrichment (Apollo → GetLeads → LeadMagic → guessed first.last@/first@, verified with MillionVerifier — pay the next provider only when the cheaper one misses); re-verify everything; a daily agent on Exa for buying signals (funding, hiring for the role you sell to, new tech, founder posting about the problem) written to Postgres with the URL as proof; score and push the good ones to Instantly — no 40 Clay tables or $2k/mo stack (X 2026-10-21).
- Best cold-email timing: they just started a new job (new VPs review the whole stack in 90 days) or their company just posted a job (they've publicly told you the problem and their tools). Pull job changes/posts daily (Coresignal) into Postgres, match to TAM, find/verify the decision maker, send under 75 words with the new title or job-post title as variables — the timing is the personalization (X 2026-10-21).
- Marketing AI agents should be discrete code running a system on a live data stream — research creative, upload, kill losers, promote winners, make more like winners — not a free-thinking model that can "go rogue" (X 2026-10-21).
- Meta is sequencing ads (sequence learning since Nov 2024, GEM Nov 2025, target-aware attention Aug 2026; ad sequencing live in auction campaigns: awareness/engagement objective, target frequency, lifetime budget, 7-day minimum, 2+ ads). Stop testing one ad in a vacuum — build the path (hook, problem, testimonial, case study, offer) (X 2026-10-21).
- AI creative workflow: brands will keep a cast of trademarked AI characters in the style guide, matched to each audience; avatar UGC = Exa-scraped pain points → hook/pain/outcome scripts → ElevenLabs voice read first so Seedance only lip-syncs; keep AI ads on brand with a vision loop that checks each draft against every style-guide rule until it passes (how they do regulated industries) (X 2026-10-21).
- Getting started is a 10-minute setup: Claude Code + one working folder with all API keys in one .env; the power is chaining tools (LinkedIn engager scrape → enrich → verify → cold email; warehouse SQL; CMS landing pages; batch ad uploads; newsjacking). An agent with a pipeline, warehouse, server, storage, cron, and git can run marketing better than most agencies (X 2026-10-21).

### From public writing (2026-10-23 incremental)
- "Stop paying for SaaS" series — rebuild the tool in Claude Code and pay per use: ad spy tools (scrape Meta/Google/LinkedIn ad libraries with ScrapeCreators, Gemini Flash tags hook/angle/offer/format, anything running 30+ days is a winner); ZoomInfo seats (Claude writes the ICP, GetLeads → Apollo → LeadMagic waterfall, MillionVerifier "ok" only, one Postgres table, weekly cron); Surfer/Clearscope (Serper top 10 → checklist of terms in 7/10 pages → rewrite only the gaps; prioritize queries you already rank 11–20 for in Search Console) (X 2026-10-22).
- Attribution tools (Triple Whale, Northbeam) are mostly six buildable parts: UTMs + click IDs, first-party cookie for first/last touch, hidden form fields or Shopify order attributes, server-side Meta CAPI and Google offline conversions, warehouse sync, one dashboard — owning the SQL shows why a campaign gets credit (X 2026-10-22).
- Reporting: replace Supermetrics-to-Sheets with an hourly warehouse pipeline with freshness checks, modeled cross-channel tables and Claude Code over MCP; the CMO has lived in a "data desert" behind CTO-owned warehouses and no longer needs a ticket to see what's working (X 2026-10-22).
- Content and creative: cut talking-head clips locally with Whisper + ffmpeg + Claude instead of Opus Clip/Descript; make AI UGC with a cloned voice read first, Seedance lip-sync at 480p, Whisper check against the script, ffmpeg resize — skip AI upscalers; mine Reddit/X complaints (ScrapeCreators) for pain points and exact quotes to use as ad copy, H1s and cold-email first lines (X 2026-10-22).
- Warm outbound beats cold as AI floods every channel: trust is the one thing AI can't fake, so a warm intro gets read when the 20th cold email gets deleted (X post promoting In the Pit ep with Super Connector, 2026-10-22).

### From public writing (2026-10-24 incremental)
- Static ads with Claude Code + GPT Image 2 for cents each: scrape your site into a brand style guide, pull competitor ads from the Meta ad library and pain points from Reddit, write 20 concepts (one pain point + one desired outcome each), generate at 3:4, have a vision model check against the guide, upload winners as paused ads — you're replacing the 3-day turnaround, not taste (X 2026-10-23).
- Build a media company for your company: platforms give free reach to content that keeps people on-platform (more ad inventory for them); AI agents can now run many LinkedIn/X/YouTube/TikTok/IG accounts to drive discovery and inbound (X 2026-10-23).
- LinkedIn profile-viewer outbound: LinkedIn Premium de-anonymizes viewers → PhantomBuster extracts new viewers → ICP filter → HeyReach DM sequence → waterfall enrichment for email → cold email on Instantly with an offer (X 2026-10-23).

### From public writing (2026-10-25 incremental)
- Price distribution in AI terms: think of it as tokens cost per thousand impressions (X 2026-10-24, quoting @ecommcowboy).

### From public writing (2026-10-28 incremental)
- Channel sequencing: start with two of paid ads, cold email, cold DMs, founder-led social (money next month); SEO, newsletter, podcast guesting and YouTube pay off ~12 months out — run it like personal finance in your 20s, 80% on what keeps you alive, 20% on what compounds, flip once past $1M ARR (X 2026-10-27).
- AEO/GEO is just SEO across three engines: Gemini/AI Overviews = Google, ChatGPT mostly Bing, Copilot = Bing, Claude = Brave — set up Bing Webmaster Tools, ping IndexNow on publish, check Brave rankings, write long-tail pages with direct answers (X 2026-10-27).
- Own the stack instead of paying VC-backed markups: waterfall enrichment is a Python script (getleads > icypeas > prospeo > leadmagic > findymail > apollo, verify with Million Verifier, write to Postgres, run on a cron); SaaS SEO without a Semrush seat (refresh pages ranking 11–20 first, DataForSEO for bottom-of-funnel 'x vs y / alternative / review / best x for y', landing pages for tool keywords, refresh every 30 days) (X 2026-10-27).
- Agents on ad accounts: read from a warehouse fed by a data pipeline, use the API only for writes — hammering the Meta API for reads gets accounts flagged; a coding agent running Google Ads daily (LLM-judged search-term intent, negatives, keyword/ad/H1 match) beats a human media buyer checking twice a week (X 2026-10-27).
- Meta structure that works now: one Advantage+ campaign, broad, CBO, optimize for the deepest event with ~50 conversions/week, ship ads in batches of 5 as a sequence, kill ad sets not single ads, spend saved time on creative; cheap AI UGC via Reddit pain points → scripts → cloned voice → Seedance, uploaded in one ad set for Andromeda to pick (X 2026-10-27).
- Warm signals over cold lists: scrape engagers of 20 creators' LinkedIn posts in your space, ICP-match with an LLM, waterfall-enrich, verify, send via Instantly with a 3-word subject and <160 characters selling the outcome; exact-match-domain directories (e.g. 'best med spa in austin') built with Claude Code and sponsored by your product capture searchers (X 2026-10-27).

### From public writing (2026-10-29 incremental)
- Build your own TAM list instead of buying SMB lead lists 400 other founders already bought: Claude Code in an empty folder, describe the ICP, pull every business from LeadMarina or an Apify Google Maps actor into Postgres, waterfall-enrich and verify owner emails — 10,000 rows for about the price of a burrito (X 2026-10-28).
- Google Ads for SaaS, simply: bottom-of-funnel keywords, phrase match, keyword in the ad and the landing page H1 + first paragraph, separate conversion events for signup and payment so Google learns who pays, keep only keywords that produce payments, judge on CAC vs LTV vs payback — if $1 in brings $5 LTV, turn it up (X 2026-10-28).
- A marketing engineer should have every channel live in 5 days (Mon data warehouse + one dashboard; Tue Google Ads; Wed Meta with Reddit-pain statics/UGC in one Advantage+ campaign; Thu refresh page-2 SEO keywords; Fri LinkedIn-engager outbound into Instantly) — still 'auditing the stack' in week 3 is a problem (X 2026-10-28).
- Creative is the targeting: ads should look and sound like the buyer (50-year-old roofer next to his truck) — GPT image + matching ElevenLabs voice, hook + desired outcome, ~50 at $2.50 each into one open-targeting CBO ad set, prune what spends without converting. Mine competitors' ad libraries (ScrapeCreators + Gemini tagging hook/angle/offer/format; 30+ days running = winner), find the empty angles, validate on Reddit, make ads for the gaps (X 2026-10-28).
- Other agent plays: job-post outbound (companies hiring for the job your product does have budget and urgency — scrape with Apify, research with Exa, LLM-pick the decision maker, enrich/verify, same-day email on a cron); rank on domains Google already trusts (LinkedIn article titled with the exact keyword, written off page-1 results, submitted to an indexer); a zero-person industry news show/newsletter (agent-written monologue, ElevenLabs, Transistor) inviting your whole TAM; cloud-run TikTok slideshow accounts in proven formats; Claude Code + DaVinci Resolve MCP replacing a $1,600/mo editor, but you still need your ear for the last 5% of timing (X 2026-10-28).

### From public writing (2026-10-30 incremental)
- Second-time founder playbook: find a job that costs $150k/yr, automate it, sell it for $50k/yr, and have a coding agent with 20 data APIs find and cold email 50,000 buyers a month before the product is done (X 2026-10-29).
- Google Ads: an LLM reading the search terms report every day saves more budget than an agency — 'does this person want to buy? yes or no'; no = negative match, yes + converts = its own ad group with matching ad and landing page; run as a cron on the warehouse (X 2026-10-29).
- Cheap traffic plays: one-shot directory sites (agent scrapes the niche, Claude Code plans in plan mode then one-shots it, submit to directories, index, brand sponsors every page, refresh monthly) win Google traffic and ChatGPT citations; AI-search arbitrage = prompts where competitors get cited and you don't (Promptwatch list, DataForSEO AI volume, 'best x for y' page with the answer in the first 2 sentences, IndexNow, check Bing/Brave); agent-run SEO makes leads through CTA placement (after first paragraph, 25/50/75% scroll, 30% popup) tracked to signups in GA4 (X 2026-10-29).
- Creative and channels: Claude Code + GPT Image replaces a $3k/mo static designer (competitor ads, style guide, 5 ideas on empty angles, 5 per ad set, kill losers); Meta is sequencing ads (sequence learning Nov 2024, GEM Nov 2025, target-aware attention Aug 2026) so ship batches across awareness/consideration/close and use ad sequencing; cold email infra is ~$125/mo for ~10,000 emails (Hypertide + Instantly), short '{company} quick question' copy, no spintax or 9-step sequences; give Claude Code the whole tool stack (Seedance, GPT Image, Apollo/GetLeads/Findymail, MillionVerifier, DataForSEO + Serper, ScrapeCreators, Exa) and it's a growth team; pick a vertical (tattoo removal, med spas…) and build vertical agent software — those 'AI assistant for x business' companies are growing fastest (X 2026-10-29).

### From public writing (2026-10-31 incremental)
- Facebook ads agents fatigue the account by regenerating last time's winner; the loop that works is a testing campaign (5 ads per ad set), winners graduate to their own campaign on a deeper event like payment, fresh creative DNA from competitor ad libraries / trending short form / Reddit, remixed back with a new angle each cycle. Use a Business Manager system user token (ads_management, ads_read), not the 60-day Graph API Explorer token (X 2026-10-30).
- B2B on Meta: Facebook ads are the best-performing B2B channel most founders won't touch — send signups back via the server-side Conversions API only when they match ICP (company size, title, business email) so Meta learns a real customer (X 2026-10-30).
- Warm outbound: scrape daily engagers on competitors' LinkedIn ads with Apify (never give an agent your own LinkedIn login), ICP-match, enrich, verify, and email the outcome the competitor promised but better; cold call ~1,000/month people who engaged with LinkedIn posts on your problem — one sentence who you are, one question, book or hang up (X 2026-10-30).
- SEO/AI search: Claude Code + Keywords Everywhere + DataForSEO replaces an agency retainer (keyword universe, SERP gaps, per-vertical long-tail pages with schema, domain-intersection link building); remix 10 competitors' sitemaps clustered by topic and add a recorded 30-min rant they can't copy; AI search for B2B SaaS is mostly 'best x for y' pages with the answer in the first 2 sentences, a comparison table and real pricing, honest about fit (X 2026-10-30).
- One person with Claude Code can ship a marketing team's month in a day; AI clip channels (e.g. a Hormozi clip channel) run fully automated: word-level transcripts, LLM picks standalone sections, ffmpeg cuts and appends the offer, hourly uploads (X 2026-10-30).

### From public writing (2026-11-01 incremental)
- GTM engineering is a Postgres database with 3 tables (accounts, people, signals); cron jobs fill signals daily (job posts, LinkedIn engagement, competitor ad engagement, site visits, funding) and on a signal the agent finds the decision maker, enriches, verifies and drafts the email (X 2026-10-31).
- Building agents is the same 5 steps: do the task once with Claude Code beside you, have it write what it did as a skill file, rerun from the skill and fix breaks, after 3 clean runs put it on a server with a cron, give it a warehouse to check its own results (X 2026-10-31).
- Market research: $100/day on Facebook for 30 days (100 ads, one VSL page, a real offer) tells you which pain point sells, which hook stops the scroll and what a booked call costs; the $3k logo teaches you nothing. SEO: make the page that answers the search, good enough to link to, and have an agent do it 500 times (X 2026-10-31).
- Tactics: niche AI-researched resource sites that send referral traffic and run display 'ads' for your own product; pull creator emails from Google site: searches instead of paying for influencer databases; DM ~400/month LinkedIn engagers on posts about your problem (Apify scrape, LLM ICP check, Botdog sequence, message about their comment not your product, non-repliers to cold email); write posts in customers' Reddit words and retarget clickers (3–5% book a demo) (X 2026-10-31).
- Paid ads for a 200+ location franchise: scrape the category's ads with Apify, Gemini breaks them into a Postgres repo the agent queries, ship cohorts of 5 ads every 3 days, a campaign per location, then an agent makes the calls per location. AI UGC: don't upscale Seedance renders (it retouches the face); start from a real creator frame remixed with GPT image, then lanczos-resize to 1080 with sharpen and phone grain in ffmpeg (X 2026-10-31).

### From public writing (2026-11-02 incremental)
- Competitive intel: pull competitors' sitemaps daily on a cron, diff against yesterday, have Claude summarize new pricing/integration/'x for y' pages into Slack on Monday — you see their roadmap before their customers do (X 2026-11-01).
- Layer ads on outbound: upload the cold-email list as customer-match audiences on Facebook, LinkedIn and Google (waterfall-enrich personal emails since work emails match badly) so the email stops feeling cold; and de-anonymize paid-ad visitors who didn't convert and cold email them about the page they viewed (X 2026-11-01).
- A marketing engineer writes the ad copy and the script that makes 200 versions, pipes Seedance into ffmpeg into the Facebook ads API, refreshes page-2 keywords with an agent monthly, turns LinkedIn engagers into verified emails, reads numbers from one warehouse — and gets paid $150k–$300k because one does a team's work. Agencies reporting with screenshots from 6 disagreeing tools should be fired: pipe Google Ads, Meta, GA4, Search Console, Stripe and HubSpot into one warehouse and one CAC/LTV/payback dashboard (X 2026-11-01).
- Google Ads 'high iq': bottom-of-funnel keywords, phrase match, keyword in the ad and H1, optimize for payment, an agent reads search terms daily — not 40 SKAGs and quality-score meetings. Parasite SEO: publish pages written off page-1 results on trusted domains (Gamma docs, shared NotebookLM notebooks, LinkedIn articles) and link to your site while your own domain is new (X 2026-11-01).
- Playbooks: make a founder famous in 12 months with a weekly podcast with people customers follow, 10 shorts per episode, a newsletter to the whole TAM, daily founder posts and retargeting everyone; post-signup nurture = welcome, 1h how-to, then daily why-we-built-it / what-it-is / questions / two case studies, then weekly updates, plain text from the founder; UGC ads = hook + desired outcome, 30s max, write 20, render 20, let the ad set pick (X 2026-11-01).

### From public writing (2026-11-03 incremental)
- Making a product is now a commodity — you can clone a product in a weekend and a feature in an hour — so distribution is the only thing that matters. All marketing is now code and tokens (static ads, media buying via API, SDR research + waterfall enrichment); we call it marketing engineering, and a coding agent needs an environment for it: a live data stream of your business, cloud hosting for agents/databases/artifacts, a git origin so the team is multiplayer, and 250+ tools, all through the CLI. That's Graphed's 'marketing engineering cloud' (X 2026-11-02).
- Why not just let Claude Code do it (investor question on our seed raise): 1) ~50% of marketing teams have no data pipeline + warehouse and IT won't let an agent touch Snowflake — maintaining it is a product in itself; 2) you'd have to monkey-patch ~7 cloud primitives; 3) you need 250+ agent tools and nobody wants that many subscriptions (X 2026-11-02).
- Surviving the saaspocalypse: build for customers on your own cloud — e.g. replacing a customer's hated $150K+/yr digital asset manager ('google drive for enterprise, manual tagging') with an AI-first one where an agent watches and categorizes uploads, shipped as a micro app that amortizes across future customers (X 2026-11-02).
- Customer mix is about 80% in-house teams, 20% agencies — agencies growing fast because they don't want to build/maintain this themselves (X reply 2026-11-02).

### From public writing (2026-11-04 incremental)
- Agents can't do marketing well out of the box — they need an environment: live data, access, and tools; without it they're nerfed. Every company wants to deploy agents for marketing and sales and can't, because marketing usually has no data warehouse access (IT won't hand Snowflake to marketing, let alone an agent) even though marketers are measured on data-driven outcomes. All marketing is now code and tokens; one software engineer can market for a 200+ location business (X 2026-11-04, seed-raise day two).
- The new funnel is agent-managed end to end: ads generated with image/video models and edited programmatically, agents making new ads from what's working, fast static-HTML landing pages agents spin up as needed, and agent lead qualification over iMessage + voice. All marketing is now CPU and inference (X 2026-11-03).
- Raising Graphed's seed round in SF (Nov 2026): Graphed is 'the marketing engineering cloud' — engineers build AI marketing agents for established companies and run them on Graphed's cloud (X 2026-11-03).

### From public writing (2026-11-05 incremental)
- You're a media company that makes product now, not a product company that makes media — anyone can build product; the only arbitrage left is distribution, and for-you-page content gives free distribution if you entertain and educate (X 2026-11-04). Playbook: capture unique source material (fireside chats, PRs, podcasts, sales calls) into a queryable library for agents, then turn insights into platform-native media (seed-dance talking heads, motion graphics, LinkedIn posts, Kurzgesagt-style explainers). Pro tip: none of it has to be from main brand accounts — 100 free LinkedIn pages, $0.50 media for 500 views = $1 CPM.
- Day 3 of Graphed seed raise (X 2026-11-05): +$120K ARR since Monday, 11 calls done / 24 booked. Final frontier is distribution — coding agents can do growth only with the right environment (live data stream, place to ship/host code, tools). All companies are media companies or they die; all discovery happens on social; all marketing is code and tokens (graphic designer → ChatGPT image; UGC/editor → seed dance + Claude Code; media buyer → Facebook Ads API scripts). Multiplayer marketing needs a git origin, shared skills hosting, and shared tool access — which is what Graphed's marketing engineering cloud is.
- Cold-email agent stack (X 2026-11-04): getleads for TAM → findymail > leadmagic > apollo waterfall enrichment → millionverifier → postgres → Instantly + Hypertide inboxes → read-only API for the team.

### From public writing (2026-11-06 incremental)
- Day 4 seed (X 2026-11-06): 14 meetings done / 32 scheduled; first commit in. Framing Graphed as 'the vercel for marketing' — selling compute to marketers. Goal: machine a business plugs into that starts doing distribution (and better LTV via enterprise data pipeline). Moat riff: 'All marketing is now code and tokens; I am the data / where the code lives and runs / the tokens.'
- Competitor LinkedIn deal-flow steal (X 2026-11-05 GTM event + CTAs): monitor 100+ competitor LinkedIn accounts; engagers signal buying cycle; daily net-new engagers → waterfall enrichment → postgres → HeyReach LinkedIn DM + Instantly cold email; ships in ~5 min on a Claude Code skill.
- TAM mapping without Clay for ~$100; Graphed value is enrichment + infra (cron, postgres, 24/7 hosting, retries, unified tool accounts) vs monkey-patching it yourself (X 2026-11-06).

### From public writing (2026-11-07 incremental)
- Day 5 seed (X 2026-11-07): 19 meetings done / 32 scheduled; +$300K ARR since raise began Monday; 35 new paying self-serve customers in a day. 'So you're a service?' — no: selling a marketing engineering cloud/compute; customers pay for first data pipeline + warehouse and replace agencies with code and tokens. Organic: ~30M impressions/yr → ~$5M MQL pipeline/month; demo lead $43, signup $3, paid is a switch he can flip. Thesis: every company will need a marketing engineering cloud; product is commodity, distribution is everything.
- Agents get 'banned' from Facebook Ads by spamming read API calls (TOS violation); fix is pipeline → warehouse, reads from warehouse, API only for writes (X 2026-11-06).
- UGC talking-head ads for ~$4.20 each (100 ads for $420) vs $50; LinkedIn-engagement tracking → per-person cold email via waterfall enrichment; agent-run media companies (X 2026-11-06 live-class posts).

### From public writing (2026-11-08 incremental)
- The 100x marketer now has more leverage than the 100x engineer: learn Claude Code, give it a brand environment (data pipeline, warehouse, cloud runtime, object storage, cron, all ad channels/CMS, git for multiplayer, image/video/transcription tools); then the coding harness is the best marketer in the world — pick a channel and build a system that improves on the data stream; all marketing is code and tokens (X 2026-11-07).
- Facebook ads bottleneck is creative velocity: ChatGPT image statics, Seedance ads remixing scripts across avatars + motion graphics, human creators managed by an agent via SideShift API; store generation JSON in Postgres, multimodal model describes human ads, each ad gets a SKU, ad + GA data to a warehouse tied to business outcomes so learnings cross between human and agent creators (X 2026-11-07).
- Ad spy tool v2: scrape FB/Google/LinkedIn ad libraries with Apify → object storage → small multimodal model describes/transcribes → Postgres + API the creative team's Claude Code can query for trends and differentiation gaps (X 2026-11-07). Trial-reels cadence advice: 3/day every 8 hours (4a/12p/8p), different algorithm than main feed (X reply 2026-11-08).

### From public writing (2026-11-09 incremental)
- Claude Code becomes a marketer with 4 things: truth (hourly live business data in a warehouse, not a pasted CSV), hands (API keys to ad accounts/CMS/CRM), a home (deployed 24/7, not a laptop), tools (seedance, waterfall enrichment, scrapers) — miss one and it's a chatbot (X 2026-11-08).
- Brand-ads agent workflow: scrape Reddit pain points -> static ads (gpt image 2 via kie) -> seedance avatar videos -> fal transcription + motion graphics -> upload to Meta/Google via API -> track to revenue in the warehouse; replaces researcher, designer, editor, copywriter, buyer, analyst (X 2026-11-08).

### From public writing (2026-11-10 incremental)
- All marketing is now code and tokens: one agent replaces designer, copywriter, UGC creator, editor and motion designer; long-form editing crossed the line (Tesseract one-shots a 90-minute podcast); you can make static/UGC ads in minutes by giving Claude Code the skills (X 2026-11-09; Greg Isenberg pod).
- Graphed is the marketing engineering cloud: engineers build AI marketing agents for established companies on Graphed's cloud; he is in SF closing the seed round (X 2026-11-09).

### From public writing (2026-11-12 incremental)
- A marketing engineer who isn't shipping code is ngmi; he built a UGC avatar video app in 48 hours with 65 pre-installed avatars, $4 per 30 seconds, $10 to onboard (X 2026-11-11).

### From public writing (2026-11-14 incremental)
- Marketing SaaS subscriptions are being replaced by open-source, agent-built tools with pay-as-you-go pricing (Clay, Higgsfield called out); software is malleable, tell the coding agent to fix it (X 2026-11-13).

### From public writing (2026-11-17 incremental)
- Launched Graphed, 'The Marketing Engineering Cloud' (live data + tool router + cloud hosting for coding agents); says marketing software and middle marketing work are dead and marketing engineer will be a top-paying 2027 job (X 2026-11-15/16).
- Keeps telling people to cancel paid tools (Clay, HeyGen, Higgsfield, Foreplay/Motion/Atria) in favor of open-source agent-built replacements (X 2026-11-15/16).

### From public writing (2026-11-24 incremental)
- The '100x marketer' is a normal marketer with a coding agent that has truth (live data from ad platforms, GA4, Stripe, HubSpot in one warehouse), tools (paid APIs) and a place to run; every team member becomes a marketing engineer by turning each marketing job into a skill file (X 2026-11-20/21/23).
- Skill files are the new agency moat; agencies will not be paid for hours but for results from agent-run operations; client reporting and media-buying 'middle work' should be automated (X 2026-11-20/21).
- GTM engineering is one postgres database with three tables (accounts, people, signals) filled by a morning cron job (X 2026-11-20).
- Daily open-source 'kill the SaaS' drops: ad spy tool (vs Foreplay/Motion/Atria), waterfall enrichment (vs Clay), UGC avatar videos with Seedance 2.5 at about $4 each (vs HeyGen/Higgsfield); posts the Graphed CTA repeatedly in self-replies (X 2026-11-22/23).

### From public writing (2026-12-01 incremental)
- Keeps open-sourcing skill files that replace paid tools (AI SEO tool vs Ahrefs/Semrush, UGC studio vs HeyGen/Higgsfield, enrichment vs Clay) (X 2026-11-30, 12-01)
- SaaS SEO for 2027: have AI research bottom-of-funnel keywords (x vs y, x alternative, best x for y) (X 2026-11-30)
- Growth 101: try many things, measure, do more of what works (X 2026-11-30)
- Graphed CTA posts repeated many times a day are one signal, not many

### From public writing (2026-12-08 incremental)
- Simple split: GTM engineering is outbound with code (Clay popularized the term; the role sits in sales or revops and builds the outbound machine); marketing engineering is inbound with code (X 2026-12-01, https://x.com/codyschneider/status/2127764719935029279; body truncated in the fetch).
- Keeps open-sourcing skill files that replace paid marketing tools: an open-source 'AI visibility' tool vs Profound ($20K/yr), an open-source 'pay as you go growth employee' vs Viktor, a Slack-based AI marketing agent, and a ~$9 one-shot ad skill in Claude Code (X 2026-12-01/02).
- Graphed is positioned as intentionally agnostic, not a point tool: hand it your SOPs and it works toward them (X reply 2026-12-01, https://x.com/codyschneider/status/2127905559009804643).
- Marketing Engineering Crash Course agenda for 2027: every agent needs live data, a tool router and cloud hosting; data pipeline Airbyte -> ClickHouse so the agent reads the warehouse, not the API; agencies that run on code can keep 70-80% margins instead of 20-30% (X 2026-12-02, https://x.com/codyschneider/status/2128189260218187842).
