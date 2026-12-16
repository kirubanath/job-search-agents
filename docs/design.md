# Design

Three decisions shape the system. Each one came from a way that the earlier versions failed.

## 1. One thing in one place

Each kind of content has one home, and every other document points to the home and never copies it.

| Kind | Where it lives | How it is written |
|---|---|---|
| Rules that every chat obeys | chats/start_here.md, section 2 | Short numbered rules. Each chat document opens with one line that points to them |
| Procedure | One document for each chat, in chats/ | Controlled English in the style of ASD-STE100 (build/STE-RULES.md): one instruction in each sentence, a command verb first, one word for one thing, a table for every decision |
| Facts about the person | me/me_facts.template.md | Plain lists and tables: dates, pay bands, years in each skill, what he has never done. A missing fact becomes a marked blank, never a guess |
| Written answers | me/me_answers.template.md | The answers as they go into a form, and a log of every new question a form asked |
| Stories | me/me_stories.template.md | Each story one time, with one number, and under it its forms: letter, form answer, spoken, interview notes |
| Voice and message texts | me/me_writing.template.md | Natural English, taught by examples. Every message text is fixed and has a letter. A procedure names a text by its letter |

The first version did the opposite on purpose: each job was self-contained, and shared rules were repeated in every job, so that a small model never had to open a second document. It worked for a few days. Then each rule change had to be made in five places, some copies were missed, and the copies drifted apart. A cleanup that only removed text did not find the contradictions. The restructure made one home for each thing and paid for it with one extra document to read: every chat reads "Start here" first.

Two places still carry a fact inside a procedure, because the text is handed over as it is: the prompt for a helper that screens postings (a helper reads no document), and the template of the cover letter document.

The voice is never written in controlled English, and the procedure is never written in the person's voice. A message to a person is not written at all: it is copied from a fixed text, and only the brackets are filled. Free-hand messages were the largest source of text that the person had to correct.

## 2. The human gate

No chat submits an application. No chat sends a message, and no chat presses Connect, Message or Follow. A chat reads, drafts and records, and the person does the rest from one tab of the tracker, in bulk.

This keeps three things true:

- every message that goes out is one the person chose and read;
- every application is one the person looked at;
- an account, a credential or a test is never touched.

For some days the apply job could submit on a few safe routes. That was taken back. The saving was small, and the work that matters moved elsewhere: a direct message to the right person does more than a faster application.

LinkedIn is the person's main account. It is read-only in every chat, with a page budget for each run, and all LinkedIn work stops at once on a login wall, a verification step or a limit message.

## 3. Small models for the routine, one strong chat for judgement

The three routine chats (search, apply, top companies) run on a smaller model from a cold start. The Main chat runs on the strongest model.

What that means in practice:

- A routine chat reads "Start here", its own document and the tracker, and nothing else. It does not read the project memory.
- A routine chat never edits a document. When it meets a case that is not covered, it takes the cautious outcome, keeps the row, and names the case in its report.
- Every judgement is a table: condition in the first column, outcome in the next.
- Every cell that a chat writes has a pattern and one filled example.
- State that must survive a chat lives in the tracker, never in the chat. The search writes one row for each helper in the tab "Search log", so a new chat continues a run from the log.
- A rule changes only in the Main chat. Main writes each decision into the one document that holds the rule, in the same turn, in its final form: no date of the decision and no note about what it replaced.
- Main is built to be replaced. Its memory is one document (chats/chat_main.template.md): how the person wants it to work, the open items that the tracker does not show, and a log with the lessons of each Main. When a chat grows long, it hands over, and the next Main starts from that document.

The person reads only three places: the tab "Today" of the tracker for what to do, one study page for what to learn, and one document before a call. Nothing that he must read goes anywhere else.
