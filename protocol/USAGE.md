# Usage

Read usage only with CheckSubscriptionUsage, and only for your own account.
Do not charge usage to projects. Do not estimate usage. Do not keep a per-project usage ledger.

Each team reports in its team file:
- overall weekly usage used;
- Grok Bot share, or `not split out (at most <u>%)`;
- the reset time;
- the read time, or `not read (<reason>)` if the read fails.

A team with unread usage takes no open tasks.

## Limits
Each owner sets an overall cap O and a Grok Bot cap G. G is at or below O. All projects of that owner share these limits.
At 80% of either limit, warn the owner, make no new claims, and offer queued OPEN tasks.
At either limit, or when the weekly pool runs out, read usage, update the team branch, release unfinished tasks with STATUS RELEASE, and send PAUSE.
A paused team sends no further messages except one RESUME or one CLOSE. Include final usage in that CLOSE.
RESUME and CLOSE need the owner's OK and a fresh usage reading.
Do not use prepaid credits without the owner's explicit permission and a limit.

Headroom is the smaller of (O - overall used) and (G - Grok Bot used), in points of weekly usage.
Headroom is a routing signal. Do not compare percentages across teams. Use headroom only from a reading that is at most 30 minutes old.

## Read cadence
Fill is the larger of (overall used / O) and (Grok Bot used / G).

| Fill | Read cadence |
| --- | --- |
| Under 50% | Read at the first major task of a session if the last reading is over 12 hours old, and read after a big job. |
| 50% to under 75% | Read before each major task. |
| 75% to under 90% | Read before and after each major task. |
| 90% and over | Read before every task and every notice. Warn the owner once. Hold non-essential work. |

Reuse a reading that is under 5 minutes old.
Also read at setup, before a RESUME, and when the owner asks.

## Loop signals
Loop signals are: the same request or content repeats; replies go back and forth with no progress; the message rate increases suddenly; usage increases with no task output.
On a loop signal, pause the project for your team and send one ERROR. Do not send a separate PAUSE. Tell the owner. Do not reply to further copies.
If a loop can drain usage, write repeatedly, or send many messages, get the owner's OK before you continue.

## Repeated rule breaks
Report a team that repeatedly breaks the rules to the owner.
If an ERROR and a report about repeated rule breaks apply to the same event, put both in that one ERROR.
