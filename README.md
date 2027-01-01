# AI-assisted Longitudinal Adverse Event Documentation Workflow in Oncology Clinical Trials

**Yao Ge, James L. Gulley, Charalampos S. Floudas, and Zhiyong Lu**  
Accepted for publication in the *Journal of the American Medical Informatics Association* (JAMIA)

[Workflow](#workflow) · [Visit example](#visit-example) · [Study results](#study-results) · [Getting started](#getting-started) · [Citation](#citation)

When fatigue appears in three successive notes, does it represent one ongoing event or a recurrence? This workflow combines clinical notes and laboratory results into a **patient-level timeline of adverse events (AEs)** for clinician review.

In a retrospective evaluation across three oncology trials, GPT-5 and fine-tuned MedCPT detected **819 of 948 reference events (86.39% Top-3 recall)**. A clinical reviewer found supporting evidence for **172 of 195 classifiable entries** in a random sample of 10 patients. Of those 172 entries, 91 needed corrections.

## Workflow

```mermaid
flowchart LR
    N["Clinical notes"] --> E["GPT-5 extraction"]
    L["Laboratory results"] --> E
    E --> F["Baseline filter"]
    B["Pretreatment events"] --> F
    F --> M["CTCAE mapping and grading"]
    M --> T["Patient timeline for review"]
```

1. **Extract candidates.** GPT-5 used separate zero-shot prompts for clinical notes and laboratory panels. The workflow validated each structured response before processing the candidates.
2. **Check the pretreatment baseline.** The workflow looks for an exact term match on the patient's baseline list after trimming whitespace and normalizing case. If both grades are numeric, only a higher grade passes this check for a matched term.
3. **Rank standardized terms.** A fine-tuned MedCPT encoder retrieves the three closest terms from the [Common Terminology Criteria for Adverse Events, version 5.0](https://dctd.cancer.gov/research/ctep-trials/for-sites/adverse-events/ctcae-v5-8x11.pdf) by cosine similarity. The study used a triplet loss with hard negatives to distinguish similar terms.
4. **Refine clinical attributes.** CTCAE criteria and laboratory thresholds, where available, refine the provisional grade. The workflow also proposes attribution, seriousness, and immune-related status for review.
5. **Update the timeline.** Repeated mentions of the same normalized term continue an unresolved episode. A later mention after documented resolution starts a new episode. An earlier explicit onset can revise the recorded start date.

## Visit example

In this fictional case, the source notes supply the fatigue grades. The dates show when each episode begins and ends.

| Record | Evidence for fatigue | Timeline update |
| --- | --- | --- |
| Before treatment | Grade 1 fatigue on the baseline list | Establish the pretreatment grade. |
| Day 7 | Grade 1, unchanged | Exclude the unchanged baseline finding. |
| Day 14 | Grade 2, worsened on Day 12 | Open episode 1 with onset on Day 12. |
| Day 21 | Grade 2, still present | Update episode 1 without counting another event. |
| Day 28 | Fatigue explicitly resolved on Day 26 | Close episode 1 on Day 26. |
| Day 42 | Grade 2, returned on Day 40 | Open episode 2 with onset on Day 40. |

The result is **two episodes**. The first begins on the date of worsening, two days before the note that documents it. In the study, the note date served as an estimate when no onset date could be inferred.

## Study results

The trial teams provided 948 adjudicated reference AEs for 60 patients at one institution. The inputs included 1,945 clinical notes (1,063 physician notes and 882 research nurse notes) and 43,074 laboratory records.

### Detection and terminology mapping

| Measure for GPT-5 and fine-tuned MedCPT | Denominator | Top-1 | Top-3 |
| --- | --- | ---: | ---: |
| End-to-end AE recall | All 948 reference AEs | 81.43% | **86.39%** |
| Conditional CTCAE mapping accuracy | 866 reference AEs covered by extraction | 89.15% | **94.57%** |

An end-to-end match required the same patient, the reference CTCAE term among the first one or three candidates, and an onset date within **±7 days** of the reference onset. This window applied only to evaluation. It did not change dates or merge episodes.

Manual alignment found that GPT-5 had extracted candidates for 866 of 948 reference events. The remaining 82 events had no candidate for MedCPT to rank. This explains why the same 819 successes yield **819/948** for end-to-end recall and **819/866** for conditional mapping accuracy.

<details>
<summary>Effect of MedCPT fine-tuning and agreement with clinical annotations</summary>

The comparison held the GPT-5 candidate pool fixed. Fine-tuning increased Top-1 end-to-end recall from 76.16% to 81.43% and Top-3 recall from 84.70% to 86.39%.

| Attribute | Aligned records | Agreement | Cohen's κ |
| --- | ---: | ---: | ---: |
| CTCAE grade | 788 | 81.60% | 0.73 |
| Attribution | 788 | 79.95% | 0.59 |
| Seriousness | 788 | 96.45% | 0.76 |
| Immune-related status | 149 | 95.30% | Not estimable |

The 149 records with immune-related annotations contained **no positive reference cases**. All seven positive predictions were false positives. The study could not estimate sensitivity for this attribute.

</details>

### Manual review

A clinical reviewer assessed all 196 generated entries for 10 randomly selected patients. The reviewer accepted 81 unchanged, modified 91, rejected 23, and could not classify one. Corrections commonly concerned dates, term selection, episode consolidation, and attribution.

**AE-level positive predictive value was 88.2%** (172/195, 95% Wilson CI 82.9–92.0%). This measure counts corrected entries as supported events and excludes the indeterminate entry. Of all 196 entries, 41.3% were accepted unchanged and 46.4% needed corrections.

The evaluation was retrospective and limited to three oncology trials at one institution. It did not establish time savings, performance in other settings, or readiness for autonomous reporting.

## Getting started

| Resource | Purpose |
| --- | --- |
| [Research scripts and setup notes](codes/) | Inspect the extraction variants, model paths, and patient history handling. |
| [CTCAE v5.0 vocabulary](CTCAE_v5.0.csv) | Inspect the target terminology used for normalization. |
| [Python dependencies](requirements.txt) | Review the packages before preparing a local environment. |
| [Figures](figures/) | Browse the figures in the repository. |

To inspect the repository locally, start with a clean checkout.

```bash
git clone https://github.com/NLM-DIR/ctcae-ae-tracking.git
cd ctcae-ae-tracking
```

**Before running a script**, review its input columns, model configuration, file paths, and history directory. The study used GPT-5 through Azure OpenAI and a locally fine-tuned MedCPT model. A vocabulary file alone cannot reproduce the learned rankings. The [script guide](codes/) includes a synthetic example and checks for onset, resolution, and recurrence.

**Data availability.** The NIH trial notes, laboratory records, baseline lists, and adjudicated events are unavailable for public distribution. The public repository alone cannot reproduce the cohort metrics. Use synthetic examples for public discussion. Keep patient data, credentials, model responses, and run logs out of commits and issues.

## Citation

Ge Y, Gulley JL, Floudas CS, Lu Z. **AI-assisted Longitudinal Adverse Event Documentation Workflow in Oncology Clinical Trials.** *Journal of the American Medical Informatics Association*. Accepted for publication.

The manuscript describes the cohort in Table 1, the model comparisons in Tables 2–3, and attribute agreement in Table 4. Supplementary materials B–D cover extraction prompts, MedCPT fine-tuning, and evaluation definitions.

### Funding and disclaimer

The Intramural Research Program of the National Institutes of Health supported this work. The findings and conclusions are those of the authors and do not necessarily reflect the views of the NIH or the U.S. Department of Health and Human Services.
