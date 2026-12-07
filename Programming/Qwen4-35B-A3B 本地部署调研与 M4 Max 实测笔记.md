---
title: Qwen4-35B-A3B 本地部署调研与 M4 Max 实测笔记
date: 2026-12-06
tags:
  - llm
  - qwen4
  - apple-silicon
  - omlx
  - local-deployment
aliases:
  - Qwen4-35B-A3B 本地部署
  - Qwen4 M4 Max 实测
---

# Qwen4-35B-A3B 本地部署调研与 M4 Max 实测笔记

> [!summary] 核心结论（2026-12-07 更新：已实测并切换主力至 `Splash 1.7.7`）
> 在 **Apple M4 Max（40 核 GPU / 546 GB/s 带宽）+ 48 GB 统一内存 + 雷电 3 外置 SSD** 上：
> - **极限速度之王（当前主力）**：**`Splash 1.7.7` + `mlx-community/Qwen4-35B-A3B-4bit` + `RadixArk/Qwen4-35B-A3B-Dflash2`** —— 实测代码/推理生成均达 **201+ tok/s**（3.5–3.7 tok/cycle），6K/24.8K 冷预填充 **1,812 / 1,697 tok/s**（快 `oMLX` **2.1×**），24.8K 缓存命中首字延迟仅 **58 ms**，原生开满 **1M（1024K）上下文**。
> - **多模型后台备选**：**`oMLX 0.8.5` + `oQ4e-mtp`** —— 代码生成 **136.7–151.0 tok/s**、Thinking 推理 **132–146.5 tok/s**、常驻内存仅 **21.38 GB**，适合多模型热切换与 Web 后台管理。

---

## 一、本机硬件基线

- **芯片**：Apple M4 Max（16 核 CPU：12P + 4E，40 核 GPU，546 GB/s 统一内存带宽）
- **统一内存**：48 GB（`iogpu.wired_limit_mb` 默认未设置，Apple Metal 默认上限 ~37.4 GB）
- **系统**：macOS 27.2.1 (Build 26B131)
- **存储**：内置 NVMe SSD（可用 181 GiB）

---

## 二、Qwen4-35B-A3B 架构特点

1. **稀疏 MoE 主干（35B 总参 / ~3B 激活）**：每 token 仅激活约 3B 参数，解码受内存带宽而非算力限制，极度契合 M4 Max 的 546 GB/s 带宽。
2. **混合注意力（Gated DeltaNet + QSA）**：40 层按 3:1 交替线性注意力与稀疏注意力，原生支持 **1M 上下文**，且实测 KV Cache 仅占 **22.73 KB/tok**。
3. **20.5B N-gram 嵌入表（Engram / PLE）**：盘面总参约 56.8B，但支持 **SSD `mmap` 懒加载**，4-bit 常驻内存仅 **~21.4 GB**。
4. **内置 2B MTP 投机解码头 + 原生多模态**：开启 Lightning MTP 后实测接受率 **84%+**（每步产出 2.2–2.3 tokens），大幅推高生成吞吐。

---

## 三、主流部署方案对比（M4 Max 48GB）

| 方案 | 格式 / 引擎 | M4 Max 4-bit 实测速度 | 投机加速 | Engram 卸载 | 核心特点 | 推荐度 |
| :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| **Splash 1.7.7** | 定制 C++ / Metal (`4bit + DFlash2`) | **实测 201–202 tok/s**<br>**Prefill 1,697–1,812 tok/s** | **DFlash2** *(3.5–3.7 tok/cycle)* | 原生 SSD 流式 + 热行缓存 | **本机实测速度断层第一**；满血 1M 上下文；INT8 KV + 持久化 SSD 缓存；支持 `--served-model-name` 无缝替代 | ⭐⭐⭐⭐⭐ **当前主力** |
| **oMLX 0.8.5** | Apple MLX (`oQ4e-mtp`) | **实测 132–151 tok/s**<br>**Prefill 809–1,358 tok/s** | Lightning MTP *(2.2–2.3 tok/cycle)* | 原生 `mmap` | 多模型热切换、Web 控制台与用量统计完善；双层 RAM+SSD 分页 KV Cache | ⭐⭐⭐⭐☆ **多模型备选** |
| **llama.cpp** | Metal + GGUF (`UD-Q4_K_XL` / `UD-Q6_K_XL`) | ~70–100+ tok/s *(开 MTP)* | 原生支持 | 原生支持 | 生态最全、支持多模态 `--mmproj` 与 6-bit 高精度档位 | ⭐⭐⭐⭐☆ |
| **Ollama** | 内置封装 (`qwen4:35b-a3b`) | ~40–65 tok/s | 视版本 | 自动 | 上手最省心（需 `>= 0.40.21`），极限速度与缓存不及 oMLX | ⭐⭐⭐☆☆ |
| **vLLM** | CUDA 服务器引擎 | — | 支持 | 支持 | 面向多卡 NVIDIA 服务器，不适合单机 Mac | ❌ |

---

## 四、本机 oMLX 实操部署与踩坑记录

### 1. 安装与下载
- **引擎**：`oMLX 0.8.5`（Homebrew 后台服务 `sh.brew.omlx`，监听 `http://127.0.0.1:8002`）
- **模型**：`mlx-community/Qwen4-35B-A3B-oQ4e-mtp`（磁盘总占用 **34.44 GB**，7 个 safetensors 分片，服务内 ID：`mlx-community--Qwen4-35B-A3B-oQ4e-mtp`）

```bash
brew tap jundot/omlx https://github.com/jundot/omlx
brew install omlx
/opt/homebrew/opt/omlx/libexec/bin/hf download mlx-community/Qwen4-35B-A3B-oQ4e-mtp
omlx start
```

### 2. 实际踩坑与修复

> [!warning] 部署中遇到的 3 个关键问题及解法
> 1. **旧模型 `is_pinned: true` 导致 507 内存不足**：原有 `Jundot--Qwen3.8-27B-oQ4e-mtp` 在 `~/.omlx/model_settings.json` 中锁死了 16.6 GB 内存，将其改为 `"is_pinned": false` 后恢复正常。
> 2. **必须开启 `trust_remote_code: true`**：Qwen4 包含自定义 `tokenization_qwen4.py` / `processing_qwen4.py`，需在 `~/.omlx/model_settings.json` 中为该模型开启 `"trust_remote_code": true`。
> 3. **缺少 `xgrammar` 依赖**：执行 `/opt/homebrew/opt/omlx/libexec/bin/pip install xgrammar` 安装至 oMLX 独立虚拟环境后重启即可。

### 3. 接入 Alma Provider

已通过 Alma CLI 完成配置（Provider ID：`mxbdfunttdcixre0hps`）并验证端到端对话通过：

```bash
alma provider add oMLX openai \
  --base-url http://127.0.0.1:8002/v1 \
  --api-key omlx \
  --models mlx-community--Qwen4-35B-A3B-oQ4e-mtp

# 端到端验证
alma run -m oMLX:mlx-community--Qwen4-35B-A3B-oQ4e-mtp --tools none --no-stream "你好，请用一句话自我介绍"
```

---

## 五、本机实测性能基准

### 1. 生成速度与 MTP 表现

| 测试场景 | Prompt Tokens | 生成 Tokens | TTFT | **Decode 生成速度** | 备注 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **编程代码生成**（Non-Thinking） | 54 | 512 | **0.26 s** | **151.0 tok/s** | MTP 接受率 **84.0%**（2.32 tok/cycle），总耗时 3.65 s |
| **逻辑推理思考**（Thinking Mode） | 84 | 768 | **0.55 s** | **132.1 tok/s** | MTP 接受率 **84.5%**（2.19 tok/cycle），总耗时 6.37 s |
| **4.8K 上下文生成** | 4,805 | 256 | 5.66 s | **107.0 tok/s** | 首次冷预填充 849.1 tok/s |

### 2. 多梯度 Prefill 速度与首字延迟（TTFT）

| 测试档位 | 实际 Prompt Tokens | 命中缓存 Tokens | **首字延迟 (TTFT)** | **Prefill 速度** | 等效 Prefill 速度 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **短输入** | 36 | 0 | **0.18 s** | 226.3 tok/s | 198.8 tok/s |
| **Cold ~1K** | 1,260 | 0 | **0.93 s** | **1,358.3 tok/s** | 1,352.4 tok/s |
| **Cold ~5K** | 5,072 | 0 | **4.97 s** | **1,022.0 tok/s** | 1,021.2 tok/s |
| **Cold ~10K** | 10,188 | 0 | **11.00 s** | **926.3 tok/s** | 925.9 tok/s |
| **Cold ~20K** | 20,326 | 0 | **23.91 s** | **850.3 tok/s** | 850.0 tok/s |
| **Cold ~40K** | 40,598 | 0 | **48.95 s** | **829.6 tok/s** | 829.4 tok/s |
| **Warm Cache ~10K** | 10,188 | 8,192 | **2.87 s** | 696.4 tok/s *(增量)* | **3,546.3 tok/s** *(TTFT 3.8×)* |
| **Warm Cache ~20K** | 20,326 | 18,432 | **2.76 s** | 688.9 tok/s *(增量)* | **7,376.4 tok/s** *(TTFT 8.7×)* |

> [!tip] 架构优势印证
> 从 **20K 翻倍至 40K** 时，冷 Prefill 速度仅从 `850.3` 微降至 `829.6 tok/s`（衰减仅 2.4%），线性注意力优势极其明显；命中 Prefix Cache 后，20K 对话 TTFT 直接从 **23.91 s 压到 2.76 s（提速 8.7×）**。

---

## 六、系统资源占用与日常工作影响

| 指标 | 模型已加载（待机） | 满速推理中（133.5 tok/s） | 评价 |
| :--- | :---: | :---: | :--- |
| **可用内存比例** (`memory_pressure`) | **39%** | **38%** | 绿色健康（可用余量 ~18 GB） |
| **物理内存** (`PhysMem`) | 40G used / 7.1G unused *(wired 25G)* | 41G used / 6.4G unused *(wired 25G)* | 模型常驻 **21.38 GB**，推理波动 ~0.7 GB |
| **磁盘 Swap** (`vm.swapusage`) | **4.38 MB** *(Swapins: 0)* | **4.38 MB** *(0 增量)* | 零换页、无卡顿 |
| **整机 CPU 占用** | ~10.9% *(89.3% 空闲)* | ~15.3% *(85.9% 空闲)* | 推理跑在 40 核 GPU，不抢占 CPU |

- **日常办公与开发**：基本无感知影响，可与浏览器、IDE、终端、会议软件并行。
- **可选优化**：如需在不常用时自动释放 21.4 GB 内存，可在 `~/.omlx/settings.json` 中设置 `idle_timeout_seconds: 1800`（空闲 30 分钟自动卸载，下次提问 ~12 秒自动重加载）。

---

## 七、`Splash 1.7.7` vs `oMLX 0.8.5` 本机同口径正面对决（2026-12-07 实测）

在同一台 M4 Max 48GB + 雷电 3 外置 SSD 环境下，分别独占 48 GB 内存运行完全相同的 5 项流式基准测试：

| 测试项（完全相同 Prompt & 参数） | **`oMLX 0.8.5`** (`oQ4e-mtp`) | **`Splash 1.7.7`** (`4bit + DFlash2`) | **Splash 领先幅度** |
| :--- | :---: | :---: | :---: |
| **冷加载权重耗时** | 9.88 s | **3.52 s** *(含热身 12s 就绪)* | 加载快 **2.8×** |
| **1. 编程 512 tok（Non-Thinking）** | 136.7 tok/s *(TTFT 0.159s)* | **201.8 tok/s** *(TTFT **0.085s**)* | **+47.6%（1.48×）** |
| **2. 逻辑推理 768 tok（Thinking）** | 146.5 tok/s *(TTFT 0.262s)* | **201.2 tok/s** *(TTFT **0.154s**)* | **+37.3%（1.37×）** |
| **3. 6K 冷预填充（6,186 tok）** | 942.8 tok/s *(TTFT 6.560s)* | **1,812.3 tok/s** *(TTFT **3.413s**)* | **+92.2%（1.92×）** |
| **4. 24.8K 冷预填充（24,787 tok）** | 809.4 tok/s *(TTFT 30.623s)* | **1,697.4 tok/s** *(TTFT **14.603s**)* | **+109.7%（2.10×）** |
| **5. 24.8K Prefix Cache 命中 TTFT** | 0.713 s *(命中 24,576 tok)* | **0.058 s** *(服务端 35.3 ms，命中 24,768)* | **快 12.3×** |
| **有效上下文窗口** | 256K *(全局配置)* | **1024K（满血 1M）** *(INT8 KV)* | 开箱满血 1M |

> [!tip] 最终切换方案
> 已将本机主力推理服务从 `oMLX` 无缝切换至 **`Splash 1.7.7`**（`LaunchAgent: com.ralmia.splash`），保持相同的 **`0.0.0.0:8002`** 与别名 **`mlx-community--Qwen4-35B-A3B-oQ4e-mtp`**，Alma 及所有局域网下游客户端零改动直接享受 **200+ tok/s**。外置盘路径与后台运维细节见 [[M4 Max 本地模型外置硬盘迁移与运维方案（2026-12-07）]]。

### `Splash 1.7.7` 正式服务全梯度性能概览表（2026-12-07 实测）

测试环境：M4 Max 48GB + 雷电 3 外置 SSD + `Splash 1.7.7`（`0.0.0.0:8002`，`mlx-community/Qwen4-35B-A3B-4bit` + `DFlash2`）：

| 测试场景 | 输入 Tokens | 命中缓存 | 生成 Tokens | **首字延迟 (TTFT)** | **Prefill 速度** | **Token 生成速度** | 总耗时 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **短输入·编程**（Non-Thinking） | 52 | 0 | 512 | **0.090 s** | 576.0 tok/s | **209.7 tok/s** | 2.53 s |
| **短输入·推理**（Thinking） | 69 | 0 | 768 | **0.145 s** | 476.8 tok/s | **222.7 tok/s** | 3.59 s |
| **Cold ~1K** | 1,359 | 0 | 128 | **0.792 s** | **1,715.5 tok/s** | **164.7 tok/s** | 1.56 s |
| **Cold ~5K** | 5,079 | 0 | 128 | **2.833 s** | **1,792.7 tok/s** | **182.4 tok/s** | 3.53 s |
| **Cold ~10K** | 10,101 | 0 | 128 | **5.687 s** | **1,776.2 tok/s** | **182.3 tok/s** | 6.38 s |
| **Cold ~20K** | 20,146 | 0 | 128 | **11.801 s** | **1,707.1 tok/s** | **162.8 tok/s** | 12.58 s |
| **Cold ~40K** | 40,235 | 0 | 128 | **24.405 s** | **1,648.6 tok/s** | **128.8 tok/s** | 25.39 s |
| **Warm Cache ~20K** *(8K 检查点)* | 20,151 | 16,384 | 128 | **2.360 s** | **8,539.9 tok/s** *(等效)* | **158.4 tok/s** | 3.16 s |
| **Warm Cache ~24.8K** *(末尾全命中)* | 24,787 | 24,768 | 2 | **0.058 s** | **430K+ tok/s** *(等效)* | — | 0.08 s |


