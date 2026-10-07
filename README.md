# Camp Fire — evidence and decision support

The notebook explains the problem, source data, preliminary findings, narrative enrichment, historical policy and the proposed decision-support workflow. Open **camp_event_evidence.ipynb** to read the saved report or run the analysis.

## Shared data in Google Drive

[Open the project data folder](https://drive.google.com/drive/folders/1drSbWKHYg3x99j-fr50BAPFFkyPNDH8W).

1. Get viewer access using the Google account used for Colab. Request access from the owner if needed.
2. Add a shortcut to the folder in **My Drive**, retaining the name **AI Emergency Management - Shared Data**.
3. Open the notebook in Colab and run the setup cell. Authorize Drive access when prompted.
4. The notebook reads **camp-data-2026-10-06.zip**, unpacks a working copy into the runtime, and loads the CSVs into pandas DataFrames. It does not modify the shared package.

The folder uses restricted access. Team members need explicit access or an approved access request. The Drive-mount setup is included; hosted execution has not been verified.

## Run locally

Download the repository, use Python 3.12, and install dependencies with:

```text
python -m pip install -r requirements-evidence.txt
```

Keep either **camp-data-2026-10-06.zip** or **camp-evidence-starter.zip** beside the notebook. Open the notebook in VS Code or Jupyter, select the Python kernel and run all cells. The package unpacks automatically. The complete starter also includes the editable notebook-building scripts.

## Keep changes in GitHub

GitHub is the authoritative version of the notebook, code and data releases. Colab edits do not sync automatically. Use **File → Save a copy in GitHub**, or download the edited notebook and commit it for review. Refresh the shared Drive data package after an agreed data release. Do not edit a shared ZIP as a substitute for a GitHub commit.

## What the report shows

- 198 event records, including the project's 163 Paradise records.
- 2,664 extracted narrative observations.
- 28 preliminary narrative matches across 21 events, including transport, mobility, medical and changing threat information.
- Named tables and charts with takeaways: what the finding means, how it informs suggested model features, and what additional evidence is needed.
- Historical Paradise, California and NIMS policy sources and concrete questions for policy retrieval.
- Suggested decision-tree inputs/outputs, policy retrieval outputs and the planned historical-versus-simulated comparison.

Independent source and feature review remains pending. The 21 matched events are a selected review sample, not a validated training set. No trained-model performance is claimed.

Sources: [NIST main report](https://doi.org/10.6028/NIST.TN.2252) and [data supplement](https://doi.org/10.6028/NIST.TN.2252sup). The CSVs are research extractions from those reports. Source references, unknown values and checksums are retained. No PDF is bundled.

## Five-event policy demonstration

The report follows five source-linked requests from known facts to a proposed need, cited policy guidance and a notional resource assignment. Lookup questions follow the reported need. The displayed guidance is a concise, curated paraphrase of the retrieved source, with a page citation and an applicability limit. An unsupported question, missing passage or changed source record sends the case to review.

The pretrained FLAN-T5-small model also produces draft explanations. Those drafts sometimes omit useful policy details, so they remain in [the supporting model audit](model_audit.json), rather than driving recommendations. They are not substituted for the source-derived guidance. Set `RUN_LIVE_GENERATION=True` after installing `requirements-rag.txt` to generate fresh drafts; default execution uses the exact cached model outputs.

Priority follows reported circumstances. All three resource slots, authorizations and busy durations are scenario assumptions. The demonstration tests integration and explains its reasoning; it does not establish real-world policy compliance or faster aid. A trained decision tree and held-out evaluation remain the next modeling step.
