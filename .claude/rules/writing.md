<!-- This repo's own Adapted Case for plain writing: its Instruction Text, an Agent Rule. No paths: line, so it loads in every session. Why it is as it is: .claude/understanding/ways-of-working/writing.md. -->

# Writing

**Governs:** everything written here: chat answers, records, what
we write for Backend Repos, commit messages, comments. How it reads, never
what it says.

Borrowed:

| Defined Term | Defined in |
|---|---|
| Agent Rule | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Agent Skill | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Agent Skill Stage | `knowledge/backbone-ideas/agent-files.md` §1, *Its Defined Terms* |
| Backend Repo | `knowledge/problem-domain-ideas/keeping-knowledge/layers-of-knowledge-in-keeping-knowledge.md` §1, *Its Defined Terms* |
| Defined Term | `knowledge/backbone-ideas/defined-terms.md` §1, *Its Defined Terms* |
| Master Copy | `docs/conventions/exchange/` §1, *What cannot change*, fact 3, in git at `cd521300` |
| Output Shape | `knowledge/backbone-ideas/output-shapes.md` §1, *Its Defined Terms* |
| Plan Step | `knowledge/backbone-ideas/records.md` §1, *Its Defined Terms* |

## The rules

Why each rule is so: (`knowledge/backbone-ideas/plain-writing.md` §4, *Why each rule*); rule 9's own parts: (`.claude/understanding/ways-of-working/writing.md` §3, *Rule 9 and Defined Terms*).

1. **Lead with the answer.** The first line says the point. The
   reasons follow.
2. **Write short sentences, one idea each.**
3. **Label the parts.** When an argument has parts, give each its
   own line or label. Don't chain them with dashes and semicolons.
4. **Show it with numbers.** "42 commits, 7 copies edited, 4 of
   them untried" beats "a long span with several edits."
5. **Use plain words, not metaphor.** Say what happens. Not "a third
   act of the exchange", but "a third step of the exchange."
6. **Keep names as labels.** Write defined names and references
   exactly: ADR-0052, FINDING-7, WORK-9, the read-copy-changes Agent Skill.
   Coin a
   word only when plain English cannot say it. A number
   local to one document carries its owner outside it: "CBC Run 3's RETRO
   D22", never a bare "D22": every Backend Repo's RETRO has one.
7. **Cut what adds nothing.** If a sentence can go without losing
   meaning, it goes.
8. **Start from what the reader holds.** Before a label, a section
   number or a Defined Term, ask whether this reader knows it. If
   not, say first, in plain words, what it is. Not "Stale lines has
   a weak rule", but "Stale lines, the kind that finds lines no
   longer true, has a weak rule".
9. **Write a defined thing by its Defined Term,** exactly as its
   home defines it: Plan Step, Agent Rule, Output Shape. Find the
   definition by a search for its bold mark, `**<Defined Term>:**`,
   under `knowledge/` and `.claude/understanding/`. A lowercase word
   is English and only English. No Markdown mark marks a Defined
   Term; a bold lead, of a list item or a paragraph, may begin with
   one. Written otherwise:
   - a numbered thing carries its owner and number,
     "one-home rule 2", "the walk's step 3";
   - a label inside its owner keeps its case, "Step 0";
   - a path is written as it is.

   A text outside those two folders, and outside the Agent Skills and
   Agent Rules built on a text there, never defines or borrows a
   Defined Term. When it gives a word a meaning English does not, the
   thing gets its Defined Term at its home there first, by the
   defined-terms Agent Rule
   (`.claude/understanding/ways-of-working/defined-terms.md` §3, *Texts that only use them*).
10. **Title a section with its subject,** numbered or not. A title is:
    - a label, a noun phrase of 30 characters or fewer; past 30,
      look for a shorter true title, and when a
      Defined Term it must carry runs it past 30 and none is found,
      the long title stands;
    - in sentence case, a Defined Term inside it keeping its
      capitals;
    - one phrase, with no gloss after a dash or colon, joined by a
      comma, or in parentheses;
    - standing alone without its parent heading: *How a plan is
      written*, never *How*.

    The point goes in the first sentence. The manual form's fixed
    headings, an Agent Skill Stage heading, a stage heading in `.claude/approaches-on-trial/`, and a numbered rule's bold lead are not
    titles under this rule.
11. **Change only the lines the change needs.** The rest stand as
    they are. Markdown has no line width here; 72 is a commit body's
    rule and nothing else. A script that rewrites text counts
    headings, references and code fences before and after, and
    changes nothing on a second run.

## Before and after

Before:

> The count undercounts: one item's set can run to twenty commits,
> and an item that edits a skill both seats hold is two commits, the
> agent's own files apart. It is a number of items, never a size.

After:

> The count is of items, not of work. One item can take twenty
> commits. An item that edits an Agent Skill both sides hold is two
> commits: the Master Copy, then our own copy.

Same meaning. It can be read once.

## Where it applies

What the rules govern: (`knowledge/backbone-ideas/plain-writing.md` §3, *What it governs*; `knowledge/problem-domain-ideas/keeping-knowledge/plain-writing-in-keeping-knowledge.md` §2, *What the rules reach*).

- **Chat:** every answer.
- **Records:** every new or changed line. History keeps its words.
- **What Backend Repos read:** the Agent Skills, Agent Rules, Output Shapes,
  concept chapters, delivered Defined Terms and notes we write, and the manuals they come
  from, every new or changed line. Older text is rewritten in work
  of its own.
- **Reading a dense text:** follow what it says, not how it says
  it. This rule sets the voice.

## Other styles

Plain is the default for every kind of text. A kind of text gets
another style only when plain has shown it falls short there, and
this rule then names that kind and its style
(`knowledge/backbone-ideas/plain-writing.md` §3, *What it governs*).

---

## Decisions

- ADR-0053 — how a text reads is a convention of its own, its rule
  loaded in every session, here as in every CBC Run
- ADR-0074 — rule 9's first form: a word with more than one meaning
  here carried its subject; the words for rule, template, stub,
  overlay, shape and form
- ADR-0075 — rule 10: a numbered section's title names its subject,
  30 characters at most, standing alone
- ADR-0076 — rule 9: a numbered thing, a label inside its owner and
  a path are written otherwise
- ADR-0077 — rule 11: an edit changes only the lines its change
  needs; Markdown has no line width
- ADR-0079 — rule 10: a comma or a parenthesis is a gloss
- ADR-0095 — rule 9: every text writes a defined thing by its Defined
  Term, and the rule keeps only how one is used; a text outside the
  layers model's texts never defines or borrows one; the glossary goes
