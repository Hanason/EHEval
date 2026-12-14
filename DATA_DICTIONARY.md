# Data dictionary

## Released counts

Each row in [case_counts.csv](case_counts.csv) represents a health information category. The columns zh_total and en_total count Chinese and English cases. Their sum is total. The columns zh_evaluation and en_evaluation count cases selected for evaluation. Their sum is evaluation_total. Evaluation cases are included in the full dataset counts.

## Case schema used in the study

This schema documents the underlying data. The current release contains no individual case records.

| Field | Type | Meaning |
|---|---|---|
| case_id | string | Study-specific case identifier |
| language | string | zh for Chinese or en for English |
| category | string | One of the five categories listed in the counts file |
| evaluation_subset | boolean | Whether the case is one of the 4,000 evaluation cases |
| user_profile | text | Structured description of the older adult’s circumstances |
| question | text | Main consultation question |
| reference_answer | text | Reference answer developed through retrieval-augmented generation and model review |
