# Camp Fire emergency decision support

This research prototype explores whether incoming reports, historical policy and resource tracking can help emergency staff reach better-supported decisions sooner. The intended future setting is a 911 call center: call transcripts create cases, later reports update them, and an operator reviews proposed decisions. Live call transcription and operational deployment are outside this handoff.

## Start here

- **Stakeholder report:** download and open [camp_fire_decision_support.html](camp_fire_decision_support.html). It presents the supplied notebook's saved outputs without requiring Python. It is a static report, not a live dispatcher interface.
- **Engineering notebook:** [camp_fire_decision_support.ipynb](camp_fire_decision_support.ipynb). This is a portability-only adaptation of the team notebook modified December 5, not the older November 20 all-layer notebook.
- **Policy workbook:** [PrjC_Frameworks_wPolicyMapping_LocalPolicy.xlsx](PrjC_Frameworks_wPolicyMapping_LocalPolicy.xlsx). The LocalPolicyRules sheet contains LOCAL-001 through LOCAL-013. Source wording and review statuses remain unchanged.
- **Research inputs and code:** [camp_fire_team_assets_2026-10-09.zip](camp_fire_team_assets_2026-10-09.zip). This required frozen dependency includes dataframes, scripts, geographic inputs, prior evaluations and source registers. Its date identifies its data/code release, not the main notebook version.
- **Provenance:** [SOURCE_REGISTER.json](SOURCE_REGISTER.json) records source hashes, packaging changes and checks.

The repository contains one current notebook and its dependencies. Earlier root-level notebooks/packages remain available through Git history, rather than alongside the current handoff.

## What the selected notebook demonstrates

The first portion reconstructs source evidence and overlapping missions, fits baseline report readers, retrieves policy, tracks finite vehicles/crews and evaluates scenario allocation. The comparison section examines text rules, supervised models and pretrained language models. The appended Qwen3-4B-Instruct-2507 prototype loads the local-policy workbook, interprets a synthetic report, returns supporting quotations and policy references, identifies missing information, and flags human review.

That appended prototype is separate from the original full-event allocation replay. Its separately defined task/resource policy checks are not called by run_layer1. This selected December 5 file does not contain the real-case batch runner or human-element synthetic benchmark from the separately named all-layer notebook. We do not silently merge those versions.

## Read the results with the correct population

The full catalog has **198 cases**, **2,664 source observations** and **328 linked report updates** from one wildfire. The saved report-reader precision/recall/F1 comparison uses **59 later reports from 38 cases**, after earlier training and model-selection partitions. These are previously inspected development data with provisional AI-assisted annotations, not an independent operational test.

| Reader | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| Selected TF-IDF + logistic baseline | 30.6% | 45.8% | 36.7% |
| Qwen3-4B, prompt examples and earlier context | 32.2% | 79.2% | 45.8% |
| Text-rule benchmark | 69.6% | 66.7% | 68.1% |

Those scores precede the appended 13-rule prototype. They measure need-tag agreement, not response speed, final Event Class accuracy or human-assisted decision quality. The separate Paradise-only decision-time experiment has different coverage and targets; its 96 cases without eligible intake requests are not 96 new test cases for this table.

Finite resources, uncertain receipt times, provisional links and assumed travel/service durations constrain the simulation. Source-derived policy cards and generated explanations remain distinct. A relevant retrieved passage or a passing JSON/quote validator does not prove a recommendation is correct. Human review could improve the final workflow, but the selected notebook does not measure human decision-time or accuracy gains.

## Run locally in VS Code or Jupyter

1. Download the full repository ZIP or clone the repository. Keep the notebook, data ZIP and workbook together in the repository folder.
2. Create a Python 3.12 environment and install `python -m pip install -r requirements.txt`.
3. Open the notebook from that folder. The setup verifies the frozen archive and all 333 member hashes, then expands inputs/code into `.camp_fire_runtime/`. The original ZIP and workbook remain unchanged.
4. Run the evidence/baseline sections in order. These analysis cells refit models and write outputs in the working directory.
5. The appended Qwen section requires compatible CUDA hardware and installs Transformers, Accelerate and bitsandbytes in its own cell. Model weights download from Hugging Face and are not stored here. GPU compatibility and a fresh complete notebook run have not been verified for this handoff.

The setup works locally without Google credentials when the bundled ZIP is present. If you open only the notebook in Colab, upload the ZIP and workbook into the runtime first, or use the existing authorized Drive fallback for the ZIP. Each runtime has its own working files. Colab edits do not automatically update this repository.

## Policies, data and attribution

The underlying investigation is [NIST TN 2252](https://doi.org/10.6028/NIST.TN.2252) and its [supplement](https://doi.org/10.6028/NIST.TN.2252sup). Within the unpacked archive, inspect `data/evidence/policy_register.csv`, `data/evidence/policy_passages.json`, `data/quality/source_manifest.csv`, `data/resources/`, `data/temporal_uncertainty/` and `data/geospatial/road_source_manifest.json`.

The historical policy excerpts cover Paradise EOP 2011, California SEP 2017 and NIMS 2017. Local adoption, jurisdiction and pending policy interpretations require review. The supplied workbook is preserved byte-for-byte and its hash is recorded; this does not establish that every saved output used this exact workbook revision.

Map data: © OpenStreetMap contributors, [ODbL 1.0](https://www.openstreetmap.org/copyright). The source archive retains the geographic attribution and provenance. No LLM weights, Python environments, credentials or source PDFs are included.

This is a research and stakeholder-review prototype. It has no live dispatch authority and establishes no real-world lives saved, property protected or faster aid.

## Sharing and version control

The GitHub repository remains private. A stakeholder needs repository access to use its links or can receive a downloaded repository ZIP through an authorized channel. This handoff does not change sharing or repository visibility. Keep stakeholder feedback and proposed code changes in GitHub so the team has one authoritative version.
