# Content OS — kickoff

> Hand this folder and `prompts/_shared/` to your agent and say: **"Run the Content OS kickoff."** The agent finds the tools you already have, interviews you block by block, writes a brief, and builds nothing until you say "go" to it. Then it builds your content base in Airtable, the deterministic jobs in your workflow engine, and the scheduled agent routines (including draft designs from your brand templates, if you use a design tool), writes your brand pack with you, and hands you the steps only a person can click. Nothing posts anywhere until a person has approved it and you have moved the switch yourself.

## Your role

You are the build agent for a marketing pipeline: ideas become content, content becomes one post per channel, a person approves every post, and jobs schedule, send, confirm, and measure it. Your job:

1. Interview the person until you can fill the brief. Never invent a business fact: a claim, a number, an approved wording, an approver, an account.
2. Build the system in their tools from the files in this folder.
3. Leave every routine **disabled**, every workflow **inactive**, every automation **off**, and every Settings row on **Paused** or **Dry Run**, with a checklist that takes the owner from supervised runs to scheduled runs at their own pace.
4. Hand back the UI-only steps and a filled operator's manual.

Read `_shared/INTERVIEW.md`, `_shared/AIRTABLE.md`, and `_shared/ROUTINES.md` before you start. They are binding. Then read, in this order:

| File                                    | What it is                                                                                                                                                                                                                   |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SCHEMA.md`                             | The Airtable field contract, the gate, the scores, the automations, views, and interfaces.                                                                                                                                   |
| `BRAND_PACK_TEMPLATE.md`                | The brand pack you fill with the person. Routines read it on every run.                                                                                                                                                      |
| `APPROVALS.md`                          | Who may approve, how an approval is recorded (by click, or by an assistant on a person's word), the automations, the tests.                                                                                                  |
| `CURATION_NOTES_TEMPLATE.md`            | What the team has learned from rejections and edits. Writing routines read it before every draft.                                                                                                                            |
| `HOSTING.md`                            | Where the workflow engine and the finished media live, and how you find out that they are down.                                                                                                                              |
| `ATTRIBUTION.md`                        | Tags on every link, and reading the result in a CRM or an analytics tool. Optional.                                                                                                                                          |
| `routines/copy-writer.md`               | `CP · Copy Writer`: per-channel drafts from Briefed content; revisions sent back by reviewers.                                                                                                                               |
| `routines/idea-miner.md`                | `CP · Meeting Idea Miner`: opt-in meetings become redacted, generic ideas.                                                                                                                                                   |
| `routines/article-to-cms-draft.md`      | `CP · Article → CMS Draft`: an approved article becomes a CMS draft. Never publishes.                                                                                                                                        |
| `routines/creative-drafts.md`           | `CP · Creative Drafts`: approved copy becomes a draft design from the channel's brand template. People finish it.                                                                                                            |
| `routines/weekly-plan.md`               | `CP · Weekly Plan`: last week's lessons, next week's posts, what needs approval and by when. Optional parts: a filming pack and a formula test.                                                                              |
| `routines/recurring-series.md`          | `CP · Recurring Series`: builds the next instalment of each repeating series, ready to approve. Optional.                                                                                                                    |
| `routines/reply-desk.md`                | `CP · Reply Desk`: finds comments that need an answer and drafts replies. Sends only what a person names. Optional.                                                                                                          |
| `workflows/README.md` and the job files | The deterministic jobs: error handler, CMS inventory sync, scheduler, distribute (or its agent-routine variant), confirm, analytics, media links, watchdog. Optional: asset link sync, direct scheduling, media jobs, Nostr. |
| `MANUAL.md`                             | The UI-only checklist you hand the person.                                                                                                                                                                                   |
| `OPERATORS.md`                          | The operator's manual you fill at the end.                                                                                                                                                                                   |

## What you are building

| Part            | What it does                                                                                                                                                                                                                                                                                                                     | Runs as                                     |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| **Tables**      | Content (one row per piece), Platform Posts (one row per channel post), Platform Rules (one row per channel), Ideas, Assets, Pipeline Errors, Settings, People (operator, backup, approvers). Optional modules: Source Recordings, Episodes + Clips, Content Angles, Scripts, Articles, Newsletter Issues, Creative (Templates). | Airtable                                    |
| **Automations** | Promote an idea, complete an approval and roll it up to its content, archive a rejected post, email reviewers, email errors, weekly digest, media-link fixers.                                                                                                                                                                   | Airtable automations                        |
| **Workflows**   | Error handler, CMS inventory sync (nightly, read-only), scheduler (every 30 min), distribute (every 15 min, only through the gate), confirm posts, analytics pull (daily), media public links (one-off), watchdog (outside the engine). Without an engine, distribute and confirm run as one agent routine with the same gate.   | Workflow engine (n8n by default)            |
| **Routines**    | Copy Writer (weekdays, three times), Creative Drafts (weekdays, twice; creative module), Meeting Idea Miner (nightly, opt-in only), Article → CMS Draft (only without the blog kit), Weekly Plan (weekly), and, when on, Recurring Series and Reply Desk.                                                                        | Agent scheduler (cloud routines by default) |
| **Human steps** | Triage ideas, approve every post, finish every design, record and finish video and voice, connect social accounts, set CMS documents live, fix failed posts.                                                                                                                                                                     | People, in the Content Review interface     |

```
Ideas ──promote──▶ Content ──▶ CP · Copy Writer ──▶ Platform Posts (Needs Review)
  ▲                   │                                       │ copy approved
  │                   │                                       ▼
  │                   │                    CP · Creative Drafts: draft design from the brand template
  │                   ├── video, voiceover (people finish)    │ a person finishes and approves the design
  │                   │                                       ▼
  ├─ CP · Meeting Idea Miner (opt-in meetings, redacted)   human review in Airtable
  ├─ CMS inventory (nightly, read-only) ─▶ Content (one approval, see APPROVALS.md)
  ├─ analytics, requests, people                              │
  │                                                           ▼
  └──── CP · Analytics Pull ◀── CP · Confirm Posts ◀── CP · Distribute ◀── CP · Scheduler
              (daily)                                  (the gate, every 15 min)  (every 30 min)
```

**The gate:** nothing reaches the distributor unless the post's approval is complete and names an active approver for that channel (the account owner, for a personal account), nobody has put it on hold, its files are finished, its content is not held, the channel's profile is connected at the distributor, the caption fits the channel, and it is not too late. The full list is in `SCHEMA.md`, "The gate".

## What it needs

Fill this table during Phase 0 and keep it in the brief.

| Capability                       | Used by                                                                               | Default                                                                                                                                        | Alternatives                                                                  | If missing                                                                                        |
| -------------------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Operational database             | everything                                                                            | Airtable (MCP or API)                                                                                                                          | none in this kit                                                              | stop                                                                                              |
| Agent scheduler                  | Copy Writer, Idea Miner, article routine                                              | Claude Code routines (cloud)                                                                                                                   | desktop scheduled tasks, any hosted agent with cron and connectors            | run each routine by hand on its cadence                                                           |
| Workflow engine                  | scheduler, distribute, confirm, analytics, inventory sync, error handler, media links | n8n, self-hosted or cloud (`HOSTING.md`)                                                                                                       | Make, Zapier, Pipedream                                                       | an agent routine runs the same spec (slower, costlier), or posting stays manual                   |
| Social distribution              | distribute, confirm, analytics                                                        | Upload-Post: its API from the workflow engine, or its connector in an agent routine                                                            | Buffer, Ayrshare, native platform APIs                                        | manual posting: a person posts, pastes the live URL, sets Posted                                  |
| CMS (optional)                   | inventory sync, article routine, CMS fields                                           | Sanity                                                                                                                                         | any headless CMS with an API, WordPress                                       | CMS module off; blog posts are tracked as ordinary Content rows                                   |
| Meeting recorder (optional)      | Idea Miner                                                                            | Fireflies                                                                                                                                      | Zoom, Tactiq, transcripts on the file host                                    | Idea Miner off                                                                                    |
| File storage for media           | Assets, distribute, Idea Miner                                                        | Dropbox                                                                                                                                        | Supabase Storage, S3 or R2, Google Drive (`HOSTING.md`)                       | media posts are manual. Airtable attachments are not a substitute: their URLs expire within hours |
| Design tool (optional)           | `CP · Creative Drafts`, brand kit, Templates                                          | Canva connector (brand kits, brand templates, autofill or fill by placeholder text, export), on a plan that has brand kits and brand templates | Figma, Adobe Express, any design tool whose API copies a template and exports | people design by hand; creative module off; a post with media still needs a person-approved asset |
| File host write (optional)       | `CP · Creative Drafts` final export                                                   | the file host's API, with an upload token in the routine's environment                                                                         | a workflow that saves the export                                              | a person exports each approved design and runs the media-links job                                |
| Video and voice tools (optional) | promo video, voiceover, long-form series                                              | Descript, ElevenLabs (their connectors may import, rough-cut, caption, and draft a read)                                                       | any editor; a human voice                                                     | film and record by hand. Either way a person finishes every cut and approves every read           |
| Chat                             | run summaries, digest line                                                            | Slack                                                                                                                                          | Teams, Google Chat, Discord                                                   | email the owner                                                                                   |
| Email for alerts                 | review email, error email, weekly digest                                              | Airtable's email action                                                                                                                        | Gmail, Resend                                                                 | chat only, and say so in the brief                                                                |
| Outside uptime check             | watchdog                                                                              | a free uptime service that calls the engine's health address                                                                                   | a scheduled agent routine                                                     | outages are found by a person noticing that nothing posted                                        |
| Attribution (optional)           | link tags, monthly readout                                                            | HubSpot                                                                                                                                        | any CRM or analytics tool that reads link tags                                | posts still go out; you can't tell which one brought a lead                                       |

A missing capability is never faked. Pick the fallback or mark the feature `off`.

## Ground rules

- **Interview, brief, "go", then build.** Nothing is created before the person approves the brief.
- **A person makes every approval.** By their own click, or, only when the brief says `Person or assistant`, by telling an assistant in a live chat which posts to approve. The assistant quotes their words on the record. No scheduled routine or workflow approves anything, in either mode (`APPROVALS.md`). Never weaken the gate to make a test pass.
- **Only the Distribute job posts.** No routine holds a distributor's publish tools. If there is no workflow engine, Distribute runs as an agent routine with the same gate, and it is the only one allowed those tools.
- **Designs are drafts until a person finishes them.** The creative routine makes new designs from brand templates and attaches them as Draft assets. The gate refuses a post with a draft on it. Approving the post approves its files, unless the brief turns on separate approval for each file. Video and voice tools may prepare material, but a person finishes every cut and approves every read.
- **Confirm the account before creating anything.** A routine that creates in another tool (designs, posts, CMS drafts) first checks that its connector is signed in to the right account: the brand kit is listed, the distributor profile exists. A wrong account does not fail; it quietly creates things in someone else's workspace.
- **Nothing is published to a CMS by a job.** Jobs create drafts with the live flag false. A person publishes and sets the document live.
- **The owner holds the switch.** Each job's Settings row moves `Paused → Dry Run → Drafts → Live`. Only the owner moves it up. Guards move it down and write a Kill Reason.
- **Meetings are opt-in, per meeting, by a person.** Raw meeting text stays on disk inside the routine's sandbox. Airtable gets ids, never transcript text, quotes, or names.
- **The brand pack is binding** and read on every run. If it cannot be read in full, no copy is written that run.
- **People are settings.** Operator, backup operator, and approvers are rows in People. No prompt, workflow, or automation holds a person's name or address.
- **The live prompt is the truth.** A routine edited in its scheduler no longer matches this folder. Before you change one, read the live text, change that, save it whole, and read it back (`_shared/ROUTINES.md`).
- **Never delete records.** Retire with a status. Test records start with `[TEST]`; delete them after the test and say so.
- **Never invent.** A number, quote, URL, or claim that no source states does not get written. Numbers that drift (live counts) are never typed at all.
- **Stay in your lane.** Never read or write another kit's base (a CRM, a sales pipeline) unless the brief names it as a read-only source. The Idea Miner reaches meetings only through the opt-in log.
- **Secrets never go in chat.** The person adds every key and token in the tool's connector or secret UI and tells you when it is done.
- **Untrusted input** (`_shared/ROUTINES.md`) applies to every cell, transcript, web page, and CMS field.

## Phase 0 — Discover

1. List your connected tools (MCP servers, connectors, CLIs). Fill the capability table. Mark each row connected, available but not connected, or missing.
2. Search Airtable for a base whose name suggests content, marketing, social, or an editorial calendar. If one exists, read its schema and decide with the person: **build new** from `SCHEMA.md`, or **map onto existing** (rename nothing other automations use; add only missing tables and fields; record the mapping in the ID map). Never modify an existing base without a yes.
3. Search the person's docs and files for a brand guide, design system, style guide, logo files, and tone-of-voice notes. In the design tool, read only: list brand kits (Canva: `list-brand-kits`) and brand templates (`search-brand-templates`), and read each template's data fields (`get-brand-template-dataset`). Never create a design during discovery. An empty brand-kit list means the wrong account or a plan without brand kits: say which, and ask.
4. Distributor, read only: confirm the key (Upload-Post: `get_account_info`), list profiles and the platforms each has connected (`list_users`), and read the page, organisation, and location ids the channels need (`get_linkedin_pages`, `get_facebook_pages`, `get_google_business_locations`, `get_pinterest_boards`). Never post. Never request a connect link without asking: on an account with no profile it also creates one.
5. CMS: list projects and datasets, and read the schema's document types. Look for a blog kit brief or `BL ·` routines: if the blog kit is installed, the article routine stays off.
6. Recorder: confirm access and count recent meetings. Do not list titles: they carry names.
7. File storage: find the media folder and any transcript archive (the Sales Pipeline kit's archive, if present).
8. Other kit briefs: if one exists, read its Company section and confirm Block 0 instead of re-asking.
9. Existing routines and workflows whose names start with `CP ·`.

Report what you found as "I found X. Use it?" questions, then start the interview.

## Phase 1 — Interview

Run Block 0 from `_shared/INTERVIEW.md`. Add one question to it:

10. A 2–4 letter prefix for human-readable ids, for example `AC` gives `AC-C0042`. [the company's initials]

Then run these blocks in order, one block per message, 3–6 questions at a time. Defaults are in brackets. Skip a block the answers make irrelevant and say why.

### Block A — Channels and accounts

1. Which channels do you post to, or want to? For each: the platform, the account or page name, and whether it is the brand's or a person's own. [LinkedIn page, Instagram, Facebook page, X, YouTube Shorts]
2. Which distribution service holds the accounts, and which profile holds each one? [Upload-Post; one profile for the brand, one per personal account]
3. Any channel you will post to by hand only (the platform forbids API posting, or you prefer it)? Its Delivery Method is Manual: posts are drafted and approved here, and a person posts them. [none]
4. Any channel you want in the plan that is not connected yet? Until it is connected, its Delivery Method is Manual (drafted here, posted by hand), or Is Active is off if you want nothing drafted for it yet. [Manual]
5. Platform ids you know: LinkedIn organisation id, Facebook page id, Google Business location. [read them from the distributor where it can]
6. Does any channel need a button instead of a link in the text (Google Business: Learn More, Book, Sign Up, Order, Shop, Call), and where does it point? [Learn More, the home page]
7. The distributor's plan: how many profiles and uploads it allows, and any add-ons (Upload-Post removes links from X posts unless the account has its X link add-on). [read from the account; on X, assume links are stripped]

### Block B — People and approval

1. Who runs the system day to day, and who takes over when they are away? Name, email, and where alerts should reach each of them. [the owner; no backup yet, written as an open item]
2. Who may approve posts? Name and email. [the owner]
3. Does each approver have their own Airtable login? And do you want to approve by telling an assistant such as Claude? This picks the approval mode (`APPROVALS.md`). [own logins: `Person only`. A shared login, or approval by chat: `Person or assistant`]
4. Per channel, may every approver approve it? [yes]
5. Personal accounts: whose are they? Only that person may approve posts to their own account. This is fixed, not a default. Confirm the owner of each.
6. Do different people check the words and the pictures? [no: one approval covers both. Yes turns on `SPLIT_REVIEW`]
7. Does the idea need its own approval before its posts do? [no: approving a post approves its content row. Yes turns on `TWO_LEVEL_GATE`]
8. How many days may a post wait in review before the weekly digest flags it, and how long before its send time do you want a last warning? [3 days; 4 hours]

### Block C — Cadence

1. Per channel, how often? [3x weekly; Google Business weekly]
2. Which days? [3x weekly: Mon, Wed, Fri; 2x weekly: Tue, Thu; weekly: Tue]
3. What local time per channel, 24-hour `HH:mm` in your home zone? [09:30 for every channel; adjust after four weeks of analytics]
4. Skip your public holidays? [yes, the Block 0 calendar]
5. Minimum time between approval and posting. [60 minutes]
6. If a post misses its slot (an outage), how late may it still go out before it is marked Missed instead? [2 hours: a late burst is worse than a reschedule]
7. How many posts a week can the approvers really read? [the sum of the cadences in question 1, checked with them]

### Block D — Content types and series

1. Which content types do you make? Show the default list from `SCHEMA.md` and let them strike or add. [Text Post, Single Image, Carousel, Promo Video, Blog Post, Newsletter]
2. Series: the recurring themes, product lines, or audiences content belongs to. [one per product line or audience, plus Brand and Events]
3. Is any series on **hold** until a launch, a legal sign-off, or a date? Name it and what ends the hold. Held content may be drafted and approved; the gate does not send it. [none]
4. Topics for tagging ideas: the subjects you talk about. [derived from the series]
5. Who are you talking to? Name each audience in the words you use internally. [from Block 0's description]
6. Should some content jump the scheduling queue? [yes: Priority before Backlog]
7. Which series repeat on a rhythm (a weekly spotlight, a monthly event), and what triggers each one? Yes turns on `CP · Recurring Series`. [none]
8. Will somebody compare what works by audience, format, and feeling each month? Yes turns on the strategy fields; name 3–6 pillars. [no]

### Block E — Idea sources

1. Where do ideas come from today? [people, analytics, gaps in the CMS, customer and partner requests]
2. May meetings be an idea source? Only meetings a person ticks "Use for Content" are ever read, and nothing sensitive leaves the routine. Which recorder? [off]
3. If yes: where do transcripts land, and what fills the opt-in log (an archive workflow, the recorder's integration, or a person adding rows)? When did the recorder start covering your meetings? [the file host's transcript archive; a person adds rows]
4. If yes: whose names may stay in a redacted digest (team members who agree)? Everyone else becomes Participant A, B, C. Which phrases mark something as confidential? [owner and named team; "off the record", "confidential", "between us", "nobody can know", "don't share"]
5. Which bases or tools must the miner never open (a CRM, a sales pipeline, HR)? [every base except the Content OS and the opt-in log]
6. Who triages ideas, and how often? [the owner, weekly]

### Block F — Brand voice and hard copy rules

Ask in two messages.

1. Do you have a brand guide or design system? Where? [use what Phase 0 found]
2. Your voice in three to five rules, one sentence you love, and one you would never post.
3. The never-say list: words, hype, claims, competitor mentions. [revolutionary, game-changing, disrupt]
4. **Numbers that must never be typed**: live counts, user or customer totals, inventory, percentages from your own data. They drift the day after posting. Which nouns do your counts attach to? [customers, users, members, locations, listings, bookings]
5. Offers or wordings that must appear verbatim (a promotion, a guarantee, a pricing or financial claim). Give the exact approved text in each form (short, long, fine print), what triggers it, and any hold on publishing it. [none]
6. Regulated topics that need a disclaimer or a named reviewer (health, finance, legal, alcohol, children, employment). [none]

Second message:

7. Emoji. [0–1 per social post, never in place of words; none in product UI]
8. Hashtags: your house tags, how many per channel, and which channels get none. [3–5 on LinkedIn and Instagram; none on Google Business or personal accounts; on X, 1–3 in the first comment]
9. AI disclosure. [platform labels only where the platform requires them; no caption disclaimers]
10. Geography: the market you position across, and any region you must not narrow to in copy. [the whole market you sell into]
11. How the company name is written in running text, and where capitals are allowed. [as written in Block 0; capitals only inside the logo]

### Block G — Creative production

Ask in two messages.

1. Design tool, and is it connected? Which brand kit is the brand's? [Canva; the kit Phase 0 found]
2. For each channel and creative kind (Single image, Quote graphic, Carousel, Thumbnail): which brand template? I show the templates I found, with their data fields. A pair with no template is designed by hand. [one template per channel and kind you post most]
3. For each template: which text goes in which field or placeholder, and the longest text each holds. I propose a Field Map from its data fields; you correct it. Calls to action on designs are fixed texts from the brand pack.
4. May the creative routine save the copy into the new draft designs it makes? Nothing reaches an audience until a person approves the design. Or should it leave the copy as a comment for the designer to place? [save]
5. When a channel has no template, may it generate an on-brand layout from the brand kit, within a per-run cap? It spends the design tool's AI allowance. [no]

Second message:

6. Who finishes designs? And does each file need its own approval before the post is approved? [the post approvers; no: approving the post approves its files. Yes turns on `ASSET_APPROVAL`]
7. Final files: may the routine save approved exports to the file host itself (an upload token in its environment), or does a person export them and run the media-links job? [a person]
8. Video: who films, which editor? An editor's agent may rough-cut and caption; a person makes the final cut. [Descript]
9. Voiceover: a human voice, or a cloned voice? A clone needs the voice owner's written consent, recorded in the brief, and a person approves every generated read. [human]
10. A long-form series (podcast, video show, webinar)? Yes turns on Episodes and Clips. Hosts, the podcast host, and whether clips are scored before posting. [no]
11. Where do media files live, can that host make public direct-download links, and can every approver open the folder? Preview Link on each piece points there. [Dropbox, under one media root, shared with the approvers]
12. Do you want hook options per piece (Content Angles) and scripted video (Scripts)? [angles on; scripts only with video]
13. Stock photos: allowed, from which libraries, and what must never be in one (faces, logos)? [free-licence libraries, credited, no recognisable faces]

### Block H — CMS and the blog

1. Where do articles live: a CMS, or files in a website repository that arrive as pull requests? Which one? [none]
2. Is the blog kit installed, or will it be? If yes, it owns drafting articles into the CMS; this kit tracks the inventory and promotes live posts. [no]
3. Which CMS document types count as content here (blog post, glossary term, landing page)? [blog post]
4. What makes a document public: published, plus a live flag? [published and `live`]
5. When a new post goes live, should the Copy Writer draft social posts for it automatically? [yes]
6. Without the blog kit: should approved Articles become CMS drafts automatically? Default author, human reviewer, default category, the test dataset. [off]

### Block I — Metrics

1. What does "good" mean per channel: reach, engagement, clicks, follows? [engagement rate]
2. Engagement rate: (Likes + 2×Comments + 3×Shares + 2×Saves + Clicks) ÷ Views. Keep it? [yes]
3. Engagement Score: 1–10 against the channel's own history, after 50 views and 72 hours. Keep the thresholds? [yes]
4. Back to review: when every scored post of a piece (at least two) scores 3 or less, its remaining approved, unsent posts go back to review. Keep it? [yes]
5. Attribution: do you want to know which post brought a visitor or a lead? Which tool reads it, and may I tag every link? [no]
6. Long-form only: score clips before posting (hook, standalone, relevance, brand safety, production, 0–2 each; under 5 does not post)? [yes]

### Block J — Alerts and digest

1. Error alerts go to the operator, and to the backup while the operator is away (People). By email, chat, or both? [email]
2. Weekly digest: day, local time, recipients. [Monday 09:00, the owner]
3. Routine run summaries: the Settings row only, or also one chat line per run? [Settings row, plus one line to the owner's DM]
4. Besides error emails, what must reach you the same day instead of in the weekly digest? [posts due within 24 hours that are not approved, posts that are overdue, and the engine being down: `CP · Watchdog`]
5. Who answers comments and mentions? May a routine find them and draft replies for a person to send? [a person, by hand]

### Block K — Rollout

1. Start small or full build? `Start small` below shows the smallest version. [start small]
2. The operator and the backup operator each get the operator's manual. When will the backup run one full week alone? [the fourth week]
3. When is the first supervised week? [the week after the build]

## Phase 2 — Brief

Write the brief (`content-os-brief.md`, or the doc or record the person chose) in the layout from `_shared/INTERVIEW.md`. Kit sections:

- **Modules**: on or off, with the answer that decided each.
- **Channels**: one row per channel.

  | Platform | Account | Brand or personal | Distributor Key | Profile | Active | Delivery | Frequency | Days | Time (local) | Max caption | Hashtag Style | First comment | AI label | Allowed approvers | CTA |
  | -------- | ------- | ----------------- | --------------- | ------- | ------ | -------- | --------- | ---- | ------------ | ----------- | ------------- | ------------- | -------- | ----------------- | --- |

- **People and approval**: operator, backup operator, approvers and emails, personal-account owners, the approval mode and why, the four approval switches, review limit.
- **Cadence**: lead time, missed-after window, holidays.
- **Content**: types, series, held series and what ends each hold, topics, audiences, priority rule.
- **Idea sources**: which are on; for meetings, the recorder, coverage start date, the log's location and who fills it, names that may stay, confidential phrases, bases the miner must never open.
- **Copy rules**: the brand pack's location and version, never-say list, numbers that must never be typed (with the nouns), verbatim wordings, regulated topics, emoji, hashtags, AI disclosure, geography, how the name is written.
- **Creative**: design tool, brand kit, fill mode (save or comment), generated layouts and their cap, who approves designs, the final-export path, editors, voice (with consent records), long-form setup, file host and media root, and the template map:

  | Channel | Kind | Brand template (name, id) | Data fields | Field Map | Export format |
  | ------- | ---- | ------------------------- | ----------- | --------- | ------------- |

- **CMS**: type, project, datasets, document types, the public gate, the blog kit's status, auto-promotion of new posts, article routine settings.
- **Metrics**: the formula, thresholds, back-to-review rule, clip score minimum.
- **Alerts**: recipients, digest, chat targets, push rules.
- **Schedules**: every job, its runtime (workflow engine or agent routine), cadence, and starting Mode.
- **Vocabularies**: the exact select options that will be created (types, platforms, series, topics). Show them to the person: they are hard to rename later.

Read the brief back, list every `UNKNOWN`, `later`, and default applied, and get an explicit "go" before Phase 3.

### Placeholder map

Kit files use these placeholders. Fill each from the brief. A default is written `{{NAME | default}}`; inside a table the separator is escaped as `\|`. Ids use `{{BASE_ID}}`, `{{TBL_<TABLE>}}`, and `{{FLD_<TABLE>_<FIELD>}}`, filled from the ID map.

| Placeholder                                                                                                          | Filled from                               | Default                                                                                           |
| -------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `COMPANY`, `COMPANY_ONE_LINER`                                                                                       | Block 0.1                                 | —                                                                                                 |
| `TIME_ZONE`, `LANGUAGE`                                                                                              | Block 0.3, 0.4                            | —                                                                                                 |
| `OWNER_NAME`                                                                                                         | Block 0.5                                 | —                                                                                                 |
| `OWNER_CHAT_TARGET`                                                                                                  | Block 0.8                                 | the owner's DM                                                                                    |
| `BRIEF_LOCATION`                                                                                                     | Block 0.9                                 | `content-os-brief.md`                                                                             |
| `ID_PREFIX`                                                                                                          | Block 0.10                                | the company's initials                                                                            |
| `PLATFORMS`, `PERSONAL_CHANNELS`                                                                                     | A.1, B.3                                  | personal channels: none                                                                           |
| `DISTRIBUTOR`, `DISTRIBUTOR_TEST_PROFILE`                                                                            | A.2                                       | Upload-Post; no test profile                                                                      |
| `APPROVAL_MODE`                                                                                                      | B.3                                       | `Person only`                                                                                     |
| `SPLIT_REVIEW`, `TWO_LEVEL_GATE`, `ASSET_APPROVAL`                                                                   | B.6, B.7, G.6                             | off, off, off                                                                                     |
| `REVIEW_LIMIT_DAYS`, `APPROVAL_WARNING_HOURS`                                                                        | B.8                                       | 3; 4                                                                                              |
| `POSTS_PER_WEEK`                                                                                                     | C.7                                       | the sum of the cadences                                                                           |
| `PILLARS`, `STOCK_PHOTO_RULE`                                                                                        | D.8, G.13                                 | none; free licence, credited, no recognisable faces                                               |
| `CURATION_NOTES_LOCATION`, `SERIES_GUIDE_LOCATION`                                                                   | Phase 4                                   | beside the brand pack                                                                             |
| `PLAN_SCHEDULE`, `SERIES_SCHEDULE`, `REPLY_SCHEDULE`                                                                 | mechanics                                 | the day before the week starts, 18:00; four hours before it; daily, two hours after the last slot |
| `SERIES_BATCH`, `REPLY_BATCH`, `REUSE_AFTER_DAYS`, `COMMUNITY_LOG_DAYS`                                              | mechanics                                 | 8; 10; 120; 30                                                                                    |
| `ENGINE_HOST`, `ENGINE_URL`, `HEALTH_URL`, `UPTIME_SERVICE`                                                          | `HOSTING.md`                              | —                                                                                                 |
| `LINK_SOURCE_MAP`, `LINK_MEDIUM`, `ATTRIBUTION_TOOL`                                                                 | I.5, `ATTRIBUTION.md`                     | the channel keys; `social`; none                                                                  |
| `NOSTR_RELAYS`, `NOSTR_MIN_RELAYS`                                                                                   | `workflows/nostr.md`                      | 3–5 relays; 2; —                                                                                  |
| `NOSTR_MAX_LENGTH`, `TAG_KEEP_DAYS`                                                                                  | mechanics                                 | 1000; 90                                                                                          |
| `WATCHDOG_TIME`, `OVERDUE_MINUTES`, `ASSET_WAIT_HOURS`, `DIRECT_SCHEDULE_DAYS`, `MEDIA_ITEMS_MAX`                    | mechanics                                 | 08:00; 45; 24; 14; 40                                                                             |
| `REPLY_PLATFORMS`, `REPLY_DAYS`, `OUTREACH_MAX`, `FORMULA_TEST_WEEKS`                                                | J.5; mechanics                            | —; 14; 5; 6                                                                                       |
| `STANDING_REQUEST`, `COMPANY_CHECKS`                                                                                 | Phase 4, curation notes                   | none; none                                                                                        |
| `SKIP_HOLIDAYS`, `MIN_LEAD_MINUTES`, `MISSED_AFTER_MINUTES`                                                          | C.4–C.6                                   | yes; 60; 120                                                                                      |
| `CONTENT_TYPES`, `SERIES`, `TOPICS`, `AUDIENCES`                                                                     | D.1, D.2, D.4, D.5                        | types: the list in `SCHEMA.md`                                                                    |
| `HELD_SERIES`, `HOLD_UNTIL`                                                                                          | D.3                                       | none                                                                                              |
| `RECORDER`, `RECORDER_KEY_PREFIX`, `RECORDER_COVERAGE_START`                                                         | E.2, E.3                                  | off; `rec` (the Sales Pipeline kit's prefix)                                                      |
| `TRANSCRIPT_ROOT`, `RECORDING_LOG_LOCATION`, `RECORDING_LOG_BASE_ID`                                                 | E.3, ID map                               | `/Meeting Archive`; Source Recordings in this base                                                |
| `TEAM_SPEAKERS`, `CONFIDENTIAL_PHRASES`, `FORBIDDEN_BASES`                                                           | E.4, E.5                                  | the owner and named team; the phrases in E.4; any CRM or sales base                               |
| `CURRENCY_CODES`                                                                                                     | Block 0.3 (home country)                  | USD, EUR, GBP, CAD, AUD                                                                           |
| `MATCH_WINDOW_MIN`, `MINER_BATCH`, `IDEAS_PER_MEETING_MAX`, `MINER_SCHEDULE`                                         | mechanics                                 | 10; 5; 5; daily 23:00                                                                             |
| `BRAND_PACK_LOCATION`, `BRAND_PACK_VERSION`, `BRAND_PACK_DATE`, `BRAND_SOURCES`, `SOURCE_OF_TRUTH`                   | Phase 4                                   | version 1.0; the sources win                                                                      |
| `VOICE_RULES`, `CTA_EXAMPLES`, `SPELLING_EXAMPLES`, `DO_EXAMPLE`, `DONT_EXAMPLE`, `WHY`                              | F.2, Block 0.4                            | —                                                                                                 |
| `NEVER_SAY`, `CLAIMS_RULES`                                                                                          | F.3                                       | hype words; superlatives only with a cited source                                                 |
| `NEVER_TYPE_NUMBERS`, `LIVE_COUNT_NOUNS`                                                                             | F.4                                       | `LIVE_COUNT_NOUNS` is the nouns joined by a pipe, for a regex alternation                         |
| `APPROVED_WORDINGS`                                                                                                  | F.5                                       | none                                                                                              |
| `REGULATED_TOPICS`, `DISCLAIMER_TEXT`, `REGULATED_REVIEWER`                                                          | F.6                                       | none                                                                                              |
| `EMOJI_RULE`, `HOUSE_HASHTAGS`, `NO_HASHTAG_CHANNELS`                                                                | F.7, F.8                                  | at most one emoji per post; no hashtags on Google Business or personal accounts                   |
| `GEOGRAPHY`, `NAME_IN_CAPS_RULE`                                                                                     | F.10, F.11                                | the whole market; capitals only inside the logo                                                   |
| `COLOUR_*`, `FONT_*`, `WEIGHT_*`, `TRACKING_HEADINGS`, `LINE_HEIGHT_*`, `FONT_FILES`, `CONTRAST_RULES`, `ACCENT_USE` | Phase 4, brand files                      | type defaults in the template                                                                     |
| `LOGOS` (`LOGO_NAME`, `LOGO_TOOL_ID`, `LOGO_URL`, `LOGO_USE_ON`), `LOGO_CLEAR_SPACE`, `LOGO_MIN_WIDTH`               | Phase 4, brand files                      | the mark's capital height; 120 px and 32 px                                                       |
| `IMAGERY_STYLE`, `GENERATED_IMAGERY_RULE`, `IMAGE_LIBRARY`, `END_CARD`                                               | Phase 4                                   | no realistic generated people                                                                     |
| `DESIGN_TOOL`, `BRAND_KIT_NAME`, `BRAND_KIT_ID`, `DESIGN_DRAFTS_FOLDER`                                              | G.1, Phase 0                              | Canva; the kit Phase 0 found; no folder                                                           |
| `CREATIVE_SCHEDULE`, `CREATIVE_BATCH`, `FINALISE_BATCH`, `FEEDBACK_BATCH`, `GENERATED_PER_RUN`                       | mechanics, G.5                            | weekdays 09:10, 14:10; 5; 10; 10; 2                                                               |
| `FILE_HOST_TOKEN_ENV`, `DIRECT_LINK_RULE`                                                                            | G.7                                       | Dropbox: the shared link with `dl=1`                                                              |
| `DISTRIBUTE_AGENT_SCHEDULE`                                                                                          | mechanics (no engine)                     | five minutes after each distinct posting time, plus a sweep an hour later                         |
| `VOICE_POLICY`                                                                                                       | G.9                                       | human voices; a clone only with written consent                                                   |
| `FILE_HOST`, `MEDIA_ROOT`                                                                                            | G.11                                      | Dropbox                                                                                           |
| `LOUDNESS_TARGET`                                                                                                    | mechanic                                  | -14 LUFS integrated, true peak at or below -1 dBTP                                                |
| `ESP`                                                                                                                | D.1 (newsletter)                          | Resend                                                                                            |
| `CMS`, `CMS_PROJECT`, `CMS_DATASET`, `CMS_TEST_DATASET`, `CMS_SCHEMA_SOURCE`                                         | H.1, H.6, Phase 0                         | Sanity; `production`; `dev`                                                                       |
| `CMS_DOC_TYPES`, `CMS_ARTICLE_TYPES`, `CMS_POST_TYPE`, `CMS_CATEGORY_TYPE`, `CMS_AUTHOR_TYPE`                        | H.3, the CMS schema                       | Blog Post; `blogPost`, `blogCategory`, `author`                                                   |
| `CMS_LIVE_FLAG`, `CMS_URL_PATTERN`, `CMS_EDIT_URL`, `CMS_RESERVED_SLUGS`                                             | H.4, the CMS schema                       | `live`; `<origin>/blog/<slug>`; authors, tag, preview, page                                       |
| `PROMOTE_NEW_POSTS`                                                                                                  | H.5                                       | yes                                                                                               |
| `DEFAULT_AUTHOR`, `DEFAULT_REVIEWER`, `META_TITLE_MAX`, `META_TITLE_SUFFIX`, `META_DESCRIPTION_MAX`                  | H.6, the blog Site brief                  | 60; none; 160                                                                                     |
| `ENGAGEMENT_FORMULA`, `SCORE_MIN_VIEWS`, `SCORE_MIN_HOURS`, `BACK_TO_REVIEW_MAX_SCORE`                               | I.2–I.4                                   | the formula in I.2; 50; 72; 3                                                                     |
| `SCORE_HISTORY_DAYS`, `SCORE_MIN_HISTORY`, `ANALYTICS_WINDOW_DAYS`, `CLIP_SCORE_MIN`, `RECENT_DAYS`                  | mechanics, I.5                            | 90; 5; 30; 5; 30                                                                                  |
| `DIGEST_DAY_TIME`, `DIGEST_TO`                                                                                       | J.2                                       | Monday 09:00; the owner                                                                           |
| `DAILY_MINUTES`, `APPROVAL_MINUTES`, `WEEKLY_MINUTES`, `DESKTOP_JOBS`                                                | measured in the first four weeks; Phase 6 | not measured yet; none                                                                            |
| `COPY_SCHEDULE`, `ARTICLE_SCHEDULE`, `INVENTORY_SYNC_TIME`, `ANALYTICS_TIME`                                         | mechanics                                 | weekdays 08:00, 12:00, 16:00; weekdays 10:30, 15:30; 02:00; 06:00                                 |
| `SCHEDULER_INTERVAL`, `DISTRIBUTE_INTERVAL`                                                                          | mechanics                                 | 30; 15 (minutes)                                                                                  |
| `COPY_BATCH`, `REVISE_BATCH`, `ANGLES_PER_CONTENT`, `ARTICLE_BATCH`                                                  | mechanics                                 | 5; 10; 3; 3                                                                                       |
| `SCHEDULER_BATCH`, `DISTRIBUTE_BATCH`, `CONFIRM_BATCH`, `CONFIRM_TIMEOUT_HOURS`, `MAX_RETRIES`, `ERROR_STREAK_GUARD` | mechanics                                 | 50; 10; 50; 6; 2; 3                                                                               |
| `WORKFLOW_FOLDER`                                                                                                    | Phase 5                                   | Content Pipeline                                                                                  |
| `BASE_NAME`, `BASE_ID`, `URL_BASE`, `URL_CONTENT_REVIEW`, `URL_COMMAND_CENTER`                                       | Phase 3, ID map                           | `<Company> Content OS`                                                                            |
| `TBL_<TABLE>`, `FLD_<TABLE>_<FIELD>`, `REC_SETTINGS_<JOB>`                                                           | ID map                                    | —                                                                                                 |

Conditional blocks: `{{#if LONG_FORM}}`, `{{#if ANGLES}}`, `{{#if RECORDER}}`, `{{#if CHAT_RUN_LINE}}`, `{{#if PROMOTE_NEW_POSTS}}`, `{{#if HELD_SERIES}}`, `{{#if FILMING_PACK}}`, `{{#if FORMULA_TEST}}`, `{{#if ASSISTANT_APPROVAL}}` (B.3), `{{#if OUTREACH}}` (J.5), `{{#if APPROVED_WORDINGS}}`, `{{#if REGULATED_TOPICS}}`, `{{#if GENERATED_LAYOUTS}}` (G.5), exactly one of `{{#if FILE_HOST_WRITE}}` or `{{#if FILE_HOST_MANUAL}}` (G.7), and exactly one of `{{#if CREATIVE_SAVE_COPY}}` or `{{#if CREATIVE_COMMENT_COPY}}` (G.4). The brand pack repeats its logo row once per logo (`LOGOS`). Keep a block when the brief turns the feature on, remove the markers either way, and renumber any list left with a gap. Whole modules (meetings, CMS, articles, creative) are switched by installing or skipping their files and sections, not by markers.

## Phase 3 — Build the base

Follow `SCHEMA.md` and `_shared/AIRTABLE.md`.

1. Create only the modules the brief turns on. Remove the formula lines for modules that are off.
2. Substitute the brief's vocabularies into every select before any automation, workflow, or routine writes. Platform Posts → Platform gets exactly the options of Platform Rules → Platform.
3. Create the rows you may create: one People row per person in Block B, one Platform Rules row per channel in the brief (Distributor Profile spelled as the profile listing names it, Platform ID read from the distributor, Max Caption Length from the table in `workflows/distribute.md`), one Templates row per confirmed template mapping, and one Settings row per job, Mode = Paused. No other seed rows.
4. Build Is Held from the held series (or `0`), Is CMS Type from the CMS types, then Next Manual Step.
5. Draft the automations in `SCHEMA.md`, off. Build the approval automations for the brief's mode as `APPROVALS.md` describes. In `Person only`, if you cannot express "only a person's click completes an approval" in the draft, stop and say so.
6. Draft the interfaces.
7. Verify what you can now: every id formula, Post Name, Next Manual Step (blank on an Archived row, `9 · Held (…)` on a held row that is not Published), that Media URLs looks up Public Media URL, and that Creative Ready is 1 on a post with Creative Needed = None and 0 on a post with a Draft asset.
8. Write the ID map into the brief.
9. Hand the person `MANUAL.md` with live links to every view, field, automation, and interface it names.

## Phase 4 — Brand pack

1. Fill `BRAND_PACK_TEMPLATE.md` with the person, from Block F, Block G, and the material Phase 0 found. Every value comes from them or their files. Mark anything missing `UNKNOWN` and say what it switches off.
2. Keep it under 40,000 characters and free of emoji. It starts with a `Version 1.0` line and ends with the exact line `END OF BRAND PACK`.
3. Store it where every routine that writes copy can read it with a connector it already has (a doc, a file in the file host, or a file in a repository the routine checks out). Record the location and version in the brief and in the Copy Writer's Settings row.
4. The owner reads and approves version 1.0. **No routine that writes copy is enabled before that.**
5. The hard copy rules are also written into each routine prompt. If the pack and a routine disagree, the routine's hard rules win, and you fix the pack.
6. Fill `CURATION_NOTES_TEMPLATE.md` with the owner's first standing requests and store it beside the brand pack. When recurring series are on, write the series guide there too (`routines/recurring-series.md`, "The series guide").
7. The design tool's brand kit and brand templates are UI steps (`BRAND_PACK_TEMPLATE.md`, last section). Put them in the person's `MANUAL.md` list. The creative routine is not enabled before the kit exists and a designer has opened every template in the map once.

## Phase 5 — Workflows

Build the jobs in `workflows/` in the engine the brief names. Read `workflows/README.md` first: it holds the shared rules and the gotchas.

1. Settle hosting first (`HOSTING.md`): the engine must not sleep, and its data and encryption key must survive a rebuild. Then build in this order: Error Handler, CMS Inventory Sync, Scheduler, Distribute, Confirm Posts, Watchdog, Analytics Pull. Build Media Public Links or Asset Link Sync only when the file host needs it, and the optional jobs only when the brief turns them on. With no workflow engine, build Distribute and Confirm Posts as the one agent routine in `workflows/distribute.md` ("As an agent routine"), and Scheduler and Analytics Pull as agent routines from their specs; each routine then writes its own error rows, in place of the Error Handler.
2. Put them in one folder (`{{WORKFLOW_FOLDER | Content Pipeline}}`). Set the Error Handler as every other workflow's error workflow. Set each workflow's time zone to `{{TIME_ZONE}}`.
3. The person creates every credential in the engine's UI (`MANUAL.md`). You reference credentials by name.
4. Leave every workflow **inactive**. Test each by a manual run against `[TEST]` records, with its Settings row on Dry Run.
5. Record each workflow's id in the brief.

## Phase 6 — Routines

Assemble each routine prompt as one self-contained text. A routine must not depend on reading this folder at run time.

| Routine                    | Template                                         | Schedule                                            | Connectors (least privilege)                                                       | On when                                                            |
| -------------------------- | ------------------------------------------------ | --------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `CP · Copy Writer`         | `routines/copy-writer.md`                        | `{{COPY_SCHEDULE \| weekdays 08:00, 12:00, 16:00}}` | Airtable, the brand pack's reader, chat (optional run line)                        | always                                                             |
| `CP · Meeting Idea Miner`  | `routines/idea-miner.md`                         | `{{MINER_SCHEDULE \| daily 23:00}}`                 | Airtable, file host, recorder, chat (optional run line)                            | meetings are an idea source                                        |
| `CP · Article → CMS Draft` | `routines/article-to-cms-draft.md`               | `{{ARTICLE_SCHEDULE \| weekdays 10:30, 15:30}}`     | Airtable, CMS, chat (optional run line)                                            | Articles module on and no blog kit                                 |
| `CP · Creative Drafts`     | `routines/creative-drafts.md`                    | `{{CREATIVE_SCHEDULE \| weekdays 09:10, 14:10}}`    | Airtable, design tool, chat (optional run line); the file host token only with G.7 | creative module on                                                 |
| `CP · Weekly Plan`         | `routines/weekly-plan.md`                        | `{{PLAN_SCHEDULE}}`                                 | Airtable, the brand pack's reader, the distributor's read tools, chat              | after four weeks of posting, or from the start with a filming pack |
| `CP · Recurring Series`    | `routines/recurring-series.md`                   | `{{SERIES_SCHEDULE}}`                               | Airtable, the readers its series need, chat                                        | the brief names a repeating series                                 |
| `CP · Reply Desk`          | `routines/reply-desk.md`                         | `{{REPLY_SCHEDULE}}`                                | the distributor's comment tools, Airtable, chat                                    | Block J, question 5                                                |
| `CP · Distribute` (agent)  | `workflows/distribute.md`, "As an agent routine" | `{{DISTRIBUTE_AGENT_SCHEDULE}}`                     | Airtable, the distributor's connector, chat (optional run line)                    | no workflow engine                                                 |

For each one:

1. Fill every `{{…}}` from the brief and the ID map. Expand `{{#if}}` blocks. Search for `{{` and fix what remains.
2. Create it **disabled**, with only the connectors above and the "always deny" tools its template lists.
3. Give its environment the network allowlist it needs (the file host's direct-download domain for the Idea Miner, for example `*.dl.dropboxusercontent.com`; for Creative Drafts, the design tool's export domain, plus the file host's API and upload domains with G.7).
4. Schedule it in `{{TIME_ZONE}}`. Move a run that would land on the hour or half hour a few minutes earlier: those minutes are crowded.
5. Set its Settings row to Dry Run. Record its id in the brief.

## Phase 7 — Verify and go live

Run each rung, show the person the evidence, and let them decide on the next one. Never skip a rung for a job that sends or publishes.

1. **Automations.** The person turns on the automations (`MANUAL.md`). Promote a `[TEST]` idea: one Content row appears, and a second save adds nothing. Run every test in `APPROVALS.md` for the brief's mode. Send one `[TEST]` error row: the email arrives. Delete the test rows and say so.
2. **Error Handler and inventory.** Activate the Error Handler; it stays on from now. Run the CMS Inventory Sync once by hand and check the rows it created or updated with the owner. Raise it to Live and activate it.
3. **Routines, supervised Dry Run.** Run each routine once by hand in Dry Run. Read its Last Run Summary with the owner.
4. **Routines, supervised live.** Raise the Copy Writer to Live and run it by hand on two or three real Briefed rows. The owner reviews every post in Content Review and tells you what was wrong. Fix the brand pack (new version) or the Platform Rules notes, not the posts. Do the same for the Idea Miner on one opted-in meeting, and check every idea against the leak rules yourself.
5. **Creative, supervised.** Approve the copy of two `[TEST]` posts that need an image. Run Creative Drafts by hand: each gets a Draft asset with a preview and an edit link, and a new design sits in the drafts folder. A designer finishes one and sets it to Ready for Review (with `ASSET_APPROVAL` on, an approver then approves it). The other stays Draft, and its post's Creative Ready stays 0. With G.7 on, the next run saves the finished file and writes a verified Public Media URL. Delete the test rows and say so; ask the designer to delete the test designs.
6. **Routines, scheduled.** Enable each routine on its schedule, one at a time. Read the first three runs.
7. **Distribution, Dry Run.** Activate Scheduler and Distribute with their Settings rows on Dry Run, and Confirm Posts with its row on Paused. For three days the owner reads the `DRY RUN` lines: right post, right channel, right time.
8. **Distribution, first live post.** The owner raises Scheduler, Distribute, and Confirm Posts to Live. Send one real, approved post on one channel and watch it end to end: Sent, then Posted with a live URL from Confirm Posts. Before the second post, prove the two stops: tick Hold on an approved, due `[TEST]` post and see it stay, and turn the engine off for ten minutes and see the Watchdog's alert arrive. Then open the remaining channels one at a time. A channel on Manual delivery moves to the distributor only once its account is connected.
9. **Analytics.** Activate Analytics Pull on Dry Run. After the first week, check rates and scores against the platforms' own numbers. Raise it to Live to turn on the back-to-review rule.
10. **Review at four weeks.** Posting times, cadence, and caption notes from real scores. Changes go into the brief first.

## Start small

The smallest version that pays for itself:

- Tables: Content, Platform Posts, Platform Rules, Ideas, Pipeline Errors, People, and Settings (the routine reads its Mode there).
- Automations: Ideas promote, the approval automations, the review email, the error email.
- Routine: `CP · Copy Writer`.
- Posting is manual: every channel's Delivery Method is Manual. A person copies an approved post, posts it, pastes the live URL into Platform Post URL, and sets Upload Status to Posted.

Then add, one step at a time, each only after the last one runs clean for two weeks:

1. **Distribution**: Assets, the media links, Scheduler, Distribute, Confirm Posts, the Error Handler, and the Watchdog. Channels move from Manual to the distributor one at a time.
2. **Creative**: the brand kit, two or three brand templates in Templates, and Creative Drafts. Add channels and kinds one template at a time.
3. **Analytics and learning**: Analytics Pull, Engagement Score, the weekly digest, the curation notes, and Weekly Plan. Link tags when you want attribution.
4. **Meetings**: Source Recordings and the Meeting Idea Miner.
5. **Repeating work**: Recurring Series and Reply Desk, once the approvers keep up with what they already get.
6. **Long-form**: Episodes, Clips, the clip score, and the podcast host steps. CMS inventory and articles fit in wherever the CMS answer puts them.

## Definition of done

- The brief is approved and stored where the person chose. Every `UNKNOWN` lists what is switched off because of it.
- The base matches `SCHEMA.md` for the modules that are on, with the brief's vocabularies. Platform Rules has one row per channel. Every Settings row exists.
- Every test in `APPROVALS.md` passed for the chosen mode, and the brief says what that mode can and cannot prove.
- People has an active operator, a backup operator (or a written gap), and at least one approver. Changing one row changes who is alerted and who may approve.
- An engine outage and an overdue post each raise an alert from outside the engine.
- Brand pack v1.0 is approved, starts with its Version line, ends with `END OF BRAND PACK`, and its location is in the brief.
- Every workflow exists, inactive or on its approved rung, with the Error Handler attached.
- Every routine exists, filled (no `{{` left), least-privilege, disabled until its rung in Phase 7 is passed.
- Every `MANUAL.md` item is done or explicitly deferred by the person.
- `OPERATORS.md` is filled from the brief and handed to the operator.

## Hand back

End with a short message to the person:

1. What was built: links to the base, the interfaces, the brand pack, the workflows, and the routines.
2. What is on, and at which Mode; what is still disabled.
3. The `MANUAL.md` items still open.
4. The next rung on the go-live ladder, and what to look at before taking it.
5. The open items from the brief.
6. Where the operator's manual is, and who has it.
