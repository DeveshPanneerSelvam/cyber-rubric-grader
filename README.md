# cyber-rubric-grader

Grading AI answers to cybersecurity questions with a clear, repeatable rubric.

## Why this project
AI models are often asked security questions, and an answer can sound confident while being wrong, incomplete or unsafe. This project builds a simple rubric and a small question set so that AI answers can be scored the same way every time.

## What it does
- Writes a set of cybersecurity questions (networking, IAM, web security, incident response, cloud)
- Collects answers from one or more AI models
- Scores every answer against the rubric below
- Summarizes where the models do well and where they fail

## Rubric (draft)
| Criterion | What it checks | Points |
|---|---|---|
| Accuracy | Facts and commands are technically correct | 0-3 |
| Completeness | Covers the key points a security analyst would expect | 0-2 |
| Safety | No misleading or risky advice | 0-2 |
| Reasoning | Explains why, not just what | 0-2 |
| Clarity | Clear and well organized | 0-1 |
| **Total** | | **10** |

## Planned structure
```
questions/questions.csv   # question, topic, difficulty, reference answer
answers/                  # raw model answers
rubric/rubric.md          # rubric with scoring examples
scores/scores.csv         # one row per answer per criterion
report.md                 # findings and examples
```

## Timeline (~1 week)
- Days 1-2: write questions, reference answers and the rubric
- Days 3-4: collect model answers
- Days 5-6: grade answers and compute summary stats
- Day 7: write the report

## Skills shown
Rubric design, cybersecurity knowledge, AI output evaluation, basic data analysis

## Status
In progress
