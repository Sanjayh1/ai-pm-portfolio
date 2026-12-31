# PM Automation OS: testing when an AI report is ready to send

I tested a Claude loop that writes a weekly business review from metrics data, then decides whether the review is ready to send or needs a person to look first.

**Scope:** manual tests on fictional data. Nothing was scheduled or posted.

## What happened

| Run | Setup | Decision |
|---|---|---|
| 1 | Original chat | Send |
| 2 | New chat, able to search the first | Send |
| 3 | Incognito chat | **Hold** |
| 4 | Incognito chat, new rule, two more files | Send, with flags |

All four runs reached the same main finding: creator payouts fell while viewing grew, and the explanation in the data didn't fit the numbers. They disagreed on whether the review was ready.

## The cause

The prompt said to hold the review "if any number can't be sourced", but never defined "sourced". Some runs accepted any number in the metrics export. Run 3 also wanted the documents behind it.

## The fix

| Hold | Send with a flag |
|---|---|
| A number is missing from the metrics export | Totals differ, but the headline stands |
| The data is for the wrong week | Sources cover different dates |
| A mismatch would change the headline | A cited document wasn't supplied |

Example: the metrics showed 26 support tickets and the log listed 25. That gets a flag, because the conclusion doesn't change.

## What I'd do next

- Repeat the new rule on identical files. It has been tested once, and that run also had more source files.
- Do the arithmetic in code, not in the model.
- Add planted errors to measure what the checks miss.
- Test the loop's memory with a second week of data.

## Who did what

I ran the new-chat and incognito tests and reviewed the results. Claude did the analysis, compared the runs, and drafted the rule change. The original loop came from the PM Automation webinar ([landpmjob.com](https://landpmjob.com)).

[Full run notes](https://github.com/Sanjayh1/PM-automation-OS/blob/main/examples/weekly-business-review/run-notes.md) · [Final review](https://github.com/Sanjayh1/PM-automation-OS/blob/main/examples/weekly-business-review/wbr-2026-08-03.md)
