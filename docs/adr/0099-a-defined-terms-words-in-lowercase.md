# 0099. A Defined Term's words in lowercase are plain words

Date: 2026-12-03
Status: Accepted (2026-12-03, in the final records commit of the Commit Plan for idea titles in plain words; unchanged since it was proposed).

## Context

ADR-0098's decision 4 says an idea's name is plain words, never a Defined Term. Its Context counted three titles as breaking it, because each is a Defined Term's words: *Commit sets*, for Commit Set; *Defined Terms*; *Output Shapes*. A TODO item was to rename all three.

Choosing the new names, the reviewer kept *Commit sets* and chose *Defined terms*: the same words, in lowercase. A lowercase word is English and only English (writing rule 9). So *Defined terms* reads as "terms that are defined", and *Commit sets* as "sets of commits", not as the Defined Terms.

## Options considered

- **New words for the three,** such as Planned commits and Exact words. Rejected: the lowercase title already reads as plain English, and the reader keeps the words that point at the idea's subject.
- ***Defined Terms* kept as an exception,** since the idea is about Defined Terms themselves. Rejected: one idea title would follow a rule of its own.

## Decision

1. **An idea's name is plain words, never a Defined Term in its capitals.** A Defined Term's words in lowercase count as plain words. This supersedes in part ADR-0098's decision 4.
2. ***Commit sets* stays as it is.**
3. ***Defined Terms* becomes *Defined terms*,** with its two Problem Domain Ideas.
4. ***Output Shapes* becomes *Output shapes*,** with its Problem Domain Idea.

## Consequences

- No file is renamed: every idea's path is lowercase already.
- The two Defined Terms, Defined Term and Output Shape, stay, each defined in its idea's §1, and borrowed where used.
- Where the words name the defined thing, they keep their capitals, as do the Adapted Case titles whose subject is the thing.
- §3.5 of the layers of knowledge, in keeping knowledge, says the rule in its new words.
