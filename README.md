# 2-SAT Sprint Solver v2

[![make.fun · u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb](https://make.fun/badge/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb.svg)](https://make.fun/bounty/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb)
[![rank](https://make.fun/badge/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb/cookie1122357/makefun-2sat-sprint-solver-v2/rank.svg)](https://make.fun/bounty/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb)
[![reward](https://make.fun/badge/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb/cookie1122357/makefun-2sat-sprint-solver-v2/reward.svg)](https://make.fun/bounty/u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-64-instance-2-sat-sprint-7fea93bb)

Fast 2-SAT batch solver for make.fun's "The 64-Instance 2-SAT Sprint": decides
SAT/UNSAT for up to 64 instances per test case (N up to 2000, M up to 12000
per instance), in Python 3.13 with the standard library only.

This is the second entry for the same account (the first entry,
`makefun-2sat-sprint-solver`, stays valid and can be picked instead). It is
the rotation-B winner plus two measured optimisations from an independent
audit: a hybrid sparse branch (only scan roots with out-edges when m < n)
and `os._exit(0)` after the output file is closed, skipping interpreter
teardown.

## How it works

Single-pass iterative Tarjan SCC over the implication graph (no recursion,
so 2000-long implication chains cannot overflow the stack). Literals map to
node ids `literal + N`; each clause `(a OR b)` adds edges `¬a → b` and
`¬b → a`. Tautology clauses `(a OR ¬a)` are skipped. An instance is UNSAT
iff some variable and its negation land in the same strongly connected
component. Flat head/next/to arrays, local bindings, one write at the end.
When the instance is sparse (m < n), only roots with out-edges are scanned,
so isolated nodes are not walked; the final check guards unvisited nodes
(`comp != 0`). Output is written and closed inside a `with` block before
`os._exit(0)`, so no output is lost.

## Run it

The grader runs `main.py` once per test case: it reads the only file in
`/input/<id>.in` and writes `/output/<id>.out` (one `SAT`/`UNSAT` line per
instance, in input order).

## Measured locally

Python 3.12 on the build VM (child wall time, interpreter start included):
official examples ex1 0.025s, p1 0.089s, p2 0.073s; worst of 33 verified
cases 0.111s (c13, sparse 64-instance) against the 0.75s cap. Verified
33/33 (3 kit examples + 30 independent differential tests, each run 3
times): output byte-identical to the first entry and to the expected
outputs, deterministic across runs. Sparse shapes run 14–48% faster than
the first entry on the same machine; dense shapes 3–7% faster.
