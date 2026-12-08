# Claude in OpenClaw and the Signal channel

Gathered on 2026-12-08 (OpenClaw doc at commit 0751e74, web searches). Maintainer's decisions of 2026-12-08: both Claude profiles; Signal as the channel, on a dedicated number (value outside the repository).

## Claude: two auth profiles

- `anthropic:abo` ("abo" for subscription): subscription token (`setup-token`, type `token`); `anthropic:api`: API key of a linked Console organization (type `api_key`). The tasks given to each differ; split per agent; overflow from one profile to the other only for some agents, chosen when they are created.
- Subscription token: `claude setup-token` on a machine with Claude Code (token `sk-ant-oat01-…`), then `openclaw models auth login --provider anthropic --method setup-token` (needs a TTY). OpenClaw's doc deems the API key more predictable.
- Profiles are **per agent** (`<agentDir>/openclaw-agent.sqlite`). Order per agent: `openclaw models auth order set --agent <id> --provider anthropic <profiles…>`; a profile missing from the order is never tried (`models status --probe` → `excluded_by_auth_order`).
- Agent without overflow: one profile in its order; with overflow: both, in the wanted order. With no order set, OpenClaw puts OAuth/token before the API key and switches on rate limit, billing limit or timeout (doc `concepts/model-failover.md`): always set the order.
- API key: **never** name it `ANTHROPIC_API_KEY`, `ANTHROPIC_API_KEYS` or `ANTHROPIC_API_KEY_*` (read by the whole gateway, hence offered to every agent — doc `gateway/authentication.md`); planned name `OC_CLAUDE_API_KEY` (final name: OC-36), referenced by SecretRef in the API agents' profiles only (mechanism: OC-16).
- Billing (support.claude.com, articles 15036540 and 17154008, read on 2026-12-08): signed in with the subscription account (including `setup-token`), the Agent SDK, `claude -p` and third-party apps draw on the subscription limits; some plans include a monthly API credit, usable with a key of a linked Console organization, not carried over, requests stop when it runs out unless credits are bought. Unclear point: the article excludes "third-party application usage billed through linked billing" without defining the term or naming OpenClaw (OC-29).
- Claude Code started by OpenClaw through ACP (`claude-agent-acp`, built on the Agent SDK) runs on the host: with an API key it draws on the API credit; with the subscription, on its limits.

## Signal

- Official extension `@openclaw/signal`, installed with `npm:@openclaw/signal` (not ClawHub), through `signal-cli` (native, or container `bbernhard/signal-cli-rest-api` in `MODE=json-rpc`: OC-39). Keep `signal-cli` up to date.
- Number registration by SMS: `signal-cli -a <number> register`, a captcha from `signalcaptchas.org` is likely, then `verify <code>`; only receiving the SMS is needed, not mobile data. Before: check that no Signal account is active on that number (OC-18; registering with `signal-cli` would sign the Signal app out of it).
- Sender pairing: first message from the maintainer's phone, then `openclaw pairing approve signal <code>`. Exec approvals by reaction (`approvals.exec` / `approvals.plugin` routed to Signal; explicit approvers in `channels.signal.allowFrom`).

## Other channels

- Telegram (ruled out): no end-to-end encryption with a bot ("Implement Secret Bot Chats" still open on bugs.telegram.org).
- WhatsApp (ruled out): unofficial client (Baileys), risk of the number being blocked by Meta.
- Matrix (not chosen): end-to-end encrypted, but needs a Matrix server.
- Exec approvals per channel (doc `tools/exec-approvals-advanced.md`): Telegram native buttons; Signal and WhatsApp emoji reactions; Matrix reactions and native routing.
