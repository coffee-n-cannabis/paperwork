# Hardening review

Blue team job. We read what you run, config by config, and close what does not need to be open.

## What it is

A review of your servers, containers, accounts, DNS and mail settings against a known-good baseline, then the changes to get there. It covers the things that are boring until they are not: who can log in and how, what listens on the network, what runs as root, whether updates happen, and whether anyone could send mail as you.

## What you get

- A [findings report](../../forms/06-findings-report.md), worst first.
- The [hardening checklist](../../templates/hardening-checklist.md), filled in for each system.
- The changes, if you want us to make them, each with a written way to undo it.

## What we need from you

- The list of systems, and an account on each that only reads, with sudo for the read-only commands on the checklist. Docker access is the same as root, so we ask for it only if containers are in scope. Or you run the commands and send us what they print.
- The person to ask before anything is changed.

## The paperwork

1. [Intake](../../forms/01-intake.md)
2. [Data and AI](../../forms/02-data-and-ai.md)
3. [Scope and rules of engagement](../../forms/03-scope.md)
4. [Permission to test](../../forms/04-permission-to-test.md), only if the scope includes scanning
5. [Agreement](../../forms/05-agreement.md), signed
6. [Findings report](../../forms/06-findings-report.md) and the [hardening checklist](../../templates/hardening-checklist.md)
7. [Close-out](../../forms/07-close-out.md)

## Rules for this job

- The review only reads. Every change is agreed first, made in the hours on the scope form, and has its way back written down before it is made.

## What it does not cover

- Proving that a weakness can be used to get in. That is a [pentest](../red-team/pentest.md).

## Case notes

[The tunnel made the whole internet look local](https://github.com/coffee-n-cannabis/field-notes/blob/main/notes/2026-09-10-the-tunnel-made-everyone-local.md): an admin API open to anyone, a mail-spoofing gap and a firewall rule that matched too much, found in one audit.
