# Restore drill

Blue team job. Your backups, restored for real before you need them.

## What it is

A backup that has never been restored is a hope. We take one of your backups, restore it somewhere safe, and check it: every file there, every checksum right, and the database loads and answers. Then we write down how long it took and what was missing.

## What you get

- The [restore drill record](../../templates/restore-drill-record.md), filled in.
- A list of what to fix in the backups.
- Your restore steps, written so that someone else could follow them on a bad day.

## What we need from you

- Read access to a backup.
- The keys or passwords to decrypt it, passed the way the [Data and AI](../../forms/02-data-and-ai.md) form sets.
- A scratch place to restore into: ours, or one of yours that is not live.

## The paperwork

1. [Intake](../../forms/01-intake.md)
2. [Data and AI](../../forms/02-data-and-ai.md)
3. [Scope and rules of engagement](../../forms/03-scope.md)
4. [Agreement](../../forms/05-agreement.md), signed
5. The [restore drill record](../../templates/restore-drill-record.md)
6. [Close-out](../../forms/07-close-out.md). The restored copy is deleted here unless you ask to keep it.

## Rules for this job

- We never restore over a live system. The backup itself is only read.

## What it does not cover

- Designing a new backup setup. That is an [infrastructure](../build/infrastructure.md) job, and it can follow from this one.

## Case notes

[Restoring a backup copy nobody had restored](https://github.com/coffee-n-cannabis/field-notes/blob/main/notes/2026-11-08-restore-drill.md): 188,416 entries decrypted with every checksum matching, after the first try returned nothing at all.
