# Prompt Refinement Example
This is an illustrative example, not a record of a live model test.

## Goal
Explain SQL joins to a beginner.

## Version 1 – Vague
> Explain SQL joins.

Limitations: no learner level, database version, examples, specific join types, or output format.

## Version 2 – Improved
> Act as a beginner-friendly MySQL 8.0 tutor. Explain INNER JOIN, LEFT JOIN, RIGHT JOIN, and CROSS JOIN using two small sample tables named Students and Enrollments. Show sample rows, one query for each join, explain the result in simple English, and show expected output in a table. Do not show FULL OUTER JOIN as native MySQL syntax; if mentioned, explain that MySQL requires a workaround.

## Why it is stronger
- Defines role and audience.
- Specifies database engine/version.
- Lists exact topics.
- Requests examples and a clear format.
- Adds a technical constraint.

## Your experiment
Run both prompts in the same AI assistant, save the actual outputs, compare them using the evaluation worksheet, and record what improved.
