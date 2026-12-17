# Attack surface check

Red team job. Everything of yours the internet can reach, found and tested from outside.

## What it is

We map what the internet can see of you: domains and subdomains, open ports and services, login pages, admin panels, old test sites, and what each one gives away. Then we test each one from outside for the weaknesses an attacker would try first.

This touches your systems: we scan them. That is the difference from an [exposure check](../osint/exposure-check.md), which uses public sources only. Because it touches them, it needs permission to test.

## What you get

- A list of everything we found reachable: what it is, what it runs, and who should own it. The ones nobody on your side knew about are marked.
- A [findings report](../../forms/06-findings-report.md) for the weaknesses, each rated, with how to fix it and how to check the fix.
- A retest at [close-out](../../forms/07-close-out.md).

## What we need from you

- Your domains, and the address ranges that are yours.
- The names of your DNS, hosting and cloud providers.
- Written permission for everything in scope.

## The paperwork

1. [Intake](../../forms/01-intake.md)
2. [Data and AI](../../forms/02-data-and-ai.md)
3. [Scope and rules of engagement](../../forms/03-scope.md), including its "Security testing only" section
4. [Permission to test](../../forms/04-permission-to-test.md), signed
5. [Agreement](../../forms/05-agreement.md), signed
6. [Findings report](../../forms/06-findings-report.md)
7. [Close-out](../../forms/07-close-out.md), with the retest

## Rules for this job

- We scan only addresses you have confirmed are yours. Anything we find that may belong to someone else is reported to you, not tested.
- Scans are paced so they don't load your services, and they come from the source addresses on the scope form.

## What it does not cover

- Anything inside your network that the internet can't reach.
- A full test of each service we find. That is a [pentest](pentest.md).

## Case notes

No published case yet. The closest is [The tunnel made the whole internet look local](https://github.com/coffee-n-cannabis/field-notes/blob/main/notes/2026-09-10-the-tunnel-made-everyone-local.md), a hardening review of DNS and tunnels in front of 44 public hostnames: their configuration read with read-only API access, then each hostname asked, as a stranger would, what it gives away.
