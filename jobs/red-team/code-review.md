# Code review

Red team job. We read what you are about to ship, before it ships.

## What it is

A security read of source code: one change before it merges, a feature, or a whole small project. We look for the bugs that let someone in, take data or take over: injection, missing or broken access checks, unsafe file handling, secrets in the code, and risky dependencies.

## What you get

- A [findings report](../../forms/06-findings-report.md), with the file and line for each finding.
- Where we can, a test that fails on the bug, so a fix can be checked against it.
- The results of a dependency audit, and what to update.

## What we need from you

- Read access to the code, and how to build it and run its tests.
- What the code is for, who uses it, and what it must never let happen.

## The paperwork

1. [Intake](../../forms/01-intake.md)
2. [Data and AI](../../forms/02-data-and-ai.md). This one matters for code: it settles which models, if any, may read it.
3. [Scope and rules of engagement](../../forms/03-scope.md)
4. [Agreement](../../forms/05-agreement.md), signed
5. [Findings report](../../forms/06-findings-report.md)
6. [Close-out](../../forms/07-close-out.md)

No permission to test, unless the scope also covers the running system.

## Rules for this job

- We read and run your code on our own machines, never against your live systems, unless the scope says so. If it does, [permission to test](../../forms/04-permission-to-test.md) applies.

## What it does not cover

- A test of the running system. That is a [pentest](pentest.md).
- The design as a whole. That is a [threat model](../blue-team/threat-model.md).

## Case notes

[Four hangs our script counted as catches](https://github.com/coffee-n-cannabis/field-notes/blob/main/notes/2026-12-planted-faults.md): a publish script that writes as root, read cold by two reviewers.
