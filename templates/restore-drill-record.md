# Restore drill record

What a [restore drill](../jobs/blue-team/restore-drill.md) restored, how long it took, and what was missing.

```
DRILL    The date. Times are in UTC.
BACKUP   What was backed up, from which date, and where it is kept
TARGET   Where it was restored to. Never over a live system.
BY       Who ran the drill
```

## Steps

| Step | Started | Finished | What happened |
|---|---|---|---|
| Fetch the backup | ____ | ____ | ____ |
| Decrypt it | ____ | ____ | ____ |
| Restore the files | ____ | ____ | ____ |
| Load the database | ____ | ____ | ____ |
| Start the service and use it | ____ | ____ | ____ |

## Checks

| Check | Expected | Found | Pass or fail |
|---|---|---|---|
| Number of files or entries | ____ | ____ | ____ |
| Checksums | ____ | ____ | ____ |
| Database loads, and its tables and row counts match | ____ | ____ | ____ |
| A sample of real records compared with the live copy | ____ | ____ | ____ |

## What was missing or wrong

____

## Time to restore, start to finish

____

## How to do it again

The steps, written for someone who has never done it, on a bad day. Where each key comes from, by name, never the key itself.

## Next drill

____
