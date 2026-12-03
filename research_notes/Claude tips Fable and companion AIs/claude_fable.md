# Claude Fable (Fable 5 / 5.1 / 5.2): what it is and what people use it for (as of December 2026)

Research note: Claude Fable is real and well documented. It is Anthropic's top-tier, "Mythos-class" model line, sitting above Opus. I found primary Anthropic sources (announcement, help center) and plenty of secondary coverage. Many use-case reports come from blogs, Substack and Medium posts, which often summarize X and Reddit posts. I did not open any Reddit thread directly. A few facts below come only from search-result summaries, and they are marked that way. Pricing for the other models comes from a local Claude API reference bundled with Claude Code (labelled "cached 2026-11-03"), not from a fetched web page.

## 1. What is Claude Fable, when was it released, and how is it positioned vs. Opus 5.5 / Sonnet 5.5 / Haiku 5.5?

### Takeaway
Claude Fable is Anthropic's most capable widely released model line. It is the public, safeguarded version of the same model sold as "Mythos" to vetted organizations. It sits one tier above Opus. Anthropic's own advice is to use Opus 5.5 as the daily driver and move up to Fable only for the hardest, longest, most open-ended work. The current version is Fable 5.2, released November 9, 2026, and it costs $8/$40 per million tokens, twice Opus 5.5's per-token price.

### Cited Findings
**Release timeline**
- **Fable 5**, launched June 9, 2026. It was billed as Anthropic's first public "Mythos-class" model, "safe for general use," and its "most capable publicly available model." — [MacRumors](https://www.macrumors.com/2026/06/09/anthropic-fable-5/) (from a search summary). One aggregated search summary says some sources give June 2 instead. — [eWeek](https://www.eweek.com/news/anthropic-fable-5-export-control-directive-neuron/) / search summary
- Fable 5 was $10/$50 per million tokens at launch. Mythos 5 (the same underlying model with some safeguards removed) was limited to trusted partners such as cyber defenders and infrastructure providers. Fable restricts certain cybersecurity, chemistry, biology and model-distillation requests, and blocked requests fall back to Claude Opus 4.8. — [TweakTown](https://tweaktown.com/news/112121/anthropic-releases-state-of-the-art-ai-model-claude-fable-5-and-its-safe-to-use/index.html), [Free Press Journal](https://www.freepressjournal.in/tech/anthropic-launches-claude-fable-5-for-general-public-all-you-need-to-know-about-the-mythos-class-ai-model) (from search summaries)
- **Export-control shutdown:** On June 12, 2026, Anthropic disabled Fable 5 and Mythos 5 for all customers after a U.S. Commerce Department export-control directive about access by foreign nationals. Reporting links the directive to a jailbreak that got Fable 5 to find vulnerabilities and, in one case, write exploit code. The controls were lifted June 30, and Fable 5 returned July 1 on Claude.ai, Claude Platform, Claude Code and Cowork. — [Greenberg Traurig](https://gtlaw.com/en/insights/2026/6/ai-company-anthropic-suspends-access-to-claude-fable-5-claude-mythos-5-following-us-export-control-directive), [eWeek](https://www.eweek.com/news/anthropic-fable-5-export-control-directive-neuron/), [YourStory](https://yourstory.com/ai-story/anthropic-restores-fable-5-mythos-5-after-us-eases-ban) (from search summaries)
- **Fable 5.1**, launched September 1, 2026, with Mythos 5.1, again the same model with different safeguards. It was $10/$50. — [SD Times](https://sdtimes.com/claude-fable-5-1/61089/), [Decrypt](https://decrypt.co/377078/anthropic-claude-fable-5-1?amp=1) (from search summaries)
- **Fable 5.2**, launched November 9, 2026, with Mythos 5.2. Anthropic says the two are the same underlying model: Fable has stronger cyber and biology safeguards and is open to all users, while Mythos is limited to vetted organizations through the Cyber Verification and Life Sciences Verification programs. — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)

**Positioning vs. Opus, Sonnet and Haiku (Anthropic's own framing)**
- Anthropic calls Opus 5.5 its "strongest daily driver for most coding and knowledge work." Users can move up to Fable or Mythos for harder tasks, or down to Sonnet 5.5 or Haiku 5.5. — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- Fable 5.2 can work as an "Advisor" that Haiku, Sonnet or Opus consult, or as an "Orchestrator" that hands simpler tasks to smaller models. — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- **API list prices per million tokens (input/output):** Fable 5.2 $8/$40; Fable 5.1 and Fable 5 $10/$50; Opus 5.5 $4/$20; Sonnet 5.5 $2/$10; Haiku 5.5 $0.10/$0.50 (up to 100K-token prompts). Every model in this list has a 1M-token context window. — Claude API reference bundled with Claude Code (local, cached 2026-11-03); the Fable 5.2 price matches the [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- Fable 5.2 fast mode (up to 2.5x faster output) costs $16/$80. It is available in Claude Code, Claude Platform, Claude on Google Cloud and Microsoft Foundry. — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- API model ID `claude-fable-5-2`. It is also on AWS, Google Cloud and Microsoft Azure. — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- **Technical differences from Opus:** thinking is always on and can't be turned off. Depth is set with "effort" (low to max). It has 128K max output, single hard requests can run for many minutes, and 30-day data retention is required, so zero data retention isn't available without special authorization. — Claude API reference bundled with Claude Code (local, cached 2026-11-03)

**Benchmarks (vendor-reported, Fable 5.2 vs. Opus 5.5)** — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- FrontierCode 2.0 (agentic coding, xhigh effort): 49.1% vs. 45.5%
- FrontierSWE v2: 69.9% vs. 62.3%
- AutomationBench: 51.4% vs. 42.5%
- Terminal-Bench-Science 0.1: 74.6% vs. 58.7%
- Remote Labor Index (high): 41.3% vs. 21.3%
- Humanity's Last Exam (with tools): 74.2% vs. 67.7%
- OSWorld 2.1 (computer use, partial): 89.3% vs. 87.2%
- RoboDojo Sim (max): 64.9% vs. 39.4%
- Chartography (no tools): 73.4% vs. 64.4%
- AA-Briefcase: 66.1% vs. 61.2%
- Anthropic says Fable 5.2 generates output up to 30% faster than Fable 5.1, at about 40% of the cost per task on some benchmarks. — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)

**Safeguards and fallbacks (Fable 5.2)** — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- Classifiers block high-risk cyber activity (penetration testing, exploit generation, binary vulnerability work) and most research biology. Blocked cyber queries fall back to Opus 4.8, and blocked biology queries fall back to Opus 5.
- Fable 5.2 makes about 55% fewer blocks than Fable 5.1 (about 60% fewer in cyber, about 40% fewer in biology).
- AI R&D capabilities (accelerator kernel optimization, LLM architecture work) were deliberately held to roughly Opus 5.5 level, with fallback to Opus 5 on some topics.

### Inferences
- In plain terms, there are now four tiers for public users: Haiku (cheap and fast), Sonnet (everyday), Opus (strong daily driver), and Fable (top-end specialist). Mythos is a fifth tier for vetted organizations only.
- Fable has changed a lot in six months: three versions, a two-and-a-half-week government-ordered shutdown, a price cut (5.2 is 20% cheaper per token than 5.0 and 5.1), and changing plan rules. Any tips should say which version they mean.

### Gaps
- I did not fetch Anthropic's original Fable 5 or Fable 5.1 announcement pages. Those dates and prices come from press summaries, which agree with each other. Sources disagree on Fable 5's exact launch date (June 2 vs. June 9).
- I did not open the Fable 5.2 system card, so I could not check independent benchmark replications.

## 2. What tasks do users and reviewers say Fable is best at, and worst at?

### Takeaway
Reviewers agree that Fable shines on long, hard, open-ended work: big coding refactors, spotting bugs nobody asked about, multi-hour autonomous agent runs, deep research, complex documents, and spatial or creative builds such as games, animation and CAD. The common complaints are cost and fast usage burn, safety classifiers that misfire on harmless questions (including silent routing to another model), slow long turns, and weaker web or visual design than its other skills suggest.

### Cited Findings
**Strengths reported by reviewers and users**
- **Hard engineering and debugging:** Addy Osmani (July 6, 2026), after several weeks of real use, called Fable 5 the most capable model he had used. It found a WebRTC bug that Opus 4.8 and GPT-5.5 missed, and edge cases in a linear-algebra routine without being asked. He sees its "noticing problems you didn't ask about" as a real step beyond autocomplete. — [Addy Osmani field note](https://addyosmani.com/notes/fable-5/)
- **Creative, animation and spatial reasoning:** Claire Vo (Lenny's Newsletter, Nov 9, 2026) spent two days with Fable 5.2. She turned a tweet plus a brand book into an animated marketing video that "doesn't look like slides," animated game sprites, built a bug-defense game with a trailer, built a 3D typewriter, and wrote flat-pack furniture assembly instructions from blurry photos with no manual, a test she says "every other model failed." She also re-architected her company's (ChatPRD) product-intelligence pipeline. Her review title calls it "fast, creative, and finally not annoying." — [Lenny's Newsletter](https://www.lennysnewsletter.com/p/claude-fable-52-review-fast-creative)
- **Long autonomous runs:** Ethan Mollick (Wharton) reportedly built three playable games from one prompt each in Claude Code, and said Fable ran up to about 12 hours on long instructions. Another user ran a benchmark-harness build unattended overnight for 10 to 12 hours, using more than 100 million tokens. — [AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases) (secondhand, not verified by the author)
- **Large refactors and planning:** One developer's view is that Fable suits large refactors where the model must understand the whole project first. They use it as the "brain" for planning and review, with faster models doing the smaller loops. — [DEV Community](https://dev.to/danielbergholz/claude-fable-5-review-i-let-anthropics-new-bazooka-loose-on-my-saas-41co) (from a search summary)
- **Document-heavy professional analysis:** Harvey (legal AI) found Fable 5.1 "strongest on complex, document-heavy analysis," with the largest gains over Fable 5 in litigation and dispute resolution and strong results in data privacy, cybersecurity and capital-markets work. At its lowest reasoning setting it still did tasks thoroughly with about half the output tokens. — [Harvey blog, Sep 1, 2026](https://www.harvey.ai/blog/fable-5-1-in-harvey)
- **Research:** A reservoir-computing researcher revisited an open physics question with Fable. It built the model, diagnosed two failures as physics problems, and formalized two overlooked conditions. — [AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases)
- **Writing tone:** One LinkedIn post says Fable 5.1 writes better and with a better tone, with less "Claude-speak." This is a single secondary source. — search summary of LinkedIn post (no stable URL captured)

**Weaknesses reported**
- **Safety false positives and silent routing:** Osmani reports harmless queries being routed to the more conservative Opus, for example a clinical-trial stats calculator, "What is a cell?", a nicotine-withdrawal question, and code with a variable named `DNA`. He complains users aren't clearly told when they've been switched to another model. — [Addy Osmani field note](https://addyosmani.com/notes/fable-5/). Anthropic says Fable 5.2 cuts these blocks by about 55% compared with 5.1. — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- **Cost:** It is priced at the top of the market and adds up fast in agentic loops. — [Addy Osmani field note](https://addyosmani.com/notes/fable-5/). A researcher found a Fable session "burned through usage noticeably faster than Opus 4.8." — [AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases)
- **Web design:** Claire Vo still wouldn't let Fable 5.2 design a website on its own. — [Lenny's Newsletter](https://www.lennysnewsletter.com/p/claude-fable-52-review-fast-creative). This conflicts with reports of "designer-quality" one-shot landing pages from Fable 5. — [AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases)
- **Code review precision:** In one developer's benchmark, Fable found roughly the same amount of actionable review issues as the baseline and Opus 4.8, but with weaker precision and more comments. — search summary (source among [DEV Community](https://dev.to/evan-dong/-i-went-through-60-curated-claude-fable-5-cases-so-you-dont-have-to-heres-whats-actually-1gbd) / related posts; not opened)
- **Sycophancy:** One commenter's own index reported declining "resistance" across Opus 4.6 → 4.7 → 4.8 → Fable 5, from 68% down to 64.3%. This is anecdotal and unverified. — [AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases)
- **Community skepticism:** Reddit and X users are reported to be split over cost, refusals and "AI inequality" (Mythos-class power gated behind price), and an r/ArtificialInteligence thread questioned the benchmarks. Some commenters suspected one-shot game demos reused code from training data. — search summaries; [AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases)
- **Comparison with OpenAI:** Osmani cites another tester, Gostev, who finds GPT-5.6 Sol better for getting things done quickly while Fable is "smarter," and suggests using both. — [Addy Osmani field note](https://addyosmani.com/notes/fable-5/)

### Inferences
- The pattern across reviews: Fable earns its cost when a task is long, ambiguous, or has hidden problems to catch. For short, well-defined tasks it mostly adds cost and latency.
- For someone in insurance, sales or fraternal-organization work, the relevant strengths are complex document analysis (Harvey), research and multi-step planning. The coding and game demos dominate coverage but matter less to a non-developer.

### Gaps
- I did not open any Reddit or X thread directly. Community sentiment comes through blogs and search summaries.
- I found no systematic, independent head-to-head test of Fable vs. Opus 5.5 for everyday writing, email or sales copy.
- The Lenny's page was mostly show notes, so Vo's detailed pros, cons and routing advice weren't in the text.

## 3. When should an everyday user pick Fable vs. Opus vs. Sonnet? Cost and usage-limit tradeoffs

### Takeaway
Fable isn't on the Free plan. On Pro (and standard Team or Enterprise seats) every Fable message is paid for with pay-as-you-go usage credits. On Max, Ultra and premium seats, Fable can use up to 50% of the weekly limit, and it uses that limit faster than other models. Anthropic and most reviewers agree: start with Opus 5.5 (or Sonnet for routine chats) and switch to Fable only for a hard, long or high-stakes task.

### Cited Findings
**Plan availability (Anthropic help center, current article covering Fable 5.2, 5.1 and 5)** — [Claude Help Center: Claude Fable models on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)
- **Free:** not available.
- **Pro:** Fable runs on pay-as-you-go usage credits from the start. It isn't included in plan limits.
- **Max and Ultra:** included. Fable counts toward weekly limits, and you can spend up to 50% of the weekly limit on Fable at no extra cost. Fable uses limits faster than other models. After the Fable cap you can continue on usage credits or switch models. The 50% isn't added on top of the weekly limit.
- **Team:** premium seats are treated like Max, and standard seats like Pro (credits).
- **Enterprise (seat-based):** premium seats are treated like Max. Standard seats use credits if the admin has enabled them. Fable 5.2 stays off until an admin enables it, and seven days after launch it is added automatically to roles that already have Fable, unless the admin opts out.
- **Usage-based Enterprise and API:** billed at standard API rates.
- **Where it works:** the model picker on web, Desktop and mobile; Cowork (latest Desktop); Claude Code (version 2.1.321+ for Fable 5.2). Limits behave the same across all of them.
- **History:** a promotion that included Fable 5 in Pro weekly limits ended July 19, 2026. Eligible Pro and standard Team seats got a one-time credit when Fable 5 moved to credits. Fable 5.2 launched with limited-time extra Fable usage ("resets") for eligible paid plans. — [Claude Help Center](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan), [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- Anthropic's 5.2 announcement page mentions that Fable is included "for up to 50% of weekly usage on Pro and standard Team seats" as part of the launch promotion, along with 1 to 3 Fable resets based on subscription length. — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2). **This conflicts with** the help-center rule that Pro runs Fable on credits from the start. It is probably a time-limited 5.2 launch offer, but I could not confirm its end date. — [Claude Help Center](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)

**Guidance on choosing a model**
- Anthropic: use Fable for "the most ambitious, open-ended technical work" and Opus 5.5 for most everyday coding and knowledge tasks. — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- Osmani: use Fable for hard problems that need its full ceiling and a cheaper model for routine work. Consider an "advisor" setup, where a cheaper model such as Sonnet does the work and consults Fable, so most tokens bill at the lower rate. — [Addy Osmani field note](https://addyosmani.com/notes/fable-5/)
- AI Blew My Mind (June 2026): Sonnet as the daily default, Opus for heavy unattended tasks, and Fable for hard jobs Opus can't handle alone. — [AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases)
- A 5.1 review called Fable "a specialist, not an everyday default," rated highly for deep research and multi-step agents. — [iWeaver review](https://www.iweaver.ai/blog/claude-fable-5-1-review/) (from a search summary; the review describes itself as an editorial assessment, not independent testing)
- Per-token, Fable 5.2 costs 2x Opus 5.5, 4x Sonnet 5.5 and 80x Haiku 5.5. — Claude API reference bundled with Claude Code (local, cached 2026-11-03)

### Inferences
- **Rule of thumb for a non-technical professional:** use Sonnet or Opus for email drafts, meeting prep, summaries and quick questions. Try Fable when a task is big and messy, for example analyzing a long contract or policy document, planning a multi-week campaign, or a research question where missed details are costly. Expect to pay credits on Pro, or to use up your weekly limit quickly on Max.
- A safety reroute to Opus can happen silently on medical or biology-adjacent questions (for example health-benefit or wellness topics). Users should know an answer may come from Opus rather than Fable.

### Gaps
- I could not find the exact per-message credit cost of Fable on Pro, or how much faster it drains Max limits (for example, an exact multiplier).
- I could not confirm whether the "Ultra" plan replaced Max or sits above it. The help center lists "Max and Ultra" together, and one third-party site says Max was renamed. — [claude-monitor.com](https://claude-monitor.com/claude-fable-usage-limits) (search summary)

## 4. Notable stories, benchmarks, and professional or business use cases

### Takeaway
Business use reported so far is mostly enterprise engineering (Uber, Vercel, Shopify, Datadog, Snowflake), legal analysis (Harvey), and long autonomous agent work. Individual professionals use it for research, analytics dashboards, CRM and knowledge-base overhauls, and publishing automation. The biggest news story was the June 2026 U.S. export-control shutdown.

### Cited Findings
**Enterprise and customer stories (vendor-reported)** — [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)
- Uber used Fable 5.2 for a 10 to 12 hour security audit with about 170 reviewer agents.
- Snowflake called it the strongest model it has measured on its data-engineering benchmark.
- Fundamental Research Labs scored 91% on its eval vs. 86% for the next-best model.
- Vercel, Shopify, Datadog, Uber and others reported faster project completion and less need for correction.
- A 1,000-agent Fable team formalized Fermat's Last Theorem in 30 hours.
- Anthropic says more than 90% of changes merged into its own core codebase are now written by Claude, with human guidance.

**Legal**
- Harvey offers Fable 5 and 5.1 to opted-in customers for document-heavy legal analysis (litigation, privacy, capital markets). All Fable data is processed in the U.S., with no regional processing, and zero data retention is available only under a time-limited exemption. — [Harvey blog](https://www.harvey.ai/blog/fable-5-1-in-harvey)

**Individual professionals and small business (June 2026, Fable 5; secondhand, unverified)** — [AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases)
- **Business assessment:** turned field data and interviews into scored records, and built assessment instruments calibrated against high and low performers (Rich Carr).
- **Operations:** worked through nine workstreams in one evening, including a knowledge-base audit, build and deploy, a CRM rebuild, and updates to dozens of skills (Christopher Duffy).
- **Marketing analytics:** a cross-platform analytics dashboard for Substack, Instagram, Threads, Facebook and LinkedIn with daily refresh. It worked around Substack's lack of an API by using a headless browser (Daria Cupareanu).
- **Publishing:** automated draft-to-published Medium posts through a Chrome extension, plus a product demo video (Daniel, Dig. Craft Workshop).
- **Consumer app:** carboneye.app estimates the water and CO2 impact of a product from a photo or description (Gabriel Tsuruta).
- **Session memory:** a `/reflect` skill that saves durable facts and workflows at the end of a session (Hans van Gent).
- **Engineering and CAD:** a V8 engine CAD model in under 10 minutes, and an animated, collision-tested actuator design in about 30 minutes using about 400K tokens.
- **Creative and personal:** an explorable Hogwarts (Matt Shumer), a Minecraft-style clone in about 20 minutes, an iOS calorie tracker, and a wall-calendar dashboard for a TV plus Sonos and Spotify control apps (a Reddit user).

**Notable story: export-control shutdown**
- Three days after launch, the U.S. Commerce Department ordered access suspended for foreign nationals. Anthropic switched off Fable 5 and Mythos 5 worldwide on June 12, 2026, and restored them July 1 after the controls were lifted June 30. Reports tie the directive to a jailbreak that produced vulnerability findings and exploit code. — [Greenberg Traurig](https://gtlaw.com/en/insights/2026/6/ai-company-anthropic-suspends-access-to-claude-fable-5-claude-mythos-5-following-us-export-control-directive), [eWeek](https://www.eweek.com/news/anthropic-fable-5-export-control-directive-neuron/), [YourStory](https://yourstory.com/ai-story/anthropic-restores-fable-5-mythos-5-after-us-eases-ban) (from search summaries)

### Inferences
- Explicit sales use cases (prospecting, CRM, pitch writing) are thin in the coverage. The closest examples are a CRM rebuild, analytics dashboards and assessment instruments. For sales-style work, Opus or Sonnet will probably handle most of it at lower cost, with Fable for complex analysis or long multi-step projects.
- Enterprise and legal users accepted U.S.-only data processing and retention requirements to use Fable. Anyone handling member or customer personal data should keep that in mind.

### Gaps
- I found no specific reports of Fable used in insurance, financial-services sales, or nonprofit or fraternal work.
- The enterprise customer results are vendor-reported in Anthropic's own announcement, and I found no independent verification.
- I did not survey YouTube reviews or Hacker News threads directly.
