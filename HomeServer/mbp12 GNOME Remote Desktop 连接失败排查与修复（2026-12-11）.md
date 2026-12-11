---
title: mbp12 GNOME Remote Desktop 连接失败排查与修复
date: 2026-12-11
tags:
  - homelab
  - mbp12
  - rdp
  - ubuntu
  - gnome
---

# mbp12 GNOME Remote Desktop 连接失败排查与修复

相关笔记：[[Homelab]] · [[mbp12 Claude Code 与 Magpie 部署分析（2026-12-10）]]

> [!success] 结论与最终方案
> 从 `greymatter` 使用 **Windows App** 通过 RDP 连接 `mbp12`（Ubuntu 26.04.1 LTS，GNOME Remote Login）失败，原因是 GNOME Remote Desktop 的系统级 Remote Login 依赖两段式 **Server Redirection / Handover**，而 Microsoft 客户端默认未开启 **RDSTLS**，导致重定向后的 NLA/NTLM 认证失败（`SEC_E_MESSAGE_ALTERED` / `SEC_E_NO_CREDENTIALS`）。
>
> **已验证修复方案**：将连接导出为 `.rdp` 文件，添加 `use redirection server name:i:1` 后重新导入 Windows App 即可正常连接。

---

## 环境信息

| 项目 | 详情 |
| --- | --- |
| 服务端主机 | `mbp12`（MacBookPro12,1，`192.168.5.13` 有线 / `192.168.5.113` Wi-Fi） |
| 操作系统 | Ubuntu 26.04.1 LTS（Kernel `7.0.0-44-generic`） |
| RDP 服务模式 | GNOME Remote Login（系统级 `gnome-remote-desktop.service`，监听 `*:3389`） |
| 核心软件包 | `gnome-remote-desktop 50.2-0ubuntu0.1`、`gdm3 50.3-0ubuntu0.2`、`libfreerdp3-3 3.33.1+dfsg-0ubuntu0.26.04.1` |
| 客户端 | `greymatter` 上的 Microsoft **Windows App** |
| 防火墙 | `ufw` 为 `inactive`，`nftables` 未拦截 3389 |

---

## 故障现象与关键日志

在 `mbp12` 通过 `sudo journalctl` 排查，发现网络连通性、端口监听、TLS 证书与第一阶段认证均正常，但每次连接都会在 **Server Redirection 后的 handover 阶段** 稳定失败：

1. **第一阶段认证通过，服务端下发重定向**：
   `gnome-remote-desktop-daemon --system`（监听 3389）校验初始凭据成功，触发 GDM 拉起无头登录会话（`gdm-greeter-2`）及 `gnome-remote-desktop-daemon --handover`，随后下发 RDP Server Redirection PDU 并主动断开初始连接：
   ```text
   gnome-remote-desktop-daemon[1228]: [RDP] Sending server redirection
   gnome-remote-desktop-daemon[1228]: [ERROR][com.freerdp.core.peer] - [rdp_set_error_info]: ERRINFO_LOGOFF_BY_USER [0x0001000C]
   ```

2. **约 86ms 后自动重连到 `--handover`，NTLM MIC 校验失败**：
   客户端携带 routing token 重连，系统进程将连接移交给 `--handover`，但 NLA/CredSSP 认证报 MIC 校验失败：
   ```text
   gnome-remote-desktop-daemon[8015]: [ERROR][com.winpr.sspi.NTLM] - [ntlm_read_AuthenticateMessage]: Message Integrity Check (MIC) verification failed!
   gnome-remote-desktop-daemon[8015]: [WARN][com.winpr.sspi] - [winpr_AcceptSecurityContext]: AcceptSecurityContext status SEC_E_MESSAGE_ALTERED [0x8009030f]
   gnome-remote-desktop-daemon[8015]: [ERROR][com.freerdp.core.transport] - [transport_accept_nla]: client authentication failure
   ```

3. **弹窗重输凭据后，临时 SAM 数据库查无此人**：
   数秒后客户端再次携带同一 routing token 重试（用户重新输入常规用户名密码），而 `--handover` 的临时 SAM 数据库只认刚才生成的一次性随机凭据，导致直接拒绝：
   ```text
   gnome-remote-desktop-daemon[8015]: [ERROR][com.winpr.sspi.NTLM] - [ntlm_fetch_ntlm_v2_hash]: Error: Could not find user in SAM database
   gnome-remote-desktop-daemon[8015]: [WARN][com.winpr.sspi] - [winpr_AcceptSecurityContext]: AcceptSecurityContext status SEC_E_NO_CREDENTIALS [0x8009030e]
   ```

```mermaid
sequenceDiagram
    participant C as Windows App (greymatter)
    participant S as grd --system (:3389)
    participant H as grd --handover (gdm-greeter)

    C->>S: 1. 初始连接 + Remote Login 凭据
    S->>H: 2. 拉起 headless GDM 会话并生成一次性凭据
    S-->>C: 3. Server Redirection PDU (routing token + 一次性凭据)
    S-xC: 4. 断开初始连接 (ERRINFO_LOGOFF_BY_USER)
    C->>S: 5. 携带 routing token 自动重连
    S->>H: 6. 移交 TCP Socket (Handover)
    Note over C,H: 未启用 RDSTLS 时走 NLA/NTLM -> MIC 校验失败 (SEC_E_MESSAGE_ALTERED)<br/>启用 use redirection server name:i:1 后走 RDSTLS -> 握手成功
```

---

## 根因分析

GNOME Remote Desktop 的 **Remote Login** 使用两段式架构（`--system` 负责入口与路由，`--handover` 负责实际 GDM/桌面会话）。在 Server Redirection 阶段，服务端下发路由令牌与一次性凭据，要求客户端在重定向连接时启用 **RDSTLS**。

Microsoft 客户端（Windows App / `mstsc`）在默认配置下不会自动为重定向启用 RDSTLS，转而回退走 NLA/NTLM，最终触发 `SEC_E_MESSAGE_ALTERED` 和 `SEC_E_NO_CREDENTIALS`。`/usr/libexec/gnome-remote-desktop-daemon` 二进制中本身就内置了对应的官方提示：

> `This Remote Desktop connection is insecure. To secure this connection, enable RDSTLS Security in your client by saving the connection settings in your client as an RDP file and set use redirection server name:i:1`

---

## 修复步骤（已验证有效）

1. 在 `greymatter` 的 **Windows App** 中，将 `mbp12` 的连接配置**导出为 `.rdp` 文件**。
2. 使用文本编辑器打开该 `.rdp` 文件，新增（或将值改为 `1`）：
   ```ini
   use redirection server name:i:1
   ```
3. 删除 Windows App 中原来的旧连接条目，**重新导入修改后的 `.rdp` 文件**，再次连接即可正常进入登录/桌面界面。

> [!tip] 备选方案
> - 使用原生支持 GNOME Remote Login 重定向的客户端（如 **Thincast Client** 或 FreeRDP 系列客户端）。
> - 若不需要从锁屏/登录界面远程拉起会话，可改用用户级 **Desktop Sharing（桌面共享）**，该模式不经过 Server Redirection / Handover。

---

## 运维与延伸注意点

- **连接地址与 TLS 证书 SAN**：`mbp12` 的 Remote Login 证书（`/var/lib/gnome-remote-desktop/.local/share/gnome-remote-desktop/remote-login.crt`）SAN 仅包含 `DNS:mbp12`、`DNS:mbp12.local` 与有线 IP `192.168.5.13`，不包含 Wi-Fi IP `192.168.5.113`，连接地址应固定填 `192.168.5.13` 或 `mbp12.local`。
- **sing-box 路由边界**：`mbp12` 运行着 `sing-box`（`sbtun0`），其策略路由 `table 2022` 仅排除 `192.168.5.0/24` 局域网段。如果未来需要从其他私网/VPN 网段（如 Tailscale）直连 `mbp12:3389`，需确认对应网段也在直连排除规则内，否则回包会被 `sbtun0` 劫持。
- **常用服务端排障命令**：
  ```bash
  # 查看系统级 Remote Login 状态与证书指纹
  sudo grdctl --system status

  # 实时查看系统级与 handover 进程日志
  sudo journalctl -f | grep -iE "gnome-remote-desktop|gdm"

  # 清理异常残留的 handover / gdm-greeter 会话并重启服务
  sudo systemctl restart gnome-remote-desktop.service
  ```
