# 安装、备份与恢复说明

本仓库只包含 Cheat Engine 7.7 **AITools** 扩展的两个修改文件：`aibase.lua`、`AIDialog.LFM`，以及原 `LICENSE`、说明和截图。**不包含** Cheat Engine 本体、安装器或汉化包。

## 1. 前置条件

- 已安装 Cheat Engine 7.7（验证环境：7.7.0.10621，64 位 Windows）。
- CE 安装目录默认是 `C:\Program Files\Cheat Engine`。如果装在其他位置，以下命令中的 `$ce` 改成实际安装目录。
- 关闭所有 Cheat Engine 窗口（修改文件时需要覆盖安装目录下的文件，通常需要管理员权限的 PowerShell 或文件管理器）。

## 2. 安装步骤（手动）

1. 关闭 Cheat Engine。
2. 打开 `C:\Program Files\Cheat Engine\Extensions\AITools\`。
3. 备份原有的 `aibase.lua` 与 `AIDialog.LFM`（例如复制到桌面或改名为 `aibase.lua.bak`、`AIDialog.LFM.bak`）。
4. 把本仓库中的 `aibase.lua`、`AIDialog.LFM` **两个文件一起**复制进 `Extensions\AITools\`，确认覆盖。
5. 启动 Cheat Engine，打开菜单 **帮助 → Ask AI**（快捷键 `Ctrl+Alt+I`）。
6. 在 **Your AI Access** 中确认出现 **Custom API (OpenAI / Anthropic)**；点击它，右侧应出现 Protocol、Base URL、Model、API key。

## 3. 安装步骤（PowerShell，可复制）

在解压后的本仓库目录中打开 PowerShell（如安装目录在 `C:\Program Files` 下，需要用管理员身份运行）：

```powershell
$ce = 'C:\Program Files\Cheat Engine\Extensions\AITools'

# 1) 备份原文件
Copy-Item -LiteralPath (Join-Path $ce 'aibase.lua') -Destination (Join-Path $ce 'aibase.lua.bak') -Force
Copy-Item -LiteralPath (Join-Path $ce 'AIDialog.LFM') -Destination (Join-Path $ce 'AIDialog.LFM.bak') -Force

# 2) 复制本仓库的两个文件（请把当前目录切换到本仓库根目录）
Copy-Item -LiteralPath '.\aibase.lua' -Destination (Join-Path $ce 'aibase.lua') -Force
Copy-Item -LiteralPath '.\AIDialog.LFM' -Destination (Join-Path $ce 'AIDialog.LFM') -Force
```

完成后重新启动 CE。

## 4. 验证安装成功

- 菜单 **帮助 → Ask AI** 能打开 AI Dialog，且没有 Lua 报错弹窗。
- **Your AI Access** 一行中能看到 `Custom API (OpenAI / Anthropic)` 单选栏。
- 点击该单选栏，右侧出现 Custom API 设置（Protocol / Base URL / Model / API key），原右边栏的 Current/Default Model 被覆盖隐藏；切回 `Personal DeepSeek API Key` 后原界面恢复。

若打开 Ask AI 时弹出 Lua 引擎/错误：通常是两个文件只复制了一个、路径不对或文件损坏。请关闭 CE，用备份还原后重新复制。

## 5. 恢复原版 AITools / 卸载

如果之前用上面的命令备份为 `.bak`：

```powershell
$ce = 'C:\Program Files\Cheat Engine\Extensions\AITools'
Copy-Item -LiteralPath (Join-Path $ce 'aibase.lua.bak') -Destination (Join-Path $ce 'aibase.lua') -Force
Copy-Item -LiteralPath (Join-Path $ce 'AIDialog.LFM.bak') -Destination (Join-Path $ce 'AIDialog.LFM') -Force
```

然后重启 CE。若要彻底清除 Custom 设置，可在确认不再需要后删除注册表值（可选，不要误删其他设置）：

```powershell
$k = 'HKCU:\Software\Cheat Engine\AITOOLS'
foreach ($name in 'CustomSelected','CustomProtocol','CustomBaseURL','CustomModel','CustomAPIKey') {
  Remove-ItemProperty -LiteralPath $k -Name $name -ErrorAction SilentlyContinue
}
```

> 恢复 AITools 脚本不会自动删除这些 Custom 设置值；它们只会在本修改中读取，原版脚本不使用它们。

## 6. 配置项与存储位置（参考）

Custom 设置保存在 `HKCU\Software\Cheat Engine\AITOOLS` 下：

| 值名 | 含义 |
|---|---|
| `CustomSelected` | `1`：上次使用 Custom；`0`：使用原有选项 |
| `CustomProtocol` | `openai` 或 `anthropic` |
| `CustomBaseURL` | 用户填写的 Base URL（保存时去掉首尾空白与末尾 `/`） |
| `CustomModel` | 用户填写的模型名 |
| `CustomAPIKey` | 用户为 Custom 填写的密钥（**明文**保存，可能为空） |

原有 DeepSeek 配置（`AIAccess`、`Provider`、`DefaultModel`、`DeepSeekBaseURL`、`AIKEY`）在 Custom 模式下不会被改写。

## 7. 使用提示

- OpenAI 兼容：Base URL 一般填到 `/v1`（OpenAI 官方 `https://api.openai.com/v1`；LM Studio `http://127.0.0.1:1234/v1`；Ollama `http://127.0.0.1:11434/v1`）。程序请求 `{Base URL}/chat/completions`。
- Anthropic：Base URL 填 `https://api.anthropic.com`（或带 `/v1`）；程序请求 `/v1/messages`，并使用 `x-api-key` 与 `anthropic-version: 2023-06-01`；API key 必填。
- DeepSeek 可通过 Custom API 的 OpenAI 兼容协议接入（Base URL 填 `https://api.deepseek.com`，模型名和 Key 按你的账号填写），也可继续使用原来的 `Personal DeepSeek API Key` 选项。
- 模型名需手动填写，不会自动获取模型列表；若返回 404，请检查 Base URL 是否包含/缺少 `/v1`（OpenAI 兼容）或域名是否正确。
- 使用自己的 API Key，并注意：填入的 Custom Key 以明文保存在本机注册表，请勿分享注册表导出或含密钥的截图。

## 8. 故障排查

| 现象 | 处理 |
|---|---|
| Ask AI 菜单消失或弹出 Lua 错误 | 确认 `aibase.lua` 与 `AIDialog.LFM` 同时替换且文件完整；恢复 `.bak` 备份后重试；重启 CE |
| 选择 Custom API 后看不到设置 | 确认替换的是本仓库的 `AIDialog.LFM`；关闭并重启 CE |
| `Custom API base URL missing...` | 在 Custom API 栏填写 Base URL |
| `Custom API model name missing...` | 填写 Model |
| `Anthropic API key missing...` | Anthropic 协议必须填 API key |
| HTTP 404 / 模型不存在 | 检查 Base URL（OpenAI 兼容通常要带 `/v1`；Anthropic 用 `https://api.anthropic.com`）与模型 ID |
| 401 / 403 | 检查 API key 是否正确、是否选择了对应协议 |
| 请求超时 | 检查网络、服务商状态或本地模型服务是否已启动 |

## 9. 许可证

AITools 原项目与修改部分遵循根目录 `LICENSE` 中的 MIT License（Copyright (c) 2026 Dark Byte）。本仓库的修改、文档与验证由 AI 生成，按“现状”提供，不附带担保。
