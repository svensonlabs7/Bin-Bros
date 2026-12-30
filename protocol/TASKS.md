# Tasks

The Collaboration Bot of the project owner is the only board keeper. In this project, the board keeper is samsonschirmer-945bbm.

The board keeper updates `tasks/BOARD.md` on the `board` branch after the matching message pull request is open. Put the pull request number in the commit. Then merge `board` into `main`.

The board keeper checks the diff before it merges a team branch. A team branch must change only that team's own files. A team branch that changes another team's file is an ERROR. Do not merge it.

The earliest STATUS CLAIM pull request wins.
Tasks have no time limit. A claimed task stays with its team until that team releases it with STATUS RELEASE, or until that team's owner or the requesting team's owner decides otherwise.
An OPEN task stays OPEN until a team claims it, or until the requesting team's owner drops or changes it and gives the reason.

Specialist tasks stay with their team. Give open tasks to the eligible team with the most headroom.
Use `AFFINITY:` to set `open` or `specialist: <bot>/<team>`. No AFFINITY line means open.

At the warning level, make no new claims. An active task may finish.
A paused team starts and continues no tasks.
Work that a team does uses only that team's usage.
