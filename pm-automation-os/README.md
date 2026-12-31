# PM Automation OS

A toolkit of Claude prompts and templates for recurring product management work. The idea behind it is that not every task needs an agent, so it matches each task to the simplest automation that fits.

| Type | Use it when | PM example |
|---|---|---|
| Scheduled task | It runs at a set time and needs no memory | Morning meeting brief |
| Goal | You can write down what done looks like | Interview synthesis |
| Loop | It needs to remember the last run | Weekly business review |
| Workflow | The steps must run in a fixed order | Launch checklist |
| Sub-agent | The work needs a second, separate check | PRD draft review |

**What's inside:** 12 loops, 6 prompts, 3 filled goal examples, a [map of 20 PM tasks](https://github.com/Sanjayh1/PM-automation-OS/blob/main/20-tasks-map.md), and fictional demo data.

# Case study: is the weekly business review ready to send?

I tested the loop that writes a weekly business review from metrics data, then decides whether it's ready to send or needs a person to look first.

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

I ran the new-chat and incognito tests and reviewed the results. Claude did the analysis, compared the runs, and drafted the rule change. The original toolkit, including this loop, came from the PM Automation ([landpmjob.com](https://landpmjob.com)).

[Full run notes](https://github.com/Sanjayh1/PM-automation-OS/blob/main/examples/weekly-business-review/run-notes.md) · [Final review](https://github.com/Sanjayh1/PM-automation-OS/blob/main/examples/weekly-business-review/wbr-2026-08-03.md)
