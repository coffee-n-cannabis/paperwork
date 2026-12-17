# OSINT report

The report from an [exposure check](../jobs/osint/exposure-check.md), a [footprint review](../jobs/osint/footprint-review.md) or an [impersonation check](../jobs/osint/impersonation-check.md). Public sources only, under the scope form's "OSINT only" rules.

```
CASE     The dates of the search. Times are in UTC.
JOB      Exposure check, footprint review or impersonation check
CLIENT   You. For a footprint review, the person it is about
SUBJECT  Who or what was searched for, as the scope and consent forms set
SOURCES  The kinds of source used, from the scope form
CHECKED  Who reviewed this report, and when
```

## The short version

One paragraph, worst first. What to do this week.

## How bad is bad

| Rating | Meaning |
|---|---|
| High | Could be used to harm you, find you, or get in, now |
| Medium | Helps someone who is already trying |
| Low | Small on its own, but adds to a picture |
| Info | Worth knowing. No harm on its own. |

## The findings

One section per finding, most serious first.

### O1. A title that says what was found

| Field | Entry |
|---|---|
| Rating | ____ |
| Where we found it, and when (UTC) | ____ |
| What it shows | ____ |
| Why it matters | ____ |
| How to remove it or shrink it | ____ |
| How to check it is gone | ____ |

## What we did not look at

The sources we left out, and why. A quiet result from a source we did not search is never implied.

## What we kept

What we saved (screenshots, records), where, and when it is deleted. It is personal data and is handled as the [scope form](../forms/03-scope.md) says.
