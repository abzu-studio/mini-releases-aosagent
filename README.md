<div align="center">

# roster

**Which AI agents the system knows, which one is yours, and how to open it.**<br>
The agent registry of [Agent OS](https://github.com/abzu-studio/agent-os), on its own.

[![Release](https://img.shields.io/github/v/release/abzu-studio/mini-releases-roster?label=release&color=3341c9&style=flat-square)](https://github.com/abzu-studio/mini-releases-roster/releases/latest)
[![Signed](https://img.shields.io/badge/builds-signed-3341c9?style=flat-square)](https://github.com/abzu-studio/agent-os/blob/main/docs/supply-chain.md#tool-releases)
[![Rust](https://img.shields.io/badge/rust-LTO-0c1117?style=flat-square)](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/roster)
[![License: MIT](https://img.shields.io/badge/license-MIT-0c1117?style=flat-square)](LICENSE)

[Install](#install) · [Releases](https://github.com/abzu-studio/mini-releases-roster/releases) · [Agent OS](https://github.com/abzu-studio/agent-os) · [Issues](https://github.com/abzu-studio/agent-os/issues)

</div>

The agent registry. Agent OS is built around an AI agent, but not one in
particular: Claude Code, Codex, Gemini CLI or any other. Everything
agent-aware asks this library which agents exist and which one is yours,
instead of naming one.

- **Known agents** are listed in [`dotfiles/agents.txt`](https://github.com/abzu-studio/agent-os/blob/main/dotfiles/agents.txt):
  id, label, process names, how each takes a first prompt, and a
  desktop app if it has one. Add or change one in `~/.config/agent-os/agents.txt`
  (same format; the same id replaces the repo's line). A tool installed on
  its own, without Agent OS, uses the list it was built with.
- **Yours** is the id in `~/.config/agent-os/agent`; unset, the first one
  installed, in the list's order.
- **Which process is an agent:** `roster::of(exe, arg1)` matches the
  executable's name (a truncated 15-byte `comm` by prefix), or for a CLI run
  by node, bun, deno or python, its script's name.

## The command

| | |
|---|---|
| `roster open` | Open your agent: its desktop app, else a terminal (Super+A, the bar) |
| `roster ask [--dir DIR] PROMPT` | A terminal with your agent and a first prompt (the palette, Super+Print); an agent that takes none opens with the prompt on the clipboard |
| `roster list` | Known agents: id, label, installed, yours |
| `roster use ID` | Make ID yours (Dial > Agent does the same) |

## Agents as modules

Each agent's own module installs it and its hooks, so its sessions show as
live cards ([glance](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/glance)): `claude` (Claude Code and the Claude app,
plus voice control; the default with no host), `codex`, `gemini`. Any other
agent in the list works with Super+A, the bar, the palette and the task
manager once it is installed.

## Cost

The list is read once per process (two small files), with no dependencies.
The command runs only to open or ask, and exits.

## Install

In [Agent OS](https://github.com/abzu-studio/agent-os) it is already there. On its own, on any x86-64 Linux with
a Wayland desktop: download the latest release, check its signature against
the Agent OS release key, and put it on your `PATH`.

```sh
u=https://github.com/abzu-studio/mini-releases-roster/releases/latest/download
curl -fLO $u/roster-x86_64.tar.gz -fLO $u/SHA256SUMS -fLO $u/SHA256SUMS.sig
curl -fLo release-signers https://raw.githubusercontent.com/abzu-studio/agent-os/main/.github/release-signers
ssh-keygen -Y verify -f release-signers -I release@agent-os -n file -s SHA256SUMS.sig < SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
tar xf roster-x86_64.tar.gz && install -Dm755 -t ~/.local/bin roster/roster
```

## Source

This repository is a read-only mirror of
[`tools/crates/roster`](https://github.com/abzu-studio/agent-os/tree/main/tools/crates/roster), updated on every change
to it. Issues, ideas and pull requests go to [Agent OS](https://github.com/abzu-studio/agent-os).
