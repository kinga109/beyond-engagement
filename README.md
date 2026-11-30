# Beyond Engagement
## Independent research case study on user-goal-aligned recommendation systems

**Project type:** independent research and product prototype  
**Status:** synthetic offline research completed through V5.30; public archive release published; independent adult review pending.  
**Independence:** This is independent portfolio work. It is not affiliated with, sponsored by, or based on internal data from Meta or any social platform.

## Start here

- **[Live project website](https://beyond-engagement-site.vercel.app/)** — project summary and fictional interactive demo.\n- **[Five-minute interview briefing](https://beyond-engagement-site.vercel.app/presentation.html)** — a concise presentation for interviews, research conversations and community introductions.
- **[Consolidated research report](research/RESEARCH_REPORT.md)** — research question, methods, findings and limitations.
- **[Project overview](research/PROJECT_OVERVIEW.md)** — problem framing, design principles and technical approach.
- **[Claims and limitations](research/CLAIMS_AND_LIMITATIONS.md)** — what the evidence supports and what it does not.
- **[Experiment log](research/EXPERIMENT_LOG.md)** — V5-series research progression.
- **[Public V5-series archive release](https://github.com/kinga109/beyond-engagement/releases/tag/research-archives-2026-11-27)** — 31 original ZIP packages, source checksum manifest and verification script.
- **[Current 31-archive SHA-256 manifest](research/SHA256SUMS_V5_SERIES_SOURCE_2026-11-29.txt)** — hashes for the original ZIP bytes.
- **[Reproducibility release status](research/REPRODUCIBILITY_RELEASE_STATUS.md)** — what has been published and what verification remains.
- **[Reproduction instructions currently available](research/REPRODUCING_V5_26_TO_V5_30.md)** — provisional instructions for V5.26–V5.30.

## Research question

How might a recommendation system serve a user's explicitly stated goal while respecting safety constraints, uncertainty, user control, and the reliability limits of its own measurement process?

The guiding design principle is that recommendations should serve the user's current objective and constraints—not merely maximize click likelihood, watch time, or an automated evaluator score.

## What the project investigates

The research programme explores:
1. User-intent uncertainty versus prediction reliability.
2. Context-aware and goal-aware ranking.
3. Diversity, repetition and feedback burden.
4. Benchmark coverage and evaluator integrity.
5. Evaluator gaming, counterfactual invariance and adaptive attacks.
6. Monitoring drift and fallback systems that may inherit proxy failures.

It includes synthetic experiment cycles from V5.5 through V5.30, alongside supporting audit, calibration-pilot and milestone-bundle packages.

## Selected lesson

In the V5.26 synthetic evaluator-gaming experiment, a surface-cue strategy improved the proxy evaluator score relative to a robust multisignal strategy while producing lower simulated underlying utility. This illustrates why optimizing a measurement proxy is not the same as improving the outcome the proxy is intended to represent. The result is a simulation finding, not evidence about real users or live platforms.

## Evidence boundary — essential

All reported experiment results are **synthetic offline simulations**. No human participants, teenagers, real user data, production telemetry, clinical outcomes, live platform systems, or causal evidence were involved.

The public website's interactive example is a **fictional static browser demonstration**. It uses hand-authored examples and illustrative deterministic rules; it is not a trained production recommender, not connected to the local API, and not validated for safety.

The local FastAPI prototype was developed as a separate local demonstration. **Its backend source code is not currently included in this public repository.** The public source code here includes the static site and fictional demo. Do not describe the local backend as publicly open-source or production-ready.

A simulated hard safety filter is not a real moderation classifier. Zero unsafe selections in a simulator is not proof of real-world safety. No independent expert review or endorsement is claimed until actual feedback is received and documented.

## Public archive scope and caveats

The public GitHub Release contains 31 V5-series ZIP packages. The count includes experiment, audit, calibration-pilot and milestone-bundle material; it is not a count of 31 independent experiments.

- V5.5 is a reconstructed analysis package, not the original raw workspace.
- No V5.6 ZIP was located in the available project-library inventory.
- The source checksum manifest identifies original ZIP bytes. See the reproducibility status before treating public-download verification or full rerun readiness as complete.
- Some milestone histories have known provenance/reporting limitations, including the unresolved V5.13 result-record conflict and the corrected V5.8 validation-plus-test reporting note. These are documented rather than silently reconciled.

## Technical approach

- Python-based synthetic experiment runners and analysis.
- FastAPI local prototype, developed separately from this public repository.
- Static HTML/CSS/JavaScript portfolio and fictional interactive demonstration in `site/`.
- Deterministic illustrative ranking logic in the static demo.
- Scenario-based synthetic evaluation, paired comparisons, counterfactual tests, evaluator-gaming and monitoring stress tests.

## Independent review status

Six adult experts were invited to critique the project. Invitations are not endorsements. As of the latest recorded status, no substantive expert criticism has been received; an automatic acknowledgement is not counted as a review. See the [review response tracker](research/REVIEW_RESPONSE_TRACKER.csv), [review packet](research/REVIEW_PACKET.md), and [findings template](research/INDEPENDENT_REVIEW_FINDINGS_TEMPLATE.md).

## What would strengthen the work next

- Separately download every public release asset and compare its SHA-256 with the source manifest.
- Complete per-package dependency pins and clean-environment reproduction records where possible.
- Obtain and document genuine independent adult critique.
- Publish disagreements, evidence-based responses and a transparent change log.
- Seek external replication of selected synthetic experiments.

Any future research involving minors would require a separate ethics-reviewed protocol, applicable Kenyan approvals, guardian permission where required, teen assent, privacy protections, safeguarding and voluntary withdrawal.

## How to cite

Kelvin Kinga Kabati, *Beyond Engagement: Independent Research Case Study on User-Goal-Aligned Recommendation Systems* (2026), public repository: https://github.com/kinga109/beyond-engagement. Identify reported results as synthetic offline simulations.
