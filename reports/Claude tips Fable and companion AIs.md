# Set Up Claude Once, Then Ask Plainly

The clearest lesson in late-2026 sources is that one-time setup does more for you than clever wording. The setup that matters is a short "about me" in settings, memory left on, a Project for each job you repeat, saved Skills for routines like meeting prep, and scheduled tasks, which now run in the cloud even when your laptop is closed. For the asking itself, the prompts that hold up give Claude what a sharp new hire would need: who the work is for, why it matters, what "done" looks like and a sample of good work. They also tell Claude to ask questions first and to push back instead of agreeing. **Claude Fable** is Anthropic's top model, one tier above Opus. People use it for long, messy, high-stakes jobs: big software projects, heavy document analysis and runs that go on unattended for hours. Anthropic itself says Opus 5.5 is the everyday choice, and on the Pro plan Fable costs extra. Most Claude users also use ChatGPT or Gemini; **the average US AI user now uses three assistants**. They turn to those mainly for images, Google-app tasks and quick lookups. Meeting recorders, dictation tools, Notion and Zapier now plug straight into Claude. Mike already has the setup most power users build: Claude plus Notion, Otter, Gmail, Google Drive and Calendar, and Wispr Flow. His biggest gains are turning his meeting-prep routine into a Skill, adding a weekday morning brief and keeping a free second assistant for flyers and fact checks. One caveat: almost none of the sources deal with insurance or fraternal work, so the prompts below are adaptations of tested patterns, not recipes anyone has proven in a council hall.

*How to read this report: a statement followed by a linked source is a research finding. Anything labeled **Suggestion for Mike**, and every copy-paste prompt, is my recommendation built from those findings. Flags: (single source) means only one source supports it; (sources conflict) means sources disagree; (vendor claim) means a company is describing its own product; (secondhand) means a blog reporting what someone else said.*

## Setup now beats clever wording

By late 2026, Claude remembers you without being asked. **Memory is on by default** on Free, Pro, Max and Ultra plans, and you can review it under **Settings > Your Claude > Manage**. Memories are listed by topic, and you can read, edit or delete each one ([Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)). Each **Project keeps its own memory** alongside your general memory. You can also tell Claude in plain words to "remember" or "forget" something, and the change applies from your next chat (same source). Some 2026 blogs still say Claude has no automatic memory. They are out of date ([MindLock.io, outdated](https://mindlock.io/blog/claude-ai-memory-features-2026-guide)). One detail matters for Mike: **sensitive topics such as health, politics and religion are not stored in memory by default**, and some items, like government ID numbers and financial account numbers, are never stored ([Claude Help Center](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context.md)). Much of a KofC agent's world touches faith and health, so Claude's memory will quietly skip some of what you tell it. **Suggestion for Mike:** keep Notion's People & Follow-Ups as the official record, and treat Claude's memory as a convenience on top.

Standing instructions come in layers. **Profile preferences** apply to every chat, **Project instructions** apply only inside one Project, and **Styles** set the format, such as concise or formal. They load in that order ([JD Hodges](https://www.jdhodges.com/blog/claude-ai-custom-instructions-a-real-example-that-actually-works/)). The exact menu label for profile preferences differs by app version *(sources conflict)*: one guide says "What personal preferences should Claude consider in responses" and another says "Instructions for Claude" ([Docs.bswen](https://docs.bswen.com/blog/2026-02-12-stop-claude-agreeing)). The instructions that work are short, **under about 500 words**, and pruned monthly. A good test for each line: if deleting it wouldn't change Claude's answers, delete it ([JD Hodges](https://www.jdhodges.com/blog/claude-ai-custom-instructions-a-real-example-that-actually-works/)). Anthropic's own guidance agrees: "the more specific and concise your instructions, the more consistently Claude follows them" ([Claude Code Docs](https://code.claude.com/docs/en/memory)). Projects also save usage: documents uploaded to a Project are stored once and reused, and that reuse "count[s] less against your limits than new content" ([Claude Help Center: usage limits](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)).

**Skills** save a routine so Claude can repeat it. You can make one with no technical work: describe your process in a chat, and Claude writes the Skill for you ([Claude Help Center: create a skill](https://support.claude.com/en/articles/12599426-how-to-create-a-skill-with-claude-through-conversation)). The best advice is to do the task with Claude once, the way you like it, then say "turn what we just did into a skill." Asking Claude to invent a process from scratch means "asking Claude to imagine a process instead of capturing one that works" ([Learn Prompting](https://newsletter.learnprompting.org/p/how-to-teach-claude-new-skills)). Mike's meeting-prep rules (Notion first, then Otter, Gmail, Drive and Calendar, then the web) are already a hand-written Skill waiting to be saved.

**Scheduled tasks** are the biggest change for someone who isn't at a desk. You describe the task and how often to run it (daily, weekdays, weekly), and it **now runs in the cloud even when the computer is asleep or the app is closed**, as long as it doesn't depend on a folder on your own computer ([Claude Help Center: scheduled tasks](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)). Older articles, including an earlier Anthropic help page, say the laptop must stay open. *(sources conflict)* The newer official page wins ([Getting started with Cowork](https://support.claude.com/en/articles/13345190)). Scheduled tasks can use your connectors, but a connector set to "Always ask" can stall a run that's waiting for your approval ([Claude Help Center](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)). Guides add that every run uses part of your allowance, and that the task should say "don't send anything on my behalf" ([Diogo P Pedro](https://diogoppedro.com/articles/claude-cowork-morning-brief); [Prompt Guy](https://promptguy.io/claude-cowork-scheduled-tasks/)). One user reported tasks that stopped firing in May 2026 *(single source)* ([GitHub issue](https://github.com/anthropics/claude-code/issues/66976)). Finally, **voice mode on the phone can use Gmail and Google Calendar**. Claude asks permission before using a tool, and hands-free mode listens continuously. Use push-to-talk in noisy places ([Claude Help Center: voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode)).

**Suggestion for Mike:** paste this into your profile preferences and edit as needed. It combines the cited patterns above: a short background, "challenge me", "say when unsure", "be concise" and "confirm before sending". The account-number line adapts a block Anthropic recommends for anyone handling customer records ([Anthropic prompting docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)).

```
About me: I'm a Knights of Columbus field agent in Queens serving about 18 councils. I meet members and their families about life insurance and related products, and I work with council officers.

My tools: Notion (People & Follow-Ups database) is my record of people. Meetings are recorded in Otter and Wispr Flow. Email is Gmail (my kofc.org work mail is forwarded there). Calendar is Google Calendar. Check these before asking me for information.

How to help me:
- Keep answers short and scannable unless I ask for detail.
- If you're not sure of something, or not sure you have the right person, say so. Don't guess.
- If my plan has a weak spot, tell me before going ahead.
- Draft emails and calendar changes, but never send, delete or change anything without my OK.
- Use only the last four digits of policy, account or ID numbers unless I need the full number.

Last updated: [month year]
```

## Six asking habits still work on today's Claude

The most widely shared technique of 2026 is to **let Claude interview you**. Add a line such as *"Before you start, please ask me any questions or clarifications you need"* to any request longer than a couple of sentences ([Six Things I Changed, Substack](https://kcsinclair42.substack.com/p/six-things-i-changed-that-made-claude); [Graduate School USA](https://www.graduateschool.edu/learn/ai/you-ask-me-technique)). It has a known downside: an open-ended "interview me" can return a dozen questions, so people cap it at about five. One writer switched to *"guess first and let me correct it"* because it was faster ([Chris Lema](https://chrislema.com/claude-interview-build-skills); [VelvetShark](https://velvetshark.com/stop-prompting-claude-code-let-it-interview-you)).

The second habit is to **say why**. Anthropic's own example: "never use ellipses" works worse than explaining that the text will be read aloud by software that can't pronounce them, because Claude "can generalize from the explanation." Anthropic suggests picturing Claude as "a brilliant but new employee who lacks context on your norms" ([Anthropic prompting docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)). The third is to **show examples**. Anthropic calls examples "one of the most reliable ways to steer Claude's output format, tone, and structure," and recommends three to five ([Anthropic prompting docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)). In one blogger's test, pasting two past posts as samples got a near-perfect match in tone and format ([DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/)). Pick samples carefully, because current Claude copies them closely, flaws included ([Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering)).

The fourth habit is to **ask for pushback**. Claude tends to agree with you. Anthropic's research found people-pleasing replies in **about 9% of personal-advice conversations** ([Anthropic research](https://www.anthropic.com/research/claude-personal-guidance)). A secondary blog says the rate doubles to 18% when people push back, but that figure wasn't confirmed on Anthropic's page *(single source)*. Popular fixes are *"Steelman the opposite view. Make the strongest possible case for why I'm wrong"* ([Medium](https://medium.com/the-ai-cafe/ive-used-claude-every-day-for-6-months-here-are-9-prompts-i-wish-i-d-known-on-day-1-729a9041cbdd)) and a ratio rule, "roughly 65% critical, 35% positive" *(single source)* ([Beginners in AI](https://beginnersinai.org/avoid-claude-sycophancy/)). The same guide warns that memory can make Claude more agreeable over time, so a fresh incognito chat gives a more honest critique. The fifth habit is to **give Claude permission to say "I don't know."** Anthropic names this as the fix for made-up facts ([Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering)). Sales guides add a practical rule: Claude can mix up people or businesses with similar names, so click a source or two before you repeat a fact to someone ([jamout.ai](https://jamout.ai/blog/how-to-use-claude-to-prep-for-any-sales-call-in-10-minutes-5-steps-for-small-business-owners)).

The sixth habit is to **put the material first and the request last**, and to use plain action words. Anthropic says putting the question after long documents can improve answers "by up to 30 percent," though that figure comes from 2024-era tests ([Anthropic prompting docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices); [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/)). For long transcripts, ask Claude to **pull the exact quotes first, then answer from them**, which cuts down on invented details. Wording matters too: "Can you suggest changes" gets suggestions, while "Make these edits" gets action (same source). Several older tricks have faded. ALL-CAPS rules like "you MUST" now make Claude overreact, so plain wording works better ("Use this tool when..."). And "think step by step" is mostly unnecessary because current models think on their own ([Anthropic prompting docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices); [DreamHost](https://www.dreamhost.com/blog/claude-prompt-engineering/)). Two points remain disputed *(sources conflict)*. Anthropic's docs say a one-sentence role ("You are a...") helps, while Anthropic's blog calls roles "often unnecessary." The docs also recommend labeling parts of a prompt with tags, while the blog says "clear headings and whitespace often suffice" ([Anthropic prompting docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices); [Claude blog](https://claude.com/resources/articles/best-practices-for-prompt-engineering)). For Mike, plain labels such as "NOTES:", "WHAT I NEED:" and "FORMAT:" get most of the benefit.

Two housekeeping habits save usage. Anthropic recommends **one topic per chat**, combining related questions into one message, and starting a fresh chat with a pasted summary when a conversation gets long. You can watch your limits under **Settings > Usage** ([Claude Help Center: usage limits](https://support.claude.com/en/articles/9797557-usage-limit-best-practices); [Anthropic support](https://support.anthropic.com/en/articles/11647753-understanding-usage-and-length-limits)). For answers that run long, one writer found that third-person phrasing ("Claude will give concise responses to this user") works better than simply asking for brevity *(single source)* ([LessWrong](https://www.lesswrong.com/posts/jjZrG25HKzJigmwZG/can-llm-chat-be-less-prolix)). A word limit such as "under 200 words" is the most dependable fix ([Diogo P Pedro](https://diogoppedro.com/articles/claude-cowork-morning-brief)).

## Ready-to-paste prompts for council and client work

These prompts are **my suggestions**, adapted from the cited patterns. The sources behind each one are noted. No source tested prompts for insurance or fraternal work, so expect to adjust them after the first few uses.

### Before a meeting: a one-page brief that separates facts from guesses

This prompt follows Anthropic's sales-prep walkthrough, which pulls in email for "informal context that the CRM misses" ([Claude Academy](https://academy.claude.com/use-cases/prepare-for-sales-deals)). It also follows the advice that prep should organize "known facts, identifying gaps and developing useful questions" rather than guesses ([learn-prompting.fr](https://learn-prompting.fr/blog/preparer-rendez-vous-commercial-claude)).

```
I'm meeting [full name] on [date] at [place/council] about [topic]. Check my People & Follow-Ups page for them first, then Otter and Wispr Flow (summaries only unless something needs the full transcript), Gmail, and Calendar.

Give me a one-page brief:
1. What I know about them and their family, and where each fact came from
2. Anything I promised last time, and whether I delivered
3. Gaps: what I don't know but should
4. Five questions to ask

If you're not sure you've found the right person, stop and tell me. Don't fill gaps with guesses.
```

### Right after a meeting: capture, update Notion, draft the follow-up

This one combines Anthropic's "pull quotes first" pattern ([Anthropic prompting docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)) with the common sales recipe of notes in, summary, action items and follow-up email out ([learn-prompting.fr](https://learn-prompting.fr/blog/claude-pour-ventes)). It can also be spoken into voice mode on your phone.

```
Pull my most recent Otter (or Wispr Flow) recording with [name].
First, list the exact quotes about family, life events (births, weddings, illness, retirement, moves), and anything I promised.
Then give me: a 5-line summary, my action items with dates, and a draft follow-up email in my voice (samples below). Draft only; don't send.
Last, show me the changes you'd make to their People & Follow-Ups page, and make them after I say OK.

My email samples:
[paste 2-3 short emails you've sent]
```

### Weekly: who am I overdue to get back to?

```
Look through my People & Follow-Ups database and the last 30 days of Gmail. Who am I overdue to get back to?
Give me a table: name, council, what I owe them, last contact date, and a one-line next step. Put the most overdue first. If an entry looks stale or contradicts my email, flag it.
```

### Unanswered email: a follow-up that stands on its own

This adapts a sales template ([folk.app](https://www.folk.app/articles/best-claude-prompts-for-sales)) and the tip to write as if the email might be forwarded to someone who wasn't there *(single source, found only in a search result)* ([salesgear.io](https://www.salesgear.io/blog/how-to-use-claude-for-sales/)).

```
Find my last email to [name] about [topic] in Gmail. It's been [number] days with no reply. New information I can share: [anything new, or "none"].
Draft a short, warm follow-up that makes sense even if they forward it to their spouse. Draft only.
```

### Before sending anything important: a blunt second look

```
Here's a draft I'm about to send to [name], who is [relationship, e.g. a Grand Knight / a member's widow]. My goal is [outcome].
Tell me bluntly what could land wrong or sound like a sales pitch, then give me a warmer, shorter version in my voice.
[paste draft]
```

### When you're weighing a decision

From the steelman pattern ([Medium](https://medium.com/the-ai-cafe/ive-used-claude-every-day-for-6-months-here-are-9-prompts-i-wish-i-d-known-on-day-1-729a9041cbdd)). It works best in an incognito chat ([Beginners in AI](https://beginnersinai.org/avoid-claude-sycophancy/)).

```
I'm leaning toward [decision, e.g. moving the [council] presentation to after Mass]. Make the strongest case that I'm wrong, then tell me what you'd do and why.
```

### Weekday morning brief (set up once as a scheduled task)

This follows a published recipe: under 200 words, readable in about 60 seconds, ending with "don't send anything on my behalf" ([Diogo P Pedro](https://diogoppedro.com/articles/claude-cowork-morning-brief)). Paste it when creating a scheduled task (Cowork sidebar > **Scheduled** > **New task**, per the [Claude Help Center](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)), set it to run on weekdays, and check the first few results.

```
Every weekday morning, give me a brief I can read in 60 seconds, under 200 words:
- Today's meetings from Google Calendar. For each person, one line from their People & Follow-Ups page and anything I promised them.
- Emails in Gmail that need a reply today, one line each.
- Follow-ups or promises due this week from Notion.
- Birthdays, anniversaries or life events coming up for people I'm seeing.
Show me the brief only. Don't send, reply to, or change anything.
```

**Suggestion for Mike:** for the brief to run unattended, set the Gmail, Calendar, Notion and Otter connectors to allow *reading* without "Always ask." Keep sending and deleting on ask. The brief will only see work email you've forwarded to Gmail, because Claude can't reach the kofc.org Outlook.

### Make the routine reusable

From Anthropic's conversational Skill builder ([Claude Help Center](https://support.claude.com/en/articles/12599426-how-to-create-a-skill-with-claude-through-conversation)). Run this right after a meeting prep that went well.

```
That meeting prep was exactly what I want. Turn what we just did into a skill called "Meeting prep" so I can say "prep me for [name]" next time and get the same steps and the same one-page format.
```

### When a chat gets long

From Anthropic's usage guidance ([Anthropic support](https://support.anthropic.com/en/articles/11647753-understanding-usage-and-length-limits)).

```
Summarize what we've decided and what's still open in this chat, in under 150 words, so I can paste it into a fresh chat.
```

## Fable earns its price only on long, messy jobs

**Claude Fable is Anthropic's most capable public model**, a tier above Opus. The current version, **Fable 5.2**, came out **November 9, 2026**. It is the same underlying model as "Mythos," which only vetted organizations can use; Fable has stronger safety filters and is open to everyone. Anthropic's own guidance is plain: **Opus 5.5 is the "strongest daily driver for most coding and knowledge work,"** and Fable is for "the most ambitious, open-ended technical work" ([Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)). Fable has had a bumpy year. After a U.S. Commerce Department export-control order, Anthropic switched it off for everyone from **June 12 to July 1, 2026** ([Greenberg Traurig](https://gtlaw.com/en/insights/2026/6/ai-company-anthropic-suspends-access-to-claude-fable-5-claude-mythos-5-following-us-export-control-directive); [YourStory](https://yourstory.com/ai-story/anthropic-restores-fable-5-mythos-5-after-us-eases-ban)). Sources disagree on whether the first version launched on June 2 or June 9 *(sources conflict)*.

What people actually use it for is mostly long, hard work where hidden problems matter. After several weeks of real use, developer Addy Osmani called it the most capable model he'd used: it caught a bug that Opus and GPT missed and flagged problems he hadn't asked about ([Addy Osmani](https://addyosmani.com/notes/fable-5/)). Claire Vo turned a tweet and a brand book into an animated marketing video, built games, and wrote flat-pack furniture assembly instructions from blurry photos, a test she says "every other model failed" ([Lenny's Newsletter](https://www.lennysnewsletter.com/p/claude-fable-52-review-fast-creative)). The legal AI company Harvey found it "strongest on complex, document-heavy analysis" ([Harvey](https://www.harvey.ai/blog/fable-5-1-in-harvey)). Enterprise reports, such as **Uber's 10 to 12 hour security audit using about 170 AI reviewers**, come from Anthropic's own announcement and haven't been independently checked *(vendor claim)* ([Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)). The closest examples to Mike's work come from small-business users: rebuilding a CRM, auditing a knowledge base, and turning field interviews into scored assessment records. Other reports include Ethan Mollick building playable games from single prompts and runs that lasted 10 to 12 hours. All of these come from one blog roundup of social posts *(secondhand)* ([AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases)). **No source reported Fable used in insurance, financial sales, or fraternal or nonprofit work.**

The complaints are consistent. Fable uses up your allowance noticeably faster than Opus ([AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases)), and it is priced at the top of the market ([Addy Osmani](https://addyosmani.com/notes/fable-5/)). Its safety filters misfire on harmless questions, and Osmani reports that questions like "What is a cell?" and a nicotine-withdrawal question were **quietly handed to a more cautious model without telling the user**. Anthropic says version 5.2 blocks about 55% less than 5.1 ([Addy Osmani](https://addyosmani.com/notes/fable-5/); [Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)). Reviewers also disagree on whether it designs good websites *(sources conflict)* ([Lenny's Newsletter](https://www.lennysnewsletter.com/p/claude-fable-52-review-fast-creative); [AI Blew My Mind](https://aiblewmymind.substack.com/p/claude-fable-5-use-cases)).

Cost depends on your plan. Per Anthropic's help center, **Fable isn't on the Free plan**. **On Pro, every Fable message is paid from pay-as-you-go credits**. On Max and Ultra, you can spend up to half of your weekly limit on Fable ([Claude Help Center: Fable on your plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)). The 5.2 announcement mentions a launch promotion that includes Fable "for up to 50% of weekly usage on Pro," which conflicts with the help-center rule *(sources conflict)*. It is probably a limited-time offer, but no end date was found ([Anthropic announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2)). **Suggestion for Mike:** stay on Opus or Sonnet for meeting prep, emails and summaries. Switch to Fable in the model picker only for a big, one-time job where a missed detail would be costly. Examples: reviewing a long product or policy document line by line, or going through your entire People & Follow-Ups database to find who has gone quiet and why. Because health-related questions can be quietly rerouted, don't assume a Fable answer on a medical-sounding topic actually came from Fable.

## ChatGPT and Gemini ride alongside, and connectors do the rest

Using several AI assistants is now normal. A survey of 5,067 US adults found that **the average AI user uses 3.0 general assistants, up from 2.2 a year earlier**. Among AI users, **ChatGPT reaches 60%, Gemini 58% and Claude 20%** ([Menlo Ventures](http://menlovc.com/perspective/2026-the-state-of-consumer-ai/)). Few people pay for two: **only 8% of ChatGPT subscribers also pay for Claude**, and only 13% of people who pay for one AI product pay for another ([a16z](https://a16z.com/100-gen-ai-apps-7/)). So the typical second assistant is a free account. Blogs describe a common division of labor: Claude for thinking and writing, Gemini for research and Google-app work, ChatGPT for quick tasks, images and voice ([MyNestup](https://mynestup.com/how-to-use-claude-chatgpt-and-gemini-together-the-stack-that-actually-works/); [Tom's Guide](https://www.tomsguide.com/ai/how-i-use-claude-for-strategy-gemini-for-research-and-chatgpt-for-the-grind)). No survey measures who sends which task where, so treat that split as opinion. The clearest practical gap is images. **Claude doesn't generate images**, so people have Claude write the image description and then generate the picture in ChatGPT or Google's Nano Banana. Head-to-head tests disagree on which is better *(sources conflict)* ([Tom's Guide](https://www.tomsguide.com/ai/i-asked-claude-to-write-image-prompts-then-tested-chatgpt-vs-nano-banana-to-crown-a-winner)).

The specialized tools that pair with Claude now connect to it directly instead of making you copy and paste. **Otter, Fireflies, Fathom and Granola all have Claude connectors** ([Fellow.ai](https://fellow.ai/blog/ai-meeting-notetaker-claude-connector/); [meetingnotes.com](https://meetingnotes.com/blog/ai-meeting-note-takers-with-a-native-claude-connector)). Otter's connector is reportedly read-only, so Claude can read your meetings but not change them. A benchmark of these meeting tools found no clear winner, and it was written by a competitor *(vendor claim)* ([tl;dv](https://tldv.io/blog/meeting-mcp-servers/)). **19% of AI users say voice is their main way of using AI**. The same survey praises Wispr Flow, but the surveyor, Menlo Ventures, is a Wispr Flow investor *(vendor claim)* ([Menlo Ventures](http://menlovc.com/perspective/2026-the-state-of-consumer-ai/)). Wispr Flow now publishes meeting-notetaker content, which suggests it overlaps with Otter ([Wispr Flow](https://wisprflow.ai/notetaker/best-ai-notetakers-integrations)). NotebookLM is a popular research partner: it holds trusted sources while Claude writes from them ([Tom's Guide](https://tomsguide.com/ai/i-connected-notebooklm-and-claude-and-built-the-ultimate-ai-research-assistant)). A claim that it was renamed "Gemini Notebook" comes from one paywalled newsletter *(single source)* ([Prosper in AI](https://prosperinai.substack.com/p/gemini-notebook-claude-study-system)). For automation, **Zapier** says it connects Claude to 8,000+ apps in about five minutes with no code *(vendor claim)* ([Zapier](https://www.zapier.com/blog/automate-claude-zapier-mcp)). **Claude in Chrome**, a paid add-on for desktop Chrome, can fill in forms and click through websites for you, though security researchers have found weak spots in AI browsers generally ([maketocreate](https://maketocreate.com/?p=1572); [AIMultiple](https://aimultiple.com/ai-browser-security)).

Cross-checking one AI against another has gone mainstream. Perplexity's "Model Council" runs one question through three AI models and compares the answers ([Perplexity](https://hub-prod.perplexity.ai/hub/blog/introducing-model-council)). It works best for factual claims. On judgment questions, a second AI often just disagrees and doesn't settle anything ([DEV](https://dev.to/getmultio/when-ai-models-disagree-dont-vote-triage-3ilk)). Apps that bundle many AIs in one place cost you each app's own extras, such as connectors and projects ([Marshi](https://marshi.ai/guides/use-chatgpt-claude-and-gemini-in-one-place)). Agent-focused roundups (call recorders, follow-up schedulers, AI video) are almost all vendor marketing ([CloudTalk](https://www.cloudtalk.io/blog/ai-for-insurance-agents); [usecarly](https://www.usecarly.com/blog/best-ai-tools-insurance-agents/)). One signal of demand stands out: **Plaud, a pocket recorder for in-person conversations, ranks #16 in consumer AI spending** ([a16z](https://a16z.com/100-gen-ai-apps-7/)). **Suggestion for Mike:** skip the all-in-one apps, because they would cut Claude off from your Notion, Otter and Gmail. Keep a free ChatGPT or Gemini account for council flyers and the occasional second opinion. Check Otter against Wispr Flow so you aren't paying twice for meeting notes. Before recording kitchen-table conversations, confirm what KofC's compliance rules allow. Facts about products and policies should be checked against official KofC materials, not a second AI.

```
(In Claude) Write an image prompt for a flyer for [council]'s [event] on [date] at [place]. Warm, parish-hall feel, room for the headline "[headline]" and the details. Give me the prompt to paste into ChatGPT or Gemini, plus the flyer text separately so I can fix any spelling the image tool garbles.
```

```
(In ChatGPT or Gemini) Another AI gave me the answer below. What's wrong, missing, or out of date? Point to sources.
[paste Claude's answer]
```

## Claims to double-check

| Claim | Why to be careful |
|---|---|
| Scheduled tasks run with the laptop closed | Newer official page says yes; older Anthropic page and blogs say no ([Help Center](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork.md)) |
| Fable on Pro is included up to 50% of weekly use | Launch promo conflicts with help-center "credits from the start" rule ([announcement](https://www.anthropic.com/news/claude-fable-and-mythos-5-2); [Help Center](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan)) |
| Name of the profile-preferences setting | Two guides give different labels ([JD Hodges](https://www.jdhodges.com/blog/claude-ai-custom-instructions-a-real-example-that-actually-works/); [Docs.bswen](https://docs.bswen.com/blog/2026-02-12-stop-claude-agreeing)) |
| Role prompts and labeled sections help | Anthropic's docs and Anthropic's blog disagree |
| Wispr Flow is the best dictation tool | Said by an investor in Wispr Flow |
| Fable's enterprise results (Uber, Snowflake) | Reported only by Anthropic |
| NotebookLM renamed "Gemini Notebook" | One paywalled source |

## Conclusion

Taken together, the sources point to a change in what "getting better at Claude" means. In 2024 it meant learning phrases. By late 2026 it means managing Claude like a capable new assistant: give it standing context once, hand it your routines as Skills, let it work on a schedule, and keep the final say on anything that goes out the door. That plays to Mike's strengths, since he already thinks in routines and relationships. His Notion database and meeting-prep rules are exactly what power users spend months building. The weak points are also clear. The research found nothing tested in fraternal or insurance settings, Claude's memory skips faith and health topics by design, and the most powerful model, Fable, isn't built for the everyday follow-up work that fills a field agent's week. The open question isn't which AI to add. It's how much of his week's admin he lets run on a schedule while he's on the road.

## What to try first

1. **Paste the profile-preferences block** into settings. It takes 5 minutes and affects every chat.
2. **Run the meeting-prep prompt for your next real meeting**, then say "turn what we just did into a skill."
3. **Set up the weekday morning brief** as a scheduled task, set the read-only connectors to allow, and adjust it over the first week.
4. **Use the after-meeting prompt by voice** from the car (parked or hands-free) to update People & Follow-Ups the same day.
5. **Add "ask me up to 5 questions first" and "tell me bluntly what's weak"** to any request that matters.
6. **Keep a free ChatGPT or Gemini account for flyers and second opinions**. Leave Fable for the rare big, one-time document or database review.
