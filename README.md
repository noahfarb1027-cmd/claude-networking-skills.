# Networking Emails: a Claude skill for cold emails and thank-yous

A free [Agent Skill](https://agentskills.io/) (`SKILL.md`) for Claude, Claude Code and other agents that writes the two emails that decide student and early-career networking:

- **Cold emails** busy people answer: three short paragraphs (who you are, why them, a 15–20 minute ask) plus a two-sentence follow-up after 5–7 business days.
- **Thank-you emails** that name one specific thing from the call, paraphrased, sent within 24 hours.

**It never invents facts.** If a detail about the person, firm or conversation is missing, it leaves `XXX` for you to fill, because these emails go to real people. It drafts; it never sends.

## Install

```bash
npx skills add noahfarb1027-cmd/claude-networking-skills.
```

- **Claude Code:** copy `skills/networking-emails` into `~/.claude/skills/`.
- **Claude.ai / desktop:** zip the `networking-emails` folder, then Customize → Skills → Upload. Or grab the ready zip on [Gumroad](https://noahfarb.gumroad.com/l/networking-emails) (free).

## Use

> Cold email the head of growth at Acme AI, I'm a junior at State recruiting for product internships.

> Write a thank-you to Jordan, we talked about her move from banking to VC and she offered to look at my resume.

## Want the full recruiting system?

**[Recruiting Season OS](https://noahfarb.gumroad.com/l/recruiting-os)** is the paid 7-skill version: a networking CRM with a live dashboard, call notes → CRM logging (Granola, Otter, Zoom or pasted notes), "who do I owe a reply" tracking, target-company recruiting timelines, and an advice library.

## License

MIT for the skill in this repo.
