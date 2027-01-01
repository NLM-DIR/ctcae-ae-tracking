# Working with the AE tracking scripts

[Study overview](../README.md) · [Visit example](../README.md#visit-example) · [Evaluation definitions](../README.md#study-results)

The scripts in this directory cover different experiments. Choose the extraction model and input source first. A result from one script may differ from the configuration evaluated in the paper.

## Finding the relevant files

| Task | Files to inspect |
| --- | --- |
| Trace the extraction workflow | [ae_extraction_pipeline.py](ae_extraction_pipeline.py) |
| Inspect the clinical note variants | [ae-note-pipeline-update.py](ae-note-pipeline-update.py) and [ae-note-pipeline-update-top3.py](ae-note-pipeline-update-top3.py) |
| Inspect laboratory processing | [ae-lab-pipeline-update.py](ae-lab-pipeline-update.py) |
| Work from previously extracted events | [run_from_extracted_ae.py](run_from_extracted_ae.py) |
| Follow patient history updates | [incremental_update.py](incremental_update.py) |
| Inspect a local Qwen3 experiment | [ae-lab-pipeline-update-qwen3.py](ae-lab-pipeline-update-qwen3.py) |

The study's final configuration used **GPT-5 through Azure OpenAI** for extraction and **fine-tuned MedCPT** for term retrieval. The Qwen3 file listed above reads a **notes CSV** despite the word `lab` in its filename. Its model and inputs differ from the final study configuration.

## Preparing a local environment

From the repository root, review [requirements.txt](../requirements.txt) and create an isolated Python environment. These commands prepare dependencies only.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
```

On Windows PowerShell, use `.\.venv\Scripts\Activate.ps1` for activation. Check the dependencies of the specific variant you plan to run. For example, the local Qwen3 variant imports pandas, PyTorch, and Transformers, and its optional baseline file requires an Excel reader.

### Before starting inference

- **Inspect the script before importing it.** Check the model-loading section, prompts, input readers, and main block. The Qwen3 variant loads model resources at import time and enables `trust_remote_code`. Review the model source and revision before loading it.
- **Identify the model resources.** Confirm access to the extraction model and the intended MedCPT checkpoint. The [CTCAE CSV](../CTCAE_v5.0.csv) supplies terms. It does not contain learned model weights. Record whether you use the original encoder or a fine-tuned checkpoint.
- **Check all paths and row limits.** Look for input, baseline, vocabulary, model, output, and history paths inside functions as well as in the main block. Choose a fresh history directory for each independent test so earlier runs cannot change a new patient's timeline.
- **Start with synthetic records.** Keep credentials, clinical inputs, model responses, logs, and patient history outside the checkout. Use only data and inference services approved for the project. Keep reference event labels separate from the extraction inputs.

## Inputs used in the study

| Source | Information used | What to check |
| --- | --- | --- |
| Physician and research nurse notes | Patient identifier, encounter or document date, text | Chronological order, source date, and distinction between historical and current findings |
| Laboratory panels | Patient identifier, collection time, test, result, units, reference limits or flags | Visit alignment, values, units, and test identity |
| Pretreatment AE list | Patient identifier, AE term, baseline grade | Match patient identifiers and term strings before comparing numeric grades |
| CTCAE v5.0 | Standardized terms and grading criteria | Keep the terminology version consistent across retrieval, grading, and evaluation |

These are the concepts used by the study. Check each reader for its exact file format and column names.

### Example input for the Qwen3 notes variant

The following CSV contains only fictional records. It illustrates the column names read by [this variant](ae-lab-pipeline-update-qwen3.py).

```csv
mrn,Document Date,Document Name,Document Text
DEMO-001,2025-02-14,Progress note,"Fatigue worsened to grade 2 on February 12."
DEMO-001,2025-02-21,Progress note,"Grade 2 fatigue continues."
DEMO-001,2025-02-28,Progress note,"Fatigue resolved on February 26."
DEMO-001,2025-03-14,Progress note,"Grade 2 fatigue returned on March 12."
```

The optional baseline workbook for this variant uses `Patient`, `Adverse Event Term (v5.0)`, and `Grade`. A corresponding synthetic row would contain `DEMO-001`, `Fatigue`, and `1`. The terminology reader uses `CTCAE Term`.

The example main block limits processing to one row with `max_rows=1`. A one-row run cannot test continuation, resolution, or recurrence. Check the effective limit when reviewing a multi-visit example. Inspect the patient history destination as well as the output CSV.

## Checking the results

The study requested eight pieces of information for each extracted event. Field labels and serialization can vary across scripts.

| Information | Review question |
| --- | --- |
| Patient identifier | Does the identifier match the source patient throughout the timeline? |
| AE term | Does the source support the proposed concept? Is the correct CTCAE term in the ranked candidates? |
| Grade | Does the grade reflect the available evidence and any applicable laboratory threshold? |
| Attribution | Is the attribution target treatment or disease for this protocol? |
| Onset date | Did the event start before the note that recorded it? |
| Resolution date or status | Does the record establish resolution, continued symptoms, or an unknown end date? |
| Immune-related status | What evidence supports the proposed flag? |
| Seriousness | Has the reviewer checked seriousness separately from severity grade? |

For the Qwen3 variant, inspect the ranked fields `CTCAE_Mapped_Top1` through `CTCAE_Mapped_Top3` alongside `Final_CTCAE_Term`. The selected term can differ from a reference term that appears lower in the ranking.

### Manual checks with the fictional notes

1. Confirm that the first note places worsening on February 12, even though the note is dated February 14.
2. Check that the February 21 mention continues the same episode.
3. Check that the February 28 note closes that episode on February 26.
4. Check that the March 12 recurrence opens a second episode for the same patient.

These checks describe the intended interpretation of the example. Model outputs may differ. Compare the extracted mentions, term rankings, and patient history separately when diagnosing a discrepancy.

### Interpreting failures and timing

The manuscript describes whole-response schema validation, with an initial request and up to two retries. It treats a valid empty array as a successful extraction with no events. A response that still fails validation is held for review. Check how the selected implementation handles these cases before counting empty results.

The study reported a mean automated processing time of 3.3 minutes per patient across the available records, excluding one-time fine-tuning and clinical review. Hardware minima and the time required for a single incremental visit were not measured. Record the script revision, extraction model, checkpoint, input size, history state, and hardware when timing a local run.
