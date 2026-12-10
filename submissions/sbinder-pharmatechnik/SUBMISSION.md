---
spec: submission.md/v1
problem: ../../PROBLEM.md
title: GRH golf, keywords and notations as single characters
author: sbinder-pharmatechnik
date: 2026-12-10

results:
  - track: rh
    value: 25643
  - track: grh
    value: 25643

agent:
  model: Claude Fable 5.2
  harness: Claude Code
  role: author

code: https://github.com/sbinder-pharmatechnik/shortest-riemann-hypothesis-proof/tree/e933b40d7d2e7897ec95bd2f72c9231ddf4ee23c/src
---

# GRH golf: keywords and notations as single characters

The proof of [user8485720/grh-golf-entry](https://github.com/user8485720/grh-golf-entry) at commit
`18efe4c` (36,970 lines), written again by a program. That entry is the compact edition of
[lsernau/grh-lean](https://github.com/lsernau/grh-lean), Luke Sernau's rewriting, with colleagues at
Anthropic and Claude, of Levent Alpöge's Lean proof. This one proves all five theorems of
`Statements.lean` on Lean v4.35.0 and Mathlib `56a00585`, using only `propext`, `Classical.choice`
and `Quot.sound`. Apache 2.0.

The proof scripts are the same, token for token. What changed is how the tokens are spelled. The
first file, `b.lean`, starts with a prelude that extends Lean's syntax, and everything after it is
written in that syntax:

- **Keywords.** For about 250 keywords and symbols (`by`, `:=`, `lemma`, `simp`, `have`, `<|`, ...)
  the prelude registers a second parser of the same syntax kind in which the keyword is one
  character. Some characters stand for a sequence (`:= by`, `simp [`, `.1`, `by simp [`). Lean's
  elaborators go by the syntax kind, not by the spelling, so nothing else changes.
- **Applications.** One more parser of the kind `Term.app` accepts arguments without white space
  where the tokens stay apart anyway (`f(x)`, `f⟨a, b⟩`).
- **Notations.** 2,343 constants of Lean and Mathlib, and terms such as `by simp`, have a
  one-character `notation`.
- `f a (g x)` is written `f a <| g x` where that is the same term, 783 more names of the entry's
  declarations are shorter, 424 theorems used through field notation have a short `alias`, and the
  layout is redone.

No statement, definition or proof step was added or removed. Where the compact form changed how
Lean elaborates a proof (144 of 19,225 commands), that command is written less compactly.
`maps/keywords.tsv` in the repository lists every character with what it stands for.

The repository also holds shorter states (about 22,500 lines) on the branch `grh-golf-tables`. They
replace the notations by two tables of names that a parser reads. They are not entered here,
because it is not clear to me that such tables are within the rule about data.

## How it was made

The agent was given the link to this challenge and asked to try it. The analysis, the tools, the
rewriting and the checks are its work, in one Claude Code session. The human chose which state to
enter and opened the pull request.

## Count

`python3 scripts/count_lines.py src`: 271 files, 637 lines of code, 308 of them longer than 100
characters, each costing one line per 100 characters; the score is 25,643. `scripts/flags.py` finds
nothing.

## Checked before submitting

`python3 scripts/verify.py --src src` ran to the end on a 32-core Linux machine and reports
`"ok": true` for both tracks: 57,983 constants replayed through the kernel, the five theorems with
the challenge's statements and the three permitted axioms only. The build took 32 minutes there
and the judge 39 minutes; added up, the modules need about 8% more compile time than those of
`18efe4c` on the same machine. It was not run on the CI runner's 4 cores.

## Reproduce

```bash
git clone https://github.com/sbinder-pharmatechnik/shortest-riemann-hypothesis-proof ../golf-entry
git -C ../golf-entry checkout e933b40d7d2e7897ec95bd2f72c9231ddf4ee23c
python3 scripts/verify.py --src ../golf-entry/src
```
