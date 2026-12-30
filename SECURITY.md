# Security policy

SlopBuster runs inside your CI and reads your repository. This page says what that means, what counts as a
vulnerability here, and where to report one privately.

## How to report

Use GitHub's private vulnerability reporting: **Security** tab → **Report a vulnerability**. Do not open a
public issue for a vulnerability, and do not paste an exploit into a pull request.

If that button is not there when you look, private reporting has not been switched on for this repository
yet. Open a public issue titled `security contact request` with no details in it, and the maintainer will
open a private channel before you say anything else. The absence of the button is not permission to post
the exploit in the open.

That channel reaches the maintainer directly. Expect an acknowledgement when it is read, not a service-level
agreement: this is a small project, and the answer will be honest about when a fix can land.

Include what you did, what happened, the version (`npx slopbuster --version`), the Node version, and the
smallest input that shows it. If you want credit in the advisory, say so; if not, the report stays anonymous.

## What counts

- **Code execution outside what the config declares.** The gate is designed to run the checker commands a
  project's own `slopbuster.config.json` names, and nothing else. A path where a repository's *files* — a
  comment, a filename, a fixture, a `baseline` entry, an artifact — causes a command, an argument, or a shell
  to run is a vulnerability, not a feature.
- **A report that lies.** Output that lets a finding escape well-formed `text`, `json`, `sarif` or `markdown`
  — a crafted filename breaking the SARIF, a message that injects a CI annotation, a rule id that rewrites
  the summary line.
- **A baseline that hides findings it never accepted.** A way to make `slopbuster.baseline.json` or the
  config silence a rule without the count being recorded, or to make `--prune` delete an entry that still
  matches the tree.
- **The MCP server.** `slopbuster-mcp` speaks stdio to whatever launched it. Input that crashes it, escapes
  its sandbox of the repository it was pointed at, or makes it return one project's data for another's
  request counts.
- **A path that escapes the scope.** Reading outside the scanned tree, following a symlink out of it, or
  writing a file the config did not ask for.

## What is not a vulnerability

- **A rule you disagree with.** That is an issue, or a pull request with a fixture, and the project would
  rather hear it than not.
- **Running a repository that ships a hostile config.** The config names the commands the gate runs, the way
  a `Makefile` does. Treat an untrusted repository like an untrusted `Makefile`: read the config first.
- **A finding in the baseline you accepted.** The ledger is the record of debt the maintainers took on. Raise
  it as an issue if the debt is wrong; it is not a security report.
- **A denial of service you caused with an enormous tree on your own machine.** Slow on a hostile input it
  was pointed at is different from a parser that cannot survive the input. The second one is a report, and
  `test/hostile-input.test.ts` is where the project already argues that case.

## Supported versions

The latest published release, and `main`. Older tags get a fix only when the fix is a one-line backport; the
answer will say so rather than go quiet.
