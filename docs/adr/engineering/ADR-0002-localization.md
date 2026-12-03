---
adr: ADR-0002
slug: localization
title: Localization
status: accepted
revision: 1
date: 2026-12-03
authors: [Tristan Rivoallan]
supersedes: []
traits:
  localization:
    language:
      default: french
      documentation:
      commits:
      code: english
      comments:
---

# Localization

## Status

Accepted

## Context

While these keys are empty, an agent writing in this repository does not
know which language to name a function in, which language to comment in,
or how to write a commit message. It guesses, and guesses differently each
time. Once the values are written, it reads and applies them without asking
you again.

The convention exists because each medium has different readers.
Documentation is read by the people who use and maintain the repository; a
symbol by anyone who reads the code, including tools; a comment by whoever
rereads a function in six months; a commit message by whoever walks the
history in two years. "The same language everywhere" is a value, but it
is one you choose, and `default` is where you say it.

## Decision

**What ontrack-engineering recommends, and why.** One default language, no
overrides:

| Key | Recommended value | Reason |
| --- | --- | --- |
| `default` | `english` | the repository may be read by anyone, and by agents and tools whose default language is English; one language means no rule to remember |

`documentation`, `commits`, `code` and `comments` are left empty: they take
`default`. **Only fill one of those four to depart from the default.**
Otherwise leave it empty, which keeps the decision readable at a glance.
Removing the key says the same thing, and both forms pass the check.

**This recommendation does not bind your repository.** It exists so there
is something to react to instead of a blank page: keep it, amend it or set
it aside. A team that works in French and writes for itself has good
reasons to rule `default: french` with `code: english`.

**Ruling: `default: french`, `code: english`.** This departs from the track's recommendation (`default: english`, no override): the people who work on this repository write in French, so documentation, commit messages and comments are in French. Symbols stay in English, so they read alike next to every library and API. `documentation`, `commits` and `comments` are left empty and take `default`. There was no practice to observe: the repository held no prose, code or history of its own when this was ruled.

## Consequences

### Positive

- An agent writes prose, commits and comments in French and names symbols
  in English without asking.
- The documentation is written in the language of the people who use it.

### Negative

- Two languages means one more rule to apply, and a comment beside an
  English symbol mixes both.
- Readers who do not read French cannot follow the documentation or the
  history.

### Neutral

- ADRs imported from the track keep their English text until someone
  rewrites them.

## Alternatives Considered

### Everything in French

Documentation, commits, symbols and comments in French. Natural for a
French-speaking team writing for itself, but symbols in French read oddly
next to every library and API, and the repository closes itself to
non-French readers.

### French prose, English symbols

`default: french`, `code: english`. A good fit
for a French-speaking team; ontrack-engineering does not recommend it because its
repositories are written for a wider audience, and two languages means one
more rule to apply.

### Another split

The four overrides are independent: nothing forces them to line up, for
example English code and comments with French documentation. Each extra
override is one more thing to remember.

## References

- [ADR-0001](ADR-0001-record-architecture-decisions.md): how ontrack-engineering ADRs are ruled on.

**The keys.**

| Key | What it holds | Allowed values |
| --- | --- | --- |
| `default` | the language of everything not overridden below | `french`, `english` |
| `documentation` | documentation, if it differs from the default | `french`, `english` |
| `commits` | commit messages, if they differ | `french`, `english` |
| `code` | symbols (functions, classes, variables), if they differ | `french`, `english` |
| `comments` | code comments, if they differ | `french`, `english` |

**Only `default` is required.** The other four are overrides: an empty or
removed key means "same as `default`", and that is a value, not an
oversight. The value is written in this file and nowhere else; whoever needs
it links here.

**Checking.** The schema refuses an empty `default` and names it, and lets
an empty override pass. It does not see a removed `default`: an absent key
passes, and only review catches it. See ADR-0001 for the command.
