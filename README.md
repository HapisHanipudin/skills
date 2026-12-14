# skills

Agent skills for the skills CLI. Two catalogs:

```text
skills/karir/    CV, LinkedIn, a certificate, SDR practice, interviews
skills/decks/    one HTML deck from a sentence or a source
```

A catalog folder has no `SKILL.md`. A file there would hide every skill inside it. Install by the skill name, not the folder (`--skill deck-pitch`, not `--skill decks/deck-pitch`). `--skill` also takes a glob, so `--skill 'deck*'` installs the deck catalog.

```bash
npx skills add HapisHanipudin/skills -y
```

## karir

For a tech-sales job or a career switch. Every skill reads the person's real CV and refuses a job they did not do.

| Skill | Use it for | Will not invent |
| --- | --- | --- |
| [cv-lima-warna](skills/karir/cv-lima-warna/SKILL.md) | An ATS CV, one bullet, or a short cover letter | Metrics, titles, tools |
| [sertifikat-hubspot](skills/karir/sertifikat-hubspot/SKILL.md) | Which free HubSpot Academy exam to take, and the line it earns | Quota, CRM-admin work, a sales job |
| [linkedin-tech-sales](skills/karir/linkedin-tech-sales/SKILL.md) | Headline, About, and Experience that match the CV | A second, more ambitious biography |
| [teknis-sdr](skills/karir/teknis-sdr/SKILL.md) | An ICP card, a short sequence, an opener, discovery questions | Reply rates, meetings booked, a quota |
| [siap-interview](skills/karir/siap-interview/SKILL.md) | A 60-second intro, STAR stories, questions to ask back | Stories the CV cannot support |

```bash
npx skills add HapisHanipudin/skills --skill cv-lima-warna -y
```

## decks

One HTML file a person can open by double-clicking. No repo and no host. A sentence is enough. A source (notes, a doc, a transcript, images) is the only place numbers come from. Missing facts stay `[TBD]` on the slide. Do not mix the shells.

| Skill | Pick it when | Will not invent |
| --- | --- | --- |
| [deck](skills/decks/deck/SKILL.md) | Start here, from a sentence or a source | Figures, prices, dates, names, a host |
| [deck-pitch](skills/decks/deck-pitch/SKILL.md) | The room must decide, approve, or hear a price | A price, an unagreed fee, "almost done" |
| [deck-stage](skills/decks/deck-stage/SKILL.md) | A briefing, a report, or a lesson they will also open on a phone | Headcounts, dates, links that were not supplied |
| [deck-print](skills/decks/deck-print/SKILL.md) | A PDF, a handout, or one slide per page | Examples and steps that are not in the source |

```bash
npx skills add HapisHanipudin/skills --skill 'deck*' -y
```

## License

[MIT](LICENSE).

