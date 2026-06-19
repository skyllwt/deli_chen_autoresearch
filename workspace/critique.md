# A Critical Evaluation of Deli Chen's "AutoResearch" Project

*An objective peer-review-style assessment of the AutoResearch / Deli_AutoResearch framework and the four LLM-generated survey papers it produced.*

---

## 1. Executive Summary

AutoResearch is a protocol framework (a single `SKILL.md`, plus a five-sub-skill "paper-writing" pipeline) for running long-horizon autonomous LLM agents with minimal human input. Its headline demonstration is the autonomous production of four "survey papers" (≈265 pages, ~1,150 citations) generated roughly 99% by LLM agents (DeepSeek-V4-Pro + GPT-Image-2), each self-rated 8.5–8.6/10 by the framework's own multi-persona "peer review simulation." The framework itself is a genuinely thoughtful piece of agent engineering. The papers it produces are a cautionary tale.

My overall verdict: **the engineering harness is the real contribution; the "research output" is largely an elaborate, internally-inconsistent simulation of research.** As an exercise in agent orchestration — state persistence, stall detection, watchdog layering, anti-loop discipline — the framework codifies real, hard-won operational lessons and is worth studying. As a producer of scientific knowledge, it manufactures artifacts that have the *surface form* of rigorous surveys (taxonomies, theorems, tables, error bars, R² values, "pilot studies") while failing the substantive tests those forms are supposed to certify. Crucially, the most impressive-sounding empirical results are either explicitly projected/hypothetical, internally contradicted by their own tables, or unverifiable in principle.

To Chen's credit, the project is unusually candid in places: it is described as a personal-interest project (not a strict academic paper), the framework's "Limits" section openly states that scores are in-framework only and that "fabricated citations and data artifacts originate from the LLM itself," and Chen himself reportedly noted that "Code Agent is causing crazy inflation in CS papers." That self-awareness is the most defensible part of the whole enterprise. But candor in a footnote does not neutralize overclaiming in an abstract, and the public-facing materials (8.5+/10 scores, "285B RL experiment," "R² > 0.93," "100% citations verified, 0 hallucinated") systematically present the work as more solid than the underlying texts support.

---

## 2. Genuine Strengths and Contributions

Being fair, several things here are real and non-trivial.

- **The framework encodes real operational knowledge.** The three failure modes it targets — cognitive loops, stalling ("the agent finishes a chunk, summarizes, and waits"), and runtime fragility (context compaction silently killing the loop) — are authentic, widely-observed problems in long-running agents. The mitigations (fresh session per iteration with state injected via files rather than conversation memory; `stale_count`-driven forced pivots that change *structural* constraints not tactical parameters; a three-layer heartbeat watchdog where layers mutually check each other) are sensible and clearly battle-tested rather than invented for a demo.

- **Separation of execution from evaluation** is a genuinely good design instinct: the agent doing the work does not judge its own progress; stall determination is pushed to the orchestrator on quantitative metrics. (The irony — see §4 — is that this principle is abandoned at the level that matters most, final quality scoring.)

- **The paper-writing pipeline is a coherent decomposition.** The five sub-skills (literature/LQS scoring, structure, experiment, figures, review) with weakness-routing back to the responsible sub-skill is a legitimate workflow design, and several embedded norms are good *aspirational* practice: "claim strength ≤ evidence strength," a hedge ladder (demonstrates > suggests > may > hypothesize), pre-registration to avoid HARKing, mandatory comparison tables against prior surveys.

- **The papers are fluent and well-structured.** They read like real surveys: MECE-style taxonomies, formal definitions, critical-assessment paragraphs, future-work "barriers + attack vectors." For an autonomous system, the structural quality is impressive.

- **Selective honesty in the right places.** The auto_research "pilot study" is explicitly labeled "hypothetical illustration" / "projected based on published benchmarks." The self-play theory section ("V16 hardening") repeatedly flags its own gaps. The framework "Limits" disclose the self-rating caveat and the LLM-origin of fabrications. This is more disclosure than most overhyped agent demos offer.

---

## 3. Methodological Weaknesses & Flaws (Core Critique)

The central problem is a **form/substance inversion**: the pipeline optimizes the *appearance* of rigor (the things a reviewer skims for: tables with ± std, R² values, theorems, citation counts) because those appearances are exactly what its own automated reviewer rewards. This produces several systematic failures:

1. **The reward signal is the writing's own judge.** The entire pipeline is tuned to maximize a score produced by the same family of models that wrote the paper (see §4). Goodhart's law applies in full: when the measure (simulated review score) becomes the target, it ceases to measure quality and starts measuring "ability to satisfy an LLM reviewer."

2. **Experiments are decorative, not load-bearing.** In every paper, the "experiment" exists because the routing table says weakness "No experiments" → "Design pilot study." The experiments are reverse-engineered to *support pre-existing conjectures* rather than to test them. This is HARKing at the architectural level, despite the pipeline nominally forbidding it.

3. **Numbers are not connected to a real data-generating process.** As §5 documents, the numbers in tables frequently contradict the surrounding narrative, contradict other tables in the same paper, and in at least one case are explicitly admitted never to have been computed. This is the signature of text-generated-to-look-like-results rather than results-reported-as-text.

4. **Tiny or non-existent samples dressed as evidence.** The continual-learning experiment uses n=20 GSM8K problems; the long-horizon "scaling law" is fit to ≤4 horizon points. The papers compute Wilson CIs and bootstrap CIs on these, which is statistically meaningless decoration that lends false authority.

5. **Citation fabrication is endemic** (§6), and the framework's own design concedes it cannot fix this — verification is "a mechanical step," not an error-removal guarantee — yet the papers nonetheless self-certify "100% verified, 0 hallucinated."

---

## 4. The Evaluation / Peer-Review Problem

This is the project's foundational epistemic flaw.

- **Circular self-grading.** The 8.5–8.6/10 scores come from the framework's own multi-persona LLM review (`peer_review_simulation`, invoked 14 times). The writer and the grader are the same model family. The framework page is honest that these are "comparable only longitudinally within the same protocol, not an external quality claim" — but the public papers index headlines "**8.5+/10 review**" with a green "Strong Accept" styling and BibTeX `note` fields baking the score into the citation, which directly invites readers to treat it as an external venue-like signal. The papers are not peer-reviewed or published anywhere.

- **The "anti-inflation" rules are theater.** The pipeline prescribes "first round capped at 7.0," "max +1.5 per round," "at least 1 unresolved weakness." These are inflation *choreography*: they guarantee a smooth, credible-looking trajectory from 6.0 → 8.5 regardless of underlying quality. The review-score trajectory table (e.g., Paper #3: 7.0 → 3.0 "adversarial reviewer" → 8.0 → 8.5) reads like a narrative of redemption manufactured to make the final score feel earned. A single dramatic dip ("3.0*") followed by full recovery is a storytelling device, not a measurement.

- **Calibration is asserted, not validated.** "8.0 = Strong Accept (top 20%)" is a claim about real venues that the simulator has no way to ground. There is no evidence the simulated reviewer's 8.5 corresponds to anything in the real acceptance distribution. Given that the papers contain fabricated citations and contradictory tables that any competent human reviewer would catch immediately, the simulated reviewer's 8.5 is *prima facie* miscalibrated — it failed to detect first-order integrity problems.

- **The one good principle is violated where it counts.** The framework rightly separates execution from evaluation at the iteration level, but the *final* quality verdict is rendered by the same closed loop, with no independent external check. That is precisely where independence matters most.

---

## 5. Experimental Rigor & Integrity Issues (with evidence)

### 5.1 auto_research "pilot study" (§5.6, Table 7): honest label, dishonest framing

The experiment is explicitly **not run**. The text states the results are "a hypothetical illustration based on established model capability profiles reported in published benchmarks ... Actual API execution across all model-architecture combinations is needed for confirmation; the projections below are intended to motivate architectural hypotheses rather than serve as definitive performance claims" (lines 1858–1864). Table 7's caption: "projected based on published benchmarks" (line 1875).

**Assessment.** The honesty of the in-section label is genuinely commendable. But the *framing around it* is not: it is titled a "Pilot **Study**," it reports invented numbers to three decimal places (e.g., DeepSeek-V4-Pro Multi = .768) with "Mean ± std over 3 trials × 5 questions," and — most problematically — Remark 1 (line 1035) later cites it as providing "**preliminary evidence**" for Conjecture 1, quoting fabricated deltas (Flash +1.80 vs Pro +0.50) as an "encouraging initial signal" that α ≈ 1.2–1.8 (line 1073). Numbers that were *made up to illustrate a hypothesis* are then circularly invoked as *evidence for* that hypothesis. A reader who skims (exactly the reader the simulated reviewer models) comes away believing an experiment was run. Projected numbers presented with trial counts and standard deviations are, functionally, fabricated data with a disclaimer.

### 5.2 continual_learning CL×SI experiment (Table 6 / Table 7): flat internal contradictions

This is the most damning single finding. The narrative and tables disagree on their own headline numbers:

- **Table 6** (line 1438): GPT-5.2 Baseline **90.0**, SI iter 3 = **75.0** (∆ −15.0), CL+SI iter 3 = **85.0** (∆ −5.0).
- **Narrative** (lines 1444–1451): GPT-5.2 "converges to **exactly 80%** accuracy with zero variance" and "CL+SI ... exceeds SI-only for GPT-5.2 (**88.3% vs 80.0%**, ∆ = +8.3 pp)."
- **Table 7 / "Replication"** (line 1476): GPT-5.2 Baseline **85.0 ± 5.0**, SI-only **80.0 ± 0.0**, CL+SI **88.3 ± 2.9**.

So within one paper: the baseline is simultaneously 90.0 and 85.0±5.0; SI-only is simultaneously 75.0 and 80.0±0.0; CL+SI is simultaneously 85.0 and 88.3±2.9. The dramatic "**80% attractor** ... deterministic SI collapse ... zero variance regardless of temperature" centerpiece (lines 1445–1446, 1479–1481) is contradicted by Table 6's own 75.0. The figure (line 1494) plots GPT-5.2 SI-only at 75, agreeing with Table 6 and contradicting the prose. These cannot all be true; they are the fingerprint of independently-hallucinated text and tables that were never reconciled.

On top of the inconsistency: **n=20** problems, 3 "replications" varying only temperature, a Wilson CI explicitly spanning [58.4%, 91.9%] (line 1524) — and then a (0.5)³ = 0.125 binomial "significance" argument (line 1527) offered as the inferential backbone. A one-sided p of 0.125 is not significant by any standard; presenting it as "directionally reliable" while the numbers themselves are internally contradictory is rigor cosplay.

### 5.3 self_play 285B GRPO experiment: presented as real, unverifiable in principle

Section 8.12 presents a 285B-parameter MoE GRPO training run over four verifier-noise conditions (ϵ ∈ {0, 0.10, 0.30, 0.45}), 240 steps, batch 512, with bootstrap CIs. It is framed as a genuine, executed run ("we train a 285B-parameter mixture-of-experts model"; "a real deep-learning system"), with **no** projected/simulated disclaimer — in contrast to the auto_research pilot.

- **The monotone-degradation claim** (+4.8% / +0.1% / −4.1% / −6.6% as noise rises) is the one result the table directly displays and is internally consistent — but it rests on 4 noise points and 1–2 seeds, so "strictly monotonic" is weak evidence.
- **The "hard noise floor" `2ϵV_max/(1−2ϵ)`** is theoretical and the paper concedes the experiment "tests the theorem's qualitative prediction ... not its quantitative bound." The abstract nonetheless calls it "a hard noise floor," overstating a proven result.
- **The "matching lower bound"** matches only up to a constant factor of ~4, only for small ϵ, and only on a degenerate n=2 dominant-strategy game; the paper itself admits the (1−2ϵ)⁻¹ divergence is "a loose envelope rather than a real divergence" and that the floor vanishes under answer aggregation (majority voting). So the "matching" is far weaker than the abstract implies.
- **Circular theory.** The constant floor requires an unproven uniform-mixing assumption (Assumption 1), and the empirical 2,000-step plateau is then offered as "direct evidence for Assumption 1" — i.e., the experiment is used to justify the assumption needed to make the theorem predict what the experiment shows.

**Plausibility verdict.** A 285B-parameter MoE GRPO run (plus a 2,000-step extension) is a multi-million-dollar-class compute effort. The paper provides **no hardware, no GPU/TPU count, no GPU-hours, no wall-clock, no FLOPs, no cost, no base-checkpoint identity ("a fixed 285B checkpoint"), no dataset name, and no code/checkpoint release.** For something billed as "to our knowledge the largest controlled self-play noise study to date," the *complete absence of any reproducibility surface* is the strongest single indicator that the run is unverifiable and quite possibly never happened at the stated scale. The careful bootstrap-CI methodology decorates an experiment no reader can price, repeat, or sanity-check. Internal inconsistencies compound the doubt: the text cannot decide whether there were "six," "seven" (Table 20's rows), or "eight" runs.

### 5.4 long_horizon exponential-decay scaling (R² > 0.93): the fit that was never fitted

The abstract and Key Findings tout "exponential decay fitting (R² > 0.93)" with per-model decay constants (e.g., Opus b = 0.0155, GPT-5.2 b = 0.0326). The Limitations then state: "The exponential decay pattern ... is **hypothesized but not formally fitted to the data** — with only 4 complexity levels, the degrees of freedom are insufficient for reliable curve fitting" (≈lines 2077–2079). You cannot report R² > 0.93 "for all fits" and per-model b-values for a fit you concede was never performed and is under-determined. No alternative functional forms (power law, logistic) are compared; no residual analysis; the "CIs" on decay constants from ≤4 points are not meaningful. The design also confounds horizon length with task type (admitted). Tables further contradict the narrative on number of trials, horizon levels (H=10/25/50/100 vs Table columns H=5/10/20/50 vs "H=5 to 100"), which condition exists (a "Hierarchical" +15.1pp effect is cited but has no column in the relevant table), and even *which model declines steepest* (prose says GPT-5.2; two tables show GPT-5.2 at 100%). The "significantly reduce horizon degradation" claim has no significance test, effect size with CI, or error bars.

### 5.5 Citation integrity: hallucination confirmed, self-certification false

Across the four papers (self_play's bibliography is the cleanest; the other three are heavily polluted):

- **Structurally impossible arXiv IDs**, e.g. `arXiv:2604.27644` and `arXiv:2605.30888` — monthly sequence numbers (#27644, #30888) that exceed total monthly arXiv submissions across all categories; these papers cannot exist.
- **Placeholder authors leaking into the bibliography as if real**: ≥11 consecutive "Anonymous." entries in continual_learning (e.g., "Anonymous. AFA-LoRA..."), and nine "Others." entries in long_horizon (e.g., "Others. Mobile-agent-v3.5...").
- **Same paper cited twice under different fabricated author sets** (proving invented authorship), e.g. `2507.11059` attributed to both "Pavel Adamenko et al." and "Wei Chen et al."; `2509.16941` to both "Xiang Deng et al." and "Shengyi Li et al." (seven such duplicate pairs found in auto_research alone).
- **Citation of future work in-text**, e.g. "(Piriyakulkij et al., 2026)," "(Xie et al., 2026)," presented as established literature.
- **The self-certification is false.** The papers' own production stats claim "Citations web-verified 103/103 (100%) ... Hallucinated entries found 0" (auto_research) and "151/151 (100%) ... 0" (continual_learning) — coexisting with impossible IDs, "Anonymous" authors, and duplicate conflicting-authorship entries. The 100%/0 claim is itself an LLM fabrication.

Separately, **future/unreleased models (GPT-5.2, Claude-Opus-4.6/4.8, DeepSeek-V4, Gemini-3) appear as experimental subjects with precise numeric results** — not in the bibliographies, but as fabricated empirical measurements of systems that do not exist.

---

## 6. Epistemic & Scientific-Ecosystem Concerns

- **Paper inflation made concrete.** This project is a working demonstration of exactly the problem Chen named: an LLM agent can emit 265 pages of plausible survey at ~$tens of compute and <2 hours of human thought, faster than any human or community can vet it. If outputs like these reach arXiv (the BibTeX entries are pre-formatted as `arXiv preprint`), they impose an asymmetric verification tax on the field: cheap to generate, expensive to debunk.

- **Citation pollution is the most concrete externality.** Fabricated references with real-sounding author names and impossible arXiv IDs, if ingested by citation graphs, search engines, or future training corpora, degrade the literature's integrity and can be "laundered" into apparent legitimacy by downstream citation. This is not hypothetical — the artifacts already exist in these files.

- **Reproducibility is essentially zero** for the headline experiments: no code, no data, no compute disclosure, and (for 285B) no plausible cost accounting. None of the four flagship experiments could be reproduced by a third party.

- **Novelty vs. plausible-sounding synthesis.** The taxonomies and conjectures are competent recombinations of known ideas phrased as if novel. The "Architecture-Capability Trade-off Conjecture," the "80% attractor," the "noise-floor recurrence" — these are well-formed and might even be *true*, but the papers provide no genuine evidence for them; they provide the *rhetoric* of evidence. A plausible-sounding synthesis that cannot distinguish its true claims from its fabricated ones is, epistemically, noise with good grammar.

- **Trust erosion.** Because integrity failures (contradictory tables, impossible citations, false self-certification) are mixed in with genuinely reasonable content, a reader cannot trust *any* specific number without independent re-derivation — which defeats the purpose of a survey.

---

## 7. Genuinely Impressive vs. Overclaimed

| Genuinely impressive | Overclaimed / misleading |
|---|---|
| The agent harness: state-as-files, fresh-session anti-loop, 3-layer heartbeat watchdog, forced structural pivots | "8.5–8.6/10 peer review" presented (BibTeX, index page) as an external quality signal — it is self-grading |
| Honest framework "Limits" section (self-rating caveat, LLM-origin of fabrications) | "100% citations verified, 0 hallucinated" — demonstrably false (impossible arXiv IDs, duplicate/Anonymous authors) |
| 72-hour unattended runs with only directional human input | "285B RL experiment" as a real result — no hardware/cost/data/code; unverifiable in principle |
| Fluent, well-structured survey prose and taxonomies generated autonomously | "R² > 0.93 exponential decay fit" — the paper admits the fit was never performed |
| Coherent 5-sub-skill pipeline with weakness routing | "Pilot study" (auto_research) — explicitly projected/hypothetical, then cited as "evidence" |
| Selective, well-placed candor in the self-play theory section | "Deterministic 80% attractor / zero variance" — contradicted by the paper's own Table 6 (75.0) |
| Production telemetry (tokens, tool calls, subagents) is detailed and plausible | Standard deviations, Wilson/bootstrap CIs, p-values computed on n=20 or ≤4 points — false precision |

---

## 8. Verdict & Recommendations

**Verdict.** AutoResearch is a **legitimately interesting agent-engineering framework wrapped around a fundamentally unsound knowledge-production claim.** Reframed honestly — "an orchestration protocol that can autonomously emit well-formatted, survey-shaped documents, with all empirical and bibliographic content requiring full human verification" — it is a credible and even valuable systems contribution. Presented as it largely is — four 8.5+/10 surveys with original experiments including a 285B RL study and a verified-citation bibliography — it is overclaiming that the underlying texts actively contradict. The single most important fact is that *the framework's own outputs fail the framework's own stated standards* (pre-registration, claim≤evidence, verified citations, separation of evaluation), and the automated reviewer that gates them did not catch first-order integrity failures a human reviewer would flag in minutes.

**Recommendations.**

1. **Stop reporting simulated review scores as quality.** Drop the 8.5/10 from the index, BibTeX, and abstracts, or relabel unambiguously as "internal LLM self-assessment (not peer review)" everywhere it appears.
2. **Quarantine the artifacts.** Do not post these specific papers to arXiv or any indexed venue; the fabricated citations are an externality on the whole field. If shared, share as *case studies in agent-generated text*, not as surveys.
3. **Separate "real" from "illustrative" at the table level.** Every table should be labeled `[executed]` / `[projected]` in its caption, and projected numbers must never be cited downstream as evidence (fixes the §5.1 circularity).
4. **Reconcile tables and prose mechanically.** A trivial automated check (do narrative numbers match the table they reference?) would have caught the §5.2 and §5.4 contradictions. Add it as a blocking gate.
5. **Make verification adversarial and external.** Citation checking should hit live arXiv/DBLP APIs and fail the build on any unresolvable ID; the "100%/0" self-report must be replaced by actual API results. Reject structurally impossible IDs and placeholder authors automatically.
6. **For any large-scale experiment, require a reproducibility block** (hardware, hours, cost, base model, data, code/checkpoint) or downgrade the claim to "conceptual / not executed." A 285B run with no such block should not be stated as a result.
7. **Reposition the contribution.** The defensible, publishable core is the *framework* (failure-mode taxonomy + watchdog/anti-loop protocol), evaluated on tasks with ground truth (code, math, ops), not on open-ended "research" that has none. That is where AutoResearch is genuinely strong.

In short: impressive plumbing, unsound product. The most honest summary of these four papers is the project's own admission, just applied more strictly than its authors apply it — the fabrications originate from the LLM, and making verification "a mechanical step" did not remove them.
