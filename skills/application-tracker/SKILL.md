---
name: application-tracker
description: Keep a record of every job application in one local CSV file - log applications, update stages, catch duplicates, find follow-ups that are due, and review what is working
---

# Application Tracker

## When to Use This Skill

Use this skill when the user wants to:
- Record a job they applied to, or are about to apply to
- Check whether they have already applied to a company or role
- Update an application after a reply, interview, offer or rejection
- See what needs a follow-up
- Review their job search so far
- Mentions: "log this application", "track my applications", "did I already apply", "I heard back from", "what should I follow up on", "how is my search going"

## Core Capabilities

- Log an application from a job posting, a link or a sentence
- Warn about duplicates before anything is added
- Move applications through a small, fixed set of stages
- List follow-ups that are due
- Summarize the search with honest numbers

## Core Principle

The tracker is only useful if it is true. Record what the user says or what the posting shows. Never guess a date, a stage or an outcome. Silence from an employer is "no reply yet", not a rejection.

## The Tracker File

Keep one file, `applications.csv`, in the user's project folder. If it does not exist, create it with this header:

```csv
company,role,status,applied_at,url,location,source,resume_version,last_update,next_action,next_action_date,notes
```

| Column | What goes in it |
|--------|-----------------|
| `company` | Employer name as written in the posting |
| `role` | Job title as written in the posting |
| `status` | One of the stages below |
| `applied_at` | `YYYY-MM-DD`, empty until the user has applied |
| `url` | Link to the posting |
| `location` | City, country, or Remote |
| `source` | Where the user found it: LinkedIn, referral, company site |
| `resume_version` | Resume file or version name that was sent |
| `last_update` | `YYYY-MM-DD` of the last change to this row |
| `next_action` | One short step, such as "Email recruiter" |
| `next_action_date` | `YYYY-MM-DD` |
| `notes` | Short facts only: salary range, contact name, what was discussed |

If the user already has a tracker with other columns, keep their columns and map to them. Do not rebuild their file.

### Stages

| Status | Use when |
|--------|----------|
| `saved` | Interested, not applied yet |
| `applied` | Application sent |
| `assessment` | Online test or take-home task received |
| `interview` | Any interview is scheduled or done |
| `offer` | Offer received |
| `rejected` | The employer said no |
| `withdrawn` | The user stopped the process |

## Step-by-Step Process

### 1. Log an application

1. Get the company and role. Ask only if one of them is missing.
2. Fill the other columns from the posting or the user's message. Leave a column empty when it is unknown.
3. Check for duplicates (below).
4. Use status `applied` only when the user says they applied. Otherwise use `saved`.
5. Show the new row in one line and save it.

### 2. Check for duplicates

Compare in this order:

1. **Same link:** ignore tracking parameters such as `utm_source`, `gh_src`, `ref` and `trk`. A match is the same application.
2. **Same company and same role:** ignore case and endings like "Inc", "Ltd" or "GmbH". Tell the user the date and status of the earlier one, then ask whether this is a new application.
3. **Same company, different role:** mention it, then continue.

### 3. Update a stage

1. Find the row. If two rows could match, ask which one.
2. Change `status` and `last_update`, and add a short dated note.
3. Clear `next_action` if it is done, and suggest the next one.
4. Never delete a row because of a rejection. The history is needed for the review.

### 4. Find follow-ups

List rows in this order:

1. `next_action_date` is today or earlier
2. `interview` with no update for 5 working days
3. `applied` with no update for 10 working days, and no follow-up in the notes yet

Suggest one follow-up for each application, not repeated ones. These day counts are a starting point: use the date the employer gave if there is one, or the user's own preference.

### 5. Review the search

Report counts first, then rates:

- Applications sent, by week
- Response rate = applications with any human reply or later stage / applications sent
- Interview rate = applications that reached `interview` or later / applications sent
- The same rates by `source` and `resume_version`

Do not draw conclusions from small groups. With fewer than about 20 applications in a group, give the counts and say that it is too early to compare.

A row keeps only its current status, so read the notes to see whether a `rejected` application reached an interview first.

## File Rules

- Quote a value that contains a comma, a quote or a line break, and double any quotes inside it.
- Before writing, read the current file again, so that edits the user made by hand are kept.
- Change only the rows you were asked about.
- Do not store passwords, ID numbers or other people's private details.
- If the project is a public Git repository, suggest adding `applications.csv` to `.gitignore`.

## Using Another Tracker (Optional)

The CSV file is the default and needs no account. If the user already keeps applications in another tool that their assistant is connected to, for example a Notion database or a job tracker with an MCP connector such as InterviewSeason, offer to record the application there as well or instead. Ask first, because this sends the data outside their computer. Use the duplicate check that tool provides, and do not claim something was saved until the tool confirms it.

## Examples

### Logging

**User:** "Applied to the Backend Engineer job at Northwind today through a referral, used resume v3."

❌ Before: a line in a chat that is lost next week

✅ After:

```csv
Northwind,Backend Engineer,applied,2026-03-02,,,referral,v3,2026-03-02,,,
```

> Logged Northwind, Backend Engineer, applied today by referral. Do you have the link to the posting?

### Duplicate found

> You already applied to Northwind for Backend Engineer on 2 March, and it is at `interview`. Is this a different opening?

### Update

**User:** "Northwind wants a call on Thursday."

> Northwind is now at `interview`, with the call on Thursday 12 March as the next action. Want to prepare with `interview-prep-generator`?

### Review with little data

✅ "12 applications, 3 replies, 1 interview. Two of the three replies came from referrals. That is too few to compare sources yet."

❌ "Referrals work 4x better, so stop applying on job boards."

## Edge Cases

- **The user pastes many applications at once:** show them as a table, mark possible duplicates, and save after one confirmation.
- **The posting is gone:** keep the row and the link, and note the date it closed. It is not a rejection.
- **Same role reposted:** add a new row only if the user applied again.
- **Unclear date ("last week"):** ask for the day, or leave `applied_at` empty and put the user's words in the notes.
- **Recruiter agency:** use the end employer as `company` if it is known, and put the agency in the notes.

## Implementation Checklist

- [ ] Company and role are filled in and taken from the source
- [ ] Duplicate check done before adding a row
- [ ] Status is one of the seven stages
- [ ] Dates are `YYYY-MM-DD`, and unknown values are empty
- [ ] Every row has the same number of columns as the header
- [ ] Only the requested rows changed
- [ ] Next step suggested, once

## Related Skills

- `job-description-analyzer` - Decide whether a job is worth applying to
- `resume-version-manager` - Name and manage the versions used in `resume_version`
- `interview-prep-generator` - Prepare once an application reaches `interview`
- `offer-comparison-analyzer` - Compare applications that reach `offer`
