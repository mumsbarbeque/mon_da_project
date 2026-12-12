# Prompt log: AIHW ED tweet classification

Each prompt is a plain-text file in this folder and is never edited after it has been used for a run.
A change means a new file with a new version number. The notebook loads the file, prints its
SHA-256 hash (computed after normalising line endings, so the hash is the same on Windows and Mac/Linux)
and writes that hash into every raw response and the run log.

| Version | File | Used in | Change from previous version | Why |
|---|---|---|---|---|
| 5.3.5 baseline | `ed_sentiment_535.txt` | 5.3.5 ground-truth evaluation (10 Dec 2026), sentiment only | Added sarcasm, neutral, negation and mixed-sentiment rules to the 5.3.3 prompt | Lifted macro F1 from 0.80 (5.3.3) to 0.93 on the 50-tweet ground truth |
| v1 | `ed_classify_v1.txt` | Assignment Activity 5 full run (480 tweets) | **One change:** added the topic task (5 labels, definitions, two topic rules, four invented worked examples). Sentiment rules 1–4 are copied word for word from the baseline | The brief asks for topic as well as sentiment. Sentiment rules were left alone so the new sentiment F1 can be compared with 0.93 |

## Deliberately not changed in v1

The 5.3.5 assessment recommended an explicit mixed-sentiment rule ("a long wait alongside good care = negative").
It was **not** added in v1. Writing that rule after reading the ground-truth errors and then scoring on the same
50 tweets would tune the prompt to the test set and inflate the score. It is the planned change for v2, to be
scored on a fresh labelled sample.

## Response schema (enforced by the API, not only requested in the prompt)

```
ARRAY of OBJECT {
  record_id: INTEGER
  sentiment: STRING, enum [negative, neutral, positive]
  topic:     STRING, enum [waiting times, staff, facilities, access, other]
  reason:    STRING
}  all four fields required
```
