# Launch copy, ready to paste

The promotion step this repository cannot do for itself: every channel below needs an account. This file is
the finished copy so the act that takes a minute is the act of posting, not the act of writing.

Nothing here invents a number. Each claim carries the command that shows it, and the section at the end
lists the claims that would be easy to make and are not true.

## The three lengths

- **One line.** `npx slopbuster check` — one score for AI-written slop, a floor a merge may not lower, and a
  runbook per capability that fails when its evidence is deleted.
- **One paragraph.** SlopBuster scores a repository for the shapes AI-written code fails at, then refuses a
  change that lowers the score. It runs the linters you already have as adapters, adds 24 rules of its own,
  and turns all of it into one number with a floor and a baseline committed to the repository. Underneath
  that number sit fourteen capabilities — a state machine, a contract, a mutation lane — each with a runbook
  and a command that stays red until the artifact exists. CLI, MCP server, agent skills, MIT.
- **The 140-character version.** A ratcheted quality gate for AI-written code: one score, a floor a merge may
  not lower, and fourteen capabilities each proven by a command.

## Hacker News — Show HN

**Title**

```
Show HN: SlopBuster – a score a pull request is not allowed to lower
```

**Body**

```
I kept reviewing agent-written pull requests that passed every linter and were still wrong: a retry that
drained the queue twice, a test that asserted nothing, a "TODO: handle later" with no later in it. Linters
check shapes, and these failures live in behaviour.

SlopBuster turns whatever checkers a repo already runs (ESLint, tsc, ruff, mypy, gitleaks, semgrep, ...)
plus 24 rules of its own into one score out of 100, records a baseline in the repository, and fails a change
that lowers it. The part I have not seen elsewhere: fourteen capabilities, each with a runbook and a command
that stays red until the artifact that proves it exists. Delete the proof and CI notices.

Try it without installing anything, in a repo you already have:

    npx slopbuster init
    npx slopbuster baseline
    npx slopbuster check

It writes a config, a workflow and an agent snippet, and never overwrites a file that exists. Node 22.18+,
no dependencies. `slopbuster pipeline` prints the fourteen capabilities, `slopbuster assurance` answers the
deep-risk lanes with evidence or a written waiver, and every report ends with "Not checked", naming what it
skipped and why — a skipped tool being listed as a pass is the bug I most wanted to avoid.

Source and docs: https://github.com/warsang/SlopBuster

Things I know are missing, in case they are the interesting part: it has no dashboard and no server, it is
not a replacement for ESLint or SonarQube, the mutation lane currently holds a written waiver rather than a
measured score, and it cannot tell you whether code is good. A comparison page with the honest boundaries is
at docs/alternatives.md. I would like to hear where the score is wrong.
```

**Post notes.** Post from an account with history, answer every comment for the first few hours, and put the
`npx` line in the first paragraph of the first comment rather than asking people to click through. Do not
post the same body to a second channel on the same day.

## Reddit

**Title**

```
A quality gate that fails a pull request for lowering the score, instead of only listing findings
```

**Body** — the same text as the Show HN body, with the first sentence replaced by:

```
Every linter I run says "no findings" and the agent-written diff is still wrong, so I built the part that
was missing: a number that a change is not allowed to lower.
```

**Where.** r/ExperiencedDevs or r/SoftwareEngineering for the argument, r/typescript or r/node for the
implementation, r/opensource for the announcement. Read each subreddit's self-promotion rule first; several
require participation before a project post, and a removed post is worse than an unposted one.

**Do not** post to several subreddits with the same title within an hour. It reads as a campaign, because it
is one.

## dev.to / personal blog

**Title**

```
Linters can't see what AI-written code gets wrong
```

**Shape.** Open with the concrete failure: a retry that drains the queue twice, green everywhere. Then the
distinction that carries the article — a linter answers "does this file contain a shape", and the interesting
failures are in behaviour nobody wrote down. Then the mechanism, in three screenshots or code blocks: the
score, the baseline file, one capability's runbook and the command that fails when its artifact is deleted.
Close with the honest limits and a `npx` line.

The article is the version that outlives the post: it is the page a search can still find in a year, which
is the one SEO claim in the rdp notes worth taking seriously. Cross-post it to the project's own site when
that site has a blog, with a canonical URL pointing at whichever copy is primary.

## Directory and registry blurbs

- **npm, GitHub, MCP registries — one line.** A ratcheted quality gate for AI-written code: one score, a
  floor a merge may not lower, fourteen capabilities each proven by a command.
- **Categories to file under.** developer tools, code quality, static analysis, CI, AI agents, MCP server.
- **Already automated:** the MCP registry (`server.json`, `.github/workflows/registry.yml` on release) and
  the npm package page, which renders the README.
- **Needs a human:** AlternativeTo (add as an alternative to SonarQube, CodeClimate, ESLint), the awesome
  lists (a pull request into someone else's repository, which this tooling does not open on its own), and
  any "AI code review tools" roundup that takes submissions.

## Claims you can make, and the ones you cannot

| Claim | Evidence |
| --- | --- |
| 24 rules, 15 adapter presets, 14 capabilities, 7 assurance lanes | `npx slopbuster rules`, `npx slopbuster doctor`, `npx slopbuster pipeline`, `npx slopbuster assurance` |
| It runs the linters you already have | the preset ids in `npx slopbuster doctor`: eslint, biome, tsc, ruff, mypy, go-vet, cargo-clippy, shellcheck, semgrep, gitleaks, actionlint |
| Fast enough for every push | `check` on this repository: 80 files, 11.8s |
| Every skip is reported | the **Not checked** block at the end of any run |
| No dependencies, MIT, Node 22.18+ | `package.json` |

| Do not claim | Why not |
| --- | --- |
| "Finds AI slop" | It points at shapes; it does not judge whether code is good, and `docs/alternatives.md` says so first |
| "Replaces ESLint / SonarQube" | It calls them and adds to them; the comparison page gives each one its win |
| "Mutation tested" | The lane holds a written waiver on this repository today, not a measured score |
| Any adoption number | Do not state a download or user count unless it is read from the registry at the moment of posting |

## The step this file cannot take, and the trigger for taking it

The rdp notes are blunt that a README barely moves search on its own and that reach comes from being posted
where the readers already are. So: post the article first, the Show HN second, one subreddit third, spaced by
at least a day, and answer the comments. If a post lands, the follow-up is a screencast of the three-command
quickstart — the channel the notes weight most, and the one this repository has the least of.

Deferred with its trigger: `shortcut: launch copy only, no posted channel; upgrade when a maintainer with
posting access reads this file, or after the 0.3.0 release makes the keywords in package.json searchable on
npm.`
