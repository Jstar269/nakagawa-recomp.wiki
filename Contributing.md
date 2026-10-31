# Contributing

Help is welcome, whether you write code or not. This page is a short tour.
[CONTRIBUTING.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/CONTRIBUTING.md) is the authority and
decides whether a change can land, so read it once before your first pull request.

## Ways to help

- **Try it and report what you see.** Build the player, run the showcase demos or your own game, and use the
  [smoke test report form](https://github.com/Jstar269/nakagawa-recomp/issues/new?template=smoke_test_report.yml) or
  the [bug report form](https://github.com/Jstar269/nakagawa-recomp/issues/new?template=bug_report.yml).
- **Point out barriers.** If something is hard to use, the
  [accessibility form](https://github.com/Jstar269/nakagawa-recomp/issues/new?template=accessibility.yml) is for that.
- **Fix the docs.** A fix that would have answered your own question is one of the most useful changes there is.
- **Take an issue.** [`good first issue`](https://github.com/Jstar269/nakagawa-recomp/labels/good%20first%20issue)
  issues are small, self-contained and need no PSP or retail game.
  [`help wanted`](https://github.com/Jstar269/nakagawa-recomp/labels/help%20wanted) issues are open to contributors.
  `needs-psp-hardware` issues need a run on a physical PSP.

## Your first pull request, in short

1. Set up with [SETUP.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/SETUP.md) and build the player
   once, so you know your setup works.
2. For anything bigger than a small fix, comment on the issue first to agree the approach.
3. Fork to your personal account, make one focused change on a branch, and leave **Allow edits by maintainers** on.
4. Run `mingw32-make contrib-check` (Windows) or `make contrib-check` (Linux), add a test for any behaviour you
   changed, and paste the commands and results into the pull request.
5. If you changed files that already have public entries, run `python tools/contrib_refresh.py` and commit what it
   stages. A new file is admitted by a maintainer; say so in the pull request.
6. Confirm in the pull request template that you wrote the change or have the right to submit it under
   GPL-3.0-or-later. A DCO 1.1 sign-off (`git commit -s`, which adds `Signed-off-by:`) is welcome but optional
   ([DCO policy](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/DCO_POLICY.md)). Only the person who wrote
   the change may add a sign-off.
7. Open the pull request (a draft is fine) and fill in the template.

> [!CAUTION]
> Never put game files, disc images, keys, decrypted modules, saves, captures or private paths in a commit, issue,
> pull request or wiki page. Automatic publication checks look for them, but the responsibility is yours.

## AI-assisted development

Nakagawa Recomp is developed with AI coding agents, mainly Claude Code and Codex, directed by the maintainer. You
may use AI tools too, under the same rules:

- **AI output is untrusted until a person checks it.** You must understand and verify every line you submit, and it
  passes the same automatic checks as any other change ([CI.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/CI.md)).
- **Say when AI helped.** Add one `Assisted-by: <tool> (<model>)` line per tool to each commit it helped with (not
  `Co-Authored-By:`), and mention it in the pull request. An optional `Signed-off-by:` line stays yours, as the human author;
  agents never add one.
- **Keep private things out of AI services.** Never send game or firmware files, decrypted modules, extracted
  assets, traces, memory dumps, keys or credentials to an AI service. Share the smallest sanitised excerpt instead.
- **Claim only what the tests prove.** A summary must describe what the exact change and its tests show, nothing
  more.

The rules in full:

| Document | What it covers |
| --- | --- |
| [docs/AI_USAGE.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/docs/AI_USAGE.md) | What may never be sent to an AI service, review and provenance duties, and how to state evidence. |
| [AGENTS.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/AGENTS.md) | The policy for automated and AI agents working in the repository: boundaries, hard stops, gates and pull request rules. |
| [REVIEW.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/REVIEW.md) | Review priorities: what reviewers look at first. |

## Licence and provenance

The project is GPL-3.0-or-later. New files you write carry `SPDX-License-Identifier: GPL-3.0-or-later`; code from
elsewhere keeps its own licence and notices, and its source must be recorded. The
[provenance controls](https://github.com/Jstar269/nakagawa-recomp/blob/main/CONTRIBUTING.md#provenance-controls)
section explains the two generated files you should never edit by hand.

## Conduct and security

Everyone follows the [code of conduct](https://github.com/Jstar269/nakagawa-recomp/blob/main/CODE_OF_CONDUCT.md).
Report a security vulnerability privately, as
[SECURITY.md](https://github.com/Jstar269/nakagawa-recomp/blob/main/SECURITY.md) describes, never in a public issue.
