---
spec: submission.md/v1
problem: ../../PROBLEM.md
title: GRH golf, the compact edition laid out again
author: user8485720
date: 2026-11-30

results:
  - track: rh
    value: 49372
  - track: grh
    value: 49372

agent:
  model: Claude Fable 5.2 and Claude Opus 5.5
  harness: Claude Code
  role: author

code: https://github.com/user8485720/grh-golf-entry/tree/0640434bd0fee974c3846974437c690b1906588a/src
---

# GRH golf: the compact edition, laid out again

The compact edition of [lsernau/grh-lean](https://github.com/lsernau/grh-lean) at commit
`72fead1`, Luke Sernau's rewriting, with colleagues at Anthropic and Claude, of Levent Alpöge's Lean
proof, with a new layout and nothing else. It proves all five theorems of `Statements.lean` on Lean
v4.35.0 and Mathlib `56a00585`, using only `propext`, `Classical.choice` and `Quot.sound`. Apache 2.0.

The counter charges one line per 100 characters, so the layout aims at few characters and long
lines. Compared with the compact edition the comments are gone, and the code differs only in
whitespace, in 15,937 `;` where the original has a line break between tactics, 3,362
added pairs of parentheses, 71 `{ }` blocks (56 of them in place of `·` blocks), `λ` written for
`fun`, and 267 bare binders of structure fields written `(x : _)`. No identifier, numeral,
statement, definition or proof step was added, removed or moved. The layout tools kept each of
their changes only if Lean's parser reads the command to the same syntax tree as before, once the
change is disregarded; the repository's README and `tools/` say how it was made and checked.

## Count

`python3 scripts/count_lines.py src`: 793 files, 1,140 lines of code, 814 of them
longer than 100 characters, each costing one line per 100 characters; the score is 49,372.

## Checked before submitting

All 794 modules built with no errors and no `sorry` from the comment-blanked text, and all
51,799 of the entry's constants were replayed through Lean's kernel on top of Lean, Mathlib
and `Statements` only. The five theorems have exactly the challenge's statement types and only the
three permitted axioms. `scripts/verify.py` itself was not run before submitting.

## Reproduce

```bash
git clone https://github.com/user8485720/grh-golf-entry ../grh-golf-entry
git -C ../grh-golf-entry checkout 0640434bd0fee974c3846974437c690b1906588a
python3 scripts/verify.py --src ../grh-golf-entry/src
```
