# Orchestra project and reading notes

**Bookmark · December 2, 2026.** Mike finished chapter 13 of *Orchestrating AI Agents*, including the hands-on exercise. Resume at chapter 14, **§14.1, “The Accounting Seam,” printed page 216 (PDF page 228)**. Carry forward the discount bug and ask what it cost to fix, including the failed attempt.

## What we built

Orchestra is a small, rule-based Python control plane. It takes a task, chooses an agent or a trusted skill, runs it, and records the outcome. The desktop runs Claude Code and Codex under supervision, Ollama for local model work, and native skills in offline Docker containers. Standard Python 3.9+ and PyYAML are sufficient for the package. We verified the setup with Python 3.12.

| Chapter | Where the project stands |
| --- | --- |
| 2–3 · Agents | Claude Code, Codex, and Ollama adapters share one result format. The six-probe bench checks what an agent can do and whether it stays inside its assigned workspace. |
| 4–5 · Control and delegation | The daemon takes requests from a durable file queue. Edit tasks use a private working copy and produce a diff for review. Each delegation writes an outcome. |
| 6–7 · Routing and memory | The router considers privacy, stakes, context, and autonomy. An untagged project defaults to P3. Reviewed project memories can inform later tasks. |
| 8–10 · Skills, tools, and budgets | Native skill trust is pinned to the reviewed content. Orchestra has an MCP memory server, local/cloud routing, and monthly spend checks. |
| 11 · Containment | Native skills and their self-tests run offline with read-only inputs and resource limits. A stop switch halts active native containers and holds waiting work for one Orchestra home. |
| 12 · Scheduling | Daily and interval jobs feed the queue. Duplicate submissions can share one request ID. The daemon supports one to eight concurrent reads, runs edits exclusively, and keeps a trace for each request. |
| 13 · Worked orchestration | Mike completed the reading and mapped a bug fix from brief through verification and merge. A general-purpose workflow that codes, verifies, and retries is still future implementation work. |

### What we verified on the desktop

- Recovery restored all **42** completions from the audit log and **$2.2707** of recorded cost. Seven recovered records lack the original task wording. A second recovery added zero rows. The evidence points to a pasted shell redirection as the probable cause of the empty outcome log. [Recovery record](docs/chapter-05.md#november-2026-outcome-log-incident)
- Claude passed all six bench probes. Codex first passed five. After its temporary-directory write permissions were tightened, it passed all six on the rerun. [Bench record](docs/chapter-03.md)
- With two Orchestra homes sharing a Docker engine, stopping one let the other finish. After a daemon crash, a separate stop command removed the orphaned container and its staged inputs. The chapter 11 suite passed **127 tests**. [Containment and recovery](docs/chapter-11.md)
- Three missed schedule intervals produced one link check. Two real Docker reads ran concurrently. An explicitly replay-safe read could retry once after a crash. A normal interrupted read stayed closed. A fresh clone passed **159 tests** at the chapter 12 baseline. [Queue verification](docs/chapter-12.md)

The original chapters 2–10 baseline had 94 tests. The first Docker increment brought that to 103. Open engineering work includes connecting Orchestra as an MCP client, implementing smart approvals, and coordinating workers across multiple hosts. The chapter 13 design and the chapter 14 accounting question below are separate items in that backlog.

## Using Orchestra on the Mac

The desktop checkout is `~/condor/_code/orchestra`. Its operating state lives in `~/.orchestra`, which expands to `/Users/boone/.orchestra` on the desktop. That folder holds local settings, skill trust, schedules, queued requests, and run history. In Finder, press **Command–Shift–period** to toggle hidden files. To open the folder directly from Terminal, run `open ~/.orchestra`.

**Start the desktop worker** in one Terminal tab and leave it open.

```sh
colima start --profile orchestra --activate=false
orchestra daemon
```

**Check its status and results** in a second tab.

```sh
orchestra state
orchestra schedule list
orchestra requests
```

To see a particular report, run `orchestra requests <request-id>`. For the sequence of events that produced it, use `orchestra trace <request-id>`. Replace the placeholder with an ID from the request list.

**The desktop owns the daily link check.** The registered job is `daily-links`. It runs the trusted `check-doc-links` skill against `~/throwaway` every day at **9:00 a.m. Louisville time**. The first manual run finished and found zero local Markdown links to check. The broken link reported in the chapter 12 verification came from a separate test project.

This command created the existing desktop schedule.

```sh
orchestra schedule add daily-links "Check Markdown links" --skill check-doc-links \
  --cwd ~/throwaway --daily 09:00 --timezone America/Kentucky/Louisville
```

| Intent | Command |
| --- | --- |
| Pause or resume this recurring job | `orchestra schedule pause daily-links` or `orchestra schedule resume daily-links` |
| Withdraw one pending request | `orchestra cancel <request-id>` |
| End active native skills and hold the whole home's queue | `orchestra stop` |
| Release the held queue | `orchestra resume` |
| Exit the foreground daemon after active work finishes | Press **Ctrl-C** in its Terminal tab |

## Chapter 13 · Mike's worked exercise

**Where to look in the book.** The pre-flight checklist for unattended operation is in §11.8, Listing 11.3, printed page 167 (PDF page 179). In chapter 13, §13.4 covers the compile-verify loop and §13.5 introduces the test pyramid. The hands-on exercise is §13.7, **“Trace Your Own Pipeline,” printed page 206 (PDF page 218)**. For each stage, decide who acts, where the work runs, when a human decides, and what check establishes that the stage passed.

**The blueprint.** For a feature that needs a plan, Mike would delegate the synthesis of sources to a supervised cloud agent when the project's privacy rules allow it. Give each requirement an ID. The coordinator flags any requirement with no corresponding issue. Mike reviews whether each linked issue actually covers its requirement and approves the plan before drafting starts.

**The example.** A 10% discount on $100 yields $99. The expected total is $90.

| Stage | Decision or evidence |
| --- | --- |
| Scope | Queue the issue with the expected result. A routine fix can proceed from its approved brief. Mike reviews the approach to a large or risky change before coding. |
| Reproduce | Run a local regression test that expects $90. Seeing it fail on $99 establishes that it detects the bug. |
| Patch | Give the coding agent the failing assertion and a private working copy. Keep the diff tied to the issue. |
| Verify | Rerun the same test and the pricing suite. Feed a specific failure back to the agent. Escalate with evidence when the attempt limit is reached. |
| Merge | Mike reviews the exact tested revision, its diff, and its test results before approving the shared-branch change. Production release is a separate decision when the team uses that step. |

**Any change to stored data or any database migration requires Mike's approval before an agent starts coding**, even when the patch is small. This decision also belongs in the brief handed to a new agent.

To resume after an interruption, keep the issue and requirement IDs, approved scope, revision, test evidence, attempt count, queue status, and the approval attached to that revision. The full reading notes also cover the eight named mechanisms, the software-release and customer-support examples, and where human review becomes the bottleneck. [Chapter 13 study notes](docs/chapter-13.md)

## Chapter 14 · Where the discussion starts

The book moves from verifying a result to accounting for the work used to obtain it. In Orchestra, outcome records already carry request and task IDs, attempt number, agent, input/output tokens when available, and reported dollar cost. Claude can supply dollars. Codex supplies tokens and leaves its dollar cost unknown. The monthly budget calculation sums numeric dollar amounts, so a Codex run can consume tokens without increasing that total. [Outcome records](orchestra/outcomes.py) · [Codex adapter](orchestra/adapters/codex.py) · [Monthly budget calculation](orchestra/router.py)

**Open study question.** Suppose the first discount patch fails and the second passes. What should Orchestra record on each attempt so Mike can later answer “What did fixing this one bug cost?” How should that answer read if one model reported dollars and another reported only tokens?

## Moving between desktop and laptop

The private GitHub repo carries the code, study notes, and handoff. Each Mac keeps its own `~/.orchestra`, credentials, and local paths. The desktop continues to own `daily-links`. The book PDF was in `~/Downloads/orchestrating-ai-agents.pdf` on the desktop. Use your own copy on the laptop. [Shared repository](https://github.com/boone10/orchestra) · [Laptop handoff](HANDOFF.md)

For an existing checkout, check `git status -sb` and `git remote -v`. On a clean `main`, run `git pull --ff-only`. For a fresh checkout, these commands use the laptop's GitHub access.

```sh
git clone git@github.com:boone10/orchestra.git ~/orchestra-laptop
cd ~/orchestra-laptop
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -m unittest
orchestra init
orchestra state
```

Before leaving a Mac, commit and push the code or notes you want to carry over. Pull on the other Mac before resuming. The relevant milestones on `main` are `f02bcfa` (chapters 2–10 import), `897e19f` (Docker containment and handoff fixes), `3dc7862` (operator stop), `170a1a1` (chapter 12), and `896328e` (laptop handoff and chapter 13 notes).
