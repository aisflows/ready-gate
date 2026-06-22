# AIS FLOWS / Ready Gate

Evidence before release.

Ready Gate is an AI-agent skill for release readiness checks. It makes an agent separate facts from assumptions, show what breaks, and turn findings into a concrete fix feed before a product, feature, release candidate, or handoff is published.

## Download

- [Download ZIP](https://github.com/aisflows/ready-gate/releases/download/v0.1.0-ready-gate-rc1/ais-flows-ready-gate-0.1.0-ready-gate-rc1.zip)
- [Marketplace/source ZIP](https://github.com/aisflows/ready-gate/releases/download/v0.1.0-ready-gate-rc1/ais-flows-ready-gate-0.1.0-ready-gate-rc1-marketplace-source.zip)
- [Release page](https://github.com/aisflows/ready-gate/releases/tag/v0.1.0-ready-gate-rc1)
- [AIS FLOWS Home](https://aisflows.github.io/home/)

Artifact: `ais-flows-ready-gate-0.1.0-ready-gate-rc1.zip`

![Ready Gate cover](assets/ready-gate-release-cover-16x9.jpeg)

## What It Does

```text
product evidence -> readiness verdict + missing-proof map + fix feed
```

Use Ready Gate when a task looks finished but the release decision still needs discipline:

- what is actually verified;
- what is still an assumption;
- what breaks;
- what must be fixed before release;
- whether the current state is ready to ship, ready with risks, or blocked.

## Install / Use

The scanner-visible skill entrypoint is:

```text
SKILL.md
```

In an agent that supports SKILL.md files, attach this repository or copy `SKILL.md` with its `references/` folder.

For the release ZIP, use:

```text
https://github.com/aisflows/ready-gate/releases/tag/v0.1.0-ready-gate-rc1
```

Agent discovery notes: [`AI_AGENT_DISCOVERY.md`](AI_AGENT_DISCOVERY.md).

## Compatibility Boundary

Codex-first. Runtime-neutral. Prepared for adaptation to GPTs, Claude, Kimi, Qwen, DeepSeek, and generic OpenAI-compatible agents.

This does not mean "fully verified on every model." The verified public package shape is Codex / OpenAI Agent Skills style. Other runtimes are adaptation targets unless separately tested.

## Safety Boundary

Ready Gate reviews release readiness. It is not:

- a security scanner;
- a deployment tool;
- a replacement for real tests;
- a runtime monitor;
- a guarantee that a product is safe to publish.

It must not read `.env`, provider profiles, browser profiles, cookies, tokens, SSH keys, passwords, or private account state. Runtime checks, account access, publishing, billing, admin changes, installs, package scripts, and provider calls require explicit owner approval.

## Repository Shape

This repo is intentionally scanner-first:

```text
SKILL.md
references/
agents/openai.yaml
pack.yaml
release-manifest.json
assets/
```

There is one active `SKILL.md` in the repo. Example files are not published as active skills.

## License

See `LICENSE`. This release is publicly visible but remains permissioned unless the owner approves a different public distribution license.
