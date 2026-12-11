# triage-report

A Claude Code skill that checks a web3 security / bug-bounty report for validity and submission readiness before you file it.

It reviews a drafted finding the way an experienced reviewer would: check the evidence, state what holds, state what is missing, and give the exact next step to close each gap. The output is constructive by design — it never returns a bare rejection.

**This is a self-check, not a ruling.** The platform you submit to has its own triagers, and they make the real call — on duplicates, known issues, final severity, and acceptance. This tool only helps you find gaps before they do.

## What it checks

- **Code evidence** — does the cited code actually do what the report claims?
- **Attack reachability** — does an unprivileged attacker reach the full, end-to-end impact, not just a step toward it?
- **Impact & scope fit** — does the harm match an in-scope severity row, outside every carve-out?
- **PoC rigor** — does the proof of concept run and prove the claim against a clean control, with no shortcuts?

Gaps are ranked **blocking**, **substantive**, or **polish**, each with one line of evidence and one line of fix. The skill ends every review with a plain verdict — keep working it, or drop it — plus the concrete next step.

## What it does not do

- It does not check for duplicate or known-issue status. That requires a platform's private submission history, which is not available locally. The skill says so plainly in its output instead of guessing.
- It does not decide final severity or acceptance. Those are the platform's triagers' call, not this tool's.

## Installation

Clone the repo and copy the skill folder into your Claude Code skills directory:

```
git clone https://github.com/v1ktorrr0x/triage-report.git
cp -r triage-report/triage-report ~/.claude/skills/triage-report
```

On Windows (PowerShell):

```
git clone https://github.com/v1ktorrr0x/triage-report.git
Copy-Item -Recurse triage-report\triage-report $HOME\.claude\skills\triage-report
```

Restart Claude Code, or start a new session, so it picks up the new skill. Confirm it loaded by running `/triage-report` — it should show up in the skill list.

## Usage

Invoke it with a drafted report:

```
/triage-report path/to/report.md
```

or paste the report text directly. The skill returns a write-up: checks, gaps, assumptions, strengths, a verdict, and next steps.

## Scope

Built for web3 / smart-contract security findings — the kind submitted to bug-bounty and audit-contest platforms. The checklist generalizes across programs and chains; it is not tied to any one target, engagement, or platform.
