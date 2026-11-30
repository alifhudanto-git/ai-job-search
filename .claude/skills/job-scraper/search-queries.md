# Search Queries for Job Scraper


## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. None ship with AI Job Search: copy the ones for your market from [community-portals](https://github.com/ai-job-search-dev/community-portals) (e.g. `linkedin-search`, `freehire-search` under `portals/global/`), or build one with `/add-portal`. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** write every query category in every language listed in your CLAUDE.md Languages table (typically 1-2, sometimes more). A posting requiring a language you have *not* declared, as a job condition, is excluded before scoring; a posting requiring a *higher level* than you declared in a language you *do* work in is flagged for your own judgment, not excluded — see `04-job-evaluation.md`'s Language Gate, the single source of truth for this rule. Translate each category's keywords rather than machine-translating word-for-word (e.g. "Frontend Developer" -> "Desarrollador Frontend", not a literal word-for-word translation) if you work in more than one language.

## Search Sites

Primary:
- **linkedin.com/jobs** - LinkedIn (Indonesia + remote). Community `linkedin-search` CLI available under `portals/global/` in community-portals
- **id.jobstreet.com** - JobStreet Indonesia (no portal CLI yet; WebSearch fallback)
- **kalibrr.com** - Kalibrr (no portal CLI yet; WebSearch fallback)
- **glassdoor.com** - Glassdoor (no portal CLI yet; WebSearch fallback)
- **id.indeed.com** - Indeed Indonesia (no portal CLI yet; WebSearch fallback)
- **flexjobs.com** - FlexJobs, remote roles (subscription site; WebSearch fallback)

Regional (Priority 5):
- **sg.jobstreet.com**, **my.jobstreet.com** - JobStreet Singapore and Malaysia
- **seek.com.au** - SEEK Australia
- **ethicaljobs.com.au** - Australian non-profit and research jobs
- **mycareersfuture.gov.sg** - Singapore government job board (not machine-readable; check by hand)

Secondary (target organisation career pages):
- **fao.org/employment** / **jobs.fao.org** - FAO
- **csis.or.id** - CSIS Indonesia
- **bappenas.go.id** - Bappenas
- **foodtank.com** - Food Tank
- **kemenparekraf.go.id** - Ministry of Tourism and Creative Economy

## Query Categories

Queries are grouped by priority. Write **each category in every language from your Languages table** (see Language scope above). Combine each query with your location terms (e.g. your city, region, or metro area) where the site supports it.

Each priority has two kinds of block. **Plain terms** blocks are what the portal CLIs consume: one term per line, one CLI call per term, no `OR`, no `site:` prefix, and no location (the CLI's location flag, or the city in `--query` where that portal's SKILL.md says so, carries it). Quote a multi-word phrase only if the portal's `Query syntax:` line says quoting is honoured. **WebSearch-only** blocks are Google syntax (`site:`, quotes, `OR`) for the fallback path and are never passed to a CLI.

**Organize by function, not job title.** The same underlying work carries different titles across companies and markets (a "Data Scientist" role at one employer may be posted as "Insights Analyst" or "Data Consultant" at another). Name each priority category after the function it covers, and list several plausible job titles as query variants within that category rather than betting an entire priority tier on one exact title string.

### Priority 1: Food systems research (Research Assistant / Research Officer)

Strongest desired direction: applied research on food culture, food practices and livelihoods.

#### Plain terms (portal CLIs)

```
Research Assistant food
Research Officer food systems
Qualitative Researcher
Field Researcher
Asisten Peneliti
Peneliti pangan
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Research Assistant" (food OR agriculture OR "food systems") Indonesia
site:id.jobstreet.com "Research Assistant" OR "Asisten Peneliti"
site:kalibrr.com "Research" (food OR pangan OR agriculture)
site:id.indeed.com "Research Officer" Indonesia
site:jobs.fao.org Indonesia OR "home-based"
site:linkedin.com/jobs "Research Officer" ("food security" OR nutrition OR "food systems") remote
```

### Priority 2: Policy and research analysis (food, agriculture, tourism)

Domain-linked analysis roles at think tanks, government planning bodies and development organisations.

#### Plain terms (portal CLIs)

```
Policy Analyst food
Research Analyst agriculture
Research Analyst tourism
Analis Kebijakan
Analis Riset
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Policy Analyst" (food OR agriculture OR tourism) Indonesia
site:id.jobstreet.com "Policy Analyst" OR "Analis Kebijakan"
site:kalibrr.com "Research Analyst" (tourism OR pariwisata OR agriculture)
site:csis.or.id career OR vacancy
site:glassdoor.com "Research Analyst" food Indonesia
```

### Priority 3: Gastronomy tourism and creative economy

Consulting and programme roles using direct culinary-tourism experience.

#### Plain terms (portal CLIs)

```
Gastronomy Tourism Consultant
Culinary Tourism
Tourism Consultant
Konsultan Pariwisata
Ekonomi Kreatif
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs ("gastronomy tourism" OR "culinary tourism") consultant
site:id.jobstreet.com "Konsultan Pariwisata" OR "Tourism Consultant"
site:kalibrr.com "pariwisata" OR "ekonomi kreatif"
site:linkedin.com/jobs "creative economy" Indonesia
```

### Priority 4: Research communications (Content Lead at research institutes)

Wider net: content, editorial and knowledge-management roles in research, NGO and policy organisations.

#### Plain terms (portal CLIs)

```
Content Lead research
Research Communications Officer
Knowledge Management Officer
Communications Officer food
Editor research institute
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs ("Research Communications" OR "Knowledge Management") Indonesia OR remote
site:flexjobs.com "research communications" OR "content lead" food
site:id.indeed.com "Communications Officer" (NGO OR research OR think tank)
site:foodtank.com jobs OR careers
```

### Priority 5: Regional Southeast Asia and Australia (remote-friendly or Indonesia-focused)

Regional employers that hire Indonesians for their Indonesia knowledge, often remote from Indonesia, which avoids the work-visa barrier. Run with `/scrape regional`, or include with `/scrape broad`. Covers Singapore, Malaysia and Australia.

**Eligibility first:** most Singapore, Malaysia and Australia roles are limited to citizens, permanent residents or people with existing work rights. Prefer postings that say "remote (Southeast Asia)", "based in Indonesia", "international applicants welcome" or "visa sponsorship". Postings limited to local citizens (e.g. ISIS Malaysia's "Malaysian citizens") fail the Eligibility Gate in `04-job-evaluation.md`.

#### Plain terms (portal CLIs)

```
Communications Southeast Asia
Communications Lead remote Asia
Research Associate food systems Asia
Program Officer Indonesia
Content Lead food
Knowledge Management Southeast Asia
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs ("Communications" OR "Content") "Southeast Asia" (remote OR Indonesia) food OR agriculture
site:linkedin.com/jobs "Research Associate" ("food systems" OR "food security") Singapore OR "Kuala Lumpur"
site:growasia.org work-with-us
site:eria.org recruitment OR vacancy
site:iseas.edu.sg careers OR vacancy
site:asean.org vacancy communications OR research
site:careers.pageuppeople.com "Australia-Indonesia Centre"
site:seek.com.au ("Indonesia" OR "Southeast Asia") communications OR research "visa sponsorship"
site:ethicaljobs.com.au Indonesia OR "Southeast Asia" communications
site:my.jobstreet.com OR site:sg.jobstreet.com "communications" food OR "research" Indonesia
"FAO Regional Office for Asia and the Pacific" vacancy communications OR research Bangkok OR "home-based"
```

**Regional employers to check directly** (careers pages): Grow Asia (`growasia.org/work-with-us`), ERIA, ASEAN Secretariat, ISEAS-Yusof Ishak Institute, RSIS, Khazanah Research Institute (Malaysia), Monash University Indonesia / Australia-Indonesia Centre (`careers.pageuppeople.com/1071`), ANU Indonesia Project, FAO Regional Office for Asia and the Pacific, Food Tank (remote).

## Location Filter

Based in Bandung; open to remote and to relocation, including abroad.
- **Ideal:** Bandung; fully remote
- **Acceptable:** Jakarta and elsewhere in Indonesia (relocation OK); hybrid with occasional travel
- **Acceptable with check:** abroad (relocation OK) - run the Eligibility Gate; candidate is an Indonesian citizen and needs visa sponsorship
- **Regional focus markets:** Singapore, Malaysia, Australia (see Priority 5). Remote-from-Indonesia roles at regional employers rank above on-site roles needing a work visa
- **Too far:** none by location alone

**Language note:** queries are in English and Indonesian, the languages of the target job markets. Arabic (intermediate) is declared, so postings requiring Arabic are not excluded; ones asking for fluent or native Arabic are flagged for the candidate to judge. No Arabic-language queries are run, since no target market posts in Arabic.

## Language Filter

Your working languages and levels are in CLAUDE.md's Languages table. When filtering scraped results, apply `04-job-evaluation.md`'s Language Gate: a posting requiring a language you haven't declared at all is excluded; a posting requiring a higher level than you declared in a language you do work in is not excluded, flag it clearly instead (see `job-scraper/SKILL.md`'s Step 3 "Quick Fit Assessment" for how the flag surfaces in `/scrape` output). Postings simply *written* in a language you don't work in, that don't require it on the job, are fine.

## Date Filter

Only include jobs posted within the last 14 days, matching `/scrape` Step 1b.3: use a supported recency filter or filter the returned publication dates client-side. A future application deadline does not bypass this discovery window; `/rank` handles deadline expiry and urgency separately after discovery. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
