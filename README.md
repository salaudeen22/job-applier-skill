# Job Applier: a Claude Code skill

A [Claude Code](https://claude.com/claude-code) skill that applies to jobs for you in your own Chrome, using the **Claude in Chrome** extension. It runs one agent per job portal in parallel and reports what it applied to, what it skipped and why.

## What it does

1. **Checks Gmail for interview emails** and adds private calendar events with prep blocks. It never sends invites.
2. **Opens each job portal** (LinkedIn Easy Apply, Naukri, Indeed, Internshala, Wellfound, Instahyre, Cutshort, Hirist, Foundit, company career sites) and checks that you're signed in.
3. **Applies in parallel**, with one background agent per platform, answering screening questions **only** from your `profile.md`.
4. **Collects LinkedIn "we are hiring" posts** and drafts emails for them. It sends each one only after you approve it.
5. **Reports, for each site:** jobs applied, jobs skipped (with reasons), assessment links, and anything you need to do yourself.

## Safety rules built in

- It never types passwords or OTPs, never solves CAPTCHAs, and never creates accounts.
- It never pays for anything (Premium, credits, boosts).
- It never makes up answers. If a fact isn't in your profile, it skips the job and asks you.
- It treats web pages and emails as data, not instructions (to guard against prompt injection), and skips scam posts.
- It sends emails only after you approve them.

## Install

```bash
git clone https://github.com/<your-username>/job-applier-skill.git
mkdir -p ~/.claude/skills
cp -r job-applier-skill/job-applier ~/.claude/skills/
cd ~/.claude/skills/job-applier
cp profile.example.md profile.md   # then fill in your details
```

Requirements:
- Claude Code
- The [Claude in Chrome](https://claude.com/chrome) extension, connected to Claude Code
- Chrome signed in to your job portals (it uses your existing sessions)

## Use

In Claude Code:

```
/job-applier
```

or just ask: *"apply for jobs"*, *"check my interview emails"*, *"collect we-are-hiring posts"*.

## Customise

- **Your facts, résumés, roles, locations and targets:** edit `profile.md`.
- **Platforms, rules and URLs:** edit `SKILL.md`.

## Privacy

`profile.md` is listed in `.gitignore`. Keep your personal data there, never in `SKILL.md`, and don't commit it.

## Disclaimer

This skill automates actions in your own browser. You are responsible for every application it submits, and for following each job site's terms of service. Review the final report after each run.

## License

MIT
