# The tracker: tabs and columns

The state of the system is one Google Sheet, "Job Search Tracker" (id {{tracker_sheet_id}}), in the Drive folder "{{drive_folder}}". Make it once with the tabs and the header rows below. The chats find most columns by the words in the header, so keep the header words.

A tab can hold blank rows between data rows. The chats read each tab over the whole range and skip blank rows.

## Today

What the person must do now: messages first, then applications. The apply chat fills it, the person does every row and answers one time, and the chat records the answer and clears the done rows.

| # | What to do | Person or company | Role | Open | Text to paste or use | Note | Result |
|---|---|---|---|---|---|---|---|

## To check

Roles that a search could not read or match. The person writes yes or no in the column "Add?". The next search, or Main, turns each yes into a Tracker row and deletes the answered rows.

| Date found | Company | Role | Location | Seen on | Link or where to find it | Why it was not read | Add? (yes or no) | Your note |
|---|---|---|---|---|---|---|---|---|

## Tracker and Archive

The Tracker tab holds live rows, one for each posting. The Archive tab holds finished rows. Both have the same columns.

| Column | Header | What goes in it |
|---|---|---|
| A | Date added | YYYY-MM-DD |
| B | Company | The hiring company |
| C | Role | The exact title, then the job id, for example "Applied AI Engineer (LinkedIn 4100000001)" |
| D | Location | City or "Remote", then the work mode |
| E | Source | Where the posting was found, for example "LinkedIn run" or "Inbound: company recruiter, Person A" |
| F | Link | The posting address |
| G | Status | One value from the table below |
| H | Applied on | YYYY-MM-DD, blank until applied |
| I | Next step | For an Apply row: "Apply #n by [date]; quote pay by the band; [referral clause]; [where to apply]; [first-call questions]" |
| J | Notes | Years asked, experience label, pay if stated, fit, the work in one line, the history of the row |
| K | Company group | On Apply rows only: Established, Large services, Funded startup, Small or unverified, Agency or unnamed. It decides the rank order |

| Status | Meaning | Tab |
|---|---|---|
| Apply | A role to apply to, ranked: Next step begins "Apply #n" | Tracker |
| Backup | A low-fit or parked row, applied to after the Apply rows | Tracker |
| Applied | Submitted; waiting for a reply | Tracker |
| Recruiter call, Interviewing, Offer | Live | Tracker |
| Rejected, Dropped, Closed | Finished; the reason is in Notes | Archive |

A row with Status Applied, Recruiter call, Interviewing or Offer changes only on the person's own report.

## Interviews

One row for each call or round.

| Date | Company | Role | Round | Format | AI tools allowed | Interviewers | Result | What went well | What to fix |
|---|---|---|---|---|---|---|---|---|---|

## Referrals and Referrals archive

"Referrals" holds the people still in play, one row for each person. "Referrals archive" holds the people who are finished (no reply, declined, closed), with the same columns. A chat does not ask an archived person again on its own. A person who accepts a connection or answers later is always answered, and the row moves back.

| Date asked | Person | Company | How I know them | Role or link | Status | Follow-up date | Notes |
|---|---|---|---|---|---|---|---|

Status takes these values: "to ask", "asked", "agreed", "submitted", "declined", "no reply".

"How I know them" takes one of: "1st-degree connection", "Alumni: [group]", "Ex-[employer]" (with "not connected" when that is so), "Cold: hiring manager", "Cold: engineer on the team", "Cold: recruiter", "company recruiter", "recruiter at [agency]".

## Network

The person's first-degree LinkedIn connections, rewritten by the search when the list is more than seven days old.

| Name | Headline | Company | Profile link | Refreshed on |
|---|---|---|---|---|

## Search log

The Search log tab is the state of a search run. The search writes one row for each reading helper, and a later chat reads the tab to continue the run. The tab can be hidden: only the search chat uses it.

| Column | Header | What goes in it |
|---|---|---|
| A | Helper | The helper number, from the table that groups the sites into helpers in "Chat: Search jobs (site list)" |
| B | Round | The round the helper runs in |
| C | Source | The site or the search that the helper reads |
| D | When | "Every run" or "When time allows" |
| E | Run date | YYYY-MM-DD of the run that wrote the row |
| F | Result | One word: "done", "partly", "blocked" or "not run". The reason goes in column I |
| G | Cards seen | A number |
| H | Cards kept | A number |
| I | Reason or note | Why a helper was blocked, or what the person must do first |

## Skills master

One row for each skill: a base level, the years, the work behind it and where the fact comes from. The person can change any level. A chat that fills a skills box on a form starts from this tab.

| Skill | Base level (1 to 5) | Years | Evidence | Source | Notes |
|---|---|---|---|---|---|
