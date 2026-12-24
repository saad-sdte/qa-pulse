# QA Pulse

**AI test-failure triage for CI: duplicate-free Jira bugs and a Slack and Teams digest, built on n8n and Make.com.**

[![QA Pulse](screenshots/cover.png)](https://saadshabbir4.gumroad.com/l/qa-pulse)

**[Get the kit on Gumroad](https://saadshabbir4.gumroad.com/l/qa-pulse)**

A red build with dozens of failed tests could be one real bug, a flaky test or staging being down. QA Pulse works that out the moment your pipeline finishes.

## How it works

1. Your CI (GitHub Actions, Jenkins or GitLab) posts the test report to a webhook.
2. QA Pulse parses JUnit XML, Playwright JSON, Jest JSON or Mochawesome and computes passed, failed, flaky and skipped.
3. Failures are grouped by a normalised error signature, so many tests broken by one regression become one problem.
4. AI labels each group as a product bug, flaky test, environment issue or test-code bug, with severity, likely cause and a suggested owner.
5. **Jira without duplicates:** an open bug with the same signature gets a "seen again" comment; otherwise a new bug is created with logs and affected tests.
6. A Slack and Microsoft Teams digest goes to your channel, and the run is stored in Google Sheets.
7. Every weekday morning a summary shows the pass-rate change and the flakiest failures.

## What's in the kit

- **n8n:** three workflows (CI ingest and triage, nightly summary, error handler), annotated
- **Make.com:** a blueprint, plus a CI-side normaliser so it works without a code step
- **CI snippets** for GitHub Actions, Jenkins and GitLab CI, and a zero-dependency `post-results.js` that never fails your build
- Sample JUnit, Playwright and Jest reports and a test script that fires them
- The triage prompt with a tuning guide, a Google Sheet template and an architecture diagram
- A setup guide
- **Mock mode:** rule-based triage with no API keys or Jira, so you can see it work first

## What was tested

The n8n workflows were imported into n8n 2.50.20 and run end to end against the sample reports in mock mode, and against a local stand-in for the Claude, Jira, Slack and Teams APIs. They have not been run against the real services. The Make.com blueprint is a port of the same logic: import it, connect your accounts and run the samples to confirm it in your account.

## Screenshots

![Workflow overview](screenshots/screenshot-1-n8n-overview.png)
![AI triage and Jira](screenshots/screenshot-3-ai-triage-jira.png)
![Slack digest](screenshots/screenshot-5-slack-digest-example.png)
![Jira and digest](screenshots/screenshot-4-jira-digest.png)

## Get it

The kit is sold on Gumroad under a commercial license: **[QA Pulse on Gumroad](https://saadshabbir4.gumroad.com/l/qa-pulse)**. This repository is the showcase; it does not contain the workflow files.

## Need test automation or CI tooling built for your team?

I'm Saad Shabbir, a senior QA automation engineer. I build Playwright frameworks, CI pipelines and the automations around them. I can wire QA Pulse to Azure DevOps, Linear, TestRail or your own reporting.

- Services and contact: https://saadshabbir-sdet.vercel.app
- LinkedIn: https://www.linkedin.com/in/saad-shabbir-6312a0159
- More products: https://saadshabbir4.gumroad.com
