# Abdul Rahman P Z

**I build merge gates and evals for agent-written code.**

Claude Code and Codex can open a pull request in minutes. My work decides whether that PR is allowed to land. I build review loops where the merge decision is made by code, not by the model, and evals that measure whether an agent skill actually got better.

Underneath that are ten years of enterprise C#/.NET and AWS delivery at Cognizant, Infosys and Accenture (Comcast programme, Client Champion Award, top 5%). Since late 2024 I have built C# MCP servers with explicit read/write contracts, so agents only touch approved business data.

Coimbatore, India · remote · open to agent infrastructure, evaluation and applied-AI roles.

[Portfolio](https://arm-pz.github.io/arm-pz/) · [LinkedIn](https://www.linkedin.com/in/itsarm/) · [Email](mailto:info@caffeinity.com) · [SkillSmith](https://skillsmith.tech)

---

## Featured work

| Repo | What it proves |
|---|---|
| [**pr-graph**](https://github.com/arm-pz/pr-graph) | A merge gate for agent-written PRs. Agents review, fix blocking findings on the PR's own branch, and a fresh reviewer checks each fix. A Python gate, not the model, decides the merge: it refuses 34 known-bad PR states in CI and only merges the exact SHA that was reviewed. |
| [**skill-eval-suite**](https://github.com/arm-pz/skill-eval-suite) | Evals for agent skills and scheduled loops: real prompts graded on trajectory, pass rates over 3+ trials, a hidden holdout, token budgets as gates, and a known-bad set every judge must fail first. |
| [**consistent-code-review**](https://github.com/arm-pz/consistent-code-review) | A code review that gives the same answer twice on unchanged code: fixed checklist order, file, line and snippet for every finding, re-runs reconciled by a SHA-256 input ID. |
| [**address-findings**](https://github.com/arm-pz/address-findings) | The fixer half of the loop. It touches only CRITICAL and HIGH findings, stays inside the PR's own files, makes one commit per finding and never merges. |
| [**workflow-graph**](https://github.com/arm-pz/workflow-graph) | A JSON Schema and shared Python runtime for typed, loop-backed, code-gated agent workflows. |
| [**caffeinity-skills**](https://github.com/arm-pz/caffeinity-skills) | The plugin marketplace behind [SkillSmith](https://skillsmith.tech): 80+ tested agent skills, 12 chained workflows and 7 Claude Code mods. |

---

## Stack

- **Agent work:** Claude Code, Codex, Cursor, MCP, agent evaluation, review loops, Ollama
- **Engineering:** C#, .NET 8/9, ASP.NET Core, Python, REST APIs, microservices, event-driven design, CI/CD
- **Cloud:** AWS (Lambda, SQS, SNS, Glue, S3, DynamoDB), Terraform, SQL Server

---

## Open-source agent skills

Plain-markdown skills that teach Claude Code, Codex and Cursor one job each. They are free, need no API keys and have nothing to run. Every skill says what it will not do, and none applies changes without your approval.

<details>
<summary><b>Browse the full catalog</b> (generated from the skills site)</summary>

<!-- skills:start -->
_123 skills and 7 mods in 9 groups. This block is generated from the [skills site](https://skills.caffeinity.com) manifest; edit the manifest, not this README._

### Start Here

| Skill | What it does |
|---|---|
| [workflow-router](https://skills.caffeinity.com/workflow-router/) | Start here. Tell it the outcome you want and it picks one of twelve workflows, lists the skills in order with what each hands the next, and names the ones you have not installed instead of improvising their work. [source](https://github.com/arm-pz/caffeinity-skills) |

### Skill Authoring

| Skill | What it does |
|---|---|
| [draft-skill](https://skills.caffeinity.com/draft-skill/) | Creates a new agent skill from a plain idea: confirms the purpose before writing anything, checks the installed siblings for overlap, splits scripts from references from assets, writes a description that actually triggers, then validates it with check_skill.py. [source](https://github.com/arm-pz/draft-skill) |
| [prompts-to-skill](https://skills.caffeinity.com/prompts-to-skill/) | Turns a list of your own prompts into a finished, tested skill, one skill per prompt: an intent interview, an overlap check against what is already installed, a draft written with draft-skill, trigger test cases that include near-misses, and a tune-skill gate at the end. [source](https://github.com/arm-pz/prompts-to-skill) |
| [tune-skill](https://skills.caffeinity.com/tune-skill/) | Audits and fine-tunes a skill that already exists: the description that never fires, overlap with installed siblings, stale names and counts, handoff contracts that do not hand off. [source](https://github.com/arm-pz/tune-skill) |
| [prompts-to-skill-release](https://skills.caffeinity.com/prompts-to-skill-release/) | Packages a finished skill for release: runs its trigger test cases and records which passed and which did not, sets the version and CHANGELOG, builds the archive, writes the README, and ends with a per-platform install checklist. [source](https://github.com/arm-pz/prompts-to-skill-release) |
| [skill-to-mod](https://skills.caffeinity.com/skill-to-mod/) | Checks whether a skill should become a Claude Code mod, then builds the plugin with your skill unchanged and a thin trigger, validates and tests it, and lists what it can touch. [source](https://github.com/arm-pz/skill-to-mod) |
| [skill-launch](https://skills.caffeinity.com/skill-launch/) | The full pipeline from idea to launched skill: Draft-Skill writes it, Tune-Skill gates it through the validator, Findable-Polish polishes its discovery surfaces. [source](https://github.com/arm-pz/skill-launch) |
| [tune-and-polish](https://skills.caffeinity.com/tune-and-polish/) | For a skill that both misfires and hides: Tune-Skill fixes the triggering description, sibling overlaps and stale counts, gated on check_skill.py with zero FAILs; then Findable-Polish audits and polishes the README, About and site copy against real queries. [source](https://github.com/arm-pz/tune-and-polish) |
| [tune-skill-mod](https://skills.caffeinity.com/tune-skill-mod/) · Claude Code mod | Arms when Claude edits a SKILL.md, then holds git push, PRs and releases until tune-skill has validated the change. [source](https://github.com/arm-pz/caffeinity-skills) |
| [skill-release-mod](https://skills.caffeinity.com/skill-release-mod/) · Claude Code mod | Holds gh release create and npm publish in Claude Code until prompts-to-skill-release has run the skill's test cases since your last edit. [source](https://github.com/arm-pz/caffeinity-skills) |
| [tune-and-ship](https://skills.caffeinity.com/tune-and-ship/) | One published skill at a time, all the way through: tuned with tune-skill, every version, flag and price checked against its source, listing polished, released in one PR, then the site page and marketplace copy confirmed live. [source](https://github.com/arm-pz/caffeinity-skills) |
| [straight-prose](https://skills.caffeinity.com/straight-prose/) | Writes and edits prose so it reads like a specific person wrote it and carries no stock AI patterns such as inflated significance, promotional wording, vague attribution, negative parallelisms, forced threes, em dashes, chatbot… [source](https://github.com/arm-pz/straight-prose) |
| [get-listed](https://skills.caffeinity.com/get-listed/) | Finds the best-of, top-X and alternatives articles, and the GitHub awesome-lists, that name your competitors but leave you out, finds each one's author or submission rules, and drafts a pitch, pull request or issue-form answer per list… [source](https://github.com/arm-pz/get-listed) |
| [replace-dead-tools](https://skills.caffeinity.com/replace-dead-tools/) | Checks every tool named on best-of and alternatives lists for shutdowns, parked domains, acquisitions and abandonment, confirms each verdict with evidence a person can open, and drafts a "replace the dead entry with us" pitch per affected… [source](https://github.com/arm-pz/replace-dead-tools) |
| [plugin-directory-gate](https://skills.caffeinity.com/plugin-directory-gate/) | Checks a Claude Code plugin folder against the Claude plugin directory's submission rules and returns GO or HOLD, with each blocking issue, policy hold and warning as rule, file:line and fix (scripts, install lines even in docs… [source](https://github.com/arm-pz/plugin-directory-gate) |
| [skill-eval-suite](https://skills.caffeinity.com/skill-eval-suite/) | Builds and runs the eval suite for a recurring agent loop or skill - about 5% golden, 80% real prompts graded on trajectory, 15% author-judged, with must-do, must-not and keep-working cases. [source](https://github.com/arm-pz/skill-eval-suite) |
| [ai-starter-course](https://skills.caffeinity.com/ai-starter-course/) | Runs a fun, self-paced weekly course on AI for one non-technical learner: how AI and LLMs work in plain words (tokens, parameters, weights, GPUs), today's tools for images, video, voiceovers and slides, using Claude or ChatGPT in daily… [source](https://github.com/arm-pz/ai-starter-course) |
| [public-domain-match-cut](https://skills.caffeinity.com/public-domain-match-cut/) | Make a short match-cut video (a 3-10 second loop of fast cuts where one shape, like a circle, stays in the same spot while the picture changes) using only public-domain or CC0 images pulled from museum and archive libraries, then render it… [source](https://github.com/arm-pz/public-domain-match-cut) |
| [reel-cutaway-storyboard](https://skills.caffeinity.com/reel-cutaway-storyboard/) | Turn an uploaded reel, video file, or playable link into a visual editing storyboard with timed B-roll cutaways. [source](https://github.com/arm-pz/reel-cutaway-storyboard) |
| [refine-talking-reels](https://skills.caffeinity.com/refine-talking-reels/) | Refine an existing talking-head video into a short vertical reel with translated or animated captions, story-led cutaways, and optional reaction inserts. [source](https://github.com/arm-pz/refine-talking-reels) |
| [travel-poster-storyboard](https://skills.caffeinity.com/travel-poster-storyboard/) | Paint one wordless six-panel storyboard sheet in a mid-century Indian travel-poster style. [source](https://github.com/arm-pz/travel-poster-storyboard) |
| [ai-consulting-proposal](https://skills.caffeinity.com/ai-consulting-proposal/) | Use when an AI or automation consultant wants to turn discovery notes or client interviews into an ROI-led proposal and close: pains sorted into make money, improve quality or save time with a dollar value backed by a client quote, a… [source](https://github.com/arm-pz/ai-consulting-proposal) |
| [economize-swarm](https://skills.caffeinity.com/economize-swarm/) | Cuts token and quota burn in EGM (multi-lens Goldfish) reviews and multi-agent Swarm runs before and during execution. [source](https://github.com/arm-pz/economize-swarm) |
| [agent-use-case-triage](https://skills.caffeinity.com/agent-use-case-triage/) | Use when someone has a proposed or backlogged AI agent use case (or a list of them) and needs to decide whether it should be an agent at all and whether it is ready to build: "should this be an agent?", "which of these agent ideas do we… [source](https://github.com/arm-pz/agent-use-case-triage) |
| [three-year-financial-model](https://skills.caffeinity.com/three-year-financial-model/) | Builds a 3-year monthly revenue and cost model in Excel from the user''s assumptions, with every assumption on one Inputs sheet, every other cell a live formula, and a Summary with yearly profit, the break-even month and a chart. [source](https://github.com/arm-pz/three-year-financial-model) |
| [exercise-to-animation](https://skills.caffeinity.com/exercise-to-animation/) | Create or reuse a 12-pose exercise sheet and export a looping GIF and a nine-second vertical MP4. [source](https://github.com/arm-pz/exercise-to-animation) |
| [gemini-docs-mcp-setup](https://skills.caffeinity.com/gemini-docs-mcp-setup/) | Use when someone wants a coding agent to stop writing outdated Gemini API code, or asks to set up, connect, install, verify or fix the Gemini Docs MCP server (geminiDocs, gemini-api-docs-mcp.dev) or the official Gemini Agent Skills… [source](https://github.com/arm-pz/gemini-docs-mcp-setup) |
| [skills-in-chrome](https://skills.caffeinity.com/skills-in-chrome/) | Use when someone wants to turn an AI prompt they keep retyping on web pages into a reusable Skill in Chrome (Gemini in Chrome): "save this prompt as a Chrome skill", "I keep pasting the same prompt on every page", "make a Gemini in Chrome… [source](https://github.com/arm-pz/skills-in-chrome) |
| [ai-board-of-directors](https://skills.caffeinity.com/ai-board-of-directors/) | Use when someone wants an AI Board of Directors, a group chat of experts, or named mental-model advisors (Munger, Hormozi, MrBeast, Musk, Jobs) to tear apart a product, content, growth, offer, pricing, positioning or business decision… [source](https://github.com/arm-pz/ai-board-of-directors) |
| [customer-sentence-miner](https://skills.caffeinity.com/customer-sentence-miner/) | Use when someone wants to mine customer sentences, voice-of-customer quotes or buyer language from sales call transcripts, support tickets, lost-deal notes, competitor reviews, surveys, or Reddit, X and forum threads, and turn them into… [source](https://github.com/arm-pz/customer-sentence-miner) |
| [ai-visibility-tracker](https://skills.caffeinity.com/ai-visibility-tracker/) | Use when someone wants to track whether AI assistants (ChatGPT, Claude, Gemini, Perplexity) name their brand when buyers ask 25-50 real buyer questions, who gets named instead, and which sites the answers cite, then turn those cited… [source](https://github.com/arm-pz/ai-visibility-tracker) |
| [capture-taste](https://skills.caffeinity.com/capture-taste/) | Captures design and writing taste from accepted versus rejected examples, records a one-sentence reason and explicit scope (project, domain or global) in taste.md, surfaces unwritten patterns, applies matching preferences to a fresh brief… [source](https://github.com/skill-smith/capture-taste) |
| [character-locomotion-setup](https://skills.caffeinity.com/character-locomotion-setup/) | Sets up believable walk, jog, sprint, sneak and turn cycles for a rigged 3D character, and checks an exported clip for the faults that make motion look like a puppet. [source](https://github.com/skill-smith/character-locomotion-setup) |
| [fix-skill-checks](https://skills.caffeinity.com/fix-skill-checks/) | Triages static SkillEvaluator Tier 1 JSON findings for an agent skill, audits the cited file and rule, plans minimal authorized repairs, and reruns comparable scans with a before and after scorecard. [source](https://github.com/skill-smith/fix-skill-checks) |
| [made-up-line-spotter](https://skills.caffeinity.com/made-up-line-spotter/) | Checks an AI answer against the notes or sources the user pasted, one line at a time. [source](https://github.com/skill-smith/made-up-line-spotter) |
| [rag-plain-english](https://skills.caffeinity.com/rag-plain-english/) | Teaches retrieval [RAG] to non-engineers, one question at a time, with the closed-book quiz (the chat app answers from memory) vs the open-book binder (it looks up your pages first, then answers and points to the page). [source](https://github.com/skill-smith/rag-plain-english) |
| [stop-repeat-feedback](https://skills.caffeinity.com/stop-repeat-feedback/) | Turns feedback someone has had to give twice into lessons that the next task must pass, so the same correction is not needed a third time. [source](https://github.com/skill-smith/stop-repeat-feedback) |
| [voice-to-brief](https://skills.caffeinity.com/voice-to-brief/) | Turns a rough spoken or typed request, including mid-sentence corrections and any screenshot, selection or app context, into one paste-ready prompt for another app or agent. [source](https://github.com/skill-smith/voice-to-brief) |
| [weekly-update-coach](https://skills.caffeinity.com/weekly-update-coach/) | Coaches a beginner, one question at a time, through turning their own messy weekly work notes into a short update they can send. [source](https://github.com/skill-smith/weekly-update-coach) |

### Publish & Discover

| Skill | What it does |
|---|---|
| [findable](https://skills.caffeinity.com/findable/) | Sets up discovery for a GitHub repo, skill, plugin or MCP server so it gets found by what it does, not only by its name. [source](https://github.com/arm-pz/findable) |
| [publish-pipeline](https://skills.caffeinity.com/publish-pipeline/) | Turns a pile of skill repos into a published site: a committed manifest decides what is public, discovery opens a pull request, and a green merge deploys generated pages, both discovery indexes, a sitemap and a verified build. [source](https://github.com/arm-pz/publish-pipeline) |
| [upstream-check](https://skills.caffeinity.com/upstream-check/) | Finds local commits that never reached GitHub, pushes only clean fast-forwards after a secret screen, then checks that the site index, the homepage, the marketplace and the READMEs agree with the repos that actually ship a SKILL.md. [source](https://github.com/arm-pz/upstream-check) |
| [findable-polish](https://skills.caffeinity.com/findable-polish/) | Chains Findable and Wordsmith: audits a README, skill page or landing copy against the queries a real stranger types, then writes two or three alternatives per finding that fix it without inventing a fact. [source](https://github.com/arm-pz/findable-polish) |
| [upstream-polish](https://skills.caffeinity.com/upstream-polish/) | Chains Upstream-Check — fetch-based push verdicts, fast-forward only, screened for credential-shaped lines — with Wordsmith rewriting drifted descriptions, topics and README rows, so repos and listings tell the same story again. [source](https://github.com/arm-pz/upstream-polish) |
| [skill-estate](https://skills.caffeinity.com/skill-estate/) | The whole-collection sweep: inventory every skill repo, reconcile the site, marketplace and README, tune the family, close workflow gaps, wire self-publishing, add trigger tests and listings, and leave a maintenance loop. [source](https://github.com/arm-pz/caffeinity-skills) |
| [seo-sweep](https://skills.caffeinity.com/seo-sweep/) | Runs the Skillsmith by Caffeinity SEO skills on a site you own, in order, fixes what they find in the site's code, proves each fix with a re-crawl, and turns every defect a skill shows along the way into a tested fix to that skill, chaining seo-crawl… [source](https://github.com/arm-pz/seo-sweep) |
| [get-indexed](https://skills.caffeinity.com/get-indexed/) | Tells search engines about a site's new and changed pages through every channel that has an API, and lists the few steps that still need a person. [source](https://github.com/arm-pz/get-indexed) |
| [portable-harness](https://skills.caffeinity.com/portable-harness/) | Set up a repo so any coding agent (Claude Code, Codex, Cursor) behaves the same wherever it runs - writes 12 working rules at the top of CLAUDE.md or AGENTS.md, adds map sections only where the agent keeps getting things wrong, and… [source](https://github.com/arm-pz/portable-harness) |
| [find-partners](https://skills.caffeinity.com/find-partners/) | Finds real, non-competing businesses and publishers that share your audience, such as complementary tools, agencies, newsletters and podcasts, screens out link sellers, picks one collaboration per partner (guest post, expert quote, co-made… [source](https://github.com/arm-pz/find-partners) |

### Build & Ship

| Skill | What it does |
|---|---|
| [site-prompt](https://skills.caffeinity.com/site-prompt/) | Turns a website topic into one self-contained, paste-and-build prompt: it builds and verifies the site in a scratch folder first, then embeds every file verbatim with a pinned stack and the checks that actually ran. [source](https://github.com/arm-pz/site-prompt) |
| [production-code](https://skills.caffeinity.com/production-code/) | Delivers code as a finished artifact rather than a snippet: complete scripts, bug fixes with the root cause, reviews, API integrations and SQL, each with the run instructions and the edge cases handled. [source](https://github.com/arm-pz/production-code) |
| [web-preflight](https://skills.caffeinity.com/web-preflight/) | Checks a site you own before you ship it, without pretending a status code is a finding. [source](https://github.com/arm-pz/web-preflight) |
| [pre-ship-security-red-team](https://skills.caffeinity.com/pre-ship-security-red-team/) | Red-teams a web app you own before launch, in an isolated local environment. [source](https://github.com/arm-pz/pre-ship-security-red-team) |
| [pre-ship-performance-audit](https://skills.caffeinity.com/pre-ship-performance-audit/) | Audits and fixes a web app's real-world speed before launch: four read-only subagents sweep twenty known slow-downs across images, bundles, database queries and servers, then the same mobile Lighthouse protocol, three runs per page, proves each fix before and after. [source](https://github.com/arm-pz/pre-ship-performance-audit) |
| [release-gate-chair](https://skills.caffeinity.com/release-gate-chair/) | One answer to “can we deploy?”: runs web-preflight, the security red team and the performance audit in order, keeps three separate verdicts, and computes HOLD or ready with a script instead of judgement. [source](https://github.com/arm-pz/release-gate-chair) |
| [release-gate-ledger](https://skills.caffeinity.com/release-gate-ledger/) | The release gate where each lane writes its own rows into one ledger through a validating recorder, so a malformed or missing verdict is rejected the moment it is written. [source](https://github.com/arm-pz/release-gate-ledger) |
| [release-gate-validator](https://skills.caffeinity.com/release-gate-validator/) | The cheapest release gate: turns three pre-launch reports that already exist into one posture, HOLD or ready, without running any lane or sending a single request. [source](https://github.com/arm-pz/release-gate-validator) |
| [ship-sentinel](https://skills.caffeinity.com/ship-sentinel/) · Claude Code mod | A Claude Code mod that holds git push, PR, publish and deploy commands until your pre-ship check skills have run since the last edit. [source](https://github.com/arm-pz/ship-sentinel) |
| [paper-trail](https://skills.caffeinity.com/paper-trail/) | Privacy policy, terms, refund and cookie pages written only from facts you confirm, then checked for placeholders, missing sections and emails nobody supplied. [source](https://github.com/arm-pz/caffeinity-skills) |
| [release-gate-mod](https://skills.caffeinity.com/release-gate-mod/) · Claude Code mod | Holds production deploys and PR merges in Claude Code until the release-gate chair has run web-preflight, the security red team and the performance audit since your last edit. [source](https://github.com/arm-pz/caffeinity-skills) |
| [web-preflight-mod](https://skills.caffeinity.com/web-preflight-mod/) · Claude Code mod | Reminds Claude Code to run web-preflight (exposed .env files, source maps, admin and debug surfaces) before a production deploy. [source](https://github.com/arm-pz/caffeinity-skills) |
| [pre-ship-security-red-team-mod](https://skills.caffeinity.com/pre-ship-security-red-team-mod/) · Claude Code mod | Holds production deploys in Claude Code until the pre-ship security red team has run since your last edit. [source](https://github.com/arm-pz/caffeinity-skills) |
| [pre-ship-performance-audit-mod](https://skills.caffeinity.com/pre-ship-performance-audit-mod/) · Claude Code mod | Reminds Claude Code to run the pre-ship performance audit before a production deploy. [source](https://github.com/arm-pz/caffeinity-skills) |
| [choose-effort](https://skills.caffeinity.com/choose-effort/) | Asks the user how much effort a Claude Code task deserves before heavy work starts, then recommends an effort level, whether to fan out to subagents, goal mode, workflows or agent teams, how to set it, and when to check /usage. [source](https://github.com/arm-pz/choose-effort) |
| [diagnose-usage](https://skills.caffeinity.com/diagnose-usage/) | Diagnoses why a Claude Code session or day burned through usage limits faster than expected, and says what to change. [source](https://github.com/arm-pz/diagnose-usage) |
| [session-retrace](https://skills.caffeinity.com/session-retrace/) | Find a past AI coding conversation from a fuzzy memory — "the session where we fixed the redirect" — across Qoder, Claude Code, Codex and Gemini CLI. [source](https://github.com/arm-pz/session-retrace) |
| [consistent-code-review](https://skills.caffeinity.com/consistent-code-review/) | Perform a deterministic, evidence-backed code review that produces the same findings on re-runs of unchanged code, reconciled against a previous report when one is supplied. [source](https://github.com/arm-pz/consistent-code-review) |
| [harness-audit](https://skills.caffeinity.com/harness-audit/) | Audits an existing coding-agent harness (CLAUDE.md, AGENTS.md, rules files, hooks, MCP and tool config, skills) against the project's past Claude Code sessions, then returns a ranked findings report plus proposed diffs applied only after… [source](https://github.com/arm-pz/harness-audit) |
| [setup-claude-advisor](https://skills.caffeinity.com/setup-claude-advisor/) | Configure Claude Code for quota-optimised model tiering: Sonnet as the main session model, Opus as the on-call advisor, Haiku for read-only subagents, and Sonnet for code-editing subagents. [source](https://github.com/arm-pz/setup-claude-advisor) |
| [insights-to-prompts](https://skills.caffeinity.com/insights-to-prompts/) | Turn a Claude Code /insights report into before/after rewrites of the prompts that caused friction — both the prompts you type in sessions and the prompt text inside your own skills. [source](https://github.com/arm-pz/insights-to-prompts) |
| [ship-second-brain](https://skills.caffeinity.com/ship-second-brain/) | Builds and maintains a team second brain in one markdown folder: raw issues, PRs, specs and call notes saved first, cut into one-idea notes with a source and confidence (seen, verified, opinion), linked, verified against the source, summed… [source](https://github.com/arm-pz/ship-second-brain) |
| [address-findings](https://skills.caffeinity.com/address-findings/) | Fixes the CRITICAL and HIGH findings in a consistent-code-review report for one pull request, staying inside the files that PR already changes, then reports each finding as fixed, won't fix (with evidence) or escalate. [source](https://github.com/arm-pz/address-findings) |
| [agent-attack-preflight](https://skills.caffeinity.com/agent-attack-preflight/) | Authorized pre-launch audit of your own code and public footprint against how autonomous AI attack agents hunt cloud and model-API credentials. [source](https://github.com/arm-pz/agent-attack-preflight) |
| [anthropic-claude-code-playbook](https://skills.caffeinity.com/anthropic-claude-code-playbook/) | Apply Anthropic's 5 internal Claude Code workflows and team operating patterns to any codebase or task. [source](https://github.com/arm-pz/anthropic-claude-code-playbook) |
| [aeo-loss-diagnosis](https://skills.caffeinity.com/aeo-loss-diagnosis/) | Turn the buying questions where AI assistants (ChatGPT, Claude, Gemini, Perplexity) recommend your competitors instead of you into a ranked, evidence-backed fix list. [source](https://github.com/arm-pz/aeo-loss-diagnosis) |
| [trim-agent-harness](https://skills.caffeinity.com/trim-agent-harness/) | Audit an AI agent harness (system prompt, tool list, command timeouts, context compaction) and produce a trim plan that hands decisions back to a capable model, following the Freehand paper (arXiv 2612.02442) - one shell with model-set… [source](https://github.com/arm-pz/trim-agent-harness) |
| [local-business-site](https://skills.caffeinity.com/local-business-site/) | Builds a finished one-page website for a small local business (shop, salon, trade, clinic, cafe) from the owner''s own details: services, prices, hours and contact info, as one HTML file that works on phones. [source](https://github.com/arm-pz/local-business-site) |
| [google-security-checkup](https://skills.caffeinity.com/google-security-checkup/) | Use when someone wants to audit their own Google Account: run a Google Security Checkup, see which devices are signed in, review or remove unused third-party and linked app access, set up or switch to passkeys, confirm recovery email… [source](https://github.com/arm-pz/google-security-checkup) |
| [invariant-graph](https://skills.caffeinity.com/invariant-graph/) | Audit architecture invariants across the full default-branch tree after merge and trace regressions to commits using persisted scorecards. [source](https://github.com/skill-smith/invariant-graph) |

### SEO & Search

| Skill | What it does |
|---|---|
| [seo-crawl](https://skills.caffeinity.com/seo-crawl/) | Crawls a site you own and returns deterministic, evidence-backed technical SEO findings, with blocked or unrun checks reported INCONCLUSIVE rather than a pass. [source](https://github.com/arm-pz/seo-crawl) |
| [keyword-guard](https://skills.caffeinity.com/keyword-guard/) | Plans topic clusters and kills keyword cannibalization so exactly one page wins each query. [source](https://github.com/arm-pz/keyword-guard) |
| [keyword-resolver](https://skills.caffeinity.com/keyword-resolver/) | Resolves keyword cannibalization with Keyword-Guard, then rewrites titles, H1s and meta descriptions with Wordsmith. [source](https://github.com/arm-pz/keyword-resolver) |
| [seo-polish](https://skills.caffeinity.com/seo-polish/) | seo-crawl's measured findings, an optional seo-audit diagnosis, then Wordsmith drafts optimized alternatives for every High and Medium finding: titles, meta descriptions, headings and internal-link anchors. [source](https://github.com/arm-pz/seo-polish) |
| [diagnose-search-visibility](https://skills.caffeinity.com/diagnose-search-visibility/) | Diagnoses why a homepage or service page is missing from Google or AI answers, then hands each supported finding to the right repair skill. [source](https://github.com/arm-pz/diagnose-search-visibility) |
| [verify-search-visibility](https://skills.caffeinity.com/verify-search-visibility/) | Verifies live SEO fixes and measures changes in Google performance or AI citations against a comparable baseline. [source](https://github.com/arm-pz/verify-search-visibility) |
| [check-skill-visibility](https://skills.caffeinity.com/check-skill-visibility/) | Checks why individual skill pages are missing from Google and produces URL-level findings for repair. [source](https://github.com/arm-pz/check-skill-visibility) |
| [fix-skill-visibility](https://skills.caffeinity.com/fix-skill-visibility/) | Applies and verifies fixes for individual skill pages using evidence from a completed visibility audit. [source](https://github.com/arm-pz/fix-skill-visibility) |

### Writing & Content

| Skill | What it does |
|---|---|
| [wordsmith](https://skills.caffeinity.com/wordsmith/) | Teaches your agent to edit, not just generate: 44 commands across 5 disciplines that tighten, rewrite, critique and proofread while keeping the author's meaning, hedges and voice intact. [source](https://github.com/skill-smith/wordsmith) |
| [platform-content](https://skills.caffeinity.com/platform-content/) | Writes platform-native content packs from one brief: X threads, LinkedIn posts, YouTube and TikTok scripts, Instagram captions, newsletters and blog articles, each shaped to how that platform is actually read. [source](https://github.com/arm-pz/platform-content) |
| [sales-copy](https://skills.caffeinity.com/sales-copy/) | Writes buyer-facing conversion assets: long-form sales pages, landing pages, launch and abandoned-cart email sequences and ad variations, built on the offer and the objections you can actually back. [source](https://github.com/arm-pz/sales-copy) |
| [ai-team-blueprint](https://skills.caffeinity.com/ai-team-blueprint/) | Guide a solo operator or small business from "I want an AI team" to a ready-to-run v1 blueprint for a team of 3 to 5 Claude agents. [source](https://github.com/arm-pz/ai-team-blueprint) |
| [x-growth-post](https://skills.caffeinity.com/x-growth-post/) | Use when someone asks to draft an X (Twitter) post or tweet to get GitHub stars or forks for an open-source tool: one package with a link-free main post plus a first reply that carries the repo URL, even if they never say "growth", and… [source](https://github.com/arm-pz/x-growth-post) |
| [agent-rule-eval](https://skills.caffeinity.com/agent-rule-eval/) | Use when someone wants to know whether one rule in AGENTS.md, CLAUDE.md, a skill or a prompt actually changes what their coding agent does, or whether it still works after a model, harness or instruction change: "test my TDD rule", "does… [source](https://github.com/arm-pz/agent-rule-eval) |
| [post-hooks](https://skills.caffeinity.com/post-hooks/) | Use when someone wants the opening line of a post, thread, LinkedIn post or newsletter intro written or improved: "write a hook for my post", "give me 10 hooks for this thread", "my posts get no impressions, fix the first line", "make this… [source](https://github.com/arm-pz/post-hooks) |
| [blog-to-pdf-guide](https://skills.caffeinity.com/blog-to-pdf-guide/) | Turns blog posts the user already wrote into a give-away PDF guide for growing an email list: 5 to 7 chapters in a logical order, repeats cut, a checklist after each chapter, title and contents pages and a final call to action, in the… [source](https://github.com/arm-pz/blog-to-pdf-guide) |
| [cut-trial-variants](https://skills.caffeinity.com/cut-trial-variants/) | Turn one source video or list video into 3-5 genuinely distinct Instagram trial reel variants with an overlap budget, unique captions, a spaced posting schedule, and a 48-hour scorecard. [source](https://github.com/arm-pz/cut-trial-variants) |
| [explainer-video-script](https://skills.caffeinity.com/explainer-video-script/) | Writes a 60-second explainer video script (about 150 spoken words) and a shot list table in one Word file, so a video editor can start without a call: problem in the first 5 seconds, the product''s fix in 3 steps, one call to action… [source](https://github.com/arm-pz/explainer-video-script) |
| [localize-document](https://skills.caffeinity.com/localize-document/) | Translates a Word or PowerPoint file into another language for readers in a specific country, editing a copy so layout and formatting stay the same: local date, number and phone formats, idioms swapped for local equivalents, amounts and… [source](https://github.com/arm-pz/localize-document) |
| [pitch-deck-from-notes](https://skills.caffeinity.com/pitch-deck-from-notes/) | Turns a founder''s scattered notes into a 10-slide PowerPoint pitch deck (problem, solution, product, market, model, traction, competition, team, ask, contact) with one full-sentence headline per slide and only the numbers in the notes. [source](https://github.com/arm-pz/pitch-deck-from-notes) |
| [survey-findings-report](https://skills.caffeinity.com/survey-findings-report/) | Turns a raw survey export (CSV) into the Word findings report a research freelancer would hand back: answer counts for every question, open-text answers grouped into themes, charts, real quotes and three recommendations, with every number… [source](https://github.com/arm-pz/survey-findings-report) |
| [build-scroll-page](https://skills.caffeinity.com/build-scroll-page/) | Builds a scroll-driven landing page, hero, portfolio or storefront with one scroll moment (camera move, layers parting, route drawing itself, frame-sequence film, sideways reel), starting from an original pattern, rebranding it, and… [source](https://github.com/arm-pz/build-scroll-page) |
| [gemini-file-slicing](https://skills.caffeinity.com/gemini-file-slicing/) | Use when someone sends large PDFs, Word, PowerPoint or OpenDocument files, spreadsheets, audio or video to the Gemini API and wants only part read, or wants lower Gemini file token costs: "only send pages 3 to 7 of this PDF to Gemini"… [source](https://github.com/arm-pz/gemini-file-slicing) |
| [paste-safety-check](https://skills.caffeinity.com/paste-safety-check/) | Checks text a beginner is about to paste into ChatGPT, Claude or Gemini and flags personal details (emails, phone numbers, addresses, ID, bank and card numbers, dates of birth), passwords, API keys, login links with tokens, customer or… [source](https://github.com/skill-smith/paste-safety-check) |

### Outbound

| Skill | What it does |
|---|---|
| [cold-email-list-gate](https://skills.caffeinity.com/cold-email-list-gate/) | Gate a cold-email lead list before it loads: sample ten rows, check company, title, size, and mailbox against the ICP, compare data providers on the same criteria, and return a GO or HOLD decision with the fail pattern and the re-run… [source](https://github.com/arm-pz/cold-email-list-gate) |
| [cold-email-ops](https://skills.caffeinity.com/cold-email-ops/) | Plan and audit a cold-email program at volume and keep it from degrading: computes inbox and domain capacity from a monthly send target, sets per-domain reply-rate floors, burn-replacement cadence, shadow-ban tests, and automation error… [source](https://github.com/arm-pz/cold-email-ops) |
| [email-preflight](https://skills.caffeinity.com/email-preflight/) | Checks one email before an agent sends it under the user's name and returns a send-ready payload (HTML body with a plain alternative, subject, attachments, confirmed sending account) plus a short preflight report, then holds the send until… [source](https://github.com/arm-pz/email-preflight) |
| [inbox-sweep](https://skills.caffeinity.com/inbox-sweep/) | Takes an overloaded Gmail or Outlook inbox down to zero and keeps it there, in seven passes - triage rules, bulk purge search strings, a reply-today/this-week/never shortlist with drafts, reply templates, refill-stopping filters… [source](https://github.com/arm-pz/inbox-sweep) |

### Career

| Skill | What it does |
|---|---|
| [recruiter-lens](https://skills.caffeinity.com/recruiter-lens/) | Reviews resumes, CVs and LinkedIn profiles the way recruiters actually screen them: first-impression scans, ATS compatibility, rejection-pattern diagnosis, and interview prep. [source](https://github.com/arm-pz/recruiter-lens) |
| [applicant-kit](https://skills.caffeinity.com/applicant-kit/) | Writes the better version: decoded job description, tailored resume, bullets rewritten as action-task-result-impact, honest keyword placement, five summaries, a LinkedIn rewrite and twenty interview answers, all built from real experience. [source](https://github.com/arm-pz/applicant-kit) |
| [application-pilot](https://skills.caffeinity.com/application-pilot/) | Runs the job search around the applications: turns role criteria into a live shortlist, scores each role for fit with evidence, keeps a reviewable tracker with submission and follow-up dates, flags roles that have gone quiet, drafts the follow-up and the interview briefing, and reads the funnel weekly. [source](https://github.com/arm-pz/application-pilot) |
| [career-track](https://skills.caffeinity.com/career-track/) | For the moves around a career: a positioning line you can repeat, the case for the next level, review and promotion narratives, salary negotiation scripts and a ninety-day plan. [source](https://github.com/arm-pz/career-track) |
| [prompts-to-workflow](https://skills.caffeinity.com/prompts-to-workflow/) | Turns a pasted batch of prompts that together do one multi-step job into a workflow, then decides how to split it into skills. [source](https://github.com/arm-pz/prompts-to-workflow) |
| [opus-playbook](https://skills.caffeinity.com/opus-playbook/) | Playbook for a lead model (Fable) that deputes a task to Opus, or to any subagent or worker session. [source](https://github.com/arm-pz/opus-playbook) |
| [skills-to-dynamic-workflow](https://skills.caffeinity.com/skills-to-dynamic-workflow/) | Turns a workflow, an ordered set of agent skills, or an existing orchestrator (a chain skill, a workflow agent, a folder of subagent prompts) into a Claude Code dynamic workflow script that runs those skills as subagents. [source](https://github.com/arm-pz/skills-to-dynamic-workflow) |
| [remote-job-boards](https://skills.caffeinity.com/remote-job-boards/) | Use when someone hunting for remote work asks where to look: which remote job boards fit their role, region and pay model (full-time, contract, freelance, crypto or web3), a short ranked list instead of 40 open tabs, a weekly scan routine… [source](https://github.com/arm-pz/remote-job-boards) |
| [agent-step-graph](https://skills.caffeinity.com/agent-step-graph/) | Use when a repeatable agent job burns tokens because the model is asked what to do after every step (write the file, compile, run tests, lint, build, migrate, release) even though the next step is already known: "my agent keeps calling the… [source](https://github.com/arm-pz/agent-step-graph) |
| [five-line-prompt](https://skills.caffeinity.com/five-line-prompt/) | Turns a beginner's rough typed request like \"write something about our sale\" into one ready-to-paste prompt using the five lines from learn.caffeinity.com Lesson 2: Job (what to make), Material (what to work from), Reader (who it is… [source](https://github.com/skill-smith/five-line-prompt) |
| [job-feed](https://skills.caffeinity.com/job-feed/) | Pulls live job postings from the Firecrawl job feed, keeps the ones that fit the user's lanes and location rules and that an agent can actually read, and hands the shortlist to the land-a-job workflow (recruiter-lens, then applicant-kit). [source](https://github.com/skill-smith/job-feed) |
| [project-memory](https://skills.caffeinity.com/project-memory/) | Turn messy project handoffs into a short project index and dated, source-linked decisions, verified status, blockers and next steps that a fresh agent can safely resume. [source](https://github.com/skill-smith/project-memory) |
| [safe-retry](https://skills.caffeinity.com/safe-retry/) | Tests whether a scheduled or recurring job (weekly emails, reminders, invoices, webhooks, agent sends) can run again without doing the same thing twice. [source](https://github.com/skill-smith/safe-retry) |

### Thinking & Learning

| Skill | What it does |
|---|---|
| [research-brief](https://skills.caffeinity.com/research-brief/) | Answers “what is known about this” with a sourced brief: overviews, competitor and industry analysis, fact checks with conflicts flagged, every claim tied to a dated source and every unknown named. [source](https://github.com/arm-pz/research-brief) |
| [data-readout](https://skills.caffeinity.com/data-readout/) | Turns the numbers you already own into a readout you can act on: it opens the real file first, then gives findings with the business implication of each, chart specs and the caveats that matter. [source](https://github.com/arm-pz/data-readout) |
| [crash-test](https://skills.caffeinity.com/crash-test/) | Crash-tests a decision before you build it. [source](https://github.com/arm-pz/crash-test) |
| [do-better](https://skills.caffeinity.com/do-better/) | When an answer is bad, don't ask twice: N sub-agents (100 by default, 16 with --quick) get the exact same task with different strategy cards, then attack, defend and judge each other in a single-elimination bracket until one solution survives. [source](https://github.com/arm-pz/do-better) |
| [strategy-memo](https://skills.caffeinity.com/strategy-memo/) | Turns a business question into a decision document: situation analysis, a recommendation written as ranked options, the risks, and a roadmap someone can execute. [source](https://github.com/arm-pz/strategy-memo) |
| [solo-income-blueprint](https://skills.caffeinity.com/solo-income-blueprint/) | Turns “I want to make money online” into one plan: a business model that fits your skills, time and budget, one offer, a demand check, a minimal tool stack and a seven-day launch. [source](https://github.com/arm-pz/solo-income-blueprint) |
| [topic-primer](https://skills.caffeinity.com/topic-primer/) | A world-class teacher for any topic, from zero background toward expert depth. [source](https://github.com/arm-pz/topic-primer) |
| [study-system](https://skills.caffeinity.com/study-system/) | Builds the system around a skill you are acquiring: the minimum components, a beginner-to-practitioner roadmap, deliberate practice, spaced repetition and an honest mastery check. [source](https://github.com/arm-pz/study-system) |
| [course-builder](https://skills.caffeinity.com/course-builder/) | A course for a class or cohort: measurable outcomes, modules in prerequisite order, an assessment for every outcome and a time budget that fits, checked by a script before the first session. [source](https://github.com/arm-pz/caffeinity-skills) |
| [deeper-not-bigger](https://skills.caffeinity.com/deeper-not-bigger/) | Rewrites a task at three levels, does the deeper version without adding deliverables, and tests it against an outside check locked before the work starts. [source](https://github.com/arm-pz/deeper-not-bigger) |

### Brews

Skills hand work to each other in brews (workflows). Start with [caffeinity-routing](https://skills.caffeinity.com/caffeinity-routing/) if you are not sure which you need.

- **Brew 1 · build-a-skill:** Build a skill and make it installable: draft-skill or prompts-to-skill → tune-skill → prompts-to-skill-release → skill-to-mod (optional)
- **Brew 2 · get-found:** Get a repo, skill or plugin found: findable → publish-pipeline → upstream-check → get-indexed (optional)
- **Brew 3 · launch-safely:** Decide whether a site is safe to launch: web-preflight → pre-ship-security-red-team → pre-ship-performance-audit → release-gate-chair or release-gate-ledger or release-gate-validator
- **Brew 4 · grow-search-traffic:** Grow organic search traffic: diagnose-search-visibility → seo-crawl → keyword-guard → wordsmith → pre-ship-performance-audit (optional) → platform-content (optional) → get-indexed (optional) → verify-search-visibility
- **Brew 5 · land-a-job:** Land a job: recruiter-lens → applicant-kit → application-pilot → career-track (optional)
- **Brew 6 · decision-memo:** Make a decision: research-brief → data-readout (optional) → crash-test or do-better → strategy-memo
- **Brew 7 · learn-any-topic:** Learn any topic: topic-primer → study-system → course-builder (optional)
- **Brew 8 · run-cold-outbound:** Run cold outbound: cold-email-list-gate → cold-email-ops → sales-copy
- **Brew 9 · launch-a-product:** Launch a one-person product: solo-income-blueprint → site-prompt → production-code → paper-trail → release-gate-chair → platform-content
- **Brew 10 · maintain-skills:** Maintain the skill family: tune-skill → prompts-to-skill-release (optional) → upstream-check
- **Brew 11 · audit-agent-skills:** Stand up or audit a set of agent skills: skill-estate
- **Brew 12 · set-up-a-coding-agent:** Set up a coding agent for a repo: portable-harness or harness-audit → setup-claude-advisor (optional) → diagnose-usage (optional) → choose-effort (optional)

<!-- skills:end -->

</details>

Install any skill with:

```bash
npx skills add arm-pz/<skill-name>
```

The installer detects your agent and puts the skill in the right folder. Add `--dry-run` to preview. Each skill's page on [SkillSmith](https://skillsmith.tech) shows its exact install command.

---

Hiring or collaborating: [LinkedIn](https://www.linkedin.com/in/itsarm/) or [email](mailto:info@caffeinity.com). Problems or ideas for a skill: open an issue on that skill's repo.

<sub>If a skill saved you time, you can [buy me a coffee](https://buymeacoffee.com/vagabond_) or star the repo.</sub>
