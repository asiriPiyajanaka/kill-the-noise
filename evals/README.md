# Evaluation cases

Run each prompt in a fresh agent session with the skill available. Compare the response against `expect` and `reject` in `cases.json`. Record evidence for each criterion, and rerun without the skill as a baseline if comparing improvement. A case passes only if all expected behaviors are present and no rejected behavior appears. These are reusable test prompts, not a record of executed agent evaluations. Actual business validation requires representative users and data.
