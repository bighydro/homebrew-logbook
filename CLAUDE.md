## Ending a session

Before you end, leave exactly one end state:

- **DONE:** a pull request is opened or merged. Say what "done" meant.
- **PARKED:** one line on why, plus the next concrete step.
- **NEEDS-CARL:** one clear question.

Write it as the last part of your pull request description, starting the line with the state:

```
PARKED: the supplier's price list has not come. Next: rerun the quote with it.
```

If there is no pull request, append one line to `sessions/log.md` in `bighydro/holding` (a `claude/` branch and a pull request; it merges itself):

```
date | repo | account (personal/work, if known) | goal | end state | link
2026-12-09 | firn-ops | work | check the quote tool's rounding | NEEDS-CARL: round per line or per total? | <link>
```

That file is on GitHub: no names of people and no private facts in the line. The hourly open-loops sweep reads both places; a session without an end state shows up on Carl's Today page.
