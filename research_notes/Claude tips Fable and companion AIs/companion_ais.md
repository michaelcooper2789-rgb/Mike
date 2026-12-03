# Companion AIs: What People Use Alongside Claude (late 2026)

Research date: 2026-12-03. Most sources are mid/late 2026. Many tool roundups are vendor blogs; these are flagged. Several items (Atlas shutdown, NotebookLM rename, connector launch dates) come from single secondary sources and are flagged as such.

## Which general assistants do people pair with Claude, and for what?

### Takeaway
Using several assistants is now the norm: the average US AI user uses 3.0 general assistants (up from 2.2 a year earlier), and ChatGPT and Gemini each reach close to 60% of AI users while Claude reaches 20%. So most Claude users also use ChatGPT and/or Gemini. The usual split: Claude for thinking, writing and documents; Gemini for Google Workspace and research/long documents; ChatGPT for quick everyday tasks, images and voice; Perplexity for web search with sources.

### Cited Findings
**Survey data (strongest sources)**
- Menlo Ventures "2026: The State of Consumer AI" (Sept 16, 2026; survey of 5,067 US adults, with Morning Consult, July 2026): the average AI user uses **3.0 general AI assistants, up from 2.2** a year ago. Combined reach of ChatGPT, Gemini, Claude and Perplexity is **over 150% of AI users** (about 95% in 2025), so many people use more than one. Menlo describes a "rotation" of assistants competing for each query, plus a "stack" of specialized tools that each own a workflow. — [Menlo Ventures 2026](http://menlovc.com/perspective/2026-the-state-of-consumer-ai/)
- Reach among AI users, 2025 to 2026: ChatGPT 45% to 60%; Gemini 36% to 58%; Claude 7% to 20%. Gemini's growth comes from distribution through Search, Android and Workspace. — [Menlo Ventures 2026](http://menlovc.com/perspective/2026-the-state-of-consumer-ai/)
- Claude users skew toward tech and finance professionals with advanced degrees. 82% of Claude users pay for AI, 48% use AI agents (about 1.5x the rate of ChatGPT or Gemini users), and they are twice as likely to spend $100+ a month on AI. — [Menlo Ventures 2026](http://menlovc.com/perspective/2026-the-state-of-consumer-ai/)
- 55% of AI users (about 90M Americans) pay for at least one AI product. The typical payer spends $20–49 a month. — [Menlo Ventures 2026](http://menlovc.com/perspective/2026-the-state-of-consumer-ai/) (Note: Menlo's 2025 report said only about 3% paid. The jump is large; it may partly reflect different definitions. — [Menlo 2025 coverage](https://natlawreview.com/press-releases/menlo-ventures-2025-consumer-ai-report-12b-market-18-billion-global-users))
- a16z Top 100 Gen AI Consumer Apps, 7th edition (Oct 5, 2026): ChatGPT leads with about 2x Gemini's web visits and 6x Claude's. Claude is a clear #3 on web, ahead of DeepSeek and Perplexity. Only ChatGPT, Claude, Suno, Perplexity, Photoroom, Canva and Notion appear on all three lists (web, mobile, spend). — [a16z Top 100, 7th ed.](https://a16z.com/100-gen-ai-apps-7/)
- **Paid overlap is much lower than free overlap:** only 8% of US ChatGPT subscribers also pay for Claude (YipitData panel), and only 13% of people who pay for one AI product pay for another. — [a16z Top 100, 7th ed.](https://a16z.com/100-gen-ai-apps-7/)
- a16z says Claude growth in 2026 was driven by Cowork (January), Claude Design (April) and the Fable 5 model (June). It also says desktop sessions dipped in July–August and churn rose. 7.3% of Claude consumer payers are on the $100+ Max plan, against 1.3% for Google and 1.1% for ChatGPT on comparable plans. — [a16z Top 100, 7th ed.](https://a16z.com/100-gen-ai-apps-7/)

**How people divide tasks (opinion and practitioner sources)**
- Tom's Guide article title: "How I use Claude for strategy, Gemini for research and ChatGPT for 'the grind'." The article body could not be retrieved. — [Tom's Guide](https://www.tomsguide.com/ai/how-i-use-claude-for-strategy-gemini-for-research-and-chatgpt-for-the-grind)
- One common pattern: Claude sets the idea and angle, Gemini gathers facts and structures research, and ChatGPT executes and polishes. Another guide uses Claude for writing and coding, ChatGPT for image generation and quick multimodal questions, and Gemini for research and long documents. — [Search summary of blog guides, e.g. MyNestup](https://mynestup.com/how-to-use-claude-chatgpt-and-gemini-together-the-stack-that-actually-works/); [popularaitools](https://popularaitools.ai/blog/claude-vs-chatgpt-vs-gemini-2026)
- Business advice: if the company runs on Google Workspace, use Gemini (often included with Workspace) plus Claude Pro for deep work. If it runs on Microsoft 365, use Copilot for M365 tasks plus Claude for analysis and documents. The same source estimates Claude Pro plus ChatGPT Plus at about $40 a month. — [Kersai](https://kersai.com/claude-vs-chatgpt-vs-gemini-for-business-2026-honest-comparison/)
- Claude has no native image generation as of mid-2026. A common pattern is to have Claude write the image prompts, then generate the images in ChatGPT Images or Google's Nano Banana. Head-to-head tests between those two image tools disagree on a winner. — [Tom's Guide](https://www.tomsguide.com/ai/i-asked-claude-to-write-image-prompts-then-tested-chatgpt-vs-nano-banana-to-crown-a-winner); [japan-ai.co.jp](https://japan-ai.co.jp/media/7459/)
- A third-party add-on ("Amplifiers") says it can generate Nano Banana and GPT Images output from inside Claude. This is a promotional source and is unverified. — [AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-image-generation)

### Inferences
- For most Claude users, the most common second assistant is ChatGPT or Gemini, usually the free tier. Few people pay for two subscriptions (8–13%).
- Since Mike's work runs on Gmail, Drive and Calendar, Gemini is the natural "second assistant" (it is built into Google apps). But Claude already reaches those apps through connectors, so a second paid assistant is optional, not necessary.
- ChatGPT's main advantages for him would be images (flyers, event graphics for councils) and its voice mode. Perplexity's main advantage is quick sourced web lookups.

### Gaps
- No primary survey breaks down which tasks people send to which assistant. The division-of-labor claims come from blogs and opinion pieces.
- Reddit threads (r/ClaudeAI, r/sales) did not surface in search. There is no community-level data here.
- No reliable 2026 data on Grok or Microsoft Copilot specifically paired with Claude.

## Which specialized AI tools are common companions?

### Takeaway
The main companions are meeting note-takers (Otter, Fireflies, Fathom and Granola all now connect directly to Claude), voice dictation (Wispr Flow), knowledge/notes tools (Notion, NotebookLM), automation (Zapier MCP for non-technical users, n8n for technical ones), and browser agents (Claude in Chrome, Perplexity Comet). The 2026 pattern is that these tools plug into Claude through "connectors" (MCP), so Claude can read them directly instead of the user copying and pasting.

### Cited Findings
**General**
- Use of specialized AI tools rose from 69% to 75% of AI users, and 72% use both general and specialized tools. The top reasons people stick to general assistants are privacy concerns about niche tools (27%) and not knowing which tools to trust (21%). — [Menlo Ventures 2026](http://menlovc.com/perspective/2026-the-state-of-consumer-ai/)

**Meeting note-takers**
- a16z's list includes Otter.ai, Fireflies.ai and Plaud (a hardware recorder, #16 by consumer spend). — [a16z Top 100, 7th ed.](https://a16z.com/100-gen-ai-apps-7/)
- Fireflies was reportedly the first meeting tool in Claude's connector directory (Aug 2025, per Fireflies' own blog). — [Fireflies blog](https://fireflies.ai/blog/fireflies-claude/)
- Otter has an official connector in Claude's directory (reported April 2026), which is read-only. — [Fellow.ai roundup](https://fellow.ai/blog/ai-meeting-notetaker-claude-connector/); [meetingnotes.com](https://meetingnotes.com/blog/ai-meeting-note-takers-with-a-native-claude-connector)
- Fathom has a native Claude connector and reportedly supports MCP on all plans, including Free. — [meetingnotes.com](https://meetingnotes.com/blog/ai-meeting-note-takers-with-a-native-claude-connector)
- Granola has an MCP connector for Claude, ChatGPT and Cursor. Transcript access requires a paid Granola plan. Sources disagree on when it launched (Feb vs. May 2026). — [Granola blog](https://www.granola.ai/blog/granola-mcp-claude-chatgpt-cursor)
- In a tl;dv benchmark (Oct 2026) of six meeting MCP servers, Fireflies scored 34/34 and tl;dv and Otter 33. No tool clearly won. **Biased source:** the author writes for tl;dv. — [tl;dv](https://tldv.io/blog/meeting-mcp-servers/)
- Wispr Flow publishes notetaker comparison content, which suggests it has moved into meeting notes as well as dictation. — [Wispr Flow](https://wisprflow.ai/notetaker/best-ai-notetakers-integrations)

**Voice**
- 19% of AI users say voice is their main way to use AI, and 27% switch between voice and typing. Menlo (an investor in Wispr Flow) says Wispr Flow has the lowest edit rate among dictation tools. **Conflict of interest:** Menlo is an investor. — [Menlo Ventures 2026](http://menlovc.com/perspective/2026-the-state-of-consumer-ai/)
- ElevenLabs (#25 web, #10 spend) and Speechify are the top voice and audio apps. — [a16z Top 100, 7th ed.](https://a16z.com/100-gen-ai-apps-7/)

**Research/notes**
- NotebookLM + Claude is a popular pairing: NotebookLM holds and organizes trusted sources, and Claude writes the reports, scripts or decisions from them, sometimes linked by an MCP connector. Most sources are blogs and newsletters. — [Tom's Guide](https://tomsguide.com/ai/i-connected-notebooklm-and-claude-and-built-the-ultimate-ai-research-assistant); [AI Made Simple](https://aimadesimple0.substack.com/p/10-practical-notebooklm-claude-workflows)
- One single, paywalled source says Google renamed NotebookLM "Gemini Notebook" on July 16, 2026. **Unverified.** — [Prosper in AI](https://prosperinai.substack.com/p/gemini-notebook-claude-study-system)
- Notion is in the a16z web top ten and on all three lists. — [a16z Top 100, 7th ed.](https://a16z.com/100-gen-ai-apps-7/)

**Automation**
- Zapier MCP connects Claude to 8,000+ apps (30,000+ actions). Zapier says setup takes about 5 minutes with "no terminal, no config files, no code," and it recommends Claude as the easiest starting point. **Vendor claim.** — [Zapier](https://www.zapier.com/blog/automate-claude-zapier-mcp); [Zapier MCP guide](https://zapier.com/blog/zapier-mcp-guide/)
- n8n is positioned as self-hosted and developer-oriented. a16z says top spenders over-index on n8n, Manus and similar automation tools. — [Sacra](https://sacra.com/chat/h/276feafd-797e-445f-94c2-1b3ba67c5fa9/); [a16z Top 100, 7th ed.](https://a16z.com/100-gen-ai-apps-7/)

**Browsers**
- OpenAI's ChatGPT Atlas browser was reportedly discontinued around Aug 9, 2026. Perplexity Comet is free and cross-platform (Android since Aug 2026). Claude in Chrome is an extension, not a separate browser. It requires a paid Claude plan, runs on desktop Chrome only, and reportedly became generally available Aug 27, 2026. Secondary sources only. — [tech-insider.org](https://tech-insider.org/ca/?p=1149); [TechRepublic](https://www.techrepublic.com/article/news-best-ai-browsers-2026/); [maketocreate](https://maketocreate.com/?p=1572)
- Typical advice: use Claude in Chrome for delegated multi-step work inside your normal browser, and Comet for free research. Security researchers have found possible attack paths in AI browsers. — [maketocreate](https://maketocreate.com/?p=1572); [AIMultiple](https://aimultiple.com/ai-browser-security)

**Coding**
- In the agent market, Codex has 35% of agent users and Claude Code/Cowork 32%. — [Menlo Ventures 2026](http://menlovc.com/perspective/2026-the-state-of-consumer-ai/)
- Developers can run GPT through an official OpenAI Codex plugin inside Claude Code, and Gemini through Google's CLI. Cursor is #35 on a16z's web list. — [Spiritt](https://spiritt.ai/resources/guides/claude-code-with-gemini-and-gpt); [a16z](https://a16z.com/100-gen-ai-apps-7/)

**Image/video**
- The creative apps on a16z's list include Midjourney, HeyGen, Kling, Higgsfield, Runway, Canva and CapCut. — [a16z Top 100, 7th ed.](https://a16z.com/100-gen-ai-apps-7/)

### Inferences
- Mike already has the core "stack" that power users build: Claude as the hub, plus Otter (meetings), Wispr Flow (voice), Notion (memory/CRM-like database) and Google (email, files, calendar). Most additions would be duplicates.
- Wispr Flow appears to also capture meeting notes and calendar context. If so, Mike may have two overlapping note-takers (Otter and Wispr Flow) and could consolidate.
- Zapier MCP is the most realistic automation add-on for a non-technical user. n8n is not a good fit.
- Claude in Chrome (if he uses Chrome on a desktop) could cover web tasks such as filling forms and looking things up across tabs without switching tools. Mention the security caveats.

### Gaps
- Superwhisper, Dia and Sora/Veo were not specifically researched (low relevance to the audience).
- No independent (non-vendor) accuracy comparison of Otter vs. Fireflies vs. Fathom vs. Granola for 2026.
- Could not confirm Wispr Flow's notetaker feature set from a primary product page.

## Multi-model workflows: cross-checking, critique, routers

### Takeaway
Cross-checking is mainstream enough that Perplexity built it in ("Model Council," Feb 2026), and developers build "LLM councils" through OpenRouter. For a non-technical user, the simple version is to paste Claude's answer into ChatGPT or Gemini (or the reverse) and ask "what's wrong or missing?" Use this for high-stakes facts, not routine email. Models often disagree on judgment questions, so cross-checking helps most on factual claims.

### Cited Findings
- Perplexity Model Council (launched Feb 5, 2026) runs one question through three AI models at once and compares the answers. It was initially only for Perplexity Max subscribers on the web. — [Perplexity blog](https://hub-prod.perplexity.ai/hub/blog/introducing-model-council); [Analytics Insight](https://www.analyticsinsight.net/news/perplexity-rolls-out-model-council-to-compare-ai-answers-and-improve-trust)
- The "LLM council" pattern: send a query to several models through OpenRouter, have them anonymously rank each other's answers, and have a "chairman" model write the final answer. OpenRouter also offers a fusion API where a judge model merges several models' answers. — [Medium, LLM Councils](https://medium.com/@davidwalby/multi-model-ai-advisory-board-building-llm-councils-65bf7a4d77a3); [Suprmind](https://suprmind.ai/hub/llm-council/)
- Critique of aggregators: Poe, ChatHub, OpenRouter and TypingMind mainly give convenient access to many models, not real cross-checking ("five logins, not five models thinking together"). **This comes from a competing vendor.** — [Suprmind](https://suprmind.ai/hub/llm-council/)
- Multi-model apps let you choose a model per message, but you lose each native app's memory and extras (connectors, projects). — [Marshi](https://marshi.ai/guides/use-chatgpt-claude-and-gemini-in-one-place)
- On judgment questions, a second model often disagrees with the first, leaving no clear majority to defer to. — [DEV: "When AI models disagree, don't vote, triage"](https://dev.to/getmultio/when-ai-models-disagree-dont-vote-triage-3ilk)

### Inferences
- For Mike, an aggregator (Poe, T3 Chat, OpenRouter) is not worth it, because he would lose Claude's connectors to Notion, Otter and Gmail, which is where his value comes from.
- A free ChatGPT or Gemini account as an occasional "second opinion" is cheap insurance for things like policy or tax facts. However, product and compliance facts should be checked against KofC official materials, not another AI.

### Gaps
- Found no source on T3 Chat's 2026 features.
- No survey data on how many people regularly cross-check between models.

## What's relevant for a non-technical insurance/sales field agent?

### Takeaway
The agent-specific AI market centers on call recording and summaries that sync to a CRM, automated follow-up sequences, and AI-drafted recap emails. Most roundups are vendor marketing. For an agent bound to his carrier's systems (KofC Outlook and agency tools Claude can't reach), the practical wins are: record or transcribe meetings, have Claude draft the follow-up, keep a lightweight Notion "CRM," and dictate with Wispr Flow. Recording consent and compliance rules must be checked first.

### Cited Findings
- Insurance CRMs such as InsuredMine show AI call summaries and full transcripts alongside recordings in the call log. Salesmate advertises AI call summaries and notes that sync to the CRM. — [InsuredMine](https://www.insuredmine.com/knowledge-base/voice-agent-prompts-outgoing-calls-transcribe-summarize-chat/); [Salesmate](https://www.salesmate.io/blog/best-ai-for-insurance-agents/)
- Typical stack in agent roundups: an AI dialer and call recording (CloudTalk), follow-up and scheduling assistants (Carly), ChatGPT/Claude for drafting follow-up emails, and AI video (HeyGen) for client outreach. — [CloudTalk](https://www.cloudtalk.io/blog/ai-for-insurance-agents); [usecarly](https://www.usecarly.com/blog/best-ai-tools-insurance-agents/); [HeyGen](https://www.heygen.com/blog/ai-for-insurance-agents)
- One workflow summarizes a call transcript and turns it into a recap email. It claims this cuts end-of-day admin from 45 to 15 minutes. **Unverified, vendor-style estimate.** — [cloudtalk / roundup via search](https://www.cloudtalk.io/blog/ai-for-insurance-agents)
- Voice tools for insurance agents focus on client interviews and claims dictation. — [Zack Proser](https://zackproser.com/blog/ai-voice-tools-for-insurance-agents)
- Industry press (IA Magazine) maintains a list of AI tools for independent agents. — [IA Magazine](https://www.iamagazine.com/?p=30371)
- Plaud (a wearable/phone voice recorder with AI summaries) is #16 by consumer AI spend, which shows demand for recording in-person conversations. — [a16z Top 100, 7th ed.](https://a16z.com/100-gen-ai-apps-7/)

### Inferences
- The highest-value "companion" for an agent who meets people in person (kitchen tables, council halls) may be a phone or pocket recorder such as Otter mobile or Plaud. This assumes recording is permitted, since New York is a one-party consent state but carrier and KofC compliance policy may be stricter. (The NY consent rule is general knowledge and was not sourced in this research.)
- Agency CRMs (InsuredMine, Salesforce) likely don't apply, because KofC agents use carrier-provided systems. Mike's Notion People & Follow-Ups database already serves as his personal CRM, with Claude as the AI layer.
- No LinkedIn-specific AI tool stood out. Claude plus web search covers background research. LinkedIn Sales Navigator was not researched.

### Gaps
- No source on KofC's own AI policy or approved tools (and it was not searched, to avoid exposing the user's context).
- Nothing found on phone-call recording apps that connect to Claude (for example iPhone native call recording plus transcript). Not researched.
- No independent (non-vendor) data on time saved by AI for insurance agents.
