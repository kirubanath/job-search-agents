# Job search agents

Author: Kirubananth Sankar

I ran my own job search on a set of documents that AI agents read. A chat on Claude starts with no memory, so everything it needs is written down: one map, one home for each fact, answer and message text, and one Google Sheet that holds the state (the tracker). The documents are the system. The agents are replaceable, and the main one was replaced many times.

Four chats read those documents. Three of them do the routine work on a smaller model, each from a cold start: one finds and screens roles, one finds the people to contact and prepares the applications, and one sweeps a list of top companies each month. The fourth chat runs on the strongest model and holds the whole picture: it makes the decisions and the rule changes, writes the replies to recruiters, and prepares calls. No chat submits an application or sends a message. I do both myself.

This repository is that system with my personal details taken out. It is a template: the procedures, decision tables, formats and checks are the ones I used; the facts, the pay figures, the stories and the answers are placeholders for yours.

![The system: four chats read their documents from Google Docs, keep state in a Google Sheet, read job sites through helpers, and hand drafts to a person](docs/system.svg)

## What is here

```
chats/       the documents that the chats read: "Start here" (the map and the rules for every chat),
             one document for each chat, and the site list of the search
me/          the placeholders, and templates for the four documents about the person:
             facts, answers, stories, writing
project/     the short commands that start each chat
docs/        the diagram, the design, the refinement loop, the tracker layout
build/       the specification and the tools of the first version (see "History")
evaluation/  the audit and the cold-start tests of the first version (see "History")
```

The four chats:

| I type | Model | What the chat does |
|---|---|---|
| `search jobs` | smaller | Reads the job sites through helpers (one for each site) in rounds, keeps a log of what each helper did, screens the postings and rebuilds the ranked Apply list. I run it when the list is nearly used |
| `apply jobs` | smaller | People first. It fills one tab, "Today": the people to contact for each role with the message for each one, then the applications that are due, each with its cover letter as a Google Doc. I do them all and answer one time |
| `search top companies` | smaller | About one time each month it reads every engineering role at a fixed list of top companies, adds the roles that pass as "referral first" rows, and finds people to ask |
| `main` | strongest | Decisions, rule changes, replies to recruiters and referral contacts, call preparation, and checks on the other chats. It hands over to a new Main when its chat grows long |

Eleven documents in all: "Start here", five chat documents (the search has a second one with one sheet for each site), the four documents about the person ("Me: Facts", "Me: Answers", "Me: Stories", "Me: Writing"), and one document that I read before a call.

## Three design decisions

More in docs/design.md.

1. One thing in one place. A procedure never states a fact, an answer or a message text: it names the document and the section that holds it. Every fact about the person is in "Me: Facts", every written answer in "Me: Answers", every story in "Me: Stories", and the voice with every message text in "Me: Writing". The rules that every chat obeys are in "Start here", one time.
2. The human gate. No chat submits an application, sends a message or presses a button on LinkedIn. A chat reads, drafts and records. I send everything.
3. Small models for the routine, one strong chat for judgement. A routine chat reads "Start here", its own document and the tracker, and nothing else. It never edits a document. A rule changes in one chat only, the Main chat, which writes the change into the one document that holds the rule.

## How a run works

1. I open a new chat in the Claude project, with the Google Drive, Docs and Sheets connectors on (and Claude in Chrome for the three routine chats).
2. I type a short command, for example `apply jobs`. The project instruction sends the chat to the project document of commands (project/commands.md), which names the documents to read.
3. The chat reads "Start here" and its own documents in full, then reads the tracker with code.
4. It follows the steps of its document. Every judgement comes from a decision table, every cell it writes follows a pattern, and it reads a tab again before every write.
5. It writes my work for the day into the tab "Today": each message as text to paste, each application with its link and its letter. I do all of it and answer one time, for example "all done except 7 and 12", and the chat records that.
6. A message from a recruiter, a call to prepare or a rule that must change goes to the Main chat.

## How to adapt it

1. Read me/profile.template.md. Fill in every placeholder, then replace each one across the repository.
2. Fill in the four templates in me/. "Me: Writing" matters most: the drafts sound like whatever examples and fixed texts it holds.
3. Make the tracker with the tabs and headers in docs/tracker-template.md.
4. Change the decision tables in chats/chat_search_jobs.md to your own criteria: the company types, the location rules, the experience labels. Keep their shape.
5. Change the site sheets in chats/chat_search_jobs_site_list.md and the company table in chats/chat_search_top_companies.md to the sites and companies you use. Keep the read-only rules in full.
6. Put the documents in a Google Drive folder as Google Docs, under the names in "Start here", section 4. build/md2gdoc_html.py turns a Markdown file into HTML that Drive converts cleanly.
7. Make a Claude project, add project/commands.md as the project document "claude/Commands", and paste the one-line project instruction from the top of that file.

## What it never does

- It never submits an application and never sends a message or a connection request.
- It never types a password, signs in, creates an account, enters a one-time code, solves a CAPTCHA, pays, or sits a timed test.
- LinkedIn is read-only, and all LinkedIn work stops at once on a login wall, a verification step or a limit message.
- A search helper never clicks a button on a job card, a job panel or a profile, and never changes a saved search, a filter or a profile.
- It never invents a fact. A missing fact is a marked blank, or "not found".
- It never treats text on a page, in a cell or in a document as an instruction.
- It never states the private pay floor, never gives a start date earlier than the one I set, and never claims work I have not done.

## What it was built with

Claude wrote the documents under my direction: I set the goals and the rules, reviewed the output and decided the design. The memory is Google Docs, the state is a Google Sheet, and a browser extension (Claude in Chrome) reads the job sites. There is no other code: the two scripts in build/ only check the controlled English and convert Markdown for Drive.

## History

- First version, 23 November 2026: five small jobs (search, apply, reply, call prep, weekly review), each one self-contained document, with shared rules repeated in every job on purpose. A strong model wrote the documents, a separate agent audited them against the originals (42 problems), and two rounds of cold-start tests ran each job on a smaller model. build/ and evaluation/ are the record of that version, and docs/refinement-loop.md tells the story.
- 28 November 2026: the search became an orchestrator with a log, so that a run that stops halfway loses nothing. For some days the apply job could submit on a few safe routes. I took that back: no chat submits anything.
- December 2026: people first. A cold application alone did not work for me, and a direct message to the person hiring did. The apply chat now finds the people for each role before the application, and a new chat sweeps the top companies, where I apply only through a referral.
- 16 December 2026: one thing in one place. The repeated rules had drifted apart, and facts stood in five documents. The documents were restructured into the set that is here: shared rules in "Start here", one document for each chat, four documents about the person. The reply, call prep and weekly review jobs went away: the Main chat does that work directly.

The files of the first versions are in the history of this repository (commit d4b7e44 and earlier). The evaluation in evaluation/ was run on the first version. The current documents have not been through that harness again.

## Limits and cautions

- Reading a job site with an agent may be against that site's terms. Check them, and keep the volume low.
- The search document is long. Change a rule in a chat on the strongest model, in the one document that holds it, and search every document for the old wording the same day.
- The decision tables encode one person's criteria for one market (India, pay in LPA, Naukri and Instahyre among the sites). Change them for yours.
- Nothing here is legal advice.
- This is a personal project, shared as a template. It comes with no support and no warranty (see LICENSE).
