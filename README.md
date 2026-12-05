# dsh-sensevoice

把 [SenseVoiceSmall](https://github.com/FunAudioLLM/SenseVoice) 的转写能力接入
[DeepSeek Harness（DSH）](https://github.com/deepseek-ai) 的 MCP 配置型插件。

> 这个仓库**不包含转写引擎**。它只向 DSH 的 profile 插入一条 stdio MCP 服务器配置，
> 调用本机已经部署好的 SenseVoiceSmall 项目里的 `sensevoice_batch.mcp_stdio`。

## 要求

- Windows 10/11
- DSH（profile 中自带 `@deepseek-ai/dsh-mcp-client`，本插件不引入新依赖）
- 本机已有 SenseVoiceSmall 项目，且包含：
  - `.venv\Scripts\python.exe`
  - 可运行的 `sensevoice_batch` 包（`python -m sensevoice_batch.mcp_stdio`）
  - 模型与本地服务（首次工具调用会自动拉起服务）

## 安装

在 DSH 里任选一种：

```powershell
# 方式 A：DSH 设置 -> 插件 -> 添加本地插件，选择本仓库目录
# 方式 B：命令行
dsh plugin add https://github.com/Richard-Hagrid/dsh-sensevoice.git --profile <profile>
```

仓库里的 `cordis.patch.yml` 默认指向作者的部署路径
`C:\Software\AI_Tools\SenseVoiceSmall`。如果你的项目在别处，安装后运行：

```powershell
.\scripts\configure.ps1 -ProjectRoot "D:\your\SenseVoiceSmall"
```

脚本会重写已安装 bundle 的 `cordis.patch.yml`（默认位置
`$env:DSH_PROFILE_DIR\node_modules\dsh-sensevoice`，可用 `-BundlePath` 指定），
然后重启 DSH 或让 MCP 配置热加载即可。

安装或改配置后，**新开会话**，工具会以 `mcp__sensevoice__*` 出现。

## 提供的工具

| 工具 | 作用 |
|---|---|
| `transcribe` | 提交转写任务并等待（默认 45 秒）；完成返回文本，未完成返回 job id |
| `job_status` | 任务状态、进度、每文件结果 |
| `wait_job` | 有界等待（最多 55 秒） |
| `cancel_job` | 取消任务 |
| `list_jobs` | 最近任务 |
| `get_result` | 取某个文件的 txt / srt / json |
| `backend_status` | 本地/云端可用性、模型是否已加载、Key 是否配置 |
| `verify_backend` | 用官方中文样例跑一次冒烟 |

## 后端与隐私

- `backend=local`（默认）：完全离线，使用本机 GPU 与本地模型。
- `backend=cloud`：把抽出的音轨上传到 SiliconFlow；只返回文本，没有
  SRT、分段、情绪或事件。视频只上传音轨，画面不会离开本机。
- MCP 进程本身不持有云端密钥；密钥由本地服务从环境变量或
  `%USERPROFILE%\.sensevoice\credentials.json` 读取。
- 本地服务只监听 `127.0.0.1` 并需要 token，不是对外网络服务。

## 排障

- **工具报 “service unavailable”**：先运行项目里的
  `scripts\run_gui.ps1`（或 `sensevoice-batch serve`），再重试。
- **第一次本地调用很慢**：需要 16–20 秒加载并预热模型；之后复用同一个服务进程。
- **云端不可用**：先在 GUI 的“设置”里保存 SiliconFlow Key。
- **工具不出现**：确认 bundle 已启用、`cordis.patch.yml` 路径正确、并新开了会话。
- **路径移动后**：重新运行 `scripts\configure.ps1`。

## 卸载

在 DSH 插件页禁用/移除本 bundle，或删除 profile 中对应的 MCP 条目。

## 许可

MIT（见 `LICENSE`）。SenseVoiceSmall 模型与 FunASR 工具链的许可请以各自项目为准。