# skills

Agent skills for the skills CLI. Two catalogs, no `SKILL.md` in the catalog folder itself (a file there would hide the skills inside it).

Install the whole pack:

```bash
npx skills add HapisHanipudin/skills -y
```

Or one skill. The name is the skill, not the folder:

```bash
# karir
npx skills add HapisHanipudin/skills --skill cv-lima-warna -y
npx skills add HapisHanipudin/skills --skill sertifikat-hubspot -y
npx skills add HapisHanipudin/skills --skill linkedin-tech-sales -y
npx skills add HapisHanipudin/skills --skill teknis-sdr -y
npx skills add HapisHanipudin/skills --skill siap-interview -y

# decks
npx skills add HapisHanipudin/skills --skill deck -y
npx skills add HapisHanipudin/skills --skill deck-pitch -y
npx skills add HapisHanipudin/skills --skill deck-stage -y
npx skills add HapisHanipudin/skills --skill deck-print -y
```

| Skill | Catalog | What it refuses to invent |
| --- | --- | --- |
| cv-lima-warna | karir | Metrics, titles, and tools on an ATS CV |
| sertifikat-hubspot | karir | Quota or CRM-admin experience from a free Academy exam |
| linkedin-tech-sales | karir | A second, more ambitious biography than the CV |
| teknis-sdr | karir | Reply rates and meetings from a practice sequence |
| siap-interview | karir | STAR stories that the CV cannot support |
| deck | decks | Figures, prices, dates, names, and any assumption of a host or repo |
| deck-pitch | decks | A price, an unagreed fee, or a status written as "almost done" |
| deck-stage | decks | Headcounts, dates, and links that were not supplied |
| deck-print | decks | Worked examples and steps that are not in the source |
