# Repository Guidelines

## Project structure

This repository holds QA notes and submission evidence for the [HMS Medico workshop challenge](https://codex-workshop.aridwave8.chatgpt.site/). Testing takes place in the hosted app. The repository has no local application, build step, or automated test suite.

- `README.md` identifies the project.
- `HMS-MEDICO-QA-CONTEXT.md` records the challenge rules, evidence from the hosted HMS Medico workspace, and the next functional checks.
- Use `notes.md` for working observations, controls, and unresolved hypotheses. Save verified findings in `report.md` at the repository root.
- Give evidence images descriptive lowercase names such as `appointment-report.png`. Use fictional data and crop unrelated personal details from screenshots.

## Investigation workflow

Use Codex for all investigation. Choose one user-visible workflow in [HMS Medico](https://hms-medico-77w5.vercel.app/). Before testing, record the starting page, displayed role, action, and expected result. Cite the label or instruction that establishes the expectation.

For example, follow **Overview → Book appointment** and check whether booking can begin. Compare the sidebar’s **Appointments** route while keeping the role and starting state constant. Repeat a discrepancy in a fresh session. Record the actual outcome, repeat count, and user impact. If both routes work, record a pass in the notes.

## Report format and checks

Use Markdown headings named for the affected feature and behavior. Number reproduction steps, quote exact UI labels, and distinguish observed behavior from inferred causes. Keep the entire submission within **200–250 words**. Display the full report in Codex and capture a readable screenshot of that output.

Run these commands from the repository root:

- `wc -w report.md` checks the submission length.
- `git status --short` lists changed and untracked files for review.
- `git diff --cached --check` checks staged edits for whitespace errors.

## Commits and pull requests

After each completed task that changes repository files, commit the task’s changes and push them to GitHub. Verify the published commit and include its link in the completion message.

Use short, descriptive subjects such as `Document appointment navigation checks`. In a pull request, identify the workflow checked, summarize the evidence, and link any relevant issue. Include the evidence filename when changing a finding.
