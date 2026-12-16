# Chat: Search top companies

## 1. What this job does

This job reads every engineering role at a fixed list of top companies. It adds the roles that pass to the tracker. It finds people to ask for a referral. It writes the referral messages in the tab "Today". He starts it with the command "search top companies". He runs it about one time each month.

This job is separate from the job "search jobs". Do not read "Chat: Search jobs". Do not change it. Use only the rules in this document and in "Start here".

Read these before you start: "Start here", this document, "Me: Facts", "Me: Writing" (its section 5 holds the message texts), and the tracker "Job Search Tracker" (id {{tracker_sheet_id}}).

## 2. Rules that you must never break

1. Obey the rules for every chat in "Start here", section 2.
2. Do not invent a role, a job id, a link, a number of years or a fact about him. If you did not read it, write "not read".
3. Every role of this job is "referral first". He does not apply cold at these companies.

## 3. The company list

Read each company on its own careers site. Use his signed-in Chrome: most of these sites show an empty page without a real browser. Where the column "How to read" names a feed, try the feed first with web fetch, because it is faster. If the feed fails, use Chrome.

Scope for all companies: roles in {{home_city}}, in any work mode. For Atlassian: roles that are remote in India.

| **Company** | **Careers address** | **How to read** |
|---|---|---|
| Google | https://www.google.com/about/careers/applications/jobs/results?location={{home_city}}%2C%20India | Chrome. Keep the keyword box empty. Read every card. |
| Amazon | https://www.amazon.jobs/en/search?loc_query={{home_city}}%2C+[state]%2C+India&city={{home_city}}&country=IND&region=[state]&sort=recent | Chrome. Set the job category filter to Software Development. Then run it again with the keywords AI and machine learning. Do not type in the location box. |
| Microsoft | https://apply.careers.microsoft.com/careers?domain=microsoft.com&location=India&sort_by=match&filter_include_remote=1 | Chrome only. Read all India postings and keep {{home_city}}. |
| Apple | https://jobs.apple.com/en-in/search?location=india-INDC | Chrome. The location filter does not work. Page through all India with &page=N. Keep ids that end in -1052 ({{home_city}}). |
| Meta | https://www.metacareers.com/jobsearch | Chrome only. Set the office filter to {{home_city}}. |
| Salesforce | https://salesforce.wd12.myworkdayjobs.com | Chrome only. Filter by location {{home_city}}. |
| ServiceNow | https://careers.servicenow.com/jobs/ | Chrome only. The site ignores filters without a browser. Filter by India, then {{home_city}}. About 79 India jobs on 15 December 2026. |
| Uber | https://www.uber.com/us/en/careers/list/ | Chrome only. Filter by location {{home_city}}. |
| Oracle | https://careers.oracle.com | The Oracle HCM job feed worked with web fetch on 15 December 2026 (101 {{home_city}} postings). Many roles show Bengaluru first and {{home_city}} second: keep them and write both cities. |
| Adobe | https://adobe.wd5.myworkdayjobs.com | Chrome only. Filter by India. Keep {{home_city}} and Remote India. On 15 December 2026 it was not proven that Adobe has {{home_city}} roles: report what you find. |
| NVIDIA | https://jobs.nvidia.com | The site's own job feed worked with web fetch (33 {{home_city}} roles on 15 December 2026). |
| Qualcomm | https://careers.qualcomm.com | Chrome only. Filter by location {{home_city}}. |
| AMD | https://careers.amd.com | Chrome only. Filter by location {{home_city}}. |
| Micron | https://careers.micron.com | The Eightfold feed (/api/pcsx/search) worked with web fetch (208 {{home_city}} roles on 15 December 2026). |
| Goldman Sachs | https://higher.gs.com | Chrome only. Filter by {{home_city}} and the Engineering division. |
| JPMorgan Chase | https://jpmc.fa.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_1001 | The Oracle HCM feed worked with web fetch (45 {{home_city}} technology roles on 15 December 2026). Open each posting link in Chrome one time to confirm that it is open. |
| D. E. Shaw | https://www.deshawindia.com | Chrome only. The posting pages are empty without a browser. |
| Arcesium | Arcesium careers page (Greenhouse board) | The Greenhouse feed worked with web fetch (16 {{home_city}} jobs on 15 December 2026). |
| Wells Fargo | https://www.wellsfargojobs.com | Chrome only. Filter by {{home_city}} and Technology. Many old postings stay in search results: read the posting end date and drop a posting whose end date is in the past. |
| Atlassian | https://www.atlassian.com/company/careers/all-jobs | Chrome. Keep roles that are remote in India. |

Not on the list, checked on 15 December 2026: PayPal and Intuit have no {{home_city}} roles (Bengaluru and Chennai only). Check them again only if he asks.

He can add or remove a company. Change this table only when he says so in his own message.

## 4. The run, step by step

Work on one company at a time, in the order of the table. Finish steps 4.1 to 4.4 for one company and write its rows before you start the next company. Then a run that stops early loses nothing.

If a run of today or yesterday stopped early, continue it: the report line in section 7 shows the last company that was finished.

### 4.1 Read the roles

- Open the careers address. List every open role in the scope whose title is in software engineering, AI, machine learning, data engineering, data science, platform, infrastructure, SRE, forward deployed, solutions engineering or applied engineering.
- Leave out hardware, chip design, verification, sales, support, finance, HR, program management and people manager roles.
- Write down the total number of roles that the site shows for the scope.
- Open the posting of each listed role. Read: the exact title, the company's own job id, the location and work mode, the date posted, the stated minimum years, and one sentence about the work.
- If a company has more than 80 listed roles, read the 80 newest and write the total in the report.
- If the site cannot be read, write the company in the report with the exact fault. Do not use a job board in its place. Go to the next company.

### 4.2 Screen each role

Use these rules in this order. There are no other filters in this job: no fit score, no AI test.

| **What the posting says** | **Result** |
|---|---|
| The posting is closed, or its end date is in the past | Leave out |
| A stated minimum of 5 or more years. "5 years, or 3 with a Master's" is such a posting. A role that states both 3+ and 5+ as required is such a posting | Dropped, reason "asks 5+ years" |
| "5+ years preferred", with no lower minimum | Keep. Label "stretch" |
| A stated minimum of 4 years | Keep. Label "stretch" |
| A stated minimum of 3 years or less, an entry level role, or a range that starts at 3 or below | Keep. Label "clear" |
| No years stated, with a title that has Senior, Lead, Staff, Principal, III or Vice President | Keep. Label "stretch" |
| No years stated, with any other title | Keep. Label "clear" |

Then give each kept role one AI mark from what the posting says: "AI: yes" (the main work is AI, ML, LLM or agent systems), "AI: partly", or "AI: no".

### 4.3 Check for repeats

Search the tabs "Tracker" and "Archive" for the company's job id.

| **Where the id is found** | **Do this** |
|---|---|
| Tracker, any Status | Do not add. Count it as "already in tracker". |
| Archive, with a reason that is not about years (for example "low fit" or "work is mostly ...") | The role now passes. Add it as a new row and begin Notes with "restored from Archive;". Do not change the Archive row. |
| Archive, with the reason "asks 5+ years", or the posting is closed | Do not add. |
| Not found | Add it. |

### 4.4 Write the rows

Append one row to the tab "Tracker" for each role to add. Columns:

- A Date added: today.
- B Company.
- C Role: the title, then the id in brackets, for example "Software Engineer III - Python, PySpark, AWS (JPMorgan 210805731)".
- D Location: the city and the work mode, or "work mode not stated".
- E Source: "Company site (company); top companies run of [date]".
- F Link: the posting address on the company's own site.
- G Status: "Apply".
- H Applied on: empty.
- I Next step: "Waiting: referral first (at the top companies, ask for a referral before any application; no cold application). Referral: nobody asked yet for this role. Ask on the first call: work mode; how much of the work involves AI; pay band".
- J Notes: "top companies run [date]; Posted [date] ; yrs [the stated years, in the posting's words] ; AI: [yes/partly/no]. [One sentence about the work.] ; exp: [clear/stretch]".
- K Company group: "Established".

After the rows of one company are written, read the last rows of the tab and confirm that they are there.

## 5. Find people

Do this after all companies are read, for each company that has one or more kept roles (new rows of this run, and older rows of this job that still say "nobody asked yet").

For each company, look in this order and stop when you have 4 people:

- The tab "Referrals": a person at this company with the Status "agreed" or "submitted" comes first. Read the Notes of that row: they can hold a condition (for example at Goldman Sachs: send the role id and the resume before any application exists).
- The tab "Network": his first-degree connections at this company.
- The company's LinkedIn People page, in his signed-in Chrome, read only. Set "Where they live" to India. Search with these keywords one at a time: {{alumni_group_1}}, {{alumni_group_2}}, {{previous_employer}}. Then, if there are still fewer than 4 people, search "AI" or "machine learning" for engineers in {{home_city}}.

Rules for people:

- Leave out a person who is in "Referrals archive".
- Leave out a person whose row in "Referrals" has the Status "asked" and a follow-up date that is not yet due.
- Prefer, in this order: a person who agreed before; a first-degree connection; an alumnus of his college or of {{previous_employer}}; an engineer on the team of the role.
- Read at most 6 People pages for one company. Leave 20 seconds or more between LinkedIn pages.
- Write each new person to the tab "Referrals" with the Status "to ask": name, company, how he knows them, the role and link, the profile link and the location in Notes.

## 6. Write the messages in the tab "Today"

- Read the tab "Today" first. Keep every row that is there. Add new rows below, with the next numbers.
- Choose the roles for each company: at most 3 roles in one message. Take "AI: yes" roles first, then "AI: partly", and "clear" before "stretch". Use "AI: no" roles only when the company has no other. Never name a role in a message when its title holds Principal, Staff, Director, Distinguished or Fellow, or when it is marked "stretch" and the company has a "clear" role. Never name a role that is not software, AI, ML or data work: no hardware, driver, network operations, test, safety or support role. If no role of a company passes this step, write no message for that company and say so in the report.
- Write one row for each person: column B what to do ("Send a referral ask" or "Send a connection note"), C the person and company, D the role or roles, E the profile link, F the text, G one short note (how he knows the person; any condition from the Referrals row).
- Take the text from "Me: Writing", section 5: for a person he is not connected to, write a connection note: text A for an alumnus, text B for a recruiter, texts C, C2 and C3 for a manager or an engineer. Copy the text word for word and change only the brackets. Obey the five rules that stand above those texts. For a person he is connected to, use text J.
- Every referral ask holds: the role title, the company's own job id, the posting link on the company's site, and the line about the resume.
- People at one company get different texts.
- Write at most 25 new message rows in one run. Put the companies with "AI: yes" roles first. The people who do not fit stay in "Referrals" with the Status "to ask": the next "apply jobs" chat takes them.

## 7. Report

End the run with a short message to him. Use this form:

- Companies read: [n] of [n]. Not read: [names, each with the fault].
- Roles: [n] seen, [n] added, [n] restored from Archive, [n] already in tracker, [n] dropped for 5+ years.
- For each company one line: seen, added, dropped.
- Best matches: at most 8 roles with "AI: yes", each with company, title and id.
- People: [n] found, [n] messages written in "Today", [n] left as "to ask".
- Proof: the range of the new tracker rows, and the result of the read-back.
- Faults and doubts: each one in one line. Do not hide a fault.
- Last company finished: [name]. This line lets the next chat continue a run that stopped.

Then tell him what to do: open the tab "Today", send the messages, and answer one time with what he sent.

## 8. When he answers

When he says what he sent, do the same as "Chat: Apply jobs", section 9, does: in "Referrals" set the Status to "asked", write the date and the channel, and set a follow-up date 2 days later. In the tracker row, change "nobody asked yet" to "asked [name] on [date]". Clear the done rows from "Today". If a person agrees or sends a referral link, tell him to paste the reply in the Main chat.
