---
id: BL-261206-support-amazon-bedrock
title: Support Amazon Bedrock as a model provider
status: open
priority: low
scope: task
scope_estimate: S
labels:
  - providers
assignee: null
created: 2026-12-06T21:01:34.433Z
updated: 2026-12-06T21:01:34.433Z
associated_issues: []
external_plans: []
---

## Description

Slack Council speaks only OpenAI-style Chat Completions. Bedrock offers that API for some models, but Claude on Bedrock uses Anthropic's own message format. docs/deployment.md lists Bedrock as untested and says Claude on Bedrock needs a translating gateway. No user needs it yet, so this was deferred on 2026-12-06. When it is picked up, first test one Bedrock model through its OpenAI-style API, checking in particular whether the extra request fields the app always sends (prompt-cache key, effort) are accepted. Then decide whether native support for Anthropic's format is worth a second code path.

## Acceptance Criteria

- One Bedrock model that offers the OpenAI-style API has run a full council, and `docs/deployment.md` records pass or fail, including whether the extra request fields were accepted.
- A decision is recorded on native support for Anthropic's format: build it as a separate item, or keep the gateway route.
