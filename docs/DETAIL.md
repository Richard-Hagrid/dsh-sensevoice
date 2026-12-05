# SenseVoice 转写（MCP 接入）

这个 bundle 只做一件事：把本项目的 MCP 服务器注册到 DeepSeek Harness，让模型可以调用 `mcp__sensevoice__*` 工具。它不包含转写逻辑，也不需要单独的端口。

## 提供的能力

| 工具 | 作用 |
|---|---|
| `transcribe` | 提交转写任务并等待（默认 45 秒）；完成返回文本，未完成返回 job id |
| `job_status` | 查看任务状态与每文件结果 |
| `wait_job` | 有界等待（最多 55 秒） |
| `cancel_job` | 取消任务 |
| `list_jobs` | 最近任务 |
| `get_result` | 取某个文件的 txt / srt / json |
| `backend_status` | 本地/云端可用性、模型是否已加载、Key 是否配置 |
| `verify_backend` | 用官方中文样例跑一次冒烟 |

## 后端与隐私

- `backend=local`（默认）：完全离线，使用本机 `models/` 下的 SenseVoiceSmall。
- `backend=cloud`：把抽出的音轨上传到 SiliconFlow；只返回文本，没有 SRT/分段/情绪/事件。
- MCP 进程不持有云端密钥；密钥由本地服务读取（环境变量或 `%USERPROFILE%\.sensevoice\credentials.json`）。

## 运行前提

1. 项目环境已就绪（`.venv` 存在）。
2. 第一次调用工具时，MCP 服务器会自动拉起本地服务（`runtime/service.json`）；如果启动失败，会返回明确错误，并提示先运行 `scripts\run_gui.ps1`。
3. 本地后端首次任务需要 16–20 秒加载并预热模型；之后的调用复用同一个服务进程。
4. 云端后端需要先在 GUI 的“设置”里保存 SiliconFlow Key。

## 安装

任选其一：

- **插件页**：DSH 设置 → 插件 → 添加本地插件 → 选择 `integrations/dsh-sensevoice` 目录。
- **命令行**：`dsh plugin add "C:\Software\AI_Tools\SenseVoiceSmall\integrations\dsh-sensevoice" --profile <profile>`
- 也可以不用本 bundle，直接在 MCP 面板里添加 stdio 服务器：
  `sensevoice` / `C:\Software\AI_Tools\SenseVoiceSmall\.venv\Scripts\python.exe` / 参数 `-m sensevoice_batch.mcp_stdio` / 工作目录为项目根。

安装或修改 `cordis.patch.yml` 后需要重启 DSH（或让 MCP 配置热加载），新会话里才会出现这些工具。

## 已知限制

- 云端后端没有逐句时间戳，因此不提供 SRT；`formats` 只接受 txt/json。
- 长音频在云端按 600 秒分块，分块边界可能截断句子。
- 同一个 `AutoModel` 实例不能并发推理，本地任务串行；云端任务走独立 lane。
- 本项目不是多用户服务，服务只监听 `127.0.0.1` 并需要 token。
- 插件不含 UI 面板；界面请用 `scripts\run_gui.ps1`。

## 验证

安装后在 DSH 新会话里：

1. 让模型调用 `mcp__sensevoice__backend_status`，应看到 local/cloud 两项。
2. 调用 `mcp__sensevoice__transcribe`，参数 `{"inputs":["C:\\path\\to\\audio.mp3"]}`。
3. 任务较长时用返回的 job id 调 `wait_job` 或 `get_result`。