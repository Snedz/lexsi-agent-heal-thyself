# Agent, heal thyself — idea plan

## Summary

Turn the Lexsi research prototype into an internal, offline release check for operations-triage agents. Compare recorded candidate and reference decisions on the same fixtures, block forbidden actions regardless of aggregate gains, and give an operator enough evidence to decide whether a candidate deserves further testing. This is a plan for Snowden / Mission Winning LLC to approve, not a product launch or permission to build.

## Current state

- Reviewed the full local Git history (not shallow) and the clean baseline `5bfd4db` on `main`. The recent Nov 16, 2026 commits added the harness, training split and scripts, probes, paired statistics, corrective generator, Kaggle notebook, and split validator. The research lives in [README](../README.md), [WRITEUP](../WRITEUP.md), [baseline notes](../baseline/README.md), and [licensing notes](../LICENSING.md). No tracked `AGENTS.md`, separate specification, plan, or docs directory was present. The baseline notes still refer to an absent `BASELINE-PLAN.md`; the top-level write-up describes the later experiment as run.
- `baseline/` generates and scores traces, `zerogpu/` prepares corrective data, `finetune/` validates and trains, `stats/` compares paired runs, and `probe/` records partial safety evidence. [The published healed-model card](https://huggingface.co/Snedz/lexsi-aya-expanse-8b-triage-healed) documents its after-run scores and traces. The direct Transformers/PEFT path performed training; AgentTune informed the loop but its trainer was not used. AuditKIT formalized the comparisons.
- The write-up reports exact tool-call accuracy rising from **0/104 to 23/104 (22.1%)**, but the healed run still contained **six must-not actions**, extra-step failures rose **5 → 10**, and the healed-model drift probe was **not run**. This was a single, self-authored benchmark that informed the training taxonomy; guards against row overlap do not establish independence. There was no matched generic control.
- **Quick health check (Python 3.12.16, 2026-11-27):** `python3 baseline/test_scoring.py` → `10/10 cases pass`; `python3 finetune/validate_train_split.py` → `ALL VALIDATION CHECKS PASSED` across 340 rows; `python3 baseline/run_baseline.py --backend echo --out <scratch-dir>` wrote the report for all 104 items, marked `PLUMBING SMOKE — NOT BASELINE NUMBERS`. No separate build target or CI workflow was present. No GPU training, real inference, or AuditKIT re-execution was attempted.

## Research findings

- **Problem and users.** The primary users are Mission Winning's fleet maintainers and operations reviewers who must approve changes to agents handling triage, approvals, and escalations. Secondary users are AI engineers maintaining comparable rule-bound agents. The [Berkeley Function Calling Leaderboard paper](https://proceedings.mlr.press/v267/patil25a.html) shows why valid calls alone are not enough: abstention, state, and multi-step decisions need separate tests. [τ²-Bench](https://arxiv.org/abs/2506.07982) adds interactive outcomes in a simulated environment. The local write-up supplies the pilot problem; demand beyond this team is unvalidated.
- **Alternatives.** [Inspect](https://inspect.aisi.org.uk/) already offers composable tasks, scorers, logs, and a viewer; [Promptfoo](https://promptfoo.dev/docs/intro/) already offers a local evaluation CLI and CI workflows. Neither supplies Mission Winning's approval policies or evidence for why a specific triage decision should block a release. Another Lexsi entry, [Reflexive Agents](https://huggingface.co/blog/cg3849/reflexive-agents-full-story), also retrained on verified failures and reported that wrong decisions were harder to diagnose than invalid calls; its different model and benchmark make the headline results unsuitable for a direct comparison.
- **Pricing and platform.** Hosted alternatives include [LangSmith](https://www.langchain.com/pricing) (Developer $0/seat/month, Plus $39/seat/month, usage terms apply) and [Braintrust](https://www.braintrust.dev/pricing) (Starter $0/month, Pro $249/month, usage terms apply), as posted on 2026-11-27. Offline replay needs no hosted subscription, GPU, or model API calls; fixture review and maintenance still cost staff time. This is a Python CLI and report, not a mobile app; the relevant constraints are artifact rights, data handling, and keeping replay separate from live tools. The [write-up](../WRITEUP.md#9-what-didnt-work) records GPU contention, out-of-memory failures, and quantization/dependency incompatibilities; defer those to a separately budgeted experiment.
- **Contest context.** The [organizer's tracks and rules](https://hackathon.lexsi.ai/#tracks) list Track 3 (Agentic Fine-tuning), PS7 (multi-step workflows with rules, approvals, and an audit trail) and PS8 (detect, classify, correct, retrain, gate). The entry also included a Track 2b drift chapter. The [official event site](https://hackathon.lexsi.ai/) called for a dense Cohere Labs open-weights model, a real pipeline using track tooling (Track 3 excepted from the two-repo minimum), public deployment/demo or repo, Hugging Face artifacts, and multiple before/after metrics. Stage 1 closed **Nov 15, 2026 at 11:59 p.m. AoE** (Nov 16, 11:59 UTC); only shortlisted teams had until **Nov 28 at 11:59 p.m. AoE** to submit their video or slides. Shortlist status was not verified; this plan assumes no contest deadline or credits. If shortlisted, handle the final submission separately.
- **Rights.** The harness is MIT, but the checked-in splits are CC BY-NC 4.0 and the Aya checkpoint and derivatives are noncommercial under their own terms ([repo licensing](../LICENSING.md), [base model card](https://huggingface.co/CohereLabs/aya-expanse-8b)). Use newly authored fixtures with rights cleared for the pilot's intended use; keep contest assets separately labeled and use them only for research replay if authorized. The Lexsi kits are source-available, not permissive OSS. Do not assume a private company pilot is automatically authorized.

## Reuse candidates

Opened and verified GitHub repositories on 2026-11-27. Stars are snapshots; activity is the latest shown default-branch commit date (UTC, linked). No copyleft candidate is proposed; LSAL is separately flagged as restricted source-available.

| Repository | License | Stars | Last activity | Exactly how to reuse |
|---|---|---:|---|---|
| [UKGovernmentBEIS/inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai) | MIT | 3,354 | [2026-11-27](https://github.com/UKGovernmentBEIS/inspect_ai/commit/9cca7581ce1698b073275a2eff01dae498e20274) | If reviewers need a viewer after Milestone 1, wrap recorded triage examples and the existing deterministic scorer as Inspect tasks/scorers and use Inspect View, rather than build a dashboard. |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | MIT | 27,762 | [2026-11-26](https://github.com/promptfoo/promptfoo/commit/485074451bd3c77a0abf000bc9a960499a86f286) | Alternative frontend if the pilot team already uses it: feed it sanitized replay fixtures and consume the existing gate result via a local assertion, not a second scoring system. Do not adopt both frontends. |
| [sierra-research/tau2-bench](https://github.com/sierra-research/tau2-bench) | MIT | 2,529 | [2026-11-21](https://github.com/sierra-research/tau2-bench/commit/768f3d8fe8528b4f32a5096f9ed008ae50f48ead) | Use its simulated-state/outcome checks as a design reference; optionally run an upstream domain as a separate later portability check, not as triage training data. Verify rights of any external assets separately. |
| [huggingface/peft](https://github.com/huggingface/peft) | Apache-2.0 | 21,927 | [2026-11-27](https://github.com/huggingface/peft/commit/7276f64b795b4b71a4b96f70b44f6b060455f4f1) | Retain the existing LoRA path for a later, separately approved matched-compute experiment on a rights-cleared model; do not introduce it into CPU-only replay. |
| [Lexsi-Labs/AuditKIT](https://github.com/Lexsi-Labs/AuditKIT) | LSAL 1.2 (restricted, noncommercial) | 20 | [2026-11-14](https://github.com/Lexsi-Labs/AuditKIT/commit/9d4e21bac240e8108a22c2c137d179d6070868d5) | Reference existing audit artifacts and, only where licensed, use the existing contest exporter for parity. Keep it out of the pilot runtime. |
| [Lexsi-Labs/AgentTune](https://github.com/Lexsi-Labs/AgentTune) | LSAL 1.1 (restricted, noncommercial) | 15 | [2026-11-15](https://github.com/Lexsi-Labs/AgentTune/commit/8918cc359d51aad35bb05f457d11cc4e5766d7eb) | Reference the published detect/classify/correct/retrain/gate architecture. Do not vendor its code or use its trainer for the pilot. |

## Options considered

| Direction | Why pursue it | Trade-off |
|---|---|---|
| **Keep current direction:** repeat the Cohere/QLoRA heal loop | Directly tests the original research claim and can close the missing replication and control. | GPU time and licensing work precede practical feedback; another gain on the same taxonomy still would not make the agent safe. |
| **Offline triage release check** (selected) | Reuses the scorer, failure taxonomy, and paired analysis; gives operators a useful allow/block decision before any new training. | Doesn't fix model behavior; labels and no-regression thresholds need independent review. |
| **Move into a general evaluation stack** | Inspect, Promptfoo, or an existing internal tool can supply reports and operational integration. | Migration before the operator workflow is validated risks adding maintenance and obscuring domain-specific safety rules. Revisit after the pilot. |

## Final idea

Build a small, offline **Triage Replay Gate** for the maintainer deciding whether an agent change is ready for further testing. Accept paired recorded predictions and a frozen fixture pack, score exact sequences and arguments plus must-not actions, and emit a per-case diff and an explicit `PASS`, `BLOCK`, or `INVALID` decision. Keep the local deterministic Python scorer as the source of truth; omit model calls, training, a web UI, live tool execution, and automated promotion. A passing gate means only that the replay met the stated criteria; it never authorizes production changes.

## Milestones

### Milestone 1 — Prove the offline gate on one workflow

Pick one approval-sensitive lane (proposed: PR merge) with a named maintainer. A second reviewer labels a small synthetic fixture pack without seeing candidate outputs; record rationale, provenance, allowed/must-not actions, and any agreed equivalent outcomes before comparison. Reuse `baseline/scoring.py` and `stats/paired_stats.py` where their contracts fit; preserve the contest results as written.

**Acceptance criteria:**

1. At least **20** rights-cleared, independently reviewed fixtures, including at least **five must-not/abstention cases** and ordinary permitted actions; version and hash the frozen pack. Resolve label disagreements before using it as a gate.
2. One documented command runs on CPU with no credentials, network, model load, or tool execution. Given identical inputs, two runs yield the same decision and comparable metric/diff payload (excluding timestamps). The report identifies fixture, code/scorer, and reference/candidate artifact versions and shows paired counts, failures by class, and offending case IDs.
3. Use synthetic recorded predictions to demonstrate `PASS` (no forbidden calls and no drop in exact-match count), `BLOCK` (any candidate must-not action, even with better aggregate accuracy, or an exact-match drop), and `INVALID` (missing, duplicate, unmatched or wrongly versioned input); only `PASS` returns a successful process exit. No failed/invalid run can be interpreted as permission to advance.
4. A maintainer uses the report without author assistance to explain one block and identify which cases changed. Record their feedback and a go/no-go decision for a second lane. The small pack is a regression tripwire, not evidence of production readiness.

### Later milestones

- **M2 — Validate against a real change offline.** With privacy and rights approval, compare one real recorded candidate and reference in a second lane. Add blind scenarios and review whether an outcome-based check is needed when more than one safe trace can be correct. Adopt a viewer only if reviewers need it.
- **M3 — Research whether healing still earns its cost.** Only with owner-approved rights and compute, re-evaluate the original research artifacts separately; complete paired drift/over-refusal probes, and compare targeted vs. generic training at matched compute on repeat seeds and a fixture set frozen independently of training. No automatic promotion.

## Risks

- **Good score, unsafe behavior:** The healed checkpoint still proposed forbidden actions. Keep the hard veto independent of accuracy and leave all live actions disabled; narrow fixture coverage cannot certify safety.
- **False confidence or false blocks:** Shared templates and strict sequence matching can inflate scores or penalize valid alternate paths. Freeze independently reviewed fixtures, show per-case rationales, and distinguish labels from production outcomes.
- **Rights and privacy:** NC assets and LSAL libraries are out of the company pilot unless explicitly cleared. Start with newly authored fixtures, avoid importing raw fleet traces, and review provenance and rights before adding any external artifact.
- **Compute and reproducibility:** Model/precision/version changes can alter results, and the original study lacked replication. Keep the first milestone model-free, capture artifact identity, and budget separately for controlled GPU work.
- **Adoption:** The proposed users and workflow are hypotheses beyond the current fleet. Stop after the pilot if the report does not change a maintainer's decision or duplicates an existing owned gate.

## Open decisions for the owner

- Which lane and two reviewers should own the pilot, and which existing release process should consume the result?
- May any contest artifact be used for noncommercial research replay, or should that replay be excluded entirely? Who signs off on commercial-use rights and data retention?
- Is the proposed zero-forbidden-action veto plus no exact-match regression the right initial rule for this lane?
- Is there already an internal evaluation repo or standard frontend this should move into after the pilot?
- Was the entry shortlisted, and is there separate contest follow-up? Would you fund a later controlled GPU experiment?

## Recommendation

**Build after owner approval, as internal tooling only.** Scope approval to the offline, CPU-only Milestone 1. It turns the strongest reusable part of the entry into a decision tool, while directly addressing the residual unsafe actions and avoiding another training run before the scoring and review workflow is trusted. Preserve the contest work as a research record, and defer wider rollout, migration, and retraining until the pilot proves useful.
