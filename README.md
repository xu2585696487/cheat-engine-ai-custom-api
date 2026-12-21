# Cheat Engine 7.7 AI Tools · Custom API（OpenAI 兼容 / Anthropic）

> **AI 生成声明**：本仓库中的程序源码（`aibase.lua`、`AIDialog.LFM`）、README、安装说明与验证截图，**完全由 AI 根据用户需求编写、修改、调试与测试**（本项目由 Lua 脚本和 Lazarus 窗体文件构成，无需传统编译）。**仓库拥有者不具备任何代码能力**，仅提出需求并提供 GitHub 账号进行发布。

为 **Cheat Engine 7.7** 自带 AI 工具（AITools）增加独立的 **Custom API** 选项：可以接入 **OpenAI 兼容接口**（OpenAI 官方、各类 OpenAI 兼容网关、本地 LM Studio / Ollama 等）以及 **Anthropic Messages API（Claude）**。同时保留原有 CE AI 工具、Google/Patreon/公开接口以及此前加入的 DeepSeek 兼容适配。

![Custom API 设置界面](docs/screenshots/ce-ai-custom-ui.png)

## 功能与作用

- 在 Ask AI 的 **Your AI Access** 中新增第 4 个选项栏：**Custom API (OpenAI / Anthropic)**；原有三个选项栏不改文案、位置和功能。
- 选中后出现独立的 Custom API 设置栏：

| 设置项 | 说明 |
|---|---|
| Protocol | `OpenAI compatible`（OpenAI 兼容接口）或 `Anthropic` |
| Base URL | 接口根地址；由你填写 |
| Model | 模型名称/模型 ID；由你填写 |
| API key | OpenAI 兼容接口可留空（本地服务常用）；Anthropic 必填；输入时以 `*` 隐藏 |

- **OpenAI 兼容协议**：复用 OpenAI Chat Completions 的 system / messages / tools / tool_calls / tool 消息转换，支持模型调用 CE 内置工具后回传结果再继续对话。
- **Anthropic 协议**：实现 Anthropic Messages API 的请求与响应转换，支持 `tool_use` 与 `tool_result` 的完整多轮工具调用流程。
- **默认简体中文**：两种接口的 system 提示词都会追加默认简体中文回复规则，代码、地址和原样报错保持原文。
- **CE 原生工具可用**：AI 可调用 `getOpenedProcessName`、`scanMemory`、`readMemoryBlock`、`disassembleRange`、`startWatchpoint`、`createMemoryRecord`、`writeAddress` 等 AITools 工具（共 35 个）。
- **独立配置、互不影响**：Custom 的设置保存在单独的注册表值中；选择/使用 Custom 时不会覆盖 DeepSeek 的 API Key、模型、Provider 或 Base URL。
- **已有功能保留**：公共 CE API、Patreon CE API、Personal（DeepSeek 适配）及 CE 的内存扫描、调试等原生功能均未改动；此前加入的 DeepSeek 适配仍然保留。

## 仓库内容

```text
aibase.lua                  修改后的 AITools 主脚本（含 Custom API 与 DeepSeek 适配）
AIDialog.LFM                修改后的 AI 对话框窗体（含 Custom API 选项栏与设置区）
LICENSE                     AITools 原 MIT 许可证
README.md                   本文件
docs/INSTALL.md             详细安装、备份、恢复与常见问题
docs/screenshots/*.png      验证截图
```

> 本仓库**不包含** Cheat Engine 本体、安装器或汉化包，也不包含任何 API Key、注册表导出或个人数据。

## 安装方法

### 前置条件

- 已安装 **Cheat Engine 7.7**（本修改在 `7.7.0.10621` 64 位版本上验证；其他版本可能需要适配，请先备份）。
- 典型的安装路径：`C:\Program Files\Cheat Engine`；如你装在其他位置，请替换为实际路径。
- 需要编辑 CE 安装目录的权限（通常需要管理员权限）。

### 步骤

1. **完全关闭 Cheat Engine**（包括所有 AI 对话窗口）。
2. 打开 CE 安装目录下的 `Extensions\AITools\` 文件夹。
3. **备份原文件**：把原来的 `aibase.lua` 和 `AIDialog.LFM` 复制到安全位置（或改名为 `.bak`）。
4. 把本仓库（或 Release 压缩包）里的 `aibase.lua`、`AIDialog.LFM` **一起**复制到 `Extensions\AITools\`，覆盖同名文件。
5. 重新启动 Cheat Engine，打开菜单 **帮助 → Ask AI**（快捷键 `Ctrl+Alt+I`）。
6. 在 **Your AI Access** 中应看到新增的 **Custom API (OpenAI / Anthropic)** 选项栏，点击它即可开始配置。

更详细的 PowerShell 备份/安装/恢复命令与常见问题见 [docs/INSTALL.md](docs/INSTALL.md)。

## 使用方法

1. 打开 CE 的 **帮助 → Ask AI**。
2. 在 **Your AI Access** 中选择 **Custom API (OpenAI / Anthropic)**。
3. 在右侧 **Custom API (OpenAI / Anthropic)** 设置栏填写：
   - **Protocol**：选择 `OpenAI compatible` 或 `Anthropic`；
   - **Base URL**：按下方规则填写接口根地址；
   - **Model**：填写服务商提供的模型 ID（例如 `gpt-4o-mini` 或你的 Claude 模型名；本地模型填本地模型名）；
   - **API key**：填写你自己的密钥（OpenAI 兼容本地服务可留空；Anthropic 必填）。
4. 在下方输入框输入问题，点击 **Send**。
5. 需要让 AI 使用 CE 工具时，直接用自然语言说明即可，例如“请调用工具告诉我当前打开的进程名”。

### Base URL 填写规则

| 协议 | Base URL 示例 | 实际请求地址 | 认证方式 |
|---|---|---|---|
| OpenAI compatible | `https://api.openai.com/v1`；`http://127.0.0.1:1234/v1`（LM Studio）；`http://127.0.0.1:11434/v1`（Ollama） | `{Base URL}/chat/completions` | Key 非空时使用 `Authorization: Bearer <key>`；留空则不发送认证头 |
| OpenAI compatible（DeepSeek 官方接口） | `https://api.deepseek.com` | `https://api.deepseek.com/chat/completions` | `Authorization: Bearer <key>` |
| Anthropic | `https://api.anthropic.com`（写成 `.../v1` 也可） | `{Base URL}/v1/messages`（已以 `/v1` 结尾时自动只加 `/messages`） | `x-api-key: <key>`，并自动带 `anthropic-version: 2023-06-01`；Key 必填 |

- 末尾多余的 `/` 会自动去掉；Base URL 必须是 `http://` 或 `https://` 开头。
- Base URL 或 Model 为空、Anthropic 未填 API Key 时，只会在对话区显示错误，不会发出请求。
- Anthropic 请求的 `max_tokens` 固定为 `4096`。
- 本版本使用**非流式**请求（等待完整响应后显示）；Anthropic 响应中的 `thinking` 块会被忽略。
- 模型名称需要手动填写，不自动请求模型列表；具体可用模型名以你的服务商为准。

### 切回 DeepSeek / 其他原有模式

在 **Your AI Access** 中选择 `Personal DeepSeek API Key` 即可回到原来的 DeepSeek 配置（原来的 Key、模型下拉框与设置保持不变）。选择 `Public CE API`、`Patreon CE API` 的原有使用方式也不变。

> 本仓库的 `aibase.lua` 同时保留了此前加入的 DeepSeek 适配：当 CE 注册表 `HKCU\Software\Cheat Engine\AITOOLS` 中 `Provider` 为 `deepseek` 时启用（原 Google 逻辑保留）。全新环境中如果只想用 OpenAI/Anthropic，直接使用新增的 **Custom API** 选项即可，无需配置 DeepSeek 相关项。

## 实测与验证

- **OpenAI 兼容**：用本地协议模拟服务验证了普通回复与 `getOpenedProcessName` 工具调用 + 结果回传；请求头、消息与工具格式校验通过。截图：`docs/screenshots/ce-ai-custom-openai-reply.png`、`ce-ai-custom-openai-tool.png`。
- **Anthropic**：用本地协议模拟服务验证了普通文本回复（`thinking` 块被忽略）与 `tool_use` → `tool_result` → 最终回复的完整流程；请求头、`system`、`max_tokens`、`input_schema` 校验通过。截图：`docs/screenshots/ce-ai-custom-anthropic-reply.png`、`ce-ai-custom-anthropic-tool.png`。
- **切回 DeepSeek**：真实发送测试消息并收到回复，原有模型与 Key 未变。截图：`docs/screenshots/ce-ai-custom-deepseek-ok.png`。
- **设置持久化与校验**：关闭重开后 Custom 选项与字段保留；切回 DeepSeek 后再切回 Custom 仍正常；Base URL 为空时显示错误且不发请求（`ce-ai-custom-empty-error.png`）。
- **密钥隔离**：模拟服务日志中不含原有 DeepSeek API Key；DeepSeek 的 Key 哈希在修改前后一致，相关注册表值未被 Custom 覆盖。
- **未验证**：本仓库发布时没有可用的真实 OpenAI / Anthropic 官方 Key，未直接调用官方端点；两种协议是经本地模拟服务（严格校验请求结构）验证的。只要你的服务与对应协议兼容，填入自己的 Base URL、模型名与 Key 即可使用。

## 隐私与密钥安全

- **源码中不包含任何 API Key、账号、Cookie 或个人信息**；安装包/Release 中同样不包含。
- 在对话框中填入的 Custom API Key 会保存在本机注册表 `HKCU\Software\Cheat Engine\AITOOLS\CustomAPIKey`（与 AITools 原有 `AIKEY` 的保存方式相同，明文存储），仅用于向你在 Base URL 中填写的接口发送请求。请勿把导出的注册表、截图中的密钥或配置文件分享给他人。
- 所有请求只发往你填写的 Base URL（以及 OpenAI/Anthropic 等协议默认使用的该地址）；本程序没有其它上传数据的位置。
- 建议使用独立的 API Key，并设置额度上限；不再使用时可在服务商处吊销。

## 已知限制

- 仅在 **Cheat Engine 7.7.0.10621 64 位**上验证；其他 CE 版本不保证兼容。
- 非流式请求；长回答显示会等待整段响应完成后一次性出现。
- Anthropic 的 `thinking`/`redacted_thinking` 块不保留（当前不使用扩展 thinking 回传）；`max_tokens` 固定 4096。
- 部分模型/网关可能不支持工具调用、特定 JSON Schema 或非常大的工具定义；具体能力取决于你的服务商与模型。
- 如果 CE 升级覆盖了 `Extensions\AITools\` 下的文件，需要重新复制本仓库的两个文件并重启 CE。

## 许可证与致谢

- 基于 Cheat Engine 的 **AITools**（作者 **Dark Byte**，MIT License）修改；原作者 MIT 许可证见根目录 [LICENSE](LICENSE)。
- Cheat Engine 本体是独立项目，本仓库只发布修改后的 AITools 扩展脚本与窗体文件，未包含 CE 本体。
- OpenAI、Anthropic、DeepSeek、Cheat Engine 等名称仅用于说明兼容性，本仓库与这些公司/项目无隶属或背书关系。
- 本项目按 **“现状”** 提供，不附带任何明示或暗示担保；使用本修改产生的风险由使用者自行承担。

---

版本：`v1.0.0`（2026-12-21）
