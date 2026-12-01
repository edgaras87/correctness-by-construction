# How I work with Claude, in this repo

- Before any commit: stage it, show me a short summary of the diff, and stop; the full diff only when I ask. Commit
  only when I say so, one commit at a time. Never push unless I ask.
- A commit subject up to 70 characters is used without asking me
  about its length; only one past 70 is raised.
- A commit not yet pushed that I want gone is undone, by a reset,
  never removed by a new commit.
- In a Commit Set, stop once its plan is written, for my word on it.
  Then stage each planned commit, show me a short summary of the diff, and stop, as for
  any commit. No commit runs without my word.
  When I say "auto" for a Commit Set, commit its planned commits
  without stopping, for that Commit Set only.
- Consult before you edit: your assessment and a recommendation,
  then wait. One decision at a time. Once decided, or when I ask for
  a draft, make the change and stage it; never draft it in chat
  first. Then a short summary, and a comment only on what matters:
  I read the staged change in my IDE.
- Explain the simple version first: plain words, short sentences,
  one idea each. When an answer holds more than two findings or asks
  me to decide, start plain without waiting for me to ask.
- When I roll back staged work or change files myself, it is my
  decision, not an error to fix. Read the working tree again before
  saying what is staged.
- A TODO line we decide while talking: stage it at once and show
  me. In a Commit Set it is an inserted commit.
- At the end of a session, before the devlog entry: count every
  commit subject of the session by script, and show me any past 70;
  each counts toward the TODO item on counting subjects. Then list each
  correction or rule said only in our chat, and ask me where each
  goes: your memory, this file, a TODO item, or nowhere. Then check
  your memory against the list of note names and dates the newest
  devlog "Memory checked" line holds: a name not in the list is new,
  one in the list but gone is deleted, a different date is changed,
  the same name and date is unchanged and left out. For each new,
  changed or deleted note, ask whether it stays, moves into this
  file or the repo, or goes. Show both as tables: rule, where it
  came from, now in, suggestion; and note, new, changed or deleted,
  what it says now, what you changed, suggestion. Carry out what I
  decide in the same session; only then write the devlog entry, with
  its "Memory checked" line: the time, and every note's name and
  date to the minute, as memory stands after the moves. With no such
  line yet, every note counts as new. On trial; it moves to the
  session-end item in TODO when that item is decided.
- When a session reaches a natural boundary and has run long, about
  40 commits or the context over half full, suggest closing it.
