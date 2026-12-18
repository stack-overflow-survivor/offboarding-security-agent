---
title: Employee Offboarding Security Agent
emoji: 🔒
colorFrom: red
colorTo: indigo
sdk: gradio
sdk_version: 5.9.1
app_file: app.py
pinned: false
license: mit
short_description: Automated employee offboarding with zero-touch security revocation
python_version: "3.10"
---

# Offboarding Security Agent

Automates employee offboarding by revoking accounts transferring files and sending compliance audit reports.

**Status:** Working prototype | **Stack:** Python, Gradio, OpenAI | **Run:** `python app.py`

[What It Does](#what-it-does) · [Supported Systems](#supported-systems) · [Project Structure](#project-structure)

## What It Does

* **Scenario intake**: Collects employee, manager, department, and last working day inputs in Gradio.
* **Access removal**: Models revocation for workspace, chat, and code hosting accounts.
* **File transfer**: Models moving employee files to the manager.
* **Audit reporting**: Produces an offboarding timeline and compliance summary for review.

## Supported Systems

* **Google Workspace**: Account suspension and file transfer steps.
* **Slack**: Account deactivation steps.
* **GitHub**: Organization membership removal steps.

## Project Structure

```text
offboarding-security-agent/
  app.py
  requirements.txt
  README.md
```

## Setup Notes

Install the packages in `requirements.txt`, set required secrets in the environment or Space settings, then run `python app.py`.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
