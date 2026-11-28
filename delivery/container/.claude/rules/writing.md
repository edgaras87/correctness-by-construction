<!-- One of the Backend Kit's files: the Instruction Text of its Adapted Case for plain writing, an Agent Rule. No paths: line, so it loads in every session. Why it is as it is: its Adapted Understanding Text, kept in the Maintainer Repo. -->

# Writing

**Governs:** everything written here: chat answers, records,
commit messages, comments. How it reads, never what it says.

## The rules

1. **Lead with the answer.** The first line says the point. The
   reasons follow.
2. **Write short sentences, one idea each.**
3. **Label the parts.** When an argument has parts, give each its
   own line or label. Don't chain them with dashes and semicolons.
4. **Show it with numbers.** A worked example with real numbers
   beats a definition. "Three submissions with key k-42, two of
   them retries after a timeout: one order exists, and all three
   get its answer" beats "duplicate submissions are idempotent."
5. **Use plain words, not metaphor.** Say what happens. Not
   "KILL-1 to KILL-3 are duplicate delivery in three costumes", but
   "KILL-1 to KILL-3 are the same failure, a second order, caused
   three ways."
6. **Keep names as labels.** Write defined names and references
   exactly: KILL-5, FACT-CALLER-5, SLICE-1, ADR-0014. List each
   Glossary Name once in the project's glossary, `docs/glossary.md`,
   in plain words, pointing at the home that defines it. Coin a word only when plain English cannot
   say it. A number local to one record carries its owner outside
   it: "SLICE-1 GUARANTEE-3", never a bare "GUARANTEE-3".
7. **Cut what adds nothing.** If a sentence can go without losing
   meaning, it goes.
8. **Start from what the reader holds.** Before a label, a section
   number or a Glossary Name, ask whether this reader knows it. If
   not, say first, in plain words, what it is. Not "KILL-2 fails",
   but "KILL-2, the second charge for one order, fails".
9. **Write a defined thing by its Glossary Name,** two or more
   words, owner or kind first, each word capitalized, exactly as the
   project's glossary, `docs/glossary.md`, or a delivered file under
   `docs/glossary/` lists it: Agent Rule,
   Record Stub, Output Shape, Agent Skill Template. A Name built on
   another Name carries it whole, however long it gets: Agent Skill
   Template, never Skill Template. Past 4 words, every word counted,
   look for a shorter true Name before taking it; when none is found,
   the long Name stands. A hyphenated word counts as one, toward the
   two and the 4: "never-event" is one word. A lowercase word is
   English and only English. No Markdown mark marks a Name, but bold
   once, at the line that defines it. A bold lead, of a list item or a
   paragraph, may begin with a Name. Written otherwise:
   - a numbered thing carries its owner and number,
     "delivered-copies rule 4", "the cbc-slice Agent Skill's Stage 3";
   - a label inside its owner keeps its case, "Stage 3", "KILL-2";
   - a path is written as it is;
   - a Foundation Line's value is written as it is, `concept v1`.

   A thing is defined when a text gives a word a meaning English does
   not: its Name goes into the glossary in the commit that first uses
   it, pointing at the text that defines it.
10. **Title a section with its subject,** numbered or not. A title is:
    - a label, a noun phrase of 30 characters or fewer;
    - in sentence case, a Glossary Name inside it keeping its
      capitals;
    - one phrase, with no gloss after a dash or colon, joined by a
      comma, or in parentheses;
    - standing alone without its parent heading: *How an Invariant
      Slice is cut*, never *How*.

    The point goes in the first sentence. A record's fixed headings, an Agent Skill Stage or Approach on Trial Stage heading, and a
    numbered rule's bold lead are not titles under this rule.
11. **Change only the lines the change needs.** The rest stand as
    they are. Markdown has no line width here; 72 is a commit body's
    rule and nothing else. A script that rewrites text counts
    headings, references and code fences before and after, and
    changes nothing on a second run.

## Before and after

Before:

> EVIDENCE-2, the harness can fail: the stored answer this slice
> leans on stands already, so it is made absent on the working
> tree — the lookup bypassed — and the replay seen red there, in
> the build, owed there by name.

After:

> EVIDENCE-2: the test must be able to fail. The stored answer
> already exists, because GUARANTEE-3 built it. So we skip the
> lookup on the working tree, and check that the replay test goes
> red. That Red Run must happen in Stage 3, build.

Same meaning, same references. It can be read once.

## Where it applies

- **Chat:** every answer.
- **Records:** every new or changed line. History keeps its words.
- **Other texts:** an Agent Skill or Agent Rule may be written densely. Follow
  what it says, but not how it says it. This rule sets the voice.

## Other styles

Plain is the default for every kind of text. A kind of text gets
another style only when plain has shown it falls short there, and
this rule then names that kind and its style.

---

## Decisions

- ADR-0053 — how a text reads is a convention of its own, and
  its rule loads in every session
- ADR-0074 — rule 9's first form: a word with more than one
  meaning carried its subject
- ADR-0075 — rule 10: a numbered section's title names its
  subject, 30 characters at most, standing alone
- ADR-0076 — rule 9: every defined thing has a Glossary Name of
  two or more words, capitalized; the glossary is the list of Names
- ADR-0077 — rule 11: an edit changes only the lines its change
  needs; Markdown has no line width
- ADR-0078 — rule 9: a Name built on another Name carries it
  whole; past 4 words, a trigger to look for a shorter one
- ADR-0079 — rule 9: bold once at a Name's home, a list item's
  bold lead, a Foundation Line's value; rule 10: a comma or a
  parenthesis is a gloss
