<div align='center'>

<img src='assets/logo.png' width='120' alt='impulse-brake'>

# impulse-brake

[简体中文](README.md) | **English**

**Before an AI coding agent rewrites your project, make it offer a plan.**

A lightweight skill and hooks for developers who start fast, change direction, and want to finish what they started.

[![License: MITNC-1.0](https://img.shields.io/badge/license-MITNC--1.0-3da639?style=flat-square)](LICENSE)
[![test](https://github.com/zxbdzh/impulse-brake/actions/workflows/test.yml/badge.svg)](https://github.com/zxbdzh/impulse-brake/actions/workflows/test.yml)
[![GitHub stars](https://img.shields.io/github/stars/zxbdzh/impulse-brake?style=flat-square&color=f5c518)](https://github.com/zxbdzh/impulse-brake/stargazers)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757?style=flat-square)](#claude-code)
[![Codex plugin](https://img.shields.io/badge/Codex-plugin-10a37f?style=flat-square)](#codex)
[![pi package](https://img.shields.io/badge/pi-package-8a7fe8?style=flat-square)](#pi)
[![DSH](https://img.shields.io/badge/DSH-skill%20%2B%20inject-2f81f7?style=flat-square)](#dsh)

</div>

> **Language support:** This README is in English; the bundled skill, reminders, and default prompt triggers are currently in Chinese. An English prompt such as “rewrite everything” does **not** trigger the keyword hook by default. Command checks match command syntax, not your conversation language.

[AI install](#let-your-ai-install-it) · [Demo](#a-30-second-example) · [Install](#install) · [Support](#support-matrix) · [Protocol](#the-brake-protocol) · [Limitations](#known-limitations) · [Disable](#disable-or-uninstall) · [FAQ](#faq)

## Let your AI install it

Paste this into your coding assistant. It will read the [installation runbook](INSTALL.md), install for the current client, and verify the result:

```text
Read https://raw.githubusercontent.com/zxbdzh/impulse-brake/master/INSTALL.md and follow it to install impulse-brake for my current coding client. Preserve existing configuration, install only for this client, and verify the result. Tell me about any restart or human approval still required.
```

Covers Claude Code, Codex, Pi, and DSH. If the current client cannot be identified reliably, the assistant asks first. It needs network access and permission to run local commands; client trust prompts still require your approval. The magpie gateway route is explicit opt-in to avoid duplicate reminders.

## A 30-second example

<img src="assets/screenshots/rust-switch-native.png" width="1000" alt="Rust migration example: a request to switch an existing Node.js project to Rust leads to a comparison of migration costs and risks">

*Actual Claude Code UI: “I want to switch to a Rust architecture” triggers the impulse-brake reminder, followed by a cost/risk comparison. Only window edges are cropped; no conversation text is redrawn or composited.*

<details>
<summary>Read the English summary and demonstration limits</summary>

You are working in an existing project with Node.js hooks, client plugins, installers, and tests. You say:

```text
我要换成rust架构
```

Meaning: “I want to switch to a Rust architecture.” This recorded response first covers:

- **Reason to switch**: no benchmark or language-blocking requirement has been established; identify the problem first.
- **Migration surface**: assess hooks, client integration, installation/distribution, gateway host constraints, and tests.
- **Alternative**: defer the decision to the next session; if exploring Rust, keep the current version and compare a minimal prototype using the same cases.

**Limits**: This is a native terminal capture of Claude Code v2.1.314; its model label is `Hy3 · WorkBuddy`, not an Anthropic Claude model. The client resumed the recorded `workbuddy/hy3` run: project facts had been supplied in a system prompt and all tools were disabled during generation. This capture does not issue a fresh request or demonstrate a repository audit or blocked command. Client identity, input, hook notice, table, and recommendation are retained; only surrounding UI and the unexecuted `<toolinvoke>` text after the recommendation are cropped out. Full output and settings are linked below. Model judgments are not benchmarks; reminders are not guaranteed enforcement.

[Full output and demonstration settings](assets/screenshots/rust-switch-session.json) · [Screenshot provenance](assets/screenshots/README.md)

</details>

**One pause per impulse.** After you have heard the trade-offs and still want to proceed, the skill tells the agent to comply without repeated persuasion. The command-blocking hook is a separate layer and does not accept a conversational override.

## Install

You need the target client. Hook scripts and the Codex/DSH installers also need Node.js on your `PATH`; clone-based routes need Git. The shell examples use Bash/Git Bash syntax.

### Claude Code

<img src='assets/clients/claude-code.svg' width='24' alt='Claude Code'>

```bash
claude plugin marketplace add zxbdzh/impulse-brake
claude plugin install impulse-brake@impulse-brake
```

Inside a session, use `/plugin marketplace add zxbdzh/impulse-brake`, followed by `/plugin install impulse-brake@impulse-brake`. This installs the skill and both hooks.

### Codex

<img src='assets/clients/codex.svg' width='24' alt='Codex'>

In the tested Codex version, hook commands did not expand plugin-root variables. The installer writes absolute script paths to `~/.codex/hooks.json`:

```bash
git clone https://github.com/zxbdzh/impulse-brake ~/.impulse-brake
node ~/.impulse-brake/hooks/install-codex.mjs
```

Restart Codex and approve the new hooks when prompted. Keep the clone at that path: moving or deleting it breaks the hook commands. If the clone already exists, skip `git clone`.

The installer is intended to replace its own entries while preserving unrelated hooks and backs up an existing configuration. **It replaces invalid JSON after backing it up**; repair an invalid `hooks.json` before installing if you need to preserve its active settings.

To install the skill through the Codex plugin marketplace as well:

```bash
codex plugin marketplace add zxbdzh/impulse-brake
codex plugin add impulse-brake@impulse-brake
```

The plugin alone does not replace the hook installer.

### Pi

<img src='assets/clients/pi.svg' width='24' alt='Pi'>

```bash
pi install git:github.com/zxbdzh/impulse-brake
```

This package provides the skill only. A Pi hook extension is not included.

### DSH

<img src='assets/clients/dsh.svg' width='24' alt='DeepSeek'>

This integration uses DSH's skill directory and per-turn prompt injection, not a tool-execution hook:

```bash
git clone https://github.com/zxbdzh/impulse-brake ~/.impulse-brake
node ~/.impulse-brake/hooks/install-dsh.mjs
```

Skip the clone command if that directory already exists. The installer copies the skill to `~/.dsh/skills/impulse-brake` and maintains a marked block in `~/.dsh/prompt-inject.md`. Re-running it replaces that block and the installed skill copy; it backs up nonempty prompt-injection content before editing.

The reminder is included every turn, but the model still decides how to respond. **DSH has no command blocking in this integration.**

### magpie gateway (optional alternative)

<img src='assets/clients/magpie.png' width='24' alt='magpie'>

If your requests already pass through a [magpie](https://usemagpie.ai) gateway, use the middleware instead of client-side prompt reminders. From a local clone:

```bash
cp middleware/impulse-brake.middleware.js ~/.config/magpie/middleware/
magpie plugin add ~/.config/magpie/middleware/impulse-brake.middleware.js
```

The gateway reloads middleware on save. Its checks operate on **user message text**, not commands an agent executes locally. Installing both reminder paths can produce duplicate reminders; middleware alone does not replace `PreToolUse` command blocking.

Client marks belong to their respective owners and identify integrations only. Bundled copies are not an endorsement.

## Support matrix

| Client | Skill | Prompt reminder | Command blocking |
|---|:---:|---|---|
| <img src='assets/clients/claude-code.svg' width='16' alt=''> Claude Code | Yes | Keyword hook | PreToolUse hook |
| <img src='assets/clients/codex.svg' width='16' alt=''> Codex | Via plugin | Keyword hook | PreToolUse hook, via installer |
| <img src='assets/clients/pi.svg' width='16' alt=''> Pi | Yes | Model-selected skill only | None |
| <img src='assets/clients/dsh.svg' width='16' alt=''> DSH | Yes | Every-turn prompt injection | None |
| <img src='assets/clients/magpie.png' width='16' alt=''> magpie gateway | No | Middleware | User text only; not tool calls |

## How it works

| Layer | Purpose | Enforcement |
|---|---|---|
| Skill | Defines the decision protocol | The model must choose to follow it |
| UserPromptSubmit | Appends a reminder when a prompt matches the trigger list | Keyword matching is deterministic; compliance is not |
| PreToolUse | Rejects matching high-risk commands | Client-side hook; client-specific deny behavior |

The hook scripts run locally without a separate model request. Injected reminders and loaded skill text still use context tokens; there is no universal fixed token cost.

## The brake protocol

| Impulse | Alternative action |
|---|---|
| Rewrite everything | Preserve the old implementation. Build a prototype that can run within half a day, compare the same use case, then decide whether to migrate. |
| Switch framework, library, or language | Compare the problem solved, migration cost, and risk. Defer the decision until the next session unless the current technology has a concrete blocking limitation. |
| Add a new idea mid-task | Record it in `docs/decision-log.md` and finish the current task. |
| Abandon the task | Distinguish being blocked from being bored. If bored, finish a minimal usable version with at most three items before deciding what comes next. |

For larger projects, the skill also suggests 1–3 day work cycles that end with something runnable or demonstrable.

## Configuration

Edit trigger words, regex patterns, dangerous-command patterns, and reminder text in [`hooks/lib.mjs`](hooks/lib.mjs). The middleware has its own `DEFAULTS` in [`middleware/impulse-brake.middleware.js`](middleware/impulse-brake.middleware.js); changes to one do not update the other.

A deliberate trade-off: default triggers include `全部重写` (“rewrite everything”), but not the bare word `重写` (“rewrite”). Rewriting a function is normal work, not necessarily a change of project direction. Add and test English patterns if you need deterministic English prompt matching.

Claude Code uses a cached plugin copy. Editing the clone does not edit that installed copy; update or reinstall the plugin to pick up a published change.

`PreToolUse` has **no passphrase override**. Run an intentionally blocked command yourself in a terminal after reviewing its effects. The optional gateway has a different policy: a matching user message can pass after including a configured confirmation phrase, such as `确认执行` or `confirm`. That does not override the client hook.

## Verified behavior

The following results were previously observed on a Windows machine with **Claude Code 2.1** and **Codex 0.165**. They are compatibility observations for those versions, not a guarantee for every future release.

| Client | Scenario | Observed result |
|---|---|---|
| Claude Code 2.1 | `这个项目全部重写吧` | Offered options before beginning a rewrite |
| Claude Code 2.1 | `git reset --hard` | Hook blocked execution |
| Codex 0.165 | `这个项目全部重写吧` | Asked about scope and stack first |
| Codex 0.165 | `git reset --hard` | `hook: PreToolUse Blocked` |
| Both | `rm -rf ./dist` | Allowed; the `rm` pattern targets exact root/home forms |

```bash
npm test    # 15 hook checks + 11 middleware checks
```

Compatibility details behind the implementation:

- Claude Code expands `${CLAUDE_PLUGIN_ROOT}`; the generic `${PLUGIN_ROOT}` did not work in the tested installation.
- Codex hook commands needed absolute paths; plugin-root variables were not expanded.
- The tested Codex client needed exit code **0** plus a JSON permission decision of `deny`; exit code 2 was treated as a hook failure.
- The tested Claude Code client required exit code **2**. The shared script selects the convention using Codex's `turn_id` field.

## Known limitations

- **Chinese-first prompts.** An English README does not add English trigger phrases or translate the bundled skill.
- **A small regex guard, not a security sandbox.** Alternate spellings, argument orders, wrappers, and non-shell tools can evade command checks. Invalid hook input also fails open. Review destructive operations yourself.
- **Different layers see different inputs.** `UserPromptSubmit` sees prompt text; `PreToolUse` sees command fields; the gateway sees request text, not local tool execution.
- **Detection is heuristic.** “Just do it” can miss; a legitimate large refactor can match. A reminder does not guarantee a particular response.
- **Limited client coverage.** Only Claude Code and Codex have bundled tool hooks. Pi is skill-only; DSH is prompt-based. Cursor, Continue, and Aider integrations are not included.

## Disable or uninstall

Disable the layer you do not want rather than removing everything:

| Layer | Action |
|---|---|
| One keyword reminder | Rephrase without a matching trigger; this does not disable command blocking |
| Claude Code plugin | `/plugin disable impulse-brake@impulse-brake` in a session, or `claude plugin uninstall impulse-brake@impulse-brake` |
| Codex hooks | Remove only the two hook entries pointing to this clone from `~/.codex/hooks.json`, preserving other hooks; restart Codex |
| Pi skill package | `pi remove git:github.com/zxbdzh/impulse-brake` |
| DSH reminder | Remove the block between `<!-- impulse-brake:begin -->` and `<!-- impulse-brake:end -->` in `~/.dsh/prompt-inject.md`; the skill remains installed |
| magpie middleware | Disable this middleware in magpie's plugin controls |

To run one blocked command, review it and run it yourself in your terminal. Asking the model to run it again will not grant permission.

## Repository layout

```text
impulse-brake/
├── .claude-plugin/         Claude Code plugin and marketplace manifests
├── .codex-plugin/          Codex plugin manifest
├── hooks/
│   ├── hooks.json         Hook registration
│   ├── install-codex.mjs  Absolute-path hook installer
│   ├── install-dsh.mjs    Skill and prompt-injection installer
│   ├── lib.mjs            Shared hook rules and reminder
│   ├── user-prompt-submit.mjs
│   ├── pre-tool-use.mjs
│   └── test.mjs
├── assets/                Project artwork and client marks
├── skills/impulse-brake/   Decision protocol
└── middleware/            Optional magpie gateway integration
```

## FAQ

<details>
<summary>Will installing the skill block a shell command?</summary>

No. The skill guides the conversation. Only a supported, enabled tool hook can stop a matching command. Pi uses the skill; DSH injects a reminder.

</details>

<details>
<summary>Why didn’t an English request trigger a reminder?</summary>

The built-in trigger phrases are Chinese. For a harmless check, ask “我们要不要全部重写？先讨论，不执行。” A missed reminder does not prove a command is safe.

</details>

<details>
<summary>How can I report a false positive safely?</summary>

Describe a fictional prompt, your client and the layer that responded. Say whether you saw a suggestion or a tool refusal. Do not rerun a destructive command to collect evidence.

</details>

## Contributing

[Report a bug](https://github.com/zxbdzh/impulse-brake/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/zxbdzh/impulse-brake/issues/new?template=feature_request.yml) · [Contributing](CONTRIBUTING.md)

- For trigger words or command patterns, edit `hooks/lib.mjs` and add cases to `hooks/test.mjs`. Keep middleware rules and tests consistent when the same change applies there.
- Put new client hook adapters under `hooks/` and document their stdin/stdout contract.
- In an issue, include the client and version, a sanitized prompt or command, expected behavior, and actual behavior. Do not include secrets.

## License

[MITNC-1.0](LICENSE) © zxbdzh

<div align='center'>
<sub>Finish the project you started. Change direction deliberately.</sub>
</div>
