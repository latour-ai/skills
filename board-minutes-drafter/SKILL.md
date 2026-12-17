---
name: board-minutes-drafter
description: >-
  Draft formal minutes for a portfolio company or other corporate board
  meeting from the board deck and attendee list, plus notes or resolutions
  where they exist. Produces short-form minutes in the company's house style:
  quorum, approval of prior minutes, each report as presented, resolutions
  with outcomes, recusals, executive session, action items and adjournment.
  The deck shows what was presented, not what was decided, so any outcome,
  vote or attendee the materials do not establish is left as a marked item to
  confirm. Board rosters, quorum rules and format are saved in a one-time
  setup. For deal team members acting as board secretary, company secretaries
  and CFOs. Trigger on "draft the board minutes", "minutes from this board
  deck", a request to set up or change the skill's settings, or a board deck
  uploaded with an attendee list. Do NOT use for investment, valuation or
  credit committee meetings; use the ic-minutes-generator skill. A draft for
  the secretary and counsel to review, not legal advice.
license: MIT
metadata:
  author: latourai
  version: '1.0'
---

# Board Minutes Drafter

Someone on the deal team is the board secretary, and after every meeting the minutes sit on their list for two weeks because they take half an hour of careful, joyless drafting. Most of that half hour is transcription: who attended, what management presented, which resolutions were put to the board. This drafts that from the board deck and the attendee list, in the same format as the last set, and leaves clearly marked blanks for the things only someone in the room knows: how each vote went, what was added in discussion, who stepped out.

## Why this skill exists

Board minutes are the company's legal record of what its directors did. They get read later by auditors, by a buyer's counsel in diligence, by lenders, and occasionally by a court deciding whether the board was informed and deliberate when it made a decision. For that audience the standard is specific: the minutes should show that a quorum was present, that the board received information, that it considered it, and exactly what it resolved. They should not read like a transcript, and they should not contain anything that did not happen.

That last point is where drafting from a deck goes wrong. A board deck is a proposal. It says "the board is asked to approve the budget"; it cannot say that the board did. A draft that turns every request in the deck into "the board approved" produces minutes that look finished and may be false, in a document people sign. The right draft fills in everything the deck does establish, which is most of the page, and marks every outcome as unconfirmed until notes, a transcript, signed resolutions or the secretary say otherwise.

Consistency is the other reason. Minutes that change format, level of detail and naming from meeting to meeting look careless to the people who review them in bulk. Drafting each set from the same template and the last approved set removes that.

## Inputs

**Required:**
- The board deck or board pack for the meeting. It can be attached, or pulled from connected file storage if the user names the company and meeting.
- The attendee list: directors, observers, officers and guests present, and how they attended (in person, video, phone). A calendar invite is a list of invitees, not of attendees; use it only as a starting point to confirm.
- The meeting's identity: company, date, and whether it was a regular or special meeting.

**Optional but high-value:**
- The agenda, and the notice of meeting if the format records it
- Notes or a transcript from the meeting. These are the only sources for outcomes, votes, discussion points and anything decided that was not in the deck
- Draft or signed resolutions, and any written consents
- The prior meeting's approved minutes, for format and for the "approval of prior minutes" item
- Arrival and departure times for anyone who joined late or left early

**Set once in setup (step 0):** each company's board (directors, observers, officers, secretary, chair), quorum and voting rules, the house format and level of detail, the naming convention, and where drafts are saved.

**Missing-input behavior:** A deck and an attendee list are enough for a first draft with marked placeholders. If there is no attendee list, ask once; if the user wants a draft anyway, list the saved roster under attendance with every name marked **[CONFIRM: present?]**. With no notes or transcript, every resolution carries **[CONFIRM: outcome and vote]** and the draft says at the top that outcomes were not available. With no quorum rule saved or supplied, state the number of directors present and mark quorum **[CONFIRM]**. Never infer a vote, an approval or an attendee from the fact that an item was on the agenda.

## How it works

### 0. First-run setup (once per company, then only when asked)

Run setup the first time the skill is used for a company, or when the user says "set up board-minutes-drafter" or "change my board-minutes-drafter settings". Look for a saved settings file first (`board-minutes-drafter-settings.md`, in the project's files or the company's board folder). If it has an entry for this company, read it and skip setup.

Setup is one short round of questions, each with a default the user can accept; "none" is a valid answer to any of them:

1. **Detect before asking.** If prior approved minutes are attached or findable in connected file storage, read them and pre-fill the company's legal name, the board roster, the format, the level of detail and the naming convention, for confirmation.
2. **Ask, in one message:**
   - **The board:** directors (and who appointed them, if the format records it), observers, the officers who usually attend, the chair and the secretary. Default: taken from the prior minutes or the attendee list, marked unconfirmed.
   - **Quorum and voting:** the quorum, the majority required, and any matters needing a special majority or investor consent, as set out in the governing documents. Default: none saved; quorum and required majority are then marked [CONFIRM].
   - **Format and level of detail:** match the prior minutes (default when they exist), or the built-in short-form format below. Short-form records what was presented and what was resolved; long-form adds a summary of discussion.
   - **Naming convention:** full names, "Mr./Ms. Surname", or initials. Default: full name and role on first mention, surname after.
   - **Individual votes:** record the outcome only ("unanimously", "by majority"), or name dissents, abstentions and recusals. Default: outcome only, with dissents, abstentions and recusals always named.
   - **Where drafts go:** a folder in connected file storage, or returned in the conversation (default); Word or Markdown.
3. **Save the settings** to `board-minutes-drafter-settings.md` in plain language the user can edit, one section per company. If nothing persistent can be written, show the settings as a short block and tell the user to paste it into their project instructions.
4. **Continue straight into the minutes** if the user gave a deck with the setup request.

On every later run: read the settings and never re-ask. The saved roster says who sits on the board, never who attended a given meeting. Setup never blocks a first run: if the user says "skip setup", draft in the built-in format with [CONFIRM] placeholders.

### Steps for each meeting

1. **Establish the frame.** Company legal name, type of meeting, date, time, place or medium, who chaired and who acted as secretary. Attendance in three groups: directors present, directors absent, and others present by invitation, each with role. Record anyone who joined late or left early against the item where it happened, because it can change quorum for that item.
2. **State quorum.** Count directors present against the saved rule and say whether a quorum was present. If the rule is not saved, give the count and mark it [CONFIRM].
3. **Build the item list from the agenda, or from the deck's sections if there is no agenda,** and say which was used. Standard opening and closing items (call to order, approval of prior minutes, any other business, adjournment) are included when the house format has them.
4. **Write each report as presented.** For every agenda item: who presented, the title of the materials, and two to four sentences on what the report covered, drawn from the deck. Use neutral verbs: presented, reported, reviewed, noted. Do not copy tables of figures into the minutes; refer to the deck by title and date and record that it was provided to the board.
5. **Add discussion only from notes or a transcript.** In short-form, record that discussion took place and any specific request or direction the board gave. In long-form, summarize the main points without attributing remarks to individuals, unless the house format attributes them. With no notes or transcript, write "[CONFIRM: discussion and any direction given]" under the item and nothing more.
6. **Draft the resolutions.** Find every decision the deck asks the board to make (approve, adopt, authorize, ratify, appoint) and draft each in resolution form, using the deck's own description and figures for what is being approved. Then record the outcome:
   - from signed resolutions, notes or a transcript where they establish it, including amendments made at the meeting, since what was voted on is often not what was proposed;
   - otherwise as **[CONFIRM: outcome and vote]**.
   Decisions recorded in the notes that were not in the deck are added the same way. Dissents, abstentions and recusals are named, with the stated reason for a recusal.
7. **Record conflicts and recusals** disclosed at the meeting, and any item for which a director left the room.
8. **Record executive or closed session** only as having been held: who remained, the time it began and ended, and any resolution passed in it. No account of the discussion.
9. **Extract action items:** task, owner, due date if stated. Only what was assigned; a task with no owner is listed as **[unassigned at meeting]**.
10. **List the materials** provided to the board, with titles and dates, as an attachment list.
11. **Close the record:** time of adjournment, date of the next meeting if set, and signature lines for the chair and secretary in the house format.
12. **Put a confirmation list at the top of the draft:** every [CONFIRM] marker in one numbered list, so the secretary can clear them in one pass. Save the draft where setup says, as a new file.

## Output format

The skeleton is a default; when setup holds the company's own format, follow that instead, including its headings and resolution wording.

Length follows the substance: cover what the task needs and leave out filler sections, restated summaries, and boilerplate. Short-form minutes for a regular meeting usually run two to four pages.

```
DRAFT — not approved — for review by the secretary and counsel
To confirm before circulation:
1. [each CONFIRM marker, with the item it sits under]

# Minutes of a [regular / special] meeting of the Board of Directors of [Company legal name]
Held on [date] at [time], [place / by video conference]

## Attendance
Directors present: [name, role; "by video" where relevant]
Directors absent: [name]
Also present by invitation: [name, title]
Chair: [name] | Secretary: [name]

## Call to order and quorum
[The Chair called the meeting to order at [time] and noted that a quorum was present.]

## Approval of prior minutes
[The minutes of the meeting held on [date] were approved. [CONFIRM: outcome]]

## [Agenda item title]
[Name, title] presented [report title]. [Two to four sentences on what was covered.]
[Discussion ensued. / The Board requested that management [direction]. / [CONFIRM: discussion and any direction given]]

## Resolutions
**[Short title]**
RESOLVED, that [the matter approved, with amounts and documents identified].
Outcome: [approved unanimously / approved by majority / deferred / not approved / [CONFIRM: outcome and vote]]
[Dissent, abstention or recusal by name, with stated reason for any recusal.]

## Conflicts and recusals
[Disclosures made, or "None disclosed."]

## Executive session
[Held from [time] to [time] with [who remained] present. No resolutions were passed. / Not held.]

## Action items
| Action | Owner | Due |
|---|---|---|

## Materials provided to the Board
- [Title, date]

## Adjournment
[There being no further business, the meeting was adjourned at [time]. The next meeting is scheduled for [date].]

______________________          ______________________
Chair                           Secretary
```

## What minutes are for, and what they should leave out

- **A record of actions, not of conversation.** The reader needs to know what the board was told and what it decided. Who said what, in what tone, is not part of that and creates risk for no benefit.
- **Evidence the board was informed.** Naming each report, who gave it and what materials were provided is what shows directors acted on information. This is the part a deck supports fully, and it should be complete.
- **Neutral language.** "Presented", "reviewed", "discussed", "resolved". Adjectives and characterizations ("a heated debate", "strong results", "concerns were dismissed") do not belong in minutes.
- **Resolutions precise enough to stand alone.** Someone reading only the resolution should know what was approved: the amount, the counterparty, the document and its date. "The board approved the proposal" is not a resolution.
- **Legal advice noted, not described.** When counsel advised the board, record that the board received advice from counsel on the subject and stop there. Summarizing the advice can put privilege at risk; counsel decides how it is recorded.
- **Executive session recorded as held.** Times, who stayed, and any formal action. Nothing else.
- **Quorum item by item.** A director who leaves before a vote may take quorum with them, and a recused director may not count toward it. Arrival and departure times are part of the record.
- **Dissent and abstention on request or by rule.** A director is entitled to have a dissent recorded, and recusals for conflict are always recorded.
- **The same shape every time.** Same headings, same naming, same level of detail as the last approved set. A change in format is noticed by the people who read minutes in sequence.
- **One record.** Once minutes are approved they are the record. Whether drafts and personal notes are kept is a matter for the company's retention policy and its counsel, not for the drafter.

## Guardrails

- **Never record a decision the materials do not establish.** A request for approval in the deck is drafted as a resolution with its outcome marked [CONFIRM]. Approval, vote counts and unanimity come only from signed resolutions, notes, a transcript, or the user stating them.
- **Never record an attendee who was not confirmed.** Attendance comes from the attendee list for this meeting. Rosters and calendar invites are prompts for confirmation, not evidence.
- **Nothing is added to make the minutes look complete.** No invented discussion, no assumed motion and second, no adjournment time that was not given. A blank that is marked can be filled in a minute; an invented line can end up signed.
- **Figures in a resolution are quoted from the deck or the resolution text,** with the document and page, and are not recomputed, rounded or updated.
- **The draft says it is a draft.** It carries the DRAFT header and the confirmation list until the secretary clears them, and it becomes the record only when the board approves it.
- **Not legal advice.** Corporate formalities, consent requirements, what the governing documents require the board to approve, and how privileged matters are recorded differ by jurisdiction and by company. The secretary and the company's counsel review every set before it is circulated or signed.
- **Drafts are saved as new files.** The skill does not edit, replace, move or delete approved minutes, signed resolutions or board materials. If the save location can't be reached, return the draft in the conversation and say which system was unavailable.
- **Confidentiality:** board materials contain the company's most sensitive information, including matters that may be privileged. Assume a firm-approved AI environment and keep the output to the people entitled to the board's papers.

## Example prompts

> "Attached is the Q3 board deck for [company] and the list of who attended. Draft the minutes in our usual format and give me the list of things I need to confirm."

> "Here's the board deck, the agenda and my notes from the meeting: [paste]. Draft the minutes. The budget was approved with one abstention and the acquisition item was deferred to a special meeting."

> "Set up board-minutes-drafter for [company]. Five directors, quorum is three, I'm the secretary. Match the format of the attached minutes from the last meeting, record outcomes without naming individual votes, and save drafts as Word files in the 'Board / Minutes / Drafts' folder."

> "We held a special meeting by video on Tuesday to approve the refinancing. Attached are the lender presentation and the signed resolutions. Draft minutes that match the resolutions exactly."

## Works well with

Use **ic-minutes-generator** instead for the firm's own investment, valuation or credit committee, where a balanced account of the discussion and dissent is the point of the record. **reporting-pack-digest** reads the financials the board was shown, and its digest helps the secretary describe the CFO's report accurately. Where the meeting was recorded and a general follow-up is wanted alongside the formal record, **call-transcript-followup** produces it; where nothing was recorded, **no-recording** turns the secretary's recollection into notes this skill can then draw outcomes from.
