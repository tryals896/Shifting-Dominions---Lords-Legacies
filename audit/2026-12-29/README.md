# Slop audit: decisions wanted

This folder lists what an audit of commit `dac11d6` found: code that can go, documents that are wrong, and bugs. **It changes no code.** You decide per batch, and each approved batch then gets its own pull request.

There are 1,336 findings, too many to read one by one. They are sorted into 19 batches: 13 for the reviewer and 6 for the owner. Only 13 bugs (BUG-1 and BUG-2) ask to be read one at a time.

## How to review

1. Read BUG-1 and BUG-2 in [bugs.md](bugs.md). They change how the game plays.
2. For the CUT and DOC batches, read the short section and the five findings under *Check these five*. If one of the five is wrong, reject the batch.
3. For BUG-3 and BUG-5, skim the table. Each bug is one line.
4. Copy the reply at the end of this page, change it and post it on the pull request.

Need every row of a batch? The register files at the end are searchable tables on GitHub. Type the batch name in the search field.

## Batches for the reviewer

In the suggested order of work. *Lines* is how many would go. *Checked twice* counts the findings that were read again in the code after the second agent had judged them.

| Batch | What you approve | Findings | Lines | Risk | Checked twice | Suggestion |
|---|---|--:|--:|---|--:|---|
| [DOC-1](removals.md#doc-1) | Correct statements in the guides that the code contradicts | 140 | – | none in the game | 12 of 140 | **Approve** |
| [BUG-1](bugs.md#bug-1) | Fix three serious bugs | 3 | – | changes how fights feel | all | **Approve**, one by one |
| [BUG-2](bugs.md#bug-2) | Fix ten medium bugs in code that runs today | 10 | – | changes how fights feel | all | **Approve**, one by one |
| [BUG-3](bugs.md#bug-3) | Fix small bugs in code that runs today | 31 | – | low | 8 of 31 | **Approve** |
| [BUG-5](bugs.md#bug-5) | Fix bugs in tests, checks and tools | 19 | – | none in the game | 8 of 19 | **Approve** |
| [CUT-1](removals.md#cut-1) | Delete code nothing uses | 107 | 219 | low: a build finds most mistakes | all, by name | **Approve** |
| [CUT-2](removals.md#cut-2) | Delete or repair tests that prove nothing | 68 | 114 | low: test cover only | 12 of 68 | **Approve** |
| [DOC-2](removals.md#doc-2) | Delete repeated or outdated text | 68 | 601 | none in the game | 12 of 68 | **Approve** |
| [CUT-4](removals.md#cut-4) | Simplify wrappers, impossible cases, unused options, comments | 220 | 260 | low | 12 of 220 | **Approve** after CUT-1 |
| [CUT-3](removals.md#cut-3) | Merge repeated code | 137 | 313 | low, but it rewrites working code | 12 of 137 | **Approve** after CUT-1 |
| [CUT-5](removals.md#cut-5) | Riskier clean-ups | 40 | 250 | medium | – | **Not now** |
| [BUG-4](bugs.md#bug-4) | Bugs in rules that are off or not connected | 38 | – | none until switched on | 8 of 38 | **Later**, except one |
| [BUG-6](bugs.md#bug-6) | Likely bugs that need a look in the game | 10 | – | unknown | – | **Reproduce first** |

## Batches for the owner

Rule 7 in the root `AGENTS.md` leaves these to the owner: a plan, a documented way back or an earlier decision covers them. The reviewer's advice is welcome.

| Batch | What it is | Findings | Lines | Suggestion |
|---|---|--:|--:|---|
| [OWNER-1](owner-decisions.md#owner-1) | Planned features that nothing calls yet | 179 | 4,798 | **Keep** |
| [OWNER-2](owner-decisions.md#owner-2) | Old versions and switches kept as a way back | 90 | 581 | **Remove the oldest one**, keep the rest |
| [OWNER-3](owner-decisions.md#owner-3) | The `RegionMapCheck` module | 12 | 792 | **Remove** |
| [OWNER-4](owner-decisions.md#owner-4) | Grapple display kept twice, and its browser mock-up | 3 | 482 | **Keep one copy** |
| [OWNER-5](owner-decisions.md#owner-5) | Options tables kept in two places | 9 | 226 | **Keep one home** |
| [OWNER-6](owner-decisions.md#owner-6) | Test reports that print and check nothing | 17 | 108 | **Move behind a switch** |

The other 135 rows need no decision: 114 were judged necessary code, 8 bug claims were wrong and 13 are duplicates.

## How far to trust this

- **Two agents looked at every finding.** The first read every file in full. The second had to defend the code, looking at settings, entry points, build scripts, loading by name and the documents.
- **A random sample was then read again.** In CUT-2, CUT-3, CUT-4, DOC-1 and DOC-2 that was 12 findings each, 60 of 633. None was wrong. With 95% confidence that still allows an error rate of about 5%, so up to about 30 of these 633 could be wrong.
- **Bugs:** all of BUG-1 and BUG-2 and 24 of the others were read again. The faults held, but two sat in code that is off by default and were moved to BUG-4.
- **For CUT-1 the whole repository was searched again** for every name said to be unused. Nothing new turned up. A few unused `using` lines can only be proved by a build.
- **Nothing was compiled or run in the game.** Bugs were found by reading. Where one was reproduced in a script, its entry says so.
- **Each line is counted once,** also where two findings overlap.

## What an approval sets off

- One pull request per batch, with one commit per module that names the finding ids. BUG-1 gets one for each bug, and the CUT-3 changes to the shared build files get their own.
- Every finding is compared with the current code first. If the code has moved on, the finding is dropped.
- A pull request that touches code is ready only when the module builds and passes its offline tests, and `tools/patch-check.ps1` where patches change. This needs a Windows PC with the game. The repository has no automatic checks.
- BUG-1 and BUG-2 also need a battle played by a person.
- Combat has two agents at work. Its changes go through the *Claims* list in `HANDOFFS.md`.

Merging this pull request only keeps the list in the repository. Your reply is what counts.

## Reply to copy

This is the suggestion above. Change what you disagree with, and list single findings by id under *Except*.

```text
Approve: DOC-1, BUG-1, BUG-2, BUG-3, BUG-5, CUT-1, CUT-2, CUT-3, CUT-4, DOC-2
Except:
Later: BUG-4, CUT-5
Reproduce first: BUG-6
Owner decides: OWNER-1 to OWNER-6
```

## Files

| File | What is in it |
|---|---|
| [bugs.md](bugs.md) | BUG-1 to BUG-6 |
| [removals.md](removals.md) | CUT-1 to CUT-5, DOC-1 and DOC-2 |
| [owner-decisions.md](owner-decisions.md) | OWNER-1 to OWNER-6 |
| [findings-bugs.csv](findings-bugs.csv), [findings-removals.csv](findings-removals.csv), [findings-owner.csv](findings-owner.csv) | Every finding, with its evidence |
| [findings-no-action.csv](findings-no-action.csv) | What was looked at and stays |

Line numbers are those of commit `dac11d6`. Links open the current file, so they may be a few lines off later.
