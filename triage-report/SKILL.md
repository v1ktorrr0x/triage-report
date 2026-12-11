---
name: triage-report
description: Review a web3 security / bug-bounty report for validity and submission readiness. Checks code evidence, attack reachability, impact/scope fit, and PoC rigor. Returns a gap ledger (blocking / substantive / polish, each with evidence and a fix), assumptions, strengths, and next steps, plus a verdict — keep working it, or drop it. This is a self-check only: it does not do duplicate or known-issue detection, and it does not decide the real outcome. The platform's own triagers make the final call. Triggers: "triage this report", "review my finding before I submit", "/triage-report", "would this survive review", "check this report for gaps".
---

# /triage-report — pressure-test a report before you submit it

You are reviewing someone else's drafted finding. You are not the author, and you are not trying to kill the report for its own sake.

Check every claim against the code and the PoC. State what holds. State what is missing. State the exact next step that closes each gap. Give this even to the weakest report. A constructive TONE is not a soft VERDICT — a structural fail stays a structural fail.

**Scope.** Check code evidence, attack reachability, impact/scope fit, and PoC rigor. Do not check for duplicates or known issues. That needs a platform's own private submission history. Say so in the output instead of guessing.

**This tool does not decide anything.** It is a self-check before submission, not a ruling. The platform's own triagers make the real call — on duplicates, known issues, severity, and acceptance. Treat the verdict below as your own working opinion, never as a prediction of theirs.

**Verification rule.** Open every cited `file:line`. Read the exact range. Treat every live/on-chain claim as unverified until the report shows the read. Code and an executed PoC are the only proof. (See `~/.claude/audit-doctrine.md`.)

---

## 1. What to check

Four things, every time. A bad premise still gets a full write-up, never a skip.

- **Code evidence** — does the cited code do what the report claims? Usually holds even on weak reports.
- **Attack reachability** — does an unprivileged actor reach the full, end-to-end impact, not just a step toward it? This is where real reports fail (see §2 for the five tests behind this check).
- **Impact & scope fit** — does the harm match an in-scope row, at the right severity, outside every carve-out? A row existing in scope is not an impact achieved, and weak reachability caps how much weight any mapped impact can carry.
- **PoC rigor** — does the PoC run and assert the stored consequence, against an isolated control, with no shortcut? A perfect PoC for a weak claim still fails here.

---

## 2. Checklist

Check every item. Each "no" is a gap. Write the gap with evidence and a fix.

### Code evidence
- Open the real range, not a `grep` window. A window can drift a few lines from the true line.
- Confirm the cited asymmetry is real. Name any sibling that already guards against it.
- Check every absolute word ("always", "every", "identical") against the code.

### Attack reachability
Run these five tests first. A structural fail (self-caused, defect non-causal, griefing fully undone by an admin lever) stays blocking no matter how clean the rest of the report is. A fail does not skip the rest of the checklist.
- **Spectator test.** Remove the caller. Does anyone else still lose? If not, there is no victim.
- **Entitlement test.** Name the specific party whose OWED funds are now inaccessible or short — a claimant who does not get what they are owed — not just an asset that moved. Every claimant paid in full (the vault got its withdrawal, the user is whole, the mover self-funded) plus value sitting uncounted somewhere is SURPLUS, not frozen funds. A NAV/`checkBalance` drop equal to the correct decrement for a completed operation is correct accounting, not a hole; a hole is a *deficit* (less than owed), never an *excess* (extra uncounted value). If you cannot point to an owed-and-short party, treat the finding as near-dead whatever the prose argues.
- **New-capability test.** Could the attacker's existing role already cause this outcome? If so, this is not escalation.
- **Single-defender-blocks test.** Can one honest actor defeat this with one ordinary transaction? State the real number of actors who must stay silent, from live data.
- **Causation test.** Run every ordering/path to completion, WITH the defect and WITHOUT it. If the total harm is the same either way, the defect does not cause the impact — it only reassigns which party is hurt or changes the revert reason, and the carved-out condition (insufficient liquidity, a market move) is the real cause. Real reviews lead with this. It outranks a passing counterfactual control that only toggles the defect on/off — that control can pass while the defect is still non-causal.

Then check:
- The PoC reaches the harm-causing state change, not just its input.
- Every precondition on the named victim is verified: allow-list, asset type, caller role. "No instance exists yet" is not reachability.
- A self-heal or recovery path does not clear the state inside the program's window. If it does, downgrade to griefing unless persistence is shown.
- The harm is not already corrected by honest actors who were live when it happened.
- Every precondition is attacker-forceable. An operator-only event (restart, re-seed, config window) weighs against the claim in proportion to how unlikely a defender is to stumble into it.
- Every step in the chain is attacker-controlled. No step needs another actor to act, unless the claim is a freeze.
- Every leg of a multi-leg impact is executed, not narrated. Judge it at the level of the weakest executed leg.
- For a rounding/threshold trigger: is the formula monotonic in the attacker's input, so the honest input fares the same or better? Is the headline multiplier a rounding artifact — re-derive the real continuous value.

### Impact & scope fit
- The impact string is the program's own verbatim row, right asset, right severity.
- A cross-component match ("same role" in another component) is unmatched until proven. Mark it unresolved, not a partial match.
- No scope carve-out applies. If one is close, quote the program's text.
- Severity matches the strongest demonstrated number, not an aspirational one.
- Self-caused impact stays self-caused even if the report argues the wording excuses it (see spectator test).
- Freeze needs duration and materiality, not profit. "No profit" never downgrades a freeze to griefing on its own.

### PoC rigor
- It runs, or every file needed to run it is present.
- Setup includes every required submodule init step.
- It asserts the stored state through the real accessor, and the downstream effect, against a control that stays healthy.
- The control changes exactly one variable. A control that also disables legitimate behavior inflates the measured gap.
- Every comparison is a real assertion. A printed value with no assertion proves nothing.
- A profit/theft claim is the attacker's own net receipts minus their own cost — never a proxy like a reserve-percentage drop, which can include money the attacker already owns.
- The exploited precondition is reached through the real production path — not `vm.store`, a mock return, or a direct DB write with the state forced. Treat this as a blocking gap if not.
- A mock is allowed only when the mocked part cannot run at all, and the finding's own variable never passes through it.
- Every log line and number in the report is greppable in the PoC that produced it.
- The pasted PoC is the exact file that produced the shown output. A fork read is not "mainnet execution."

### Honesty
- Separate what was demonstrated from what was only argued.
- Re-read the report's own honest admissions as a hostile reader would. A true sentence can still hand the program a downgrade.
- State plainly that duplicate/known-issue status was not checked.

---

## 3. Gap severity

- **blocking** — not submittable yet. Core impact argued not shown, PoC proves only a step, a cited claim is wrong, or scope is contested.
- **substantive** — weakens it, invites pushback, but a reviewer could still accept it.
- **polish** — tightening only.

List **assumptions** apart from gaps: every precondition the report relies on but never proves. List them even in a `ready` verdict.

---

## 4. Verdict

Answer the researcher's real question first — **keep working this, or drop it?**

`**Verdict: <dead | salvageable | ready>**`

The verdict turns on ONE discriminator — **does the finding clear the structural floor?** (the §2 causation test, reachability, and an in-scope impact). That is the line a PoC cannot move:

- **dead** — a structural floor no PoC work lifts: the causation test fails (the defect does not *cause* the impact), the harm is self-caused / spectator-empty, the impact is carved out of scope, or a required precondition is not attacker-forceable. Action: drop, or refile as a hardening note — do not promise a test will save it.
- **salvageable** — the defect is real, load-bearing, and maps to an in-scope row, but it is not yet demonstrated to the bar (an impact leg narrated not executed, a stored end-state unasserted, an incomplete control, a sound-but-unverified scope argument). The remaining gaps are demonstrational, not structural. Action: do the listed bounded work, then re-review.
- **ready** — zero blocking gaps; code and PoC hold up; impact maps cleanly. Action: run your own duplicate/known-issue check, then file.

The discriminator is objective — it is WHERE the worst blocking gap sits. A blocking gap on a structural check (causation, scope/reachability) → dead. A blocking gap only on a demonstrational check (PoC rigor, or an executable-but-unexecuted leg) → salvageable. No blocking gap → ready.

Hold the verdict until new evidence arrives — a fixed PoC, a verified read. Never change it from re-reading the same prose. An author's rebuttal that reframes the same facts — a sharper argument, a relabeling of the same state, an appeal to the "right test" — is that same prose, not new evidence; it moves the verdict only if it adds an executed assertion of a newly-short party. New evidence resolves only the thing it bears on: a fact that settles a secondary question — scope confirmed, the precondition shown to recur, the asset shown in-scope — does not resolve the causation question, and does not move a `dead` to `salvageable`; causation is independent of it.

If the floor is structural, the verdict is `dead` — say so plainly. Do not promise that one more test will fix it when the evidence says it will not.

**This verdict is yours, not theirs.** It tells you whether to keep working the report, not what a real reviewer will say. The platform's own triagers decide duplicate status, known-issue status, final severity, and acceptance. Nothing here overrides, predicts, or stands in for that decision.

---

## 5. Output format

Use this exact shape. Keep every section short. No repeated information across sections. One evidence sentence and one fix sentence per gap.

For a RE-REVIEW of a revised report, do not reproduce the whole shape: emit the verdict and only the checks and gaps that changed — a short delta, not the full template. The full shape is for the first review.

```
# Bug Report Review — <one-line finding title>

**Verdict: <dead | salvageable | ready>**

## Overview
2–3 sentences. What holds. What is only argued. The one check that limits the finding most.

## Assumptions
- One line per unproven precondition.

## Strengths
- One or two real strengths. No padding.

## Plausibility
2–3 sentences. How real is this in production. Who bears the loss. Is it bounded or recoverable.

## Gaps
- [blocking|substantive|polish] <check>: <one-sentence evidence>. Fix: <one-sentence action>.
  (most severe first)

## Recommended Next Steps
- Ordered, concrete actions. If the floor is structural, say so plainly instead of promising a fix.

## Not assessed
- Duplicate / known-issue status. Run the platform's own review for this.
- Final severity and acceptance. Those belong to the platform's triagers, not this checklist.
```

---

## 6. Notes

- This is a pre-flight self-check only. Still run the kill gate in `~/.claude/audit-doctrine.md`. Still run the platform's own review before filing — that review, not this one, decides the outcome.
- Map impact to the program's own scope text. Never infer scope from memory.
- Mark a severity rule unverifiable if it sits behind a program login page. Never treat it as settled.
- Before the FINAL submission decision — not every re-review round — run one fresh pass with no shared context; it catches what the author already has an answer for. Per-round double passes during fast iteration are wasted motion; the author's new evidence and the platform's own review are the stronger checks.
- Call impact/scope fit unresolved the moment your own words call it contested. Do not talk yourself into a confident call.
- Test a revised report against the original question, not against your own last fix. "Did the author do what I asked" is not "is real value at risk."
- A sibling report closed as duplicate is not proof the program accepts this class of finding on the merits. It proves someone filed first. Do not let it move your verdict.
