# Findings report

The skeleton of the report you get at the end of a security job. The case notes in [`field-notes`](https://github.com/coffee-n-cannabis/field-notes) are written from records of the same shape, with the client's name removed.

```
CASE     The dates of the work
JOB      The job, as its sheet names it
CLIENT   You
SCOPE    What was in, from the scope form
ACCESS   What we could read and what we could change
CHECKED  Who reviewed this report, and when
```

## The short version

One paragraph, worst first. What you should do this week.

## How bad is bad

| Rating | Meaning | Fix by |
|---|---|---|
| Critical | Someone could do serious harm now, with little effort, or already has | Today. We call you; we don't wait for this report. |
| High | Serious harm, but it needs skill, inside access, or an exploit that is not public yet | This week |
| Medium | Real harm in the right conditions, or a step towards something worse | This month |
| Low | Small harm, or hard to reach | When you next work on it |
| Info | Not a weakness. Worth knowing. | No date |

## The findings

One section per finding, most serious first.

### F1. A title that says what is wrong

| Field | Entry |
|---|---|
| Rating | ____ |
| Where | The file and line, the host, or the address |
| What we saw | The command and what it printed, or the log line. Never "it seemed". |
| Why it matters | What someone could do with it |
| How to fix it | ____ |
| How to check the fix | A command or a test you can run yourself |

## What this report does not prove

What we could not check, and why. A clean result for a part we did not test is never implied.

## Footprints

What our work left behind on your systems: logins in your logs, files, accounts, scans in your firewall log. Each with its time, and whether it is gone.

## Retest

Filled in at [close-out](07-close-out.md).
