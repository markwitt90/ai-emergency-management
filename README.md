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

## Five-event policy RAG demonstration

Section 11 runs five source-linked requests through policy retrieval, actual pretrained FLAN-T5-small explanations, explicit need/urgency rules and a synthetic three-unit queue. The default recomputes retrieval and uses cached outputs from the pinned model and exact prompt. For fresh generation, install `requirements-rag.txt` and set `RUN_LIVE_GENERATION=True`. Model weights are downloaded separately.

Priority follows reported circumstances: immediate fire/escape danger or a reported critical medical condition ranks above unspecified medical or mobility needs. Unknown severity and people counts stay unknown. These are provisional research rules. The small model sometimes gives incomplete answers; the notebook shows the actual drafts and review notes. Generated text does not authorize assignments. Unit capabilities, authorization flags and durations are simulation assumptions. This demonstrates integration, not trained-tree accuracy or faster historical aid.
