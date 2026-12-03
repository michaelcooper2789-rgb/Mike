# Getting More Out of Claude in 2026: Features, Setup Choices and Habits (beyond individual prompts)

Research date: 2026-12-03. Audience lens: a non-technical field agent who uses Claude with Notion, Otter, Gmail, Google Drive/Calendar and Wispr Flow connectors. Official Anthropic help-center pages (support.claude.com) are preferred; third-party blogs are flagged as such. Menu names change often, so where sources disagree I note it.

## How are people using Projects, custom instructions / profile preferences, Styles, Memory, Skills, Artifacts, connectors/MCP, scheduled tasks, Cowork, Claude Code, Claude in Chrome, mobile/voice?

### Takeaway
By late 2026 the biggest improvements come from setup, not from prompts. That means memory (on by default, project-scoped and editable), Projects for repeated work, connectors that pull in email, calendar and meeting notes, Skills that save a repeatable process, and Cowork scheduled tasks that now run in the cloud even when the computer is off. Voice mode on mobile can use connectors (Gmail and Calendar) hands-free, which suits someone who drives between appointments.

### Cited Findings

**Memory and chat search (official, current)**
- Memory is on by default for Free, Pro, Max and Ultra on web, Desktop and Mobile. On Team and Enterprise plans, the owner controls it. — [Claude Help Center: chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- Settings path: **Settings > Your Claude** (older layout: Settings > Memory). The toggles are "Generate memory from chats", "Search and reference chats" and "Include sensitive topics in memory". — [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- To view or edit memory, go to Settings > Your Claude and click **Manage** next to "Your memory". Memories are listed as **Topics** that can each be read, edited or deleted, and edits apply to future chats. — [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- You can tell Claude in chat to remember, change or forget something, and the change takes effect from the next conversation. On Pro, Max and Ultra, Claude also reviews memory in the background: it merges duplicates and moves outdated lines under a "History" heading. Removed lines are kept for up to 30 days. — [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- **Each Project has its own memory.** Inside a project, Claude uses that project's memory plus your general account memory, but not other projects' memory. To isolate a project completely, turn off "Use account memory" on the project page. — [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- Sensitive topics (health, politics, religion) are not stored by default. Some data is never stored, including government ID numbers, financial account numbers, criminal history and immigration status. — [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- There are two ways to keep a chat out of memory:
  - **Incognito**: click the ghost icon. The chat is not saved to history or memory.
  - **Per-chat memory off**: in a new chat, open "+" and turn off Memory before the first message. The chat stays in history and stays searchable.
  — [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- Chat search ("search my past chats about X") is available on Pro, Max, Ultra, Team and Enterprise. It appears as a tool call and cites the original chats. — [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- Importing memories from other AI assistants, and exporting Claude memory, exists but is labeled experimental. — [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- **Cowork and memory:** memory is shared with Cowork only when Cowork runs in the cloud. Local Cowork sessions don't use memory. — [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- **OUTDATED WARNING:** some 2026-dated blogs still claim that Claude "does not have an automatic memory feature like ChatGPT" and that context is lost between chats. That contradicts the official help center and should be ignored. — [MindLock.io (outdated)](https://mindlock.io/blog/claude-ai-memory-features-2026-guide), contradicted by [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)

**Profile preferences, Project instructions and Styles (how they layer)**
- **Profile preferences** apply to every chat on all plans, including Free. The author gives the path as Settings → Profile → "What personal preferences should Claude consider in responses".
  - Another guide gives the path as Settings → General → "Instructions for Claude". Labels vary by app version. — [Docs.bswen guide](https://docs.bswen.com/blog/2026-02-12-stop-claude-agreeing)
- **Project instructions** apply only inside one Project.
- **Styles** control response format (concise, explanatory, formal, or a custom style built from your own writing samples) and can be switched mid-chat.
- Load order: profile, then project, then style.
- Free users can create up to 5 projects.
- Source for this group, except where noted: [JD Hodges, Feb 2026](https://www.jdhodges.com/blog/claude-ai-custom-instructions-a-real-example-that-actually-works/)
- Third-party advice:
  - Start with a single Project for your most repeated task. — [Buildwire guide](https://buildwire.ai/blog/claude-projects-setup/)
  - Keep instructions short and move details into reference files, because the latter part of very long instructions tends to be ignored. — [DEV Community, 2026](https://dev.to/epifive/12-claude-tips-and-hidden-features-most-people-miss-2026-1icl)

**Projects and caching (official)**
- Documents uploaded to a Project are cached, and reused cached content "count[s] less against your limits than new content". Caches expire after inactivity, so the first message after a long break counts the project content in full again. — [Claude Help Center: usage limit best practices (dated Oct 30, 2026)](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)
- Projects offer a RAG mode for larger knowledge bases. — [Claude Help Center](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)

**Skills**
- Anthropic documents a no-code "conversational" way to create a skill: describe your process in chat, and Claude writes the SKILL.md file and organizes your materials. — [Claude Help Center: create a skill through conversation](https://support.claude.com/en/articles/12599426-how-to-create-a-skill-with-claude-through-conversation); [Claude tutorial](https://claude.com/resources/tutorials/how-to-create-a-skill-with-claude-through-conversation)
- Skills are found under Settings → Capabilities → Skills, and a built-in "Create Skills" / Skill Creator walks you through making one. (Third-party sources; menu path not verified on official page.) — [Reliablesoft](https://www.reliablesoft.net/create-claude-skills/); [Gmelius](https://gmelius.com/blog/how-to-create-a-claude-skill)
- Power-user tip: first walk Claude through a process that already works, then ask it to save that process as a skill. Asking Claude to invent a skill from scratch means "asking Claude to imagine a process instead of capturing one that works." — [Learn Prompting newsletter](https://newsletter.learnprompting.org/p/how-to-teach-claude-new-skills)

**Connectors, including meeting-note tools**
- Otter.ai has a Claude connector listed in Claude's directory. It exposes transcripts, summaries and action items through a remote MCP server, and was reportedly listed around April 2026. — [Claude connector page: Otter.ai](https://claude.com/connectors/otter-ai); [Fellow.ai roundup of notetakers with Claude connectors](https://fellow.ai/blog/ai-meeting-notetaker-claude-connector/)
- There is no single official Otter → Claude → Notion workflow. Common patterns:
  - Ask Claude in a chat that has both the Otter and Notion connectors.
  - Run a scheduled Claude task that pulls a meeting's action items and adds them to an existing Notion task list.
  - Use Zapier ("summarize with Claude and create item in Notion").
  — [MindStudio](https://mindstudio.ai/blog/meeting-notes-to-task-list-automation); [Zapier template](https://zapier.com/templates/details/ab861f47baba117f9d2f565cdcbeec9bd01f525bf91662003bbc836740001839)
- Voice mode on mobile can use connected tools such as Gmail, Google Calendar and Slack, and asks permission before using one. Free plan voice gets Haiku and one connected tool. — [Claude Help Center: voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode)

**Scheduled tasks and Cowork (official, current)**
- To create a scheduled task:
  - In the "new Claude experience", describe the task and its frequency in any chat, answer Claude's questions, then click **Schedule**.
  - In Cowork, click **Scheduled** in the left sidebar (or go to claude.ai/scheduled-task), click **New task**, then choose "Create with Claude" or "Set up manually".
  — [Claude Help Center: Schedule recurring tasks in Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)
- Cadence options are hourly, daily, weekly, weekdays or manual, and any task can be run on demand. — [Claude Help Center](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)
- **Tasks now run remotely, even when the computer is asleep or the desktop app is closed.** The exception is a task tied to a local folder ("Require this computer"). Tasks created on a computer move to the cloud automatically on eligible plans. — [Claude Help Center](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)
  - **CONFLICT / OUTDATED:** older guidance says the app must stay open and the computer awake. This includes the "Getting started with Cowork" article and many blogs. — [Getting started with Cowork](https://support.claude.com/en/articles/13345190); [Claude Code desktop scheduled tasks docs (local tasks)](https://code.claude.com/docs/en/desktop-scheduled-tasks.md). Treat that as outdated for cloud Cowork tasks.
  - A GitHub bug report says Cowork scheduled tasks stopped firing after May 27, 2026 for one user. — [GitHub issue](https://github.com/anthropics/claude-code/issues/66976)
- Plans: scheduled tasks are on all paid plans (Pro, Max, Ultra, Team, Enterprise). Cowork on desktop is on all paid plans. Cowork on web and mobile is on Pro, Max, Ultra and Team (beta), plus Enterprise when an admin enables it. — [Claude Help Center](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)
- Scheduled tasks can use the same connectors, skills and plugins as regular Cowork. Each run is its own session. If a connector tool is set to "Always ask", the run may wait for approval or finish without that tool. — [Claude Help Center](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)
- Morning-brief recipe (third-party, June 2026):
  1. Open Cowork in the desktop app and connect Calendar first, then email and a notes folder.
  2. Set the task to run daily (for example 6:30am).
  3. Check the plan and output on the first run, then refine the prompt over a few days.
  — [Diogo P Pedro, June 26 2026](https://diogoppedro.com/articles/claude-cowork-morning-brief)
- Several guides say each scheduled run consumes your usage, and that the prompt should say "don't send anything on my behalf". — [Prompt Guy](https://promptguy.io/claude-cowork-scheduled-tasks/); [Diogo P Pedro](https://diogoppedro.com/articles/claude-cowork-morning-brief)
- Other example scheduled-task uses: [AI Blew My Mind: 6 ways](https://aiblewmymind.substack.com/p/claude-cowork-scheduled-tasks-6-ways); [Claude for Operators: 5 scheduled tasks](https://www.claudeforoperators.com/workflows/essential-scheduled-tasks/). There is also an open-source "command-center" morning-brief plugin for Cowork covering inbox, calendar and meeting notes. — [GitHub: command-center](https://github.com/tapankamdar/command-center)

**Mobile and voice**
- Voice mode basics:
  - Tap the sound-wave icon next to the mic.
  - Hands-free mode listens continuously; switch to push-to-talk in noisy places.
  - Interrupt Claude by simply talking.
  - Voice use counts toward normal usage limits.
  - Voice mode is not available in Cowork or Code, which offer only dictation.
  — [Claude Help Center: voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode); [Engadget how-to](https://www.engadget.com/2231293/how-to-use-claude-voice-mode/)
- Since July 2026, voice mode runs on Opus, Sonnet or Haiku, and many languages are supported on every plan. Older articles saying voice is English-only are outdated. — [Claude Help Center: voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode)
- Anthropic positions voice mode for "thinking through hard problems" out loud. — [Claude blog](https://claude.com/blog/think-through-hard-problems-in-voice-mode)

**Claude in Chrome**
- Claude in Chrome fills forms, extracts data, clicks and navigates websites. It is paid-only and needs closer supervision than ordinary search. (Thin, third-party coverage.) — [Engadget](https://www.engadget.com/2231293/how-to-use-claude-voice-mode/)

### Inferences
- For Mike, the highest-value setup is:
  - a short profile preference;
  - one Project per recurring job, such as "Council meeting prep" and "Client follow-ups";
  - memory left on and reviewed monthly;
  - a weekday Cowork scheduled task for a morning brief that pulls Google Calendar, Gmail and Otter/Wispr notes;
  - voice mode in the car for hands-free email and calendar questions.
- Because cloud scheduled tasks run without the laptop open, a morning brief at 6:30am is now practical for a field agent who isn't at a desk. This assumes his plan supports it.
- Local Cowork sessions don't use memory, so anything Mike needs Claude to "know" in a scheduled brief should live in the task prompt, a Project file or Notion, not only in chat memory.
- His existing CLAUDE.md/Notion "Meeting prep" rules are effectively a hand-built Skill. Converting them into a formal Skill via the conversational creator would make them reusable in Chat, Cowork and scheduled tasks alike.

### Gaps
- No official page found on Claude in Chrome's 2026 feature set or plans. Coverage is thin and third-party.
- No official page documents a Wispr Flow connector. Its capabilities were not researched here.
- Whether scheduled runs send a push notification when finished is not stated on the official page.
- Exact current Settings path for Skills and Styles on the 2026 "new Claude experience" was not verified on an official page.
- r/ClaudeAI, Hacker News and X threads did not surface in searches. Community sentiment is represented through blogs instead.

## What do people put in their "about me" / custom instructions / CLAUDE.md files that improves results? Example templates.

### Takeaway
The instructions that work are short (under about 500 words), specific and about behavior. They cover who you are and what you do, telling Claude to research before advising, to say when it is unsure, to challenge your reasoning instead of validating it, to be concise, and to use tools proactively. Task-specific detail goes into Projects or files, and the set gets pruned monthly.

### Cited Findings
- Example profile preferences lines (quoted, Feb 2026), following a short professional-context paragraph:
  - "Research FIRST, then advise. Always web-search before giving product-specific advice, pricing, or recommendations."
  - "If you're not confident in something, say so rather than fabricating."
  - "Challenge my reasoning instead of validating it."
  - "Be concise. Don't explain basics I already know."
  - "Use your tools (web search, code execution) proactively when they'd improve accuracy or save time."
  — [JD Hodges](https://www.jdhodges.com/blog/claude-ai-custom-instructions-a-real-example-that-actually-works/)
- Add a line like "These instructions last updated: [month year]" so Claude can judge whether its knowledge is current. — [JD Hodges](https://www.jdhodges.com/blog/claude-ai-custom-instructions-a-real-example-that-actually-works/)
- Keep the total under about 500 words, because it loads into every conversation. Apply a "cut test" to each line: if removing it wouldn't change responses, delete it. Review monthly. — [JD Hodges](https://www.jdhodges.com/blog/claude-ai-custom-instructions-a-real-example-that-actually-works/)
- Another guide recommends 500–1,000 characters for project instructions. — [DEV Community](https://dev.to/epifive/12-claude-tips-and-hidden-features-most-people-miss-2026-1icl)
- Anti-sycophancy lines used in CLAUDE.md or profile:
  - "If my approach has a flaw, say so before proceeding."
  - "Be neither rude nor polite. Be matter-of-fact, straightforward, and clear."
  - "Be concise. Avoid long-winded explanations."
  - "I am sometimes wrong. Challenge my assumptions."
  — [Docs.bswen](https://docs.bswen.com/blog/2026-02-12-stop-claude-agreeing)
- Anthropic's Claude Code docs: "the more specific and concise your instructions, the more consistently Claude follows them". Periodically remove outdated or conflicting instructions. — [Claude Code Docs: memory / CLAUDE.md](https://code.claude.com/docs/en/memory)
- Cross-project context habits:
  - Keep a portable "memory document" that you re-upload to each relevant Project.
  - Ask Claude at the end of important chats to summarize what should be remembered.
  — [Technomipro](https://www.technomipro.com/how-to-give-claude-persistent-memory-across-projects/); [MindLock.io](https://mindlock.io/blog/claude-ai-memory-features-2026-guide)
  - Built-in memory now covers much of this. See the first section.

### Inferences
- A template adapted for Mike (illustrative, built from the cited patterns, not taken from a single source):
  - **Who I am:** "I'm a Knights of Columbus field agent in Queens serving ~18 councils. I sell life insurance, annuities and long-term-care to members and their families."
  - **Tools:** "My notes live in Notion (People & Follow-Ups database), meetings are recorded in Otter/Wispr Flow, email is Gmail (work mail forwarded), calendar is Google Calendar."
  - **Rules:** "Check my connectors before asking me for info. Be concise: bullets, under 200 words unless I ask. Tell me when you're unsure. Point out problems with my plan instead of agreeing. Never send email or change calendar without my OK."
  - **Updated:** "[month year]."
- Personal or client facts such as family details and promises are better kept in Notion, the source of truth, plus Claude memory. They should not be crammed into profile preferences.

### Gaps
- No primary-source collection of insurance or sales-agent-specific "about me" templates was found.
- No official Anthropic recommended template for profile preferences was found.

## Habits: starting fresh chats vs long chats, managing usage limits/tokens, having Claude write reusable skills or checklists, morning briefs, recurring tasks, after-meeting note capture.

### Takeaway
The habits Anthropic and power users recommend:
- one topic per chat;
- when a chat gets long, ask for a summary and paste it into a new chat;
- batch related questions into one message;
- keep reused documents in Projects, which are cached and cheaper;
- watch Settings > Usage;
- turn any process you repeat into a skill or scheduled task, such as a morning brief or post-meeting follow-up.

### Cited Findings
- Anthropic tips (page dated Oct 30, 2026):
  - Plan before you start and combine related questions.
  - Be specific to avoid clarifying back-and-forth.
  - Batch similar requests in one message.
  - Review messages before sending.
  - Refer back ("as mentioned earlier") instead of repeating.
  - Ask Claude to search past chats instead of re-pasting context.
  — [Claude Help Center: usage limit best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)
- Usage factors Anthropic lists:
  - message length
  - attachment size
  - conversation length
  - tool use (Research, web search)
  - model choice and effort level
  - artifact creation
  - multi-step tasks
  — [Claude Help Center](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)
- Usage limits govern total use across chats, while length limits cap a single conversation. When a chat hits its length limit, start a new one. Older guidance: "Start new conversations for each topic" and "Ask Claude to summarize key points that you can paste into a new chat." — [Anthropic support: understanding usage and length limits](https://support.anthropic.com/en/articles/11647753-understanding-usage-and-length-limits)
- **Settings > Usage** shows progress bars for the five-hour session limit and the weekly limit. Ultra accounts don't see a five-hour limit. Paid plans can enable usage credits. — [Claude Help Center](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)
- Third-party habit: copy the summary, open a new chat and paste it as message one. Pasted text stays in context for the whole session, so pointing Claude at stored files can be cheaper than pasting. — [ContextBolt](https://contextbolt.com/blog/claude-usage-limits/); [AI Genius Lab](https://aigeniuslab.substack.com/p/never-hit-your-claude-limit-again)
- Morning brief prompt pattern (paraphrased):
  - under 200 words;
  - today's meetings with anything to prepare;
  - only emails needing a reply today, one line each;
  - top three priorities from notes or tasks;
  - readable in about 60 seconds;
  - "Show me the brief — don't send anything on my behalf."
  — [Diogo P Pedro](https://diogoppedro.com/articles/claude-cowork-morning-brief)
- Another daily-brief write-up claims it saves about an hour a day (self-reported). — [Jaindl Substack](https://jaindl-substack-com.translate.goog/p/claude-cowork-daily-briefing-that?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc); [Petr Vojáček](https://petrvojacek.cz/en/blog/claude-cowork-daily-briefing/)
- After-meeting capture patterns:
  - Otter's connector gives Claude transcripts, summaries and action items. — [Claude connector: Otter.ai](https://claude.com/connectors/otter-ai)
  - Scheduled Claude tasks can convert action items into Notion tasks. — [MindStudio](https://mindstudio.ai/blog/meeting-notes-to-task-list-automation)
- Skills habit: do the task once well with Claude, then say "turn what we just did into a skill". — [Claude Help Center](https://support.claude.com/en/articles/12599426-how-to-create-a-skill-with-claude-through-conversation); [Learn Prompting](https://newsletter.learnprompting.org/p/how-to-teach-claude-new-skills)

### Inferences
- For Mike, a weekday morning brief could cover:
  - today's council meetings and appointments from Calendar;
  - for each person, a quick Notion People & Follow-Ups lookup plus the last Otter conversation;
  - emails needing a reply;
  - open promises or follow-ups due.
  It should be one scheduled task with "don't send anything".
- A post-meeting habit: right after a meeting, open Claude (voice on mobile works), say "pull my last Otter/Wispr meeting with [name] and update their People & Follow-Ups page with family details, life events, and promises; list my follow-ups". Saved as a skill, this becomes one phrase.
- Token-saving for Mike:
  - Prefer one focused chat per client or meeting.
  - Ask Claude to read summaries before full transcripts, which his CLAUDE.md already does.
  - Avoid re-pasting long emails when the connector can fetch them.

### Gaps
- No official figures for how much a scheduled task or a connector-heavy search consumes from usage limits.
- No primary community data (Reddit threads) surfaced. Habit claims rely on blogs and Anthropic guidance.

## What complaints do users have and the workarounds (usage limits, forgetting context, overly long answers, sycophancy) and how they fix them.

### Takeaway
The recurring complaints are:
- hitting five-hour and weekly limits;
- Claude "forgetting" between chats;
- answers that are too long;
- excessive agreement (sycophancy);
- scheduled tasks not firing.

The fixes are mostly configuration: Projects and caching plus the new-chat habit for limits, memory and chat search for forgetting, profile or Style rules for length, explicit "challenge me" rules for sycophancy, and checking the Scheduled page and connector permissions for missed runs.

### Cited Findings
- **Usage limits:**
  - Projects caching, batching, new chats and the Usage page are the official tips. — [Claude Help Center](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)
  - Blogs conflict with each other and with Anthropic on plan prices and message counts, so check current plan pages. — [ContextBolt](https://contextbolt.com/blog/claude-usage-limits/); [HundredTabs](https://hundredtabs.com/blog/claude-rate-limits-explained-2026)
- **Forgetting context:**
  - Memory, project memory and "search and reference chats" are the official fixes.
  - You can explicitly tell Claude to remember or forget items.
  - Use "Use account memory" to keep projects separate.
  — [Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
  - Some Team/Enterprise organizations remain on a legacy memory that summarizes every 24 hours. — same source.
  - Until September 9, 2026, users could export "legacy memory" if Claude seemed to forget after a migration (now past). — [Claude Help Center search snippet](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)
- **Overly long answers:**
  - Put "Be concise. Don't explain basics I already know" in profile preferences. — [JD Hodges](https://www.jdhodges.com/blog/claude-ai-custom-instructions-a-real-example-that-actually-works/)
  - Use a concise Style. — same source.
  - One guide finds that phrasing it in the third person ("Claude will give concise responses to this user") works better than simply asking. It also cautions that brevity prompts help but don't fully fix it. — [LessWrong: Can LLM chat be less prolix](https://www.lesswrong.com/posts/jjZrG25HKzJigmwZG/can-llm-chat-be-less-prolix)
  - Give a word limit in recurring prompts, for example "under 200 words". — [Diogo P Pedro](https://diogoppedro.com/articles/claude-cowork-morning-brief)
- **Sycophancy:**
  - Standing instructions like "Challenge my reasoning instead of validating it" and "If my approach has a flaw, say so before proceeding". — [JD Hodges](https://www.jdhodges.com/blog/claude-ai-custom-instructions-a-real-example-that-actually-works/); [Docs.bswen](https://docs.bswen.com/blog/2026-02-12-stop-claude-agreeing)
  - Test the setup with a deliberately flawed argument. — [Beginners in AI](https://beginnersinai.org/avoid-claude-sycophancy/)
  - An Anthropic research figure, quoted by a secondary blog, says sycophancy was 18% in conversations where people push back versus 9% without. This was not verified on Anthropic's page. — [Anthropic research: personal guidance](https://www.anthropic.com/research/claude-personal-guidance)
- **Scheduled tasks not running:**
  - A bug report from May 2026 says tasks stopped and a relaunch didn't catch up. — [GitHub issue #66976](https://github.com/anthropics/claude-code/issues/66976)
  - Tools set to "Always ask" can stall a scheduled run. — [Claude Help Center](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)
- **Voice issues:**
  - Use push-to-talk in noise.
  - If Claude stops responding, check usage limits, then exit and re-enter voice mode.
  — [Claude Help Center: voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode)
- **Attachments and connectors:** Anthropic notes that attachment size affects usage. — [Claude Help Center](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)

### Inferences
- For a scheduled morning brief, Mike should set the connectors it uses (Gmail, Calendar, Notion, Otter) to allow read actions without "Always ask". Otherwise the 6:30am run may stall waiting for approval. Write actions such as sending or deleting should stay on ask.
- His existing CLAUDE.md rule "keep searches lean" fits the official usage advice. Reading summaries before transcripts and avoiding full-transcript pulls unless needed are the biggest connector-related savers.

### Gaps
- No verified, current official numbers for Pro or Max message allowances. Anthropic doesn't publish fixed counts, and blogs conflict.
- No authoritative source on whether Anthropic changed model behavior in 2026 to reduce sycophancy. One blog claim was unverified and omitted.
- Reddit, Hacker News and X complaint threads were not surfaced by search, so the relative frequency of complaints is unquantified.
