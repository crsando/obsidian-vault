---
title: mbp12 Claude Code 与 Magpie 部署分析
 date: 2026-12-10
tags:
  - homelab
  - claude-code
  - magpie
---

# mbp12 Claude Code 与 Magpie 部署分析

配套阅读 [[Claudeasy 学习笔记（2026-12-10）]]。

## 结论

`mbp12` 已通过现有 SSH 别名只读核实为 Ubuntu 26.04.1 LTS、Linux x86_64、glibc 2.43，4 逻辑核、约 7.2 GiB RAM，根卷可用约 37 GiB，当前 SSH 用户 `Linger=yes`。当前 PATH 和已检查安装路径未见 `claude`、`magpie`，TCP `3425`、`3430` 检查未发现监听。安装应走 Linux x86_64，Magpie 适合先用 CLI 跑通，再验证用户级 systemd 服务。此次仅研究与只读检查。

如果本机要编写本机仓库，Claude Code 跑在本机，mbp12 上的 Magpie 负责模型请求。需要处理 mbp12 上的仓库时，在本机通过 SSH 登录后启动 mbp12 的 Claude Code。仅为了本机共享模型，mbp12 上无需安装 Claude Code。优先用已授权的 Anthropic Console API key 作为 Magpie 上游。 [Magpie 项目](https://github.com/yetone/magpie) · [Claude Code 安装](https://code.claude.com/docs/en/setup) · [Claude Code 网关连接](https://code.claude.com/docs/en/llm-gateway-connect)
