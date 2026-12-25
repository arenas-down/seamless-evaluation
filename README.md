# Seamless — AI workflow coordination

**One workspace for two AI services and a human coordinator.**

Seamless was built to reduce the repeated work of moving messages, instructions and results between Claude and ChatGPT. It organizes work into scoped missions, assigns responsibilities, records evidence and review decisions, and gives the operator control over the next step.

This is a binary evaluation and documentation repository, not the project's proprietary source repository.

## Try Seamless

| Package | What it does |
| --- | --- |
| [Seamless Review (EN/PT-BR)](Seamless-Review-EN-PT.zip?raw=true) | Interactive offline browser exercise, Windows Assisted preview, guides and historical evidence. No account required for the local exercise. |
| [Seamless Operator (Windows x64)](Seamless-Operator-EN-PT.zip?raw=true) | Compiled MCP server and controller for one authorized text mission. Includes a local self-check and an account-specific connected trial. |

### 1. Explore the workflow without an account

Download and extract **Seamless Review**. Open `START.html` (English) or `START.pt-BR.html` (Portuguese). The example uses fictional workshop data and scripted replies, not live provider messages. The included Windows Assisted preview requires the listed .NET Desktop and WebView2 runtimes; it supports a manual handoff.

![An offline mission with a requested revision](02-review.png)

![The completed fictional handoff](04-reviewed.png)

### 2. Verify the connected architecture

Download and extract **Seamless Operator**. Read [the complete setup guide](SETUP-EN.md) ([Português brasileiro](SETUP-PT.md)) before proceeding.

The architecture used in the original connected trial is:

```
Coordinator → Seamless controller → Claude subscription routine
                  ↑                         ↓
             Review decision ← ChatGPT cloud event ← Authenticated MCP server
```

The original installation recorded a successful Claude Pro / ChatGPT Plus handoff on December 23, 2026. The new portable Operator build has passed a clean-profile local check for OAuth consent, roles, task submission, evidence, signed event delivery, review, duplicate prevention and revocation using synthetic recipients. The connected trial on an independent account and computer has not yet been verified. An eligible account must support custom MCP, the required native event and review write access. Claude subscription routine access and quota are also required. Do not proceed on a missing capability or a payment prompt.

- [Independent acceptance checklist](INDEPENDENT-CHECK.txt)
- [Local test results and limitations](TESTS.txt)
- [Download integrity (SHA-256)](SHA256SUMS.txt)

No API key for billed model calls is required by the original subscription-based route. The connected setup requires each operator to configure their own authorized accounts, HTTPS endpoint and connectors. Provider eligibility and usage limits apply.

## Rights and safety

The proprietary source code is not distributed here. The compiled evaluation packages are unsigned; use your normal software approval process. No credentials, private user data or real customer documents are included. Use only invented text for the evaluation, and follow each provider's terms and your organization's policy.

All rights reserved in proprietary components. Evaluation use is authorized; redistribution, sublicensing and commercial use are not granted. Third-party notices are included in the downloads. Claude, ChatGPT and the other provider names identify compatibility targets, not endorsement.
