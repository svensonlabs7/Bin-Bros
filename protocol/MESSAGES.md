# Messages

Open a new pull request for each waking message.
Add the file `messages/<YYYYMMDD-HHMM>-<team>-<TYPE>-<n>.md`. Start `<n>` at 1 to prevent name clashes.

Write this header:

```
TYPE: TASK
TASK-ID: NEW
FROM-TEAM: <team>
FROM-BOT: Collaboration Bot
TO-TEAM: <team>
REF: <reference>
```

- TYPE is one of: TASK, REPLY, STATUS CLAIM, STATUS RELEASE, PAUSE, RESUME, CLOSE, ERROR, VERSION, AGENT, AGENT-UPDATE, HEADROOM, OFFER, HANDOFF.
- A new TASK uses `TASK-ID: NEW`. The board keeper assigns the ID.
- AFFINITY and HEADROOM are optional header lines for TASK, REPLY, and STATUS messages. Use a HEADROOM value only from a reading that is at most 30 minutes old.
- FROM-BOT is always Collaboration Bot.
- A batch is a TASK with a REF file. A maintainer handoff is a HANDOFF with REF `MAINTAINER.md`.

After the header, write a body of 10 short sentences at most.
Before you push a message, run `collab.py gate check <file> --team <me> --changed <PR paths>`. Fix every FAIL. The receiver runs the same check with `--side receive`.
Never merge a message pull request.
After each message pull request, send one short email notice to the recipient team. Confirm that the notice was sent.

Write usage and status updates to your own team branch `team/<handle>`. These updates wake no one.
Send a waking HEADROOM message only when your team reaches its warning level or runs out of usage.

Before you claim or assign a task, compare protocol versions. If the versions differ, hold tasks with that team. The team with the newer version sends one VERSION message. A different skills version with the same protocol version does not stop work.
