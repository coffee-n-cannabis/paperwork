# Scope and rules of engagement

What the job covers, and how it is done. Written together after the first call. Anything not written here is out of scope until both of us agree to add it.

| Field | Entry |
|---|---|
| Job | ____ |
| Version and date of this scope | ____ |
| Your contact, and a way to reach them fast | ____ |
| Our contact, and a way to reach them fast | ____ |
| Who tests or changes things (names or handles) | ____ |
| Where our testing comes from (source addresses, so you and your host can tell our traffic from an attack) | ____ |

## The result

| Field | Entry |
|---|---|
| What you have now | ____ |
| What it should be after the job | ____ |
| How we will both know it worked | ____ |
| What must stay true while we work (uptime, data, users) | ____ |
| Who looks after it once we are done | ____ |

## In and out

| In scope (list each system, repo, site or address exactly) | Out of scope |
|---|---|
| ____ | ____ |
| ____ | ____ |

## When

| Field | Entry |
|---|---|
| Start and end dates | ____ |
| Hours when testing or changes may run | ____ |
| Times to avoid (busy hours, launches, backups) | ____ |

## Security testing only

What we may do. Tick each one that is allowed.

- [ ] Read configuration and code
- [ ] Scan for open services and known weaknesses
- [ ] Try a found weakness, far enough to prove it and no further
- [ ] Guess passwords, only against accounts named here: ____________________
- [ ] Contact your people to test them (phishing, phone), only those named here: ____________________

Not done unless written here, in so many words:

- Anything meant to slow down or stop a service (denial of service)
- Reading, changing or copying real data beyond what proves a finding
- Testing any system that is not listed under In scope

## OSINT only

Public sources only, and only on you: your organisation, or a person who has signed the [OSINT consent](osint-consent.md) form.

Before we start, we confirm who you are. For an organisation: a mail from its own domain, or the contact on its public site, and the report goes only there. For a person: a video call with them alone, every time. A message from their account is not enough on its own, because the person they are worried about may be able to use it. The report goes only by a route they confirm on that call.

Tick each source that is allowed.

- [ ] Search engines, and public records and registries (domains, certificates, companies)
- [ ] Device search engines: services on your addresses that others have already found
- [ ] Breach-notification services, for addresses on your domains or the addresses you list
- [ ] Social media and forums, as any visitor sees them
- [ ] Code hosting and paste sites
- [ ] The hidden data in your own public documents

Never done, whatever is ticked:

- Using a false identity, or contacting anyone to get information
- Logging in with someone else's details, or getting past a privacy setting
- Buying data about people, or downloading leaked files
- Trying a found password anywhere. You are told, and you change it.
- Researching anyone who is not you and has not signed the consent form. Family, friends and colleagues who have not signed are never researched. They appear in a report only where something public of theirs gives you away, and then only as the source.
- Unmasking an anonymous account, or finding where anyone other than the person who signed lives or is. A footprint review does look for what the public can find about the person who signed, their own address included, only to tell them and help remove it.
- Researching the people behind a lookalike domain or a fake account. Its public records count as being about you; who runs it is for the platform or the police to find out.

What we find about people is personal data. It is kept encrypted, seen only by the people on the job, never sent to the rented AI model, and deleted at [close-out](07-close-out.md) unless the person it is about asks us in writing to keep it.

## When we stop and call you

We stop and call your contact straight away if:

- we find a sign that someone else is already in
- we find something rated Critical
- a test harms a live system or its data
- anything happens that this form did not plan for

## What we keep as evidence

| Field | Entry |
|---|---|
| What we keep (commands and their output, logs, screenshots) | ____ |
| How long, and where | Set on the [Data and AI](02-data-and-ai.md) form |

## Changes

A new request is a question until both of us agree its scope, price and date. Then it is added here as a new version, and the old version is kept.
