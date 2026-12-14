# Frozen data and input policy

## Audited inventory and evaluation

- Single-word SALMA annotation data. The audited raw data contain 715 sentence entries and 711 unique sentence identifiers; all five entries with sentence identifier 417 are retained. Remove score-zero candidate rows and punctuation-like targets, as in the submitted study. The resulting inventory has 28,894 targets, 136,766 pairs, 3,677 normalized target-lemma IDs, and 1–29 candidates per target. This is a description of the frozen policy, not a complete reimplementation of the original audit or ID construction.
- Standard: frozen sentence-entry-group partition with seed 42. Lemma-disjoint: frozen normalized lemma-group partition with seed 42. Use the supplied manifests rather than re-splitting. Different target instances from the same sentence group may occur in different lemma-disjoint partitions.

## IGT-256 (instance-consistent gloss-priority target-centered cropping)

The frozen input policy uses `aubmindlab/bert-base-arabertv02`, maximum sequence length 256, and a content budget of 253 subword tokens for joint encoding. Mark target occurrences with `[TGT]` and `[/TGT]`. Tokenize marked context and each candidate gloss separately without automatic special tokens. Retain the first at most 208 subword tokens of each gloss. The cap 208 was selected from lemma-disjoint training gloss lengths to cover at least 99% (observed coverage 99.04016082%); the minimum context guard is 16 tokens.

For each target, let G be the maximum capped candidate gloss length. The context budget is 253 minus G. If the marked context fits, retain it unchanged. Otherwise center a contiguous window on the complete marker span, clipping to the sequence boundaries and adjusting the start as needed to retain the full marker span. All candidate siblings share this window. Joint encoding uses `[CLS] context [SEP] gloss [SEP]`. Separate encoding uses the same retained context and gloss content, with component-specific special tokens, positions, padding and attention. No token-type IDs are used in the reported neural comparisons.

The frozen policy verified marker survival and identical retained context within each target. The public manifests preserve the resulting candidate inventory and split assignments but do not contain the original text, prepared token inputs, or tokenizer files.
