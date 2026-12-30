<p align="center">
  <a href="https://lessyrouter.com"><img src="assets/mark.png" width="96" alt="Lessy Router logo" /></a>
</p>

<h1 align="center">Lessy Router</h1>

<p align="center"><strong>A local AI gateway that connects Claude Code, Codex, Claude Desktop, Cursor, Gemini CLI and other AI clients through one login.</strong></p>

<p align="center">
  <a href="https://lessyrouter.com">Website</a> ·
  <a href="https://lessyrouter.com/download">Download</a> ·
  <a href="https://lessyrouter.com/guides">Client guides</a> ·
  <a href="https://lessyrouter.com/pricing">Pricing</a> ·
  <a href="https://lessyrouter.com/docs">Docs</a>
</p>

![Lessy Router — AI gateway for Claude Code, Codex, Cursor and Claude Desktop](assets/home-en.png)

## What is Lessy Router?

Lessy Router is a desktop app that runs a **local AI gateway** on `127.0.0.1:17890`.
Sign in once, pick a model, and flip one switch per AI client — the app rewrites that client's own
configuration to point at the gateway. Nothing is copied from one tool's config into another; each
client keeps working as itself (the `claude` command stays `claude`), and every change is snapshotted
first so it can be rolled back.

The gateway forwards to Lessy's data plane, which authenticates, meters and settles each request
against one USD wallet.

## Why Lessy Router

- **One login for every AI client.** No API keys or base URLs to paste into each tool. The desktop app
  configures Claude Code, Codex, Claude Desktop, Cursor, Gemini CLI and 10 more clients for you.
- **One balance instead of many subscriptions.** A single USD wallet pays for every connected app.
  Pay-as-you-go — no subscription, no per-seat fee, no monthly minimum.
- **Stability-based routing.** Once you pick a model and a tier (Economy / Stable / Ultra), Lessy
  selects an eligible route by operational stability.
- **Takeover and rollback.** Supported settings are snapshotted before a change, so you can restore
  the previous configuration in one click — including after a model switch.
- **Switch model per client.** Swap the model a client uses (for example, run Claude Code on a Codex
  model) without reconfiguring the tool.
- **Built for teams too.** Admins create subaccounts, pick team models, set per-member model access
  and monthly personal limits — members sign in with a username and password, with no per-member API
  key management.

## Supported clients

15 clients, each with a setup guide:

| Client | Guide |
|---|---|
| Claude Code | [lessyrouter.com/guides/claude-code](https://lessyrouter.com/guides/claude-code) |
| Codex CLI | [lessyrouter.com/guides/codex-cli](https://lessyrouter.com/guides/codex-cli) |
| Codex Desktop | [lessyrouter.com/guides/codex](https://lessyrouter.com/guides/codex) |
| Claude Desktop | [lessyrouter.com/guides/claude-desktop](https://lessyrouter.com/guides/claude-desktop) |
| Cursor | [lessyrouter.com/guides/cursor](https://lessyrouter.com/guides/cursor) |
| Gemini CLI | [lessyrouter.com/guides/gemini-cli](https://lessyrouter.com/guides/gemini-cli) |
| Pi | [lessyrouter.com/guides/pi](https://lessyrouter.com/guides/pi) |
| OpenCode Desktop | [lessyrouter.com/guides/opencode](https://lessyrouter.com/guides/opencode) |
| OpenCode CLI | [lessyrouter.com/guides/opencode-cli](https://lessyrouter.com/guides/opencode-cli) |
| DeepSeek Harness Desktop | [lessyrouter.com/guides/deepseek-harness](https://lessyrouter.com/guides/deepseek-harness) |
| DeepSeek Harness CLI | [lessyrouter.com/guides/deepseek-harness-cli](https://lessyrouter.com/guides/deepseek-harness-cli) |
| Hermes | [lessyrouter.com/guides/hermes](https://lessyrouter.com/guides/hermes) |
| WorkBuddy | [lessyrouter.com/guides/workbuddy](https://lessyrouter.com/guides/workbuddy) |
| Antigravity | [lessyrouter.com/guides/antigravity](https://lessyrouter.com/guides/antigravity) |
| Antigravity CLI | [lessyrouter.com/guides/antigravity-cli](https://lessyrouter.com/guides/antigravity-cli) |

## How it works

1. **Sign in** to Lessy Router (one account, one USD wallet).
2. **Add funds** — pay-as-you-go, top up from $5.
3. **Pick a model and a tier**, then flip the switch for the client you want to connect.

The app snapshots the client's current settings before rewriting them, and you can roll back at any
time. Cursor needs one initial key paste, and Tab completions do not use Lessy.

## Routing lines

| Tier | What it means |
|---|---|
| **Economy** | Cost-first line |
| **Stable** | Stability-prioritised line |
| **Ultra** | Speed- and capability-first line |

Economy, Stable and Ultra are routing choices: the tier determines which lines and models are
available, and requests are billed at the upstream retail price of the selected line. The same model
may cost differently on another tier. See the live model list at
[lessyrouter.com/models](https://lessyrouter.com/models).

## Platforms

Lessy Router runs on **macOS Apple Silicon, Intel Macs and Windows x64** — installers are on the
[download page](https://lessyrouter.com/download).

## FAQ

**How does Lessy choose a route?**
Lessy Router brings together hundreds of AI compute sources and selects eligible routes based on
operational stability within your chosen model and tier.

**Which operating systems are supported?**
macOS Apple Silicon, Intel Macs and Windows x64.

**What happens to my existing settings?**
Lessy snapshots supported settings before making changes so they can be restored. Cursor needs one
initial key paste, and Tab completions do not use Lessy.

**Does each team member need to configure an API key?**
No. Admins create subaccounts, choose team models, set per-member model access and monthly personal
limits; members sign in with a username and password.

**Is there a subscription?**
No. One USD balance covers every connected app — pay-as-you-go, top up from $5, no monthly minimum.

## Links

- Website — https://lessyrouter.com
- Download — https://lessyrouter.com/download
- Docs — https://lessyrouter.com/docs
- Guides — https://lessyrouter.com/guides
- Models & routes — https://lessyrouter.com/models
- Pricing — https://lessyrouter.com/pricing
- Help & FAQ — https://lessyrouter.com/help
- Blog — https://lessyrouter.com/blog
- Robots / sitemap — https://lessyrouter.com/sitemap.xml

## 中文简介

**Lessy Router 是一款本地 AI 网关桌面客户端**：一次登录，就能把 Claude Code、Codex、Claude Desktop、
Cursor、Gemini CLI 等 15 个 AI 客户端接到同一个本地网关（`127.0.0.1:17890`）。按稳定性自动选路
（Economy / Stable / Ultra），同一个美元余额按量计费，无需订阅或按座位付费；所有配置改动都会先做
快照，可一键回滚。

- 官网 — https://lessyrouter.com/zh-CN
- 下载 — https://lessyrouter.com/zh-CN/download
- 客户端指南 — https://lessyrouter.com/zh-CN/guides
- 价格 — https://lessyrouter.com/zh-CN/pricing

---

<sub>This repository is the public overview and documentation entry point for Lessy Router.
Product downloads, setup guides and pricing live at <a href="https://lessyrouter.com">lessyrouter.com</a>.</sub>
