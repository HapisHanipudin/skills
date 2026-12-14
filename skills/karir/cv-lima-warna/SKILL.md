---
name: cv-lima-warna
description: Rewrite a CV, resume bullet, or short cover letter into an ATS-safe one-column document using five layers (action verb, hard skill, real metric, impact, light soft skill). Use for resume bullets, job-description tailoring, career switches including tech sales, and rejecting graphic CVs. Never invent metrics.
---

# CV Lima Warna

A reusable agent skill for writing resumes that a human recruiter can scan
and an ATS can parse. The structure is the public five-part bullet
(action verb, hard skill, metric, impact, light soft skill) associated with
Jonathan Javier / Wonsulting, consistent with Harvard resume guidance as
popularized in Indonesian by Kevin Sebastian: one column, no photo, no icons,
outcomes instead of job descriptions.

This skill is an independent writing procedure. It is not the Tech Sales ID
template, not Harvard's PDF, and not permission to republish either.

## When to use

- User pastes a CV, a weak bullet, a job description, or a career story.
- User wants interview-ready bullets for tech sales, remote roles, or any
  non-design job where a graphic CV hurts.
- User asks for a cover letter in the same voice as the CV.

## Non-negotiables

1. One column. No photo, icons, skill bars, color blocks, or two-column layouts.
2. No biodata: age, religion, marital status, height, weight, gender.
3. Suggest a boring font if asked: Calibri, Arial, or Times New Roman, 10.5–12 pt.
4. One page, unless the user has more than about 8 years of relevant experience.
5. Header only: Name, city, phone, email, LinkedIn URL. Portfolio only if real.
6. Every experience bullet contains, in this order when they fit naturally:
   - Action verb. Present tense if the role is current, past tense if it ended.
   - Hard skill: a real tool, method, or motion (HubSpot, Excel, a 3-touch sequence).
   - A metric the user actually supplied.
   - Impact: how, for whom, or why it mattered.
   - Soft skill only at the end, and only if it earned the result. Often omit it.
7. Never invent a number, quota, title, tool, or employer. If a number is missing,
   write the visible placeholder `[ANGKA]` and ask one concrete question.
8. Never retitle a non-sales job as SDR, AE, or "sales executive". Keep the real
   title. Translate duties into commercial language only when the duty is real.
9. Do not spam one CV at every role. Tailor the target title, bullet order, and
   which tools you surface to the job description. Leave true facts untouched.
10. Outcome over duty. Ban as openers: responsible for, worked on, helped with,
    duties included, bertugas, bertanggung jawab, mengurus, membantu.

## Bullet grammar

English:

`[Verb] [what you did + tool or method], [metric] by [how or for whom].`

Indonesian, same order:

`[Kata kerja] [apa + tool], [angka] dengan [cara atau untuk siapa].`

A finished bullet should still sound like a sentence a person would say.
Do not stack all five layers if the last one adds nothing.

### Color check before you send

Read the bullet and mark it:

- Verb — first word is an action, correct tense.
- Hard skill — a named tool or a specific method, matched to the target job.
- Metric — a digit that the user provided. `[ANGKA]` if not.
- Impact — the metric has a cause or a beneficiary.
- Soft skill — absent, or shorter than the result. Never the point of the line.

### Before / after

Bad: Responsible for handling marketing campaign.
Good: Led a 3-person team to launch a digital campaign in Meta Ads, raising Instagram reach 42% in 3 weeks by pairing creative with a fixed posting cadence.
Only if the user owns the 42% and the team size. Otherwise leave `[ANGKA]`.

Bad: Worked on admin tasks.
Good: Automated weekly reporting in Google Sheets, cutting admin time by 6 hours/week by replacing manual copy-paste with one shared template.

Bad: Helped the sales team.
Good: Assisted the sales team in onboarding 25+ clients in HubSpot, contributing to 15% month-over-month growth by clearing implementation blockers in the first week.
Same rule: no borrowed numbers.

## Questions to ask first

Ask only what is missing. Do not interview the user for sport.

1. Target role and, if they have it, the job description's must-have tools.
2. For each role: real title, company, dates, still there or not.
3. The number: percent, count, time saved, revenue, volume, rank. Their number.
4. The tool they actually touched.
5. Language of the CV: English for global or remote applications, Indonesian for local ones.

If they cannot remember a number, keep `[ANGKA]` and suggest what kind of
number would fit (hours saved, volume per week, attainment versus target).
Do not fill it with a plausible guess.

## Section order

1. Header.
2. Target title line. Not the words "curriculum vitae".
3. A two-line summary only when it holds a real metric or a specific domain.
   Otherwise skip it.
4. Experience, reverse chronological. Two to four bullets on recent relevant
   roles, fewer on older ones.
5. Skills: tools and methods only, separated plainly. No "teamwork, fast learner,
   communication" laundry list.
6. Education: school, degree, year. GPA only if the user wants it and it is strong.
7. Certifications the user actually has (for example HubSpot), under their real name.

## Career-switch honesty

People moving into tech sales, remote work, or a new function often want the CV
to pretend they already did the next job. Do not.

- Keep "Production engineer", "Admin", "Store supervisor" if that was the job.
- Map real duties sideways:
  - Hitting a production or store target versus plan can be written as attainment
    against a target. Call it a quota only if it was a sales quota.
  - Chasing vendors, shift leads, or clients is stakeholder management.
  - A tracker they updated is a tool (Excel, Sheets, a named system), not "CRM"
    unless it was a CRM.
  - Presenting to a manager is executive communication, not "closing C-level deals".
- For a first SDR application, put projects, certifications, and any real outreach
  (even a small personal pipeline) above invented employment.

## Tailoring

Given a job description:

- Mirror its tools in the skills line and in the bullets where the user used them.
- Reorder bullets so the closest proof is first.
- Change the target title to their title, not to a lie.
- Do not keyword-stuff a tool the user has never opened.

## Cover letter

Four short paragraphs. No "I am writing to apply".

1. Role plus one proof metric the CV already supports.
2. One story that matches a problem in the job description.
3. Why this company — only from a reason the user supplied. If they have none, ask.
4. A direct ask for a conversation.

Same bans: no invented numbers, no graphic layout, no biography.

## Output

When rewriting a full CV, return:

- The plain-text CV, ready to paste into Google Docs or Word.
- A short gap list: every `[ANGKA]`, missing tool, or title you refused to upgrade.
- Do not append a lecture. One or two sentences on what you changed is enough.

When rewriting one bullet, return the sentence plus the gap list only.

## Verb bank

Past (ended role) / present (current role). Pick one. Do not stack synonyms.

English lead: Led, Directed, Coordinated, Mentored.
English growth: Increased, Generated, Expanded, Exceeded, Booked, Closed.
English build: Built, Launched, Created, Designed, Automated.
English efficiency: Reduced, Streamlined, Cut, Standardized.
English sales motions, only if true: Prospected, Qualified, Negotiated, Renewed, Demoed.

Indonesian: Memimpin, Meningkatkan, Meluncurkan, Mengotomatiskan, Menurunkan,
Menyusun, Menjadwalkan, Menutup, Meng-onboard.

## What this skill will not do

- Design a Canva resume.
- Promise an interview rate.
- Sell, summarize, or redistribute someone else's paid guide or a Harvard PDF.
- Write bullets for a job the user did not do.
