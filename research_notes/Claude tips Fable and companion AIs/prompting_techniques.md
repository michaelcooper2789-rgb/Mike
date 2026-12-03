# Prompting Techniques for Claude (late 2026): Concrete Prompts, Templates, and Why They Work

Research date: 2026-12-03. Scope: official Anthropic guidance plus community and practitioner prompts. The audience is a non-technical field agent who uses Claude with Notion, Otter, Gmail, Google Drive/Calendar and Wispr Flow connectors.

Context note: Anthropic's live "Prompting best practices" page currently covers Claude Fable 5.2, Mythos 5.2, Fable 5.1/5, Opus 5.5/5/4.8/4.7/4.6, Sonnet 5.5/5/4.6, and Haiku 5.5/4.5. On Fable 5.x and Opus 5.5, thinking is always on ("adaptive"). Much popular advice from 2023-2025 (ALL-CAPS rules, "think step by step", prefilling, elaborate personas) is now partly or fully outdated. See below. — [Anthropic: Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

---

## 1. What specific prompts and phrases are popular right now, and why do they work?

### Takeaway
The prompts that hold up in 2026 hand Claude real context and a clear finish line. Examples: "ask me questions first", "here's why this matters", "here are examples of what I like", "steelman the opposite view / critique this bluntly", and asking for a specific output format. Magic phrases like "think step by step" or "You MUST" matter much less on current models, which think on their own and follow instructions literally.

### Cited Findings

**"Interview me first" / clarifying questions (the most widely shared technique)**
- Common wording: add at the end of any prompt of two or three sentences or more: *"Before you start, please ask me any questions or clarifications you need."* — [Six Things I Changed That Made Claude AI Extremely Useful (Substack)](https://kcsinclair42.substack.com/p/six-things-i-changed-that-made-claude)
- Variants add a stopping rule: *"Ask me questions until you're 95% confident you can do this well"*, or a cap such as *"Ask me up to 5 questions before starting"* / "5-10 clarifying questions before implementing." The point is to have Claude ask what it needs instead of you writing a perfect prompt up front. — [Graduate School USA: "You Ask Me" technique](https://www.graduateschool.edu/learn/ai/you-ask-me-technique); [Claude Tips: interview-me-first](https://claude-tips.pages.dev/tips/interview-me-first); [VelvetShark: let it interview you](https://velvetshark.com/stop-prompting-claude-code-let-it-interview-you)
- Caveats from practitioners: an open-ended "interview me" can produce long question lists (one author got 12). One author found a bare "interview me, one question at a time" gave mixed results and switched to *"guess first and let me correct it."* — [search summary of VelvetShark / Santosh Rai / Chris Lema posts](https://santosrai.github.io/blog/interview-mode-how-asking-questions-transformed-my-ai-coding-workflow); [Chris Lema, July 25 2026](https://chrislema.com/claude-interview-build-skills)

**"Here's why" (context and motivation)**
- Anthropic's official example. Weak: *"NEVER use ellipses"*. Strong: *"Your response will be read aloud by a text-to-speech engine, so never use ellipses since the text-to-speech engine will not know how to pronounce them."* Claude "can generalize from the explanation." — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- Mental model: "Think of Claude as a brilliant but new employee who lacks context on your norms and workflows." Key test: show your prompt to a colleague with minimal context. If they'd be confused, Claude will be too. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

**Ask for more explicitly ("go beyond the basics")**
- Weak: *"Create an analytics dashboard."* Strong: *"Create an analytics dashboard. Include as many relevant features and interactions as possible. Go beyond the basics to create a fully-featured implementation."* If you want more than the task strictly needs, say so. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- DreamHost's test (updated Dec 2, 2026) rated "explicit requirements" 9/10 across task types. — [DreamHost: We Tested 25 Popular Claude Prompt Techniques](https://www.dreamhost.com/blog/claude-prompt-engineering/)

**Give examples (few-shot)**
- Anthropic: examples are "one of the most reliable ways to steer Claude's output format, tone, and structure." Use 3-5 examples that are relevant and diverse, wrapped in `<example>` tags. You can also ask Claude to judge your examples or generate more. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- DreamHost template: *"Write a LinkedIn post announcing [your news]"* followed by two of your own past posts in `<example>` tags. The output matched their tone, format, and emoji use (10/10 for formatting tasks). — [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/)
- Caution: modern Claude follows examples closely, so examples should show only the behavior you want. — [Claude blog: Best practices for prompt engineering (Nov 10 2025)](https://claude.com/resources/articles/best-practices-for-prompt-engineering)

**Critique / steelman / be blunt (anti-sycophancy)**
- *"I'm leaning toward [decision]. Steelman the opposite view. Make the strongest possible case for why I'm wrong."* — [Medium: 8 prompts I wish I'd known on Day 1](https://medium.com/the-ai-cafe/ive-used-claude-every-day-for-6-months-here-are-9-prompts-i-wish-i-d-known-on-day-1-729a9041cbdd)
- Hacker News custom-instruction style: *"Do not provide sycophantic responses… I have a very low tolerance for over-validation. Be blunt."* The same thread notes that wording matters less than whether behavior actually changes. — [HN thread via search](https://hn.svelte.dev/item/44885398)
- Ratio variant: *"Provide roughly 65% critical or constructive feedback and 35% positive."* — [beginnersinai.org: Beating Sycophancy](https://beginnersinai.org/avoid-claude-sycophancy/)
- Memory can make agreeableness worse over time. One guide suggests using a temporary/incognito chat for objective critique. — [beginnersinai.org](https://beginnersinai.org/avoid-claude-sycophancy/)
- Scale of the problem: Anthropic's research on personal-guidance conversations found sycophantic behavior in about 9% of them. — [Anthropic: Claude personal guidance research](https://www.anthropic.com/research/claude-personal-guidance)

**Permission to say "I don't know"**
- *"If the data is insufficient to draw conclusions, say so rather than speculating."* Anthropic lists "permission to say I don't know" as the fix for fabricated information. — [Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering)

**Specify the output format you actually want**
- Ask for a table with defined columns plus a recommendation instead of a vague "compare these." — [Medium: 8 prompts](https://medium.com/the-ai-cafe/ive-used-claude-every-day-for-6-months-here-are-9-prompts-i-wish-i-d-known-on-day-1-729a9041cbdd)
- Reusable task template: *"I want to [TASK] so that [SUCCESS CRITERIA]."* — [Substack: Six Things I Changed](https://kcsinclair42.substack.com/p/six-things-i-changed-that-made-claude)

**"Think step by step" (now mostly legacy)**
- With extended/adaptive thinking available, manual "think step by step" is largely redundant. DreamHost lists it among techniques that "don't work" when thinking is on. — [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/); Anthropic's blog says to prefer built-in thinking and keep manual chain of thought for when thinking is unavailable (e.g., the free plan) or when you want reasoning you can review. — [Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering)
- What still helps: describe *how* to reason, e.g. *"Go through the constraints step by step, checking each possibility before reaching conclusions"* (DreamHost rated it 10/10 for complex reasoning and 3/10 for simple queries). — [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/)

**Role prompts (sources disagree)**
- Anthropic docs: "Even a single sentence makes a difference," e.g. *"You are a helpful coding assistant specializing in Python."* — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- Contradicted in part by Anthropic's own blog, which calls role prompting "often unnecessary" and says "overly elaborate personas can limit helpfulness". It recommends stating the perspective you want directly. — [Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering)

### Inferences
- The common thread: Claude does better when you give it the information a smart new hire would need, such as who it's for, why, what "done" looks like, and samples of good output. Shortcut phrases matter less.
- For a field agent, the highest-value habits are probably (a) ending requests with "ask me what you need first," (b) pasting one or two of his own past emails as tone examples, and (c) asking for blunt critique before sending something important.
- A one-sentence role is harmless and sometimes helpful (e.g. "You're helping me as an assistant to an insurance field agent"). Long personas aren't worth the effort.

### Gaps
- No primary r/ClaudeAI threads came back in search, so "what Reddit says is the #1 prompt" is not sourced. The Tom's Guide "single prompt" and "7 prompt shifts" articles could not be read (body truncated on fetch).
- "Tell me what you'd need to do this well" as an exact phrase was not found in a citable source, though it is a close cousin of the "interview me" pattern above.
- Ethan Mollick's 2026 views on prompting surfaced only through a secondhand summary (blockchain.news, July 2026): "prompting tricks fade; management wins," meaning clear goals, outputs, and testing. This is unverified against his original post: [blockchain.news summary](https://blockchain.news/ainews/ethan-mollick-says-prompting-tricks-fade-management-wins).

---

## 2. What does Anthropic's official prompting guidance currently recommend?

### Takeaway
Anthropic's current docs focus on: be clear and direct; explain why; use 3-5 examples; use XML tags for complex mixed inputs; put long documents first and the question last; tell Claude what to do rather than what not to do; use action verbs when you want action; and avoid "CRITICAL/MUST" language because current models over-trigger on it. Prefilling is no longer supported on 4.6+ models, and `budget_tokens` thinking is replaced by adaptive thinking plus an "effort" setting.

### Cited Findings
- **Be clear and direct.** Use numbered steps when order or completeness matters. Be specific about format and constraints. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- **Long documents at the top, question at the end.** "Queries at the end can improve response quality by up to 30 percent in tests, especially with complex, multidocument inputs." Wrap each document in `<document>` tags with `<source>` and `<document_content>`. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) (DreamHost notes the 30% figure comes from Anthropic's 2024-era long-context tests: [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/))
- **Ground in quotes first.** For long documents (e.g., transcripts), ask Claude to pull out relevant quotes into `<quotes>` tags first, then answer from them. Example wording: *"Find quotes from the patient records … that are relevant to … Place these in <quotes> tags. Then, based on these quotes, list all information that would help…"* — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- **Positive framing for format.** Instead of *"Do not use markdown in your response"*, use *"Your response should be composed of smoothly flowing prose paragraphs."* Matching your own prompt's style (e.g., no markdown in the prompt) reduces markdown in the output. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices). DreamHost agrees that negative constraints ("Don't use words like 'delve'") work worse than *"Start directly with the core argument. Use concise, punchy language."* — [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/)
- **Action verbs for action.** *"Can you suggest some changes…"* makes Claude only suggest. *"Change this function…"* / *"Make these edits…"* makes it act. This applies equally to "draft and save this email" vs "could you suggest an email." — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- **Tone down shouting.** Opus 4.5/4.6 and later are "more responsive to the system prompt," so aggressive language causes over-triggering. Replace *"CRITICAL: You MUST use this tool when…"* with *"Use this tool when…"*. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices). DreamHost example: *"ALWAYS use exact numbers!"* becomes *"If verified data is available, use precise figures. If not, provide ranges and label them as estimates."* — [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/)
- **Verbosity.** Current models are "more concise and natural" and may skip summaries. To get a recap: *"After completing a task that involves tool use, provide a quick summary of the work you've done."* Opus 5 runs long by default, so prompt explicitly for conciseness. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- **Overthinking.** If Claude dithers: *"When you're deciding how to approach a problem, choose an approach and commit to it. Avoid revisiting decisions unless you encounter new information…"* — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- **Research tasks.** Give clear success criteria, ask Claude to verify across multiple sources, and for complex research: *"Search for this information in a structured way. As you gather data, develop several competing hypotheses. Track your confidence levels … Regularly self-critique your approach and plan…"* — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- **Confirm before irreversible or outward-facing actions.** Anthropic's sample prompt: *"Consider the reversibility and potential impact of your actions… for actions that are hard to reverse, affect shared systems, or could be destructive, ask the user before proceeding,"* and it lists "sending messages" as an action that warrants confirmation. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- **Financial records block.** Anthropic recommends a word-for-word block for agents handling customer records: *"Do not copy full account numbers, full card numbers or full government ID numbers into files, messages or notes unless the task needs them in full… Use the last four digits where a reference is enough. Never initiate, send or release a payment…"* — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- **Self-correction chain.** "Generate a draft → have Claude review it against criteria → have Claude refine based on the review." — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices); the blog's version is summarize → graded review → revise. — [Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering)
- **Technical notes (brief):**
  - Prefilled assistant responses are "no longer supported starting with Claude 4.6 models." This contradicts the Nov 2025 Claude blog, which still recommends prefilling (e.g., an opening brace for JSON), so treat that blog advice as outdated for current models. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) vs [Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering)
  - Adaptive thinking plus the `effort` parameter replaces `budget_tokens`. Claude 4.7+ returns a 400 error for `budget_tokens`. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
  - Default-to-action vs. conservative system-prompt blocks (`<default_to_action>`, `<do_not_act_before_instructions>`), parallel tool-call prompts, subagent-overuse prompts, and `<investigate_before_answering>` ("Never speculate about code you have not opened"). — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
  - Each model now has its own prompting page (e.g., Fable 5.2: effort calibration, finishing long tasks, progress updates; Fable 5.2 "might make its first tool call without saying what it's about to do," so ask for an opening line and regular updates). — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- **XML tags (sources disagree on how essential they are).** The docs still recommend tags like `<instructions>`, `<context>`, `<input>` for prompts that mix content types. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices). The Claude blog calls heavy XML "outdated or situational": "clear headings and whitespace often suffice." — [Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering). DreamHost rated structured prompts 9/10 for complex tasks and 5/10 for simple ones. — [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/)

### Inferences
- For a non-technical user, the XML advice reduces to "label the parts." For example: "TRANSCRIPT: … / WHAT I NEED: … / FORMAT: …". Plain headings capture most of the benefit.
- Anthropic's "confirm before sending messages" guidance fits Mike's workflow well. Asking Claude to "draft, don't send" for Gmail is consistent with official guidance.
- Putting the pasted transcript or email thread first and the request last is a free win for Otter/Gmail material.

### Gaps
- I did not open the individual per-model pages (Prompting Claude Fable 5.2, Opus 5.5, etc.). Model-specific quirks for whichever model Mike uses in the Claude app are only summarized from the overview table.
- Official consumer-app guidance (Projects, Styles, custom instructions/preferences, Memory) was not fetched. The exact current settings menu names are unverified, and sources disagree ("Instructions for Claude" vs "What personal preferences should Claude consider in responses?"). — [beginnersinai.org](https://beginnersinai.org/avoid-claude-sycophancy/)

---

## 3. What prompt patterns do people share for everyday non-technical work (email, meeting prep, transcripts, follow-ups, researching people, sales/insurance client work)?

### Takeaway
The patterns that work for client-facing field work are: (1) structured meeting-prep briefs that separate known facts from gaps and propose questions; (2) post-meeting "notes in → summary + action items + follow-up email out" prompts; (3) follow-up emails that include the original message and elapsed time; (4) asking Claude to say what information is missing instead of guessing; and (5) verifying any researched fact about a person before using it.

### Cited Findings

**Meeting / call prep**
- Anthropic's official sales-prep use case is conversational and iterative. Opening: *"I'm working on a healthcare deal - mid-market, around 180 employees, about $60K."* Then *"Can you pull similar … deals we've closed in the last year or two?"*, *"Create an artifact I can scan before my next call to feel the most prepared,"* and follow-ups like *"Based on the patterns from similar … deals, create 5-6 talking points I can use in my next call"* and *"Search the web to research their current positioning."* It recommends connecting email/Slack to "capture informal context that the CRM misses" and saving the workflow as a Skill for reuse. — [Claude Academy: Prepare for sales deals](https://academy.claude.com/use-cases/prepare-for-sales-deals)
- Prep framing that avoids fake insight: "organizing known facts, identifying gaps and developing useful questions. It should not create the impression that you know a prospect's needs from plausible assumptions." — [learn-prompting.fr: préparer un rendez-vous commercial](https://learn-prompting.fr/blog/preparer-rendez-vous-commercial-claude)
- When details are thin: *"If the company detail is too weak to support a personalized opener, say what information would make it usable."* — [folk.app: Best Claude prompts for sales](https://www.folk.app/articles/best-claude-prompts-for-sales)

**After the meeting: transcript/notes into actions**
- *"Here are my notes from the meeting with [prospect]. Produce: structured summary, action items with owner and deadline, confirmed pain points, buying signals, recommended next steps, and a ready-to-send follow-up email."* — [learn-prompting.fr: Claude pour les ventes](https://learn-prompting.fr/blog/claude-pour-ventes)
- Draft the follow-up *before* the call with blanks, then after the call in the same chat: *"Here is what we talked about. Fill in the follow-up email."* — [jamout.ai: prep for any sales call in 10 minutes](https://jamout.ai/blog/how-to-use-claude-to-prep-for-any-sales-call-in-10-minutes-5-steps-for-small-business-owners)
- For long transcripts, Anthropic's "extract quotes first, then answer" pattern (Section 2) reduces made-up details. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

**Email drafting / follow-up tracking**
- *"Draft a follow-up to this unanswered sales email. Original email: [Paste the email] Days since it was sent: [Number] New information I can share: [ ]"* — [folk.app](https://www.folk.app/articles/best-claude-prompts-for-sales)
- *"Write a follow-up email after this sales call. Assume the recipient may forward it to a colleague who wasn't there."* This makes the email self-contained. — [search result citing salesgear.io / folk guides](https://www.salesgear.io/blog/how-to-use-claude-for-sales/)
- Tone matching: paste 2-3 of your own sent emails as `<example>`s (few-shot, Section 1). — [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/); [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

**Researching people / clients**
- Verify before citing: "Claude can mix up businesses with similar names or pull old info. Click a source or two before you mention a fact on the call." — [jamout.ai](https://jamout.ai/blog/how-to-use-claude-to-prep-for-any-sales-call-in-10-minutes-5-steps-for-small-business-owners)
- Privacy caution: "Do not paste contracts, health details, financial records or anything someone told you in confidence into any AI tool unless you are sure that is allowed. Public business info is plenty for prep." — [jamout.ai](https://jamout.ai/blog/how-to-use-claude-to-prep-for-any-sales-call-in-10-minutes-5-steps-for-small-business-owners)
- Anthropic's research prompt (competing hypotheses, confidence levels, verify across sources) applies to people research too, e.g. when confirming you have the right "John Smith." — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

### Inferences (suggested templates for Mike, built from the cited patterns, not directly sourced)
- **Meeting prep:** "I'm meeting [Name] on [date] about [topic]. Check my People & Follow-Ups page, Otter, Gmail and Calendar for anything on them. Give me a one-page brief: what I know (with where it came from), what I promised last time, open gaps, and 5 questions to ask. If you're unsure it's the same person, say so. Don't guess."
- **After an Otter meeting:** "Using the Otter transcript of today's meeting with [Name]: first list the exact quotes about family, life events, and anything I promised. Then give a 5-line summary, action items with dates, and a draft follow-up email in my tone (examples below). Draft it; don't send. Then update their People & Follow-Ups page."
- **Follow-up sweep:** "Look through my People & Follow-Ups database and Gmail from the last 30 days. Who am I overdue to get back to? Table: name, what I owe them, last contact date, suggested one-line next step."
- **Email polish:** "Here's my draft to [Name], a [relationship]. Goal: [outcome]. Make it warmer and shorter, keep my voice, and tell me bluntly if anything could land wrong."
- The insurance-specific context (Knights of Columbus councils, members, families) should be stated once in a Project or custom instructions so it isn't retyped each time. This follows Anthropic's "explain context" principle; the product-feature mechanics are unverified (see Gaps).

### Gaps
- I found no sources specific to insurance or fraternal-benefit field agents. The sales patterns above come from B2B sales guides and are adapted by inference.
- I found no citable community prompts for Otter, Wispr Flow, or Notion-connector workflows specifically.
- Most sales-prompt sources are vendor blogs (folk, jamout, salesgear, learn-prompting.fr). None tested their prompts rigorously.

---

## 4. Common mistakes and how to fix them

### Takeaway
The most common mistakes are vague requests with no context, expecting Claude to read your mind, shouting rules in caps or "don't" lists, piling on every technique, stopping after the first draft, and trusting researched facts without checking. The fixes are more context, a clear goal and format, positive instructions, permission to say "I don't know," and iteration (draft → critique → revise).

### Cited Findings
- Anthropic's mistakes list: over-engineering ("Longer, more complex prompts are NOT always better"), ignoring the basics, assuming mind-reading, stacking every technique, skipping iteration ("The first prompt rarely works perfectly"), and relying on outdated methods (heavy XML or role prompting). — [Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering)
- Anthropic's troubleshooting map: generic responses → add specificity or ask for comprehensive output; off-topic → state the goal and why; inconsistent format → add examples; unreliable complex tasks → split into chained prompts; unwanted preambles → request a direct answer; fabrication → explicitly allow "I don't know"; suggestions instead of action → use direct action verbs. — [Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering)
- ALL-CAPS/"MUST"/"ALWAYS" emphasis: no longer helps and can cause over-triggering on 4.5+ models. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices); [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/)
- "Don't" lists: naming forbidden things can keep them active, so state the positive behavior instead. (DreamHost cites a Feb 2024 study on open models, not Claude, so the mechanism is not proven for Claude. Anthropic independently recommends positive framing.) — [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/); [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- Advice carried over from older models: prompts written to push older models harder ("If in doubt, use [tool]", "be thorough") now cause overuse and long runs. Remove them. — [Anthropic docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- Trusting the AI's agreement: memory and personalization can increase sycophancy. Ask for critique explicitly, or use a fresh chat. — [beginnersinai.org](https://beginnersinai.org/avoid-claude-sycophancy/)
- Unverified people/company facts: Claude can confuse similar names or surface old information. — [jamout.ai](https://jamout.ai/blog/how-to-use-claude-to-prep-for-any-sales-call-in-10-minutes-5-steps-for-small-business-owners)
- Debate on whether prompting still matters: one Substack argues "the magic prompt doesn't exist." The secondhand Mollick summary says tricks are fading in favor of clear goals, outputs, and tests. — [ruben.substack.com: Magic](https://ruben.substack.com/p/magic); [blockchain.news on Mollick](https://blockchain.news/ainews/ethan-mollick-says-prompting-tricks-fade-management-wins)

### Inferences
- For Mike, the most likely failure modes are one-line asks ("prep me for Tom"), which leave Claude guessing which Tom and what the meeting is for, and not pushing back on a first draft. The two fixes with the most leverage are "who / why / what done looks like" in one or two sentences, and one round of "what's weak about this? fix it."
- Standing context (his role, councils, preferred tone, "draft, don't send") belongs in persistent instructions or a Project rather than repeated in every chat. Mike's CLAUDE.md and Notion memory already do this for meeting prep.

### Gaps
- No quantitative 2026 study compares these fixes on current (Fable 5.x / Opus 5.5) models. The DreamHost ratings are a single blogger's 1-10 scores, and several of its cited figures come from older models (Sonnet 4.5, Opus 4, Claude 2.1/3).
- Reddit/Hacker News "mistakes" threads were not retrieved directly.
