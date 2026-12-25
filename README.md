# Claim-by-Claim Fact-Checker

[![CI](https://github.com/KellerAI/claim-by-claim-fact-checker/actions/workflows/ci.yml/badge.svg)](https://github.com/KellerAI/claim-by-claim-fact-checker/actions/workflows/ci.yml)

A dated source for every claim in your draft.

```text
You:   Check this: "Our app is used by 2 million people, and we are SOC 2 certified."
Agent: Checked 2 claims: 0 verified, 0 soften, 1 cut, 1 pending

       | # | Claim                          | Verdict | Source (date)                  | Replacement wording                       |
       |---|--------------------------------|---------|--------------------------------|-------------------------------------------|
       | 1 | used by 2 million people       | cut     | none found                     | Leave out the number or add a cited one.  |
       | 2 | SOC 2 certified                | pending | needs the report or attestation | Say "SOC 2 Type II report available on request" only once you can show it. |
```

Illustrative transcript, not a recorded run. A recorded demo replaces it before the first release.

Checks every claim, figure and date in a draft against live primary sources and returns a dated source table with verified, soften or cut verdicts and replacement wording. Portable Agent Plugins 1.0 package for Hermes Agent and for OpenAI Codex and the ChatGPT desktop app. Claude uses `.claude-plugin/plugin.json` for the same two skills.

## Install

Install lines pin the release payload commit. It holds every file the plugin loads; the `v0.1.0` tag adds only this pin to the README and the changelog.

Hermes Agent:

```bash
hermes plugins install KellerAI/claim-by-claim-fact-checker --ref 81da796b55b97bfa3c6ba1648b36caaab5bc4d26 --no-enable
hermes plugins enable claim-by-claim-fact-checker
```

Portable packages stay disabled until you enable them, and enabling takes effect on your next session. Hermes namespaces portable skills by plugin. On Hermes 0.22 they load as `agent-plugin-claim-by-claim-fact-checker-61c7af28:fact-check`, `agent-plugin-claim-by-claim-fact-checker-61c7af28:get-started`.

OpenAI Codex:

```bash
codex plugin marketplace add KellerAI/claim-by-claim-fact-checker --ref 81da796b55b97bfa3c6ba1648b36caaab5bc4d26
codex plugin add claim-by-claim-fact-checker@kellerai-claim-by-claim-fact-checker
```

`codex plugin add` enables the plugin when it installs it. `codex plugin remove claim-by-claim-fact-checker@kellerai-claim-by-claim-fact-checker` uninstalls it and keeps the marketplace. Skills load in Codex as `claim-by-claim-fact-checker:fact-check`, `claim-by-claim-fact-checker:get-started`. The ChatGPT desktop app reads the same `.agents/plugins/marketplace.json` format according to OpenAI's plugin documentation; it has not been tested separately here.

Tested on 2026-11-26 with Hermes Agent 0.22.0 and Codex 0.166.0: pinned install, `hermes plugins validate` and `doctor`, and the Codex marketplace listing. Skill loading and enable/disable were verified on the sibling plugin `weekly-bot-upgrade-reviewer`, which has the same package layout; they were not repeated here.

## Skills

| Skill | Use it when |
|---|---|
| `get-started` | You have just enabled the plugin. It asks what to check first, how results should come back, and which sources to trust or avoid. |
| `fact-check` | You paste a draft, claim, link or question and want every factual claim checked with a dated source table. |

## What it needs

- Web access from the host is required to check sources. Without it the plugin lists the claims and marks each one pending.


## What it does not do

- It does not post, send or publish anything. Replacement wording is a draft for you to use.
- It does not state a fact it could not source, and it never invents a source, quote or number.
- It does not give legal, medical or financial advice.

## Disclosure

- No network calls of its own. Source checks use your host's web access and record each page's URL and date.
- Reads only the text, links and files you give it.
- Model calls are your host's own; the plugin adds none.
- Skills only: no tools, hooks, MCP servers, scripts, compiled binaries, stored credentials or telemetry.

## Privacy, Support, and Claude Directory

This skills-only plugin complies with [Anthropic Software Directory Policy Section 1.E](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy). It runs locally inside your assistant, makes zero network calls to KellerAI servers, and collects zero conversation or prompt data. Your assistant uses its own web access to check sources.

[Support](https://kellerai.io/contact) | [Privacy Policy](https://kellerai.io/privacy)

## Honest limits

- Verified means the claim matches the cited source on its date, not that it is true in every sense. Sources can be wrong or go out of date.
- Paywalled, private or very recent material may be unreadable and is marked pending.
- Search results vary by day and region, so a re-run can change a verdict. Every row carries its source date.
- The approval rule is an instruction to the model, not an enforced lock. Your host's approval settings are what actually block an unapproved action.

## Measured evaluation

No measured results yet. `evals/cases.md` lists the scenarios each release is scored on. Results, including failures, are published here per release.

## Development

```bash
python -m unittest discover -s tests -v
python scripts/check_plugin.py
```

Standard library only; no install needed. See `AGENTS.md`.

## License and credit

Apache-2.0. See `LICENSE` and `NOTICE`.

Built by KellerAI (https://kellerai.io). KellerAI on X: [@KellerAI_KAI](https://x.com/kellerai_kai) · Jonathan Bowe, Co-Founder & COO, on X: [@KellerAI_COO](https://x.com/KellerAI_COO) · LinkedIn: https://www.linkedin.com/in/jonathan-bowe-kellerai

KellerAI is not affiliated with or endorsed by Nous Research, xAI or OpenAI.
