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

| 想做什么 | 放在哪 | 本机怎么接 |
| --- | --- | --- |
| 让本机 Claude Code 改本机仓库，统一通过 mbp12 调模型 | Mac 装 Claude Code，mbp12 装 Magpie CLI | 初次用 SSH 回环转发直连网关。需要图形选模时，Mac 再装 Magpie，添加 Remote Magpie provider |
| 本机操作 mbp12 的仓库和终端 | mbp12 装 Claude Code，按需连接同机 Magpie | `ssh mbp12` 后进入项目目录运行 `claude`，工具和会话都在 mbp12 |
| 用 Claude 网页或手机操作 mbp12 的仓库 | mbp12 装 Claude Code 并运行官方 Remote Control | 使用符合条件的 claude.ai 登录和官方直连。该功能要求直接连接 Anthropic，API key 或自定义网关地址不适用 |

Magpie 还有 Claude 订阅桥接，源码会在服务端启动 `claude` 子进程，并桥接部分工具调用。它与远程操作一个完整 Claude Code 会话是两套机制。Anthropic 对第三方应用接入个人 claude.ai 登录和路由订阅请求有限制，家庭自用也应以实际协议和所用服务的授权边界为准。只有个人订阅时，可在 mbp12 上用官方 Claude Code 登录，Mac 用 SSH 或符合条件时用官方 Remote Control。部署共享 API 网关时，可用独立 Console workspace/key 预算和计费。 [订阅桥接源码](https://github.com/yetone/magpie/blob/v0.1.6074/docs/subsystems/claude-subscription-bridge.md) · [凭据条款](https://code.claude.com/docs/en/legal-and-compliance#authentication-and-credential-use) · [官方 Remote Control](https://code.claude.com/docs/en/remote-control#requirements)

## 实测与待验收

| 检查 | 2026-12-10 结果 |
| --- | --- |
| 系统和会话 | `hostname` 为 `mbp12`，Git 2.53.0，用户级 systemd bus 可用，`Linger=yes`。本机是 macOS arm64 |
| SSH 与 TCP 转发 | 现有已信任 SSH 别名可免交互连接。`ssh -W` 转至远端 `127.0.0.1:22` 收到远端 OpenSSH banner，验证到远端回环的转发能力 |
| mbp12 出站 | 无凭据访问 Anthropic `/v1/models` 返回 `401`。GitHub release 入口和 `claude.ai/install.sh` 初始响应为 `302`，各跳转目标与资产下载仍需在正式安装时验证 |
| 模型与运维 | 账号及 Console 计费权限、provider 配置、模型流式响应、工具权限和重启恢复均待验证。任何一个 HTTP 响应都不足以确认推理可用 |

## 部署步骤

### 1. 在 mbp12 准备 CLI

- 固定已核对版本 `v0.1.6074`。从正式发布选择 `magpie-cli-linux-amd64` 和 `SHA256SUMS`，核对签名或构建证明及文件哈希后，用 `install -Dm755 magpie-cli-linux-amd64 "$HOME/.local/bin/magpie"` 安装到当前普通用户。已核对该版本 CLI 是静态 x86-64 ELF，桌面版的 GTK/WebKitGTK 依赖可省去。若装更新版本，按新发布资产重新核验。 [正式发布与校验文件](https://github.com/yetone/magpie-releases/releases/tag/v0.1.6074) · [项目安装和验证说明](https://github.com/yetone/magpie/blob/v0.1.6074/README.md#L50-L58)
- 实际在哪台机器运行 `claude`，就在哪台安装它。Linux 可使用 Anthropic 官方原生安装器，macOS 可用官方原生安装器或 `brew install --cask claude-code`。原生安装不需要 Node.js。安装后分别用 `claude --version`、`claude doctor` 检查，SSH 环境找不到命令时确认 `~/.local/bin` 是否在 PATH。 [Claude Code 官方安装](https://code.claude.com/docs/en/setup)

### 2. 在 mbp12 起回环服务

```bash
"$HOME/.local/bin/magpie" --version
MAGPIE_ADDR=127.0.0.1:3425 "$HOME/.local/bin/magpie" daemon install --web --addr 127.0.0.1:3430
"$HOME/.local/bin/magpie" daemon status
"$HOME/.local/bin/magpie" healthcheck --addr 127.0.0.1:3425
ss -ltn '( sport = :3425 or sport = :3430 )'
```

`3425` 是推理网关，`3430` 是管理页。安装会创建并启用用户级 `magpie.service`，并立即启动。确认两端口均只监听 `127.0.0.1`，共享开关保持关闭。通过 `journalctl --user -u magpie.service -n 50 --no-pager` 排障。用户级服务环境独立于交互 shell，如出站依赖代理，单独从服务上下文验证，避免在单元文件写入明文密钥。 [systemd 实现](https://github.com/yetone/magpie/blob/v0.1.6074/internal/daemon/systemd.go) · [服务配置与 CLI](https://github.com/yetone/magpie/blob/v0.1.6074/internal/cli/daemon_cli.go)

### 3. 从 Mac 接入

```bash
ssh -NT -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:13430:127.0.0.1:3430 \
  -L 127.0.0.1:13425:127.0.0.1:3425 \
  mbp12
```

- 在 mbp12 的可信终端运行 `~/.local/bin/magpie daemon web`，取输出链接中 `k=` 的管理 Web key。Mac 浏览器打开 `http://127.0.0.1:13430/` 后通过登录表单输入 key。到 **Providers → ＋** 配置获授权的 Anthropic Console API key。保存后可结束管理端口转发，仅保留推理端口。Web key、网关 key、上游 key 分别服务于三个不同入口，应存入各自的密钥存储，避开笔记、工单截图、命令历史和 Git。纯 API-key 路线可关闭 Magpie 的 **Subscription accounts** 自动发现。 [Headless 管理](https://usemagpie.ai/docs/docker) · [管理页代码](https://github.com/yetone/magpie/blob/v0.1.6074/internal/gui/web.go) · [项目 README](https://github.com/yetone/magpie/blob/v0.1.6074/README.md)
- 本机 Claude Code 首次接线用一次性进程环境，避免影响日常的直连会话。`magpie` 是这个版本网关的回环占位值。若从本机 SSH 到 mbp12 后直接开 Claude Code，可把同一命令的端口换成 `3425`。用 `/status` 核对 Base URL 与凭据来源，避免仅设置 Base URL 时把已经登录的个人订阅凭据发给网关。配置沿用项目现有代理时，也要看本机回环是否被 HTTP 代理接管。 [Claude Code 网关连接](https://code.claude.com/docs/en/llm-gateway-connect) · [Magpie 回环默认值](https://github.com/yetone/magpie/blob/v0.1.6074/internal/gateway/gateway.go#L49-L55)

  ```bash
  env -u ANTHROPIC_API_KEY \
    ANTHROPIC_BASE_URL=http://127.0.0.1:13425 \
    ANTHROPIC_AUTH_TOKEN=magpie \
    claude
  ```

- 想在 Mac 的 Magpie 里选远端模型时，可在服务器管理页 **Gateway → Gateway keys** 建一个限权的命名网关 key，再在本机 Magpie **Providers → Add provider → Remote Magpie** 添加 `http://127.0.0.1:13425` 和该 key，ID 可设 `mbp12`。本机 Magpie 的 **Agents → Claude Code** 会把 Claude Code 连到本机网关，再由本机 Magpie 路由给 mbp12。操作前确认 `~/.claude/settings.json` 当前配置，避免覆盖既有接线。Mac GUI 选 `magpie-darwin-arm64.dmg`。 [Remote Magpie 文档](https://usemagpie.ai/docs/zh/remote) · [Claude Code 选模](https://usemagpie.ai/docs/zh/claude-code-models) · [写入设置源码](https://github.com/yetone/magpie/blob/v0.1.6074/internal/agent/claude.go#L2343-L2352)

## 风险与验收次序

1. **回环信任。** `13425 → 3425` 的普通 SSH 转发会在 mbp12 建立回环连接，Magpie 可将其当作本机流量并放行无 key 请求。命名 key 可用于用量归因，但这条隧道的边界仍是 SSH 和两端本机权限。适合自己掌控的两台单用户机器。需要多人使用时改用受控私网的鉴权入口、私有 HTTPS、每客户端独立限权 key，并验收无 key 和越权请求确实失败。管理页继续留在回环。使用 HTTP 反代时按 Magpie 文档保留来源信息，避免远端被误识别为本机。 [本机判定源码](https://github.com/yetone/magpie/blob/v0.1.6074/internal/gateway/lan.go#L1099-L1127) · [共享与反代参考](https://github.com/yetone/magpie/blob/v0.1.6074/docs/reference.md#L978-L1052)
2. **先查服务，再查目录，再试推理。** 在 mbp12 跑 `magpie healthcheck`。Mac 通过隧道运行 `curl -fsS http://127.0.0.1:13425/v1/models`，从 `data[].id` 取模型 ID。健康检查和目录成功后，用下方请求验证一次真正推理。 [网关 API 路由](https://github.com/yetone/magpie/blob/v0.1.6074/internal/gateway/gateway.go#L1396-L1410) · [官方验证流程](https://code.claude.com/docs/en/llm-gateway-connect#verify-the-connection)

   ```bash
   curl --fail-with-body -sS http://127.0.0.1:13425/v1/messages \
     -H 'content-type: application/json' \
     -H 'anthropic-version: 2023-06-01' \
     --data '{"model":"替换为实际模型ID","max_tokens":64,"messages":[{"role":"user","content":"Reply only OK."}]}'
   ```

3. **最后试真实 Claude Code 会话。** 从无敏感内容的测试仓库启动，核对 `/status`，用一次简短会话测试流式响应和只读工具调用，再到 mbp12 的 **Usage** 对照 provider、模型和计费。可按需要补测 `count_tokens`、长会话和中断恢复。`401` 查凭据类型和上游或网关究竟哪层返回，`403` 查共享、权限、组织或地区，`404` 查根地址和模型 ID，`429` 查 workspace 限流或余额，长请求中断查代理和 SSE。不能只按状态码给账号定性。 [网关协议](https://code.claude.com/docs/en/llm-gateway-protocol) · [排障](https://code.claude.com/docs/en/llm-gateway-connect#troubleshoot-gateway-errors)
4. **持久化与回滚。** 确认重启后用户服务、回环监听、隧道和 provider 恢复。mbp12 上 `~/.config/magpie/` 或 `$XDG_CONFIG_HOME` 对应目录含 provider、网关密钥及设置，需限制备份和日志访问。Claude Code 项目设置、会话、工具权限留在运行它的机器。回滚时结束隧道和临时环境，若曾让 Agents 写全局设置则恢复原接线，服务可用 `magpie daemon stop` 停止，停用开机启动需另行 `systemctl --user disable magpie.service`。 [Magpie 数据文件](https://github.com/yetone/magpie/blob/v0.1.6074/docs/reference.md#L5135-L5182) · [Claude Code 设置范围](https://code.claude.com/docs/en/settings#settings-files-and-who-they-affect)
