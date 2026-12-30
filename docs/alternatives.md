# SlopBuster next to the alternatives

This page answers the searches that bring a reader here but not yet to a decision: *an ESLint setup for
AI-generated code*, *SonarQube alternative without a server*, *mutation testing without Stryker*,
*does an LLM reviewer replace a quality gate*. Each section gives the other tool its strength first,
because a comparison that only flatters this project is an advertisement and reads like one.

The short version: SlopBuster calls the tools below rather than replacing them. It is the thing that holds
the number and the proof across all of them. Nothing here says you should remove a tool you already run.

## ESLint, oxlint and Biome: the linter

**What a linter does better.** Autofix. A rule ecosystem of thousands of plugins. Per-line suppression and
editor squiggles as you type. A single language, understood deeply, checked in milliseconds.

**Where it stops.** A linter answers "does this file contain the shape my rule matches". It cannot say
whether the change made the tree worse than yesterday, and each linter reports on its own with no shared
number. Two linters disagreeing about the same file is your problem to reconcile.

**The boundary.** SlopBuster ships `eslint`, `biome` and `tsc` as adapter presets: when one is detected, it
runs, its findings are parsed, and they join the score rather than being summarised by hand. The linter stays
the source of truth for its own findings. SlopBuster adds 24 rules for the shapes linting misses — a
deferral with no trigger, a test whose body never asserts — and one number with a floor.

**Use both.** Do not replace ESLint with SlopBuster, and do not expect ESLint to hold a floor it does not
have.

## SonarQube, SonarCloud, CodeClimate, Qodana: the platform

**What a platform does better.** A server with a dashboard, history and trend lines. Portfolio views across
many repositories. Taint analysis and security rules worked out by a team over years. IDE integrations,
branch analysis, and a gate that an organisation administers centrally.

**Where it stops.** It is a service to run or buy, and the gate lives in its database rather than in your
repository. A clone is not self-sufficient: without the server, the history is gone, and a run needs a
JVM stack or a hosted account.

**The boundary.** SlopBuster is a CLI with no server, no account, no database and no runtime dependencies.
The floor and the accepted findings live in `slopbuster.config.json` and `slopbuster.baseline.json`, so a
clone carries its own gate, and CI reproduces the same verdict offline in about twelve seconds on this
repository.

**Choose a platform** when you need portfolio dashboards, history over quarters, or security analysis
across a large organisation. **Choose this** when the gate has to be in the repository, cheap enough to run
on every push, and readable by the agent that wrote the code.

## CodeRabbit, Copilot code review, Greptile: the LLM reviewer

**What an LLM reviewer does better.** It reads for intent, and it can say "this retry will drain the queue
twice" in prose, in the language of the change. It catches the design mistake no rule names. It is the only
one of these that can judge whether code is *good*.

**Where it stops.** It answers differently on two runs of the same diff, so it cannot hold a threshold. It
costs a service and a per-review budget. And its absence — the file it did not comment on — is
indistinguishable from a file that passed.

**The boundary.** The two answer different questions and the honest setup runs both: the reviewer suggests,
SlopBuster holds the number the merge may not lower. SlopBuster does not judge whether code is good, and
this project's own README says so in the comparison table rather than burying it.

## Stryker, mutmut, PIT: mutation testing

**What a mutation runner does better.** It does the work: it generates the mutants, runs the suite against
each one, and reports the score. SlopBuster does not contain a mutator.

**The boundary, stated plainly.** The mutation lane in `slopbuster assurance` is a gate over *evidence*: it
asks whether a measured score above a floor exists and still exists, and it accepts a written waiver when
it does not. On this repository it currently holds a waiver, not a score — the waiver is in
`slopbuster.config.json` under `assurance.mutation`. The lane's value is that the evidence cannot quietly
disappear; the value of running mutants is Stryker's.

**Use Stryker** if what you want is mutation testing. **Use this** so that nobody notices six months later
that the mutation evidence stopped being produced.

## Coverage tools: c8, nyc, `vitest --coverage`

Coverage measures which lines a test executed. It cannot see a wrong line inside executed code, which is the
failure mode a floor over coverage never catches.

SlopBuster ships no coverage adapter — none of the fifteen presets reads a c8 or nyc report — so do not
expect this page to convert one into a score. What it asks instead is the harder question under the
percentage: whether a wrong line would actually fail a test, which is the mutation lane, and whether the
capability behind the number is proven by an artifact anyone can point at.

## When a linter alone is enough

You do not need this tool when all of these hold: one language, no CI, no agent writing code into the
repository, and no reviewer asking whether a change made the tree worse. That is a real answer for a
weekend repository, and adding a gate to it is polish nobody asked for. This page exists to help you decide,
not to talk you into it.

## The decision, in one table

| What you want | Reach for |
| --- | --- |
| Autofix, editor squiggles, a rule ecosystem | ESLint, oxlint, Biome |
| Dashboard, history, portfolio, central administration | SonarQube, SonarCloud, Qodana |
| A reading of intent in prose on the pull request | CodeRabbit, Copilot code review, Greptile |
| A measured mutation score | Stryker, mutmut, PIT |
| One number a merge may not lower, in the repository, across all of the above | SlopBuster |
| A runbook per capability, with a command that fails when the artifact is deleted | SlopBuster, `pipeline` |
| A judgement about whether the code is good | None of the above. A person |
