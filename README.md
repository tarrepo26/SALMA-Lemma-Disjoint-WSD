# SALMA evaluation split manifests

Identifier-only companion artifact for *Independent Context-Gloss Encoding for Unseen-Lemma Generalization in Arabic Word Sense Disambiguation*.

This release records the exact evaluated target and candidate-pair partitions (partition seed 42). It does not contain the SALMA text, glosses, annotation grades, token sequences, training or evaluation code, predictions, or trained models. It supports identification and verification of the evaluated partitions, not complete end-to-end computational reproduction.

## Original resource and attribution

Obtain SALMA from its authors: https://sina.birzeit.edu/salma/ (resource mirror: https://sinalab.github.io/salma/index.html). Cite the original dataset paper:

Mustafa Jarrar, Sanad Malaysha, Tymaa Hammouda, and Mohammed Khalilia. 2023. SALMA: Arabic Sense-Annotated Corpus and WSD Benchmarks. ArabicNLP 2023, pp. 359–369. https://doi.org/10.18653/v1/2023.arabicnlp-1.29 ; https://aclanthology.org/2023.arabicnlp-1.29/.

SinaLab's dataset card at https://huggingface.co/datasets/SinaLab/SALMA-Arabic_Sense_Annotated_Corpus declares CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Consult the terms of the actual source edition you obtain. This companion contains project-derived identifiers and split assignments, not a copy or relicensing of the upstream corpus or its dictionaries. No additional license over third-party material is asserted by this notice.

## Files and field definitions

Both `standard_split/` and `lemma_disjoint_split/` contain `target_manifest.csv` and `pair_manifest.csv`. All identifiers must be read as strings. Row order is for file stability only; use identifiers as keys. Do not use CSV row order as candidate rank.

| Field | Meaning |
|---|---|
| target_instance_id | Existing audited project identifier for a target occurrence. |
| lemma_id_norm | Existing normalized SALMA lemma identifier. |
| pair_id | Existing audited project identifier for a retained context–candidate pair. |
| concept_id | Existing source candidate concept identifier. |
| split | Frozen train, dev or test assignment. |
| seed | Partition seed (42), not a model-training seed. |

The same 28,894 targets and 136,766 retained pairs occur in each condition; the 3,677 normalized lemma IDs are partitioned differently. Standard evaluation holds sentence-entry groups apart but allows lemma recurrence. Lemma-disjoint evaluation holds normalized target-lemma IDs apart, not sentence groups. See `dataset_statistics.json` for counts and overlap statistics. The identifiers are preserved from the audited project; they are not claimed to be universal identifiers in every SALMA release. Matching another edition requires the same source inventory and identifier-construction procedure. No raw-data reconstruction script is distributed.

## Use and verification

Use the target manifest for target assignments and the pair manifest for candidate membership; join by `target_instance_id` and identify a retained candidate by `pair_id` / `concept_id`. The pair file intentionally omits candidate rank and grades. It does not reproduce source candidate order; consult the original source and audited inventory. Do not treat the two test partitions as paired samples. For the preprocessing policy see `preprocessing_policy.md`.
