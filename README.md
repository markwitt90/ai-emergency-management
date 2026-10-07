# AI Emergency Management — Camp Fire evidence notebook

Start with **camp_event_evidence.ipynb**. This is the Milestone 3 evidence and EDA foundation for a supervised decision tree, policy retrieval, and later simulated resource allocation. No model is trained in this version.

## Run in VS Code / Jupyter

1. Download this repository (Code → Download ZIP) or clone it with an account that has access.
2. Use Python 3.12 and install dependencies: `python -m pip install -r requirements-evidence.txt`.
3. Open `camp_event_evidence.ipynb`, select your Python kernel, and run all cells.

Keep **camp-evidence-starter.zip** next to the notebook. Its setup cell automatically unpacks the data, scripts, and source register into `camp-eda/`. pandas then loads the CSVs into DataFrames. No PDF is included.

## Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and upload `camp_event_evidence.ipynb`, or use its GitHub notebook picker with repository access.
2. Download `camp-evidence-starter.zip` from this repository. In Colab's Files panel, upload that ZIP into the runtime before running the notebook.
3. Run all cells. Most Colab runtimes already include pandas, NumPy and matplotlib; install the listed requirements if needed. A fresh runtime needs the ZIP again. Save your notebook results to Drive or download them.

Repository permissions still apply. Sharing the notebook does not automatically share its runtime files; see [Colab's FAQ](https://research.google.com/colaboratory/faq.html). The notebook was executed locally, including a clean ZIP-only startup; hosted Colab execution has not been verified.

## What is included

- 198 NIST Table K-1 event records; 163 are labeled Paradise.
- 2,664 automatically extracted Appendix A observation rows. These are observations, not additional independent rescue events.
- Candidate narrative-to-event links requiring review, plus nine provisional source-checked links covering eight events.
- Definitions, four charts, missingness, a time-filtered pilot event viewer, historical policy references, candidate features/outputs, assumptions and checksums.
- Python scripts and tests inside the ZIP. The future modeling requirements add scikit-learn and ipywidgets.

## Evidence limits

Full independent extraction and linkage review remains pending. Most event features remain unknown. The pilot's recorded 911 time is only a provisional receipt-time interpretation for the receiving service. Historical actions and final Event Class are separated from decision-time inputs. Resource availability, approval delays, and leadership effects cannot be inferred simply from missing records.

Source reports: [NIST TN 2252](https://doi.org/10.6028/NIST.TN.2252) and [NIST TN 2252 Supplement](https://doi.org/10.6028/NIST.TN.2252sup). The package contains source-preserving research extractions, not an official NIST CSV release. Preserve attribution and source limitations.

## Milestone 3 scope alignment

The notebook includes an explicit crosswalk to the finalized PDF (pp.2–7 and p.9), plus `scope_alignment.json` in the package. This is the data-readiness phase, not a completed architecture: full narrative review, training/test partitions, the trained tree, RAG, fixed allocation rules, resource simulation, interactive slider and final evaluation are still pending. The comparison remains FCFS versus fixed severity versus predicted-class severity; eligibility is checked before ranking, waiting time breaks priority ties, and missing essential facts or unclear policy require human review. All PDF acceptance targets are retained as proposed targets, not claimed results. Reinforcement learning and live dispatch remain out of scope.
