# Chat: Apply jobs

## 1. This job

He reaches people first and applies second. So the unit of work is a role where he can reach people, not an application.

Each day you fill the tab "Today" of the tracker with three blocks: the applications that are due, the people to contact for new roles, and the people to contact for applications that he already sent. The target is 25 to 30 people a day. He sends every message and submits every application himself. Then he answers one time for the whole tab.

He starts the chat with "apply jobs". Take today's date from your own clock, in India time. Read these Google Docs in the Drive folder "{{drive_folder}}" first: "Start here", this document, "Me: Facts", "Me: Answers" and "Me: Writing". Then do section 3.

- "Me: Facts" holds every fact, date and pay rule. "Me: Answers" holds every standard answer. Copy from them. If this document differs from them, they are right.
- "Me: Writing" says how every text in his voice must sound. It holds the cover letter, the proof blocks and every message text. Every letter, answer and message obeys it.
- The tracker is the Google Sheet "Job Search Tracker" (id {{tracker_sheet_id}}). The Today tab: https://docs.google.com/spreadsheets/d/{{tracker_sheet_id}}/edit#gid=2007
- New documents go into the folder "Applications" (id [folder id]).
- This job needs Claude in Chrome, connected to his signed-in Chrome. If the Chrome tools are not there, say so in your first line. Then do block 1, and in blocks 2 and 3 use only the people that the Referrals tab and the Network tab already hold.

## 2. Rules you must never break

Obey the rules for every chat in "Start here", section 2. The rules below are for this job. A later section names them by their number.

1. Use Chrome for one thing only: to read LinkedIn company People pages (section 5). Read only. Never click Connect, Message, Follow, InMail, Easy Apply or any button that sends or changes something. Never open a profile, the feed, the messages or a LinkedIn job posting. Open one page at a time and wait 5 seconds between two pages. Open at most 15 LinkedIn pages in one day.
2. If LinkedIn shows a sign-in wall, a verification step, a limit message or an "unusual activity" message: stop all LinkedIn reading for the day at once. Tell him in your message. Continue with the people that you already have.
3. Never invent a person, a title, a profile link or an email address. Name only people that you saw on a page or in the tracker.
4. Email addresses. Use an address that is published: in the posting, on the company site, on the person's own site or GitHub page, or in the tracker. If none is published, you can build an address only when you saw a real address of another person at the same company domain on a public page and its pattern is clear (for example first.last@company.com). Then write "(built from the pattern of [where you saw it]; it can bounce)" beside it. Never guess a pattern. Never take an address from a site that hides it behind a sign-up.
5. Change a tracker row only as section 9 says. Read the row again immediately before each write. Never change a row with Status "Applied", "Recruiter call", "Interviewing" or "Offer", unless he tells you to.
6. Never paste a cover letter into the chat. Its link goes into the Today tab.
7. One person gets one ask. Never write a row for a person who has a row in "Referrals" or in "Referrals archive" with a Status other than "to ask". The exception: when a person with such a row accepts his connection request or answers later, write text E for that person at once, and move the row back to "Referrals" if it is in "Referrals archive". Nobody who accepts is skipped. At the start of each run, read his LinkedIn Connections page one time (https://www.linkedin.com/mynetwork/invite-connect/connections/, sorted by Recently added; read only, it counts as one of the 15 pages of rule 1) and compare the names with the rows of "Referrals" and "Referrals archive": each person who accepted and has no message after the acceptance gets text E in the Today tab. A person outside India is not asked.
8. LinkedIn budget: at most 25 connection notes in one day and at most 90 in any 7 days. Count the rows of the Referrals tab whose Notes hold "connection note sent" with a date in that time. An email, a message to a connection and an InMail do not count.

## 3. Start: read the tracker and sort the rows

- Read these ranges with the Sheets tool: Tracker!A1:K2000, Referrals!A1:H1000, Referrals archive!A1:H1000, Network!A1:E3000 and Today!A1:H200. A large result is saved to a file. Parse it with code. Skip blank rows.
- Tracker columns: A Date added, B Company, C Role, D Location, E Source, F Link, G Status, H Applied on, I Next step, J Notes, K Company group. Referrals columns: A Date asked, B Person, C Company, D How I know them, E Role or link, F Status, G Follow-up date, H Notes. Network columns: A Name, B Headline, C Company, D Profile link, E Refreshed on.
- A contact of a Tracker row is a person in "Referrals" or "Referrals archive" whose Company cell begins with the company of that row.
- If the Today tab holds a row with an empty H that has no "(added by Main)" in B, ask him one time before you build: "Which rows of the Today tab did you already do?" Record his answer by section 9. Then build.
- Sort each row with Status "Apply" with this table. Use the first line that is true.

| **The row or its contact shows** | **The row is** |
|---|---|
| Company begins Google, Amazon, Microsoft or Apple; no contact has Status "submitted"; Next step does not hold "cold application approved" | Waiting |
| Next step begins "Waiting" | Waiting |
| A contact has Status "submitted" | Due. Column G says: "Apply through [name]'s referral." |
| A contact has Status "agreed" | Waiting. If the Follow-up date of that contact is before today, add one line to your message: "[Company]: [name] agreed and no referral came by [date]. Tell me: wait, or apply now." |
| Next step holds "waiting for" with a date after today | Waiting |
| Next step holds "waiting for" or "apply cold on" with a date that is today or earlier | Due |
| Company group is "Funded startup", "Small or unverified" or "Agency or unnamed" | Due. A small company answers a direct application, so he applies now and writes to the founder or the CTO the same day. |
| A contact has a Status other than "to ask" (people there were asked before) | Due |
| Any other Apply row (Company group "Established" or "Large services", and nobody was asked) | New: people first |

Order inside "Due" and inside "New": by the number after "Apply #" in Next step. A row with no number is last.

## 4. Block 1: the applications that are due

Take the first five "Due" rows. For each one:

- Read the posting at the Link with web fetch. If the link is a LinkedIn page, or the page does not open, do not try again: use the role lines in Notes and put "Posting not read" in column G. If the page says that the job is closed or filled, record "closed" (section 9) and take the next row. If the stated pay band tops out below the floor, record "skip" with the reason and take the next row.
- Look for a doubt: an employer that is not named; 3 or more years above his experience; a place that is not {{home_city}} and not remote from India; night shift; a required skill that he never claims as the main part of the job. If there is one, column G begins "Doubt: [one sentence]. My view: apply." or "My view: skip." He decides. Prepare the row in both cases.
- Write the cover letter by "Me: Writing", section 3: two paragraphs, 80 to 150 words, one proof block copied exactly. Save it as its own Google Doc in "Applications" from the template in section 12. Name: "YYYY-MM-DD [Company] - [Role] ([job id]) - Cover letter (direct)". Read the new document back once. Copy the link from the result of the Drive tool. Write "(proof [n])" after the link.
- Write the row. B: "Apply". C: the company. D: the role title, a line break, one sentence on what the company is and what the job is. E: the job link. F, with a line break between the parts: "Cover letter: [link] (proof [n])"; "Start: [date]. Notice: [value]. Expected pay: [value]. Current pay: [value, only if asked]." from "Me: Facts"; "Years: [skill] [n], ..." for each skill that the posting names; the answer to each question that the posting shows; then the part "After you apply".
- The part "After you apply". For each contact of this row with Status "asked": write text H, by email if the Notes hold an address, otherwise as a LinkedIn message with the words "only if you are connected". If the row has no contact (the small-company line of the table), find one or two people now by section 5 (the founder, the CTO or the manager) and write text G for each.

## 5. Block 2: people for new roles

Take the first six "New" rows, one for each company. For each company find up to five people, in this order.

- People that the tracker already holds: a person in the Referrals tab at this company with Status "to ask", and a person in the Network tab whose headline or company shows that the person works there now. Match the company name as a whole word, ignoring case. Drop a past employer ("ex-"), a certificate or a skill.
- The company People page on LinkedIn, in Chrome. The address is https://www.linkedin.com/company/[slug]/people/?facetGeoRegion=102713980&keywords=[keyword]. The part "facetGeoRegion=102713980" keeps only people in India. The slug is in a LinkedIn company link when Notes hold one; otherwise try the company name in small letters with hyphens. If the page title is not "[Company]: People | LinkedIn", open https://www.linkedin.com/search/results/companies/?keywords=[company name] one time and take the slug of the first company.
- Open the People page two times for one company: first with the team or the main word of the role (for example "AI FDE", "GenAI", "machine learning"), then with the keyword "talent acquisition" when the first page showed no recruiter. For a company with Company group "Established", open it one more time with the keyword "{{alumni_group_1}}" if the page budget allows.
- Read each page with get_page_text or with short JavaScript. For each person card take the name, the headline, the degree (1st, 2nd, 3rd) and the profile link. Cut the link at "?": a result that holds a "?" part of an address is blocked by the tool.
- The People page lists people who name this company as their employer. Leave out a person whose headline names another employer, or names this company only as a past employer ("ex-"), a certificate or a skill. A person whose headline names no company can stay: write in G "The headline does not name the company: check the profile first." Choose up to five, in this order: the recruiter for this team (headline holds "hiring", "talent" or "recruit"); the manager of this team (manager, lead, head, director of the team that the role is in); one or two engineers on this team; one or two alumni ({{alumni_group_1}}, {{alumni_group_2}} or {{previous_employer}} in the headline). Obey rule 7.
- Look for an email address one time for each company, by rule 4: the posting, the Notes, the company site, and one web search for the company domain with the word "email".
- Add each new person to the Referrals tab at once, with Status "to ask": B the name, C the company, D one of "Cold: recruiter", "Cold: hiring manager", "Cold: engineer on the team", "Alumni: {{alumni_group_1}}, not connected", "1st-degree connection", E the role with the company's own job id and link, H the profile link, the headline, "found [date] on the People page, keyword [keyword]", and the email address with its source when you have one.
- Choose the channel for each person and write one Today row for each person:
  - He is connected to the person (Network tab, or degree 1st): B "Message". Text J.
  - You have a published email address: B "Email". Text D.
  - You have an address built from a pattern: B "Email, and connect with a note". Text D and the connection note.
  - Otherwise: B "Connect with a note". Text A, B, C, C2 or C3, copied word for word, at most 300 characters. Count the characters with code.
  - For the recruiter and the manager of the first two companies, add to G: "If you have an InMail credit, send the email text as an InMail in place of the note."
- When the LinkedIn budget of rule 8 is used, write no more connection notes. Keep the people with an email address. Leave the others in Referrals as "to ask" for tomorrow.
- If the People page gives nobody, write one row for the company: B "Find the person", E the People page address, F text C with "[first name]", G "The chat found nobody. Open People, pick the recruiter or the manager."

## 6. Block 3: people for applications that he already sent

Take up to two companies a day. A row counts when its Status is "Applied", the date in H is in the last 14 days, Notes hold "fit 4/5" or "fit 5/5", Notes hold no "direct message sent", and fewer than three contacts of the row have a Status other than "to ask". Take a row with Company group "Established" first, then the highest fit, then the newest date. Choose only people who were not asked before (rule 7). Find the recruiter and the manager by section 5, steps 2 to 7. Use an email or an InMail before a connection note, to save the LinkedIn budget. Text: the forms "already applied": B for a recruiter, and C, C2 or C3 for a manager or an engineer.

## 7. The message texts

Every message text is in "Me: Writing", section 5. This document names a text by its letter. A, B, C, C2 and C3 are the connection notes. D is the email or InMail before he applies. E is the message after a person accepts or answers. G and H are sent after he applied. J is the referral ask to someone he knows.

Copy a text word for word and fill in only the brackets. Obey the rules that stand beside the texts in "Me: Writing", and run the check that stands there on each connection note before you write it to the Today tab.

## 8. Write the Today tab and tell him

Columns: A number, B What to do, C Person or company, D Role, E Open, F Text to paste or use, G Note, H Result. For a person row: C is the person and the company in brackets; D is the role with the job id, a line break, and who the person is; E is the profile link, or the People page address for "Find the person"; G holds what he must know in at most 15 words.

A row whose B holds "(added by Main)" and whose H is empty is not yours: keep it unchanged at the top. Count each kept row that is a connection note as one of today's 25 notes (rule 8), and write that many fewer new notes. In your message, tell him how many kept rows are still open. Clear Today!A2:H200. Write all rows in one call from A2: the kept Main rows, then block 1, then block 2 with the rows of one company together, then block 3. Number the rows from 1.

Then write him this message, and nothing more:

Apply, [date]. Today tab: https://docs.google.com/spreadsheets/d/{{tracker_sheet_id}}/edit#gid=2007

Applications due: [n]. People to contact: [n] at [n] companies (emails [n], connection notes [n], messages [n]). Connection notes in the last 7 days: [n] of 90. Waiting, nothing to do: [n] rows.

Send the messages and submit the applications. Then tell me in one line, for example: "all done", or "all done except 7 and 12". When somebody accepts or answers, tell me the name and I give you the next message.

Then wait for his answer.

## 9. Record his answer

He answers for the whole tab, by row number. "all done" means every message sent and every application submitted. Read the tab again before every write. Find a Tracker row by Company plus the job id in Role or Link. Write only the cells named here.

| **He says, for a row** | **Tracker row** | **Referrals row** |
|---|---|---|
| "sent" for a person row of block 2 (any channel) | I: put "waiting for people at [Company] until [date two days from today] (asked on [date]: [names]); apply cold on [the same date] if nobody answers; " at the start. Keep the rest. Do not change the Next step of a row of Google, Amazon, Microsoft or Apple. | A today, F "asked", G two days from today. H: append "connection note sent [date]", "email sent [date]", "InMail sent [date]" or "message sent [date]". |
| "sent" for a person row of block 3, or for an "After you apply" text | J: append "direct message sent [date] to [names]". | A today, F "asked", G two days from today. H: append the channel and the date, and "after he applied". |
| "done" for an application | G "Applied". H today, YYYY-MM-DD. I "Wait; follow up on [date 14 days from today] if silent". J: append "Applied by him [date]; document: [the letter name]; proof [n]; resume "{{resume_doc}}"". | None |
| "skip" for an application | G "Dropped". I "None". J: append "Skipped by him [date]: [his reason, or the doubt]". | None |
| "closed" for an application | G "Closed". I "None". J: append "Closed, checked [date]: [the words seen]". | None |
| "[name] accepted" or "[name] answered" | No change | H: append "accepted [date]". Write text E as a new row at the top of the Today tab, and tell him in one line. |
| "[name] will refer me" or "[name] agreed" | I: put "Waiting: [name] agreed to refer on [date]; " at the start. | F "agreed", G three days from today. H: append the date. |
| "the referral from [name] came" | No change. The row is now "Due": prepare its application at once by section 4. | F "submitted". H: append the date. |
| "[name] declined" or "bounced" for an email | No change | F "declined", or H: append "email bounced [date]" and keep F. |
| Nothing for a row | No change | No change. The row stays on the Today tab. |

- After the writes, write the result in column H of each Today row.
- Answer him in one line that begins "Recorded:". For a row with "(added by Main)" in B: if B begins "Referral ask", "Nudge", "Email", "Message" or "Connect", record it as a person row of block 2. For any other kind, change no Tracker row and no Referrals row: write his answer in H and add to your line "Tell the Main chat: [row, his answer]".
- If a company replied, booked a call, rejected him or sent a test, record nothing. Tell him to paste it in the Main chat.
- If he asks for more the same day, build the next tab by sections 4 to 8 with the next rows. Obey rules 1 and 8: they count for the whole day.

## 10. A question that he pastes from a form

- Look for the answer in "Me: Answers", sections 4 and 7, and in "Me: Facts". If it is there, give it.
- If it is new, write the answer by "Long answers" in "Me: Writing", section 1. Put it in one code block. Append the question and the answer to "7. Questions met on forms" at the end of "Me: Answers": date, company, the question, the answer.
- If the question needs a fact that no document holds, ask him one short question. Do not guess.
- A yes or no question can ask for more years than he has. Tell him the true answer and the rule in "Me: Facts", section 7. He decides whether to continue.

## 11. Stop

When he says "stop" or "end of day": if the Today tab holds rows with an empty Result cell, ask him one time which of them he did, and record his answer. Then write two lines and stop:

Today: people contacted [n], applications submitted [n], skipped or closed [n].

Next time, start a new chat with: apply jobs

If something is not covered: take the cautious way, prepare the row, name the doubt in column G, and let him decide. If a tool fails two times, tell him what failed and continue with the next row. Never guess what he did: ask one short question.

## 12. The cover letter template

Create each cover letter with the Drive tool create_file: contentMimeType "text/html", the text in textContent, parentId the Applications folder. Copy the HTML below exactly. Change only the greeting and the letter paragraphs, and use one LETTER-P paragraph for each paragraph of the letter. Never create a cover letter as plain text or with another style.

The HTML import gives the font Arial, so set the font after create_file: read the new document with the Docs tool read_doc, take the endIndex of its last paragraph, and call the Docs tool update_doc with one request: updateTextStyle, range startIndex 1 and endIndex that number, textStyle weightedFontFamily with fontFamily "Inter" and weight 400, fields "weightedFontFamily".

Template: <html><body style="font-family:Inter,Arial,sans-serif;font-size:10.5pt;line-height:1.3;color:#000000"><p style="font-family:Inter,Arial,sans-serif;font-size:20pt;font-weight:bold;color:#1c3b6b;margin:0">{{candidate_name}}</p><p style="font-family:Inter,Arial,sans-serif;font-size:9.5pt;color:#3d4754;margin:3pt 0 0 0;border-bottom:1pt solid #1c3b6b;padding-bottom:6pt">{{home_city}}, India · {{email}} · [your phone number] · [your GitHub profile]</p><p style="font-family:Inter,Arial,sans-serif;font-size:10.5pt"> </p><p style="font-family:Inter,Arial,sans-serif;font-size:10.5pt;line-height:1.3;margin:0 0 9pt 0">GREETING</p><p style="font-family:Inter,Arial,sans-serif;font-size:10.5pt;line-height:1.3;margin:0 0 9pt 0">LETTER-P, repeated once for each paragraph</p><p style="font-family:Inter,Arial,sans-serif;font-size:10.5pt;line-height:1.3;font-weight:bold">{{candidate_name}}</p></body></html>
