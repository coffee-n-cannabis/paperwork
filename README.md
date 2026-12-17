# Paperwork

Every job we offer, and every form it uses, in the order a job uses them. Read them before you hire us. If a line in one of them would stop you signing, tell us before the job starts. Afterwards a form changes only if both of us agree to the change in writing.

## The order of a job

| Step | Form | Who fills it in | What it settles |
|---|---|---|---|
| 1 | [Intake](forms/01-intake.md) | You | What you need, by when, and what you can spend |
| 2 | [Data and AI](forms/02-data-and-ai.md) | Both of us, on the first call | Where your code and data go, and how AI is used on your job |
| 3 | [Scope and rules of engagement](forms/03-scope.md) | Both of us | What is in, what is out, how we work, and when we stop |
| 4 | [Permission to test](forms/04-permission-to-test.md) | You, signed | Written permission for security testing, from someone who can give it |
| 4 | [OSINT consent](forms/osint-consent.md) | Each person reviewed, signed | For a footprint review: agreement from the person it is about |
| 5 | [Agreement](forms/05-agreement.md) | Both of us, signed | Price, ownership, confidentiality, and how the job ends |
| 6 | [Findings report](forms/06-findings-report.md) | Us | What we found, the evidence, how to fix it, and how to check the fix |
| 7 | [Close-out](forms/07-close-out.md) | Both of us | The retest, the hand-over, and what happens to your data |
| Any time | [Incident first call](forms/incident-first-call.md) | You, or us with you | Something is wrong right now |

Smaller jobs use fewer forms. A code review or a build has no permission to test. No job skips Data and AI: it is settled before you send us anything that matters. Each job's own sheet, below, lists the forms it uses.

## Kinds of job

One sheet per job: what it is, what you get, what we need from you, the paperwork, its rules, and what it does not cover. Where we have published a case, the sheet and this table link it.

Red team here means testing as an attacker would, with your permission: pentests, attack-surface checks, code review and reversing. We don't run long covert campaigns.

| Team | Job | In one line | Published case |
|---|---|---|---|
| Red team | [Pentest](jobs/red-team/pentest.md) | We break in with your permission, then show you how we did it |  |
| Red team | [Attack surface check](jobs/red-team/attack-surface.md) | Everything of yours the internet can reach, found and tested from outside |  |
| Red team | [Code review](jobs/red-team/code-review.md) | We read what you are about to ship, before it ships | [Four hangs our script counted as catches](https://github.com/coffee-n-cannabis/field-notes/blob/main/notes/2026-12-planted-faults.md) |
| Red team | [Reversing](jobs/red-team/reversing.md) | What a program does when there is no source to read |  |
| Blue team | [Hardening review](jobs/blue-team/hardening-review.md) | We read what you run, config by config, and close what does not need to be open | [The tunnel made the whole internet look local](https://github.com/coffee-n-cannabis/field-notes/blob/main/notes/2026-09-10-the-tunnel-made-everyone-local.md) |
| Blue team | [Threat model](jobs/blue-team/threat-model.md) | Who would come for it, how, and what to fix first |  |
| Blue team | [Detection](jobs/blue-team/detection.md) | Logs and alerts that wake the right person when something is wrong |  |
| Blue team | [Compromise check](jobs/blue-team/compromise-check.md) | Has anyone been in? Checked from inside and from outside | [Has anyone been in this box?](https://github.com/coffee-n-cannabis/field-notes/blob/main/notes/2026-11-22-has-anyone-been-in.md) |
| Blue team | [Restore drill](jobs/blue-team/restore-drill.md) | Your backups, restored for real before you need them | [Restoring a backup copy nobody had restored](https://github.com/coffee-n-cannabis/field-notes/blob/main/notes/2026-11-08-restore-drill.md) |
| Blue team | [Incident response](jobs/blue-team/incident-response.md) | Something is wrong right now. We help contain it, keep the evidence, and write down what happened |  |
| Blue team | [Tabletop exercise](jobs/blue-team/tabletop.md) | A practice incident on paper, so the first real one is not the first |  |
| OSINT | [Exposure check](jobs/osint/exposure-check.md) | What a stranger can learn about your organisation without touching your systems |  |
| OSINT | [Footprint review](jobs/osint/footprint-review.md) | For people at risk: what a hostile stranger could find about you, and how to shrink it |  |
| OSINT | [Impersonation check](jobs/osint/impersonation-check.md) | Lookalike domains and fake accounts using your name, found and reported |  |
| Build | [Software](jobs/build/software.md) | Tools, services and web applications, written for the job and tested | [Four hangs our script counted as catches](https://github.com/coffee-n-cannabis/field-notes/blob/main/notes/2026-12-planted-faults.md) |
| Build | [Infrastructure](jobs/build/infrastructure.md) | Servers, networks, and backups that have been restored at least once | [One database setting was wearing out a drive](https://github.com/coffee-n-cannabis/field-notes/blob/main/notes/2026-09-12-one-setting.md) |
| Build | [Self-hosting](jobs/build/self-hosting.md) | Your chat, your files and your code, on machines you control |  |

OSINT work uses public sources only, and only on you: your organisation, or a person who has signed the consent form. We confirm who you are before we start. The full rules are in the scope form's "OSINT only" section.

## What you get at the end

The templates for what each job hands over:

- [Findings report](forms/06-findings-report.md), for security testing and reviews
- [Hardening checklist](templates/hardening-checklist.md)
- [Threat model](templates/threat-model.md)
- [Detection plan](templates/detection-plan.md)
- [Restore drill record](templates/restore-drill-record.md)
- [Incident report](templates/incident-report.md)
- [Tabletop exercise](templates/tabletop-exercise.md)
- [OSINT report](templates/osint-report.md)

## How to use them

- Copy a form, fill in what you can, and mail it to [info@coffee-n-cannabis.com](mailto:info@coffee-n-cannabis.com). "Don't know" is an answer. Or fill it in with us on a call.
- If a form holds anything sensitive, encrypt it to our key: [`pgp.asc`](https://coffee-n-cannabis.com/pgp.asc).
- Never put a password, a key or someone else's personal data in a form or a mail. The Data and AI form sets how secrets are passed, if the job needs any.
- A handle is fine on every form but one. Permission to test needs a named person or organisation with authority over the systems, and a way for us to check that authority. Testing a system without its owner's permission is a crime in most places.

## What these are not

These are plain-language templates, not legal advice. If your work needs a contract your own lawyer wrote, send it and we will read it.

## Copyright

All rights reserved: see [LICENSE](LICENSE). If you are hiring us, copy any form and fill it in for your job. Using them with your own clients needs our yes in writing. If a form was missing something you needed, tell us: [info@coffee-n-cannabis.com](mailto:info@coffee-n-cannabis.com).
