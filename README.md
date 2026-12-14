# Build-AI-Apps-Companion-Resources

Companion resource pack for *Build AI Apps Without Being a Programmer*
(RG Nexus Editorial, Build With AI #4).

- Book version: V5 release, 2026-12-13
- Resource pack version: 1.0.0
- Obtained from: https://github.com/RobertoGtz/build-ai-apps-companion-resources/releases/tag/v1.0.0
- Required platforms: the Gemini app (Google account) for Chapter 2; a Dify Cloud account (Sandbox plan is enough for the prototypes) for Chapters 3-18

Every person, client, office, address, price and record in this pack is invented for practice. It contains no API keys, no credentials and no real personal data; email addresses, where any appear, use reserved example domains.

## Which chapter uses each file

| File | Used for | Chapters |
|---|---|---|
| client-email-helper-prompt.txt | the Client Email Helper skill's fields | 2 |
| sample-client-emails.csv | fictional test emails | 2-7 |
| classification-schema.json, classification-output-example.json | the Workflow's structured output | 6-7 |
| office-handbook/office-hours.md, document-requirements.md, fees.md, appointment-policy.md, privacy-and-support.md | the five fictional handbook pages to import into a knowledge base | 9, 18 |
| office-handbook.md | the same five pages in one file, for reading | 9, 18 |
| grounded-answer-schema.json | the Chatflow's structured output | 18 |
| evaluation-dataset.csv | the forty-email urgency test set | 14 |
| cost-calculator.xlsx | the monthly cost model | 17-18 |
| sample-clients.csv | the ten fictional clients for the production-extension tests | 18 |
| acceptance-tests.csv | the twelve acceptance tests with setup and cleanup | 18 |
| incomplete-answer.json | the source-check fixture for Test 6 | 18 |
| resource-manifest.yaml | machine-readable list of the pack's files and chapters | - |

## How to use the files

- Chapter 2: paste the name, description and instructions from client-email-helper-prompt.txt into the skill's fields; the test emails are in sample-client-emails.csv (the four Chapter 2 tests are the first four rows).
- Chapters 6-7: compare your structured output with classification-schema.json; classification-output-example.json shows one filled example.
- Chapters 9 and 18: import each file inside office-handbook/ as a separate document into a Dify knowledge base, then check the document list (office-handbook.md is the same five pages in one file, for reading).
- Chapter 18: grounded-answer-schema.json is the chatflow's structured output; acceptance-tests.csv lists the setup and cleanup for each test; incomplete-answer.json feeds Test 6 (a grounded_answer whose source is empty); sample-clients.csv is for the production-extension tests only — the prototype has no client lookup.
- Chapter 14: evaluation-dataset.csv is the forty-email urgency test set.
- Chapters 17-18: open cost-calculator.xlsx, replace the example prices with current ones and read your monthly application budget.
