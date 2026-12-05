# Hermes Telegram UX

**在 Telegram 里等 Hermes 干活时，看得到它正在做什么。**

[English](README.md) · 中文

[![CI](https://github.com/pler1y/hermes-telegram-ux/actions/workflows/catalog-safe.yml/badge.svg)](https://github.com/pler1y/hermes-telegram-ux/actions/workflows/catalog-safe.yml)
[![Release](https://img.shields.io/github/v/release/pler1y/hermes-telegram-ux)](https://github.com/pler1y/hermes-telegram-ux/releases/latest)
[![Hermes](https://img.shields.io/badge/Hermes-%E2%89%A50.21.0-blue)](#安装)
[![MIT License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[Hermes Agent](https://github.com/NousResearch/hermes-agent) 的插件。Hermes 处理你的请求时，聊天里会有一条状态消息显示当前进行到哪一步；答案发出后，这条消息自动消失。装好、启用，然后照常聊天就行。

## 使用效果

同一条消息随着进度更新：

```text
🤔 思考中…
🔎 搜索官方发布信息…
📊 找到 8 条结果，继续核对…
🕒 核对不同来源中的发布日期…
✍️ 整理回答…
```

之后 Hermes 照常发出回答，状态消息随即删除。

- **只显示真实进展**：每一步都来自实际的工具调用或结果，比如搜索、读文件、出错，不会按时间编造步骤。
- **长任务也说得清**：工具本身表达不了的阶段，比如“正在比较来源”，Hermes 可以主动汇报。
- **简单问题不打扰**：简短回答不会多出一堆状态。
- **中文或英文**：根据你发的消息自动选择。
- **不留痕迹**：始终只有一条消息，编辑有节流，回合结束就删除。

## 安装

需要 **Hermes 0.21.0 或更新版本**，并且 Telegram 已经能正常使用。

```bash
hermes plugins install https://github.com/pler1y/hermes-telegram-ux.git --ref de19ddc1772e8b605d1ee97d18d0101d68dc6455 --no-enable
hermes plugins enable hermes-telegram-ux-catalog
```

重启 Gateway，发一个任务试试。

- `--ref` 只接受完整的提交编号，上面这个就是 **v2.1.0**。想自己核对，或者改用 Release 里的 ZIP，见[发布完整性说明](docs/RELEASE.md)。
- 从 v1.x 升级的，先看[迁移说明](docs/MIGRATION-v2.md)。不要在同一个 Gateway 里同时启用 v1.x 和 v2。

## 配置

默认不用设置。想调整的话，写在 `plugins.entries.hermes-telegram-ux-catalog.settings` 下，然后重启：

```yaml
language: auto        # auto、zh 或 en
update_interval: 1.5  # 两次编辑之间至少间隔几秒（1–30）
status_ttl: 600       # 多少秒没有新进展就隐藏状态（30–3600）
cleanup_delay: 1.0    # 回合结束后等几秒再清理（0–5）
```

`status_ttl` 只隐藏状态消息，不会中止 Hermes 的任务。

## 它不做什么

- 不改动 Hermes：回答、附件、审批、`/stop`、会话都照旧由 Hermes 处理。
- 只用公开的插件接口：不修改 Hermes 核心代码，也不读取隐藏的思考过程。
- 分不清任务属于哪个聊天时，宁可不显示，也不乱猜。
- 清理尽力而为：极少数情况下（比如 Hermes 异常退出），状态消息可能要等 `status_ttl` 到时才消失。

不需要时，在 Hermes 里禁用插件即可。

## 更多

[更新记录](CHANGELOG.md) · [从 v1.x 迁移](docs/MIGRATION-v2.md) · [发布完整性](docs/RELEASE.md) · [测试方法](docs/TESTING.md) · [使用的公开接口](docs/PUBLIC-API.md) · [插件 ID 为什么以 `-catalog` 结尾](docs/PLUGIN-ID.md)

v1.8.3 及更早版本已停止维护，代码保留在 [legacy/full-1.8.3](https://github.com/pler1y/hermes-telegram-ux/tree/legacy/full-1.8.3) 分支。

MIT 许可。
