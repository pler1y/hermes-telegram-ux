# Hermes Telegram UX

**See what Hermes is doing while you wait in Telegram.**

English · [中文](README.zh-CN.md)

[![CI](https://github.com/pler1y/hermes-telegram-ux/actions/workflows/catalog-safe.yml/badge.svg)](https://github.com/pler1y/hermes-telegram-ux/actions/workflows/catalog-safe.yml)
[![Release](https://img.shields.io/github/v/release/pler1y/hermes-telegram-ux)](https://github.com/pler1y/hermes-telegram-ux/releases/latest)
[![Hermes](https://img.shields.io/badge/Hermes-%E2%89%A50.21.0-blue)](#install)
[![MIT License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

A plugin for [Hermes Agent](https://github.com/NousResearch/hermes-agent). While Hermes works on your request, one status message in the chat shows the current step. When the answer arrives, the status message disappears. Install it, enable it, and chat as usual.

## What you see

The same message is edited as the work moves on:

```text
🤔 Thinking…
🔎 Searching for official release information…
📊 Found 8 search results; reviewing the sources…
🕒 Comparing release dates across sources…
✍️ Preparing the final answer…
```

Then Hermes sends its normal answer and the status message is removed.

- **Real steps only.** Each line comes from an actual tool call or result, such as a search, a file read or a failure. Nothing is made up on a timer.
- **Clear stages for longer tasks.** Hermes can report steps that tools alone can't show, like "comparing sources".
- **Quiet for simple questions.** Short answers don't produce extra status updates.
- **Chinese or English**, chosen automatically from your message.
- **Nothing left behind.** One message, rate-limited edits, removed when the turn ends.

## Install

You need **Hermes 0.21.0 or newer** with Telegram already working.

```bash
hermes plugins install https://github.com/pler1y/hermes-telegram-ux.git --ref de19ddc1772e8b605d1ee97d18d0101d68dc6455 --no-enable
hermes plugins enable hermes-telegram-ux-catalog
```

Restart your Gateway and send any task.

- `--ref` must be a full commit ID. The one above is **v2.1.0**. To check it yourself, or to use the ZIP from the Release, see [Release integrity](docs/RELEASE.md).
- Upgrading from v1.x? Follow the [migration guide](docs/MIGRATION-v2.md) first. Don't run v1.x and v2 in the same Gateway.

## Configuration

No setup is needed. To change the defaults, add these under `plugins.entries.hermes-telegram-ux-catalog.settings`, then restart:

```yaml
language: auto        # auto, zh or en
update_interval: 1.5  # minimum seconds between edits (1–30)
status_ttl: 600       # hide the status after this many idle seconds (30–3600)
cleanup_delay: 1.0    # seconds to wait before cleanup when a turn ends (0–5)
```

`status_ttl` only hides the status message. It never stops the Hermes task.

## What it doesn't do

- It doesn't change Hermes. Answers, attachments, approvals, `/stop` and sessions are all handled by Hermes as before.
- It only uses the public plugin API. No patches to Hermes core, and no access to hidden reasoning.
- If it can't tell which chat a task belongs to, it shows nothing instead of guessing.
- Cleanup is best effort. In rare cases, such as Hermes stopping abnormally, a status message may stay until `status_ttl` runs out.

To turn it off, disable the plugin in Hermes.

## More

[Changelog](CHANGELOG.md) · [Migration from v1.x](docs/MIGRATION-v2.md) · [Release integrity](docs/RELEASE.md) · [Testing](docs/TESTING.md) · [Public API usage](docs/PUBLIC-API.md) · [Why the plugin ID ends in `-catalog`](docs/PLUGIN-ID.md)

v1.8.3 and earlier are no longer maintained. Their code is kept on the [legacy/full-1.8.3](https://github.com/pler1y/hermes-telegram-ux/tree/legacy/full-1.8.3) branch.

MIT License.
