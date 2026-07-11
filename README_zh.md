# Universal Vision Analysis

[English](README.md)

为任意纯文本 LLM 接入视觉能力。使用任何轻量多模态模型（MiMo、Step、Ollama、vLLM、LM Studio 及任意 OpenAI/Anthropic 兼容 API）分析、描述和提取图片信息。

## 亮点

- **通用** — 支持任意 OpenAI 兼容或 Anthropic 兼容的多模态 API，不绑定任何供应商
- **本地模型** — 支持 Ollama、LM Studio、vLLM 本地运行，零成本、隐私安全
- **首次使用引导** — 交互式配置，无需手动编辑配置文件
- **8 种分析模式** — 描述、OCR、UI 评审、图表数据、物体检测、图片对比、代码生成、调试
- **双 API 格式** — 自动适配 Anthropic Messages API 和 OpenAI Chat Completions API
- **零外部依赖** — 仅使用 Python 标准库（`urllib`），无需 curl
- **智能模式选择** — 根据消息上下文自动选择最佳分析模式
- **多图支持** — 单次请求最多分析 4 张图片
- **语言跟随** — 自动使用用户消息的语言输出

## 支持的 Provider

| Provider | 类型 | 推荐模型 |
|---|---|---|
| [MiMo](https://platform.xiaomimimo.com) | OpenAI 兼容 | `mimo-v2.5` |
| [Step（阶跃星辰）](https://platform.stepfun.com) | OpenAI 兼容 | `step-3.7-flash` |
| [SiliconFlow（硅基流动）](https://siliconflow.cn) | OpenAI 兼容 | 用户自选 |
| [OpenRouter](https://openrouter.ai) | OpenAI 兼容 | 用户自选 |
| [Google Gemini](https://ai.google.dev) | OpenAI 兼容 | 用户自选 |
| [OpenAI](https://platform.openai.com) | OpenAI 兼容 | 用户自选 |
| [Claude（Anthropic）](https://console.anthropic.com) | Anthropic | 用户自选 |
| [Ollama](https://ollama.com)（本地） | OpenAI 兼容 | `llava:13b`、`moondream` |
| [LM Studio](https://lmstudio.ai)（本地） | OpenAI 兼容 | （取决于加载的模型） |
| [vLLM](https://github.com/vllm-project/vllm)（本地） | OpenAI 兼容 | （取决于部署的模型） |
| 自定义 OpenAI 兼容 | OpenAI 兼容 | （用户自定义） |
| 自定义 Anthropic 兼容 | Anthropic | （用户自定义） |

## 快速开始

### 1. 安装

**一行命令安装（推荐）：**

```bash
npx skills add Harvey-Will/universal-vision-analysis
```

**手动安装：**

```bash
git clone https://github.com/Harvey-Will/universal-vision-analysis.git
cp -r universal-vision-analysis/skills/universal-vision-analysis ~/.claude/skills/
```

### 2. 首次使用 — 自动配置

直接发送带图片的请求，技能会引导你完成一次性交互式配置：

```
"帮我看看这张截图 /path/to/screenshot.png"
```

配置过程会询问：
1. 使用哪个 Provider（MiMo、Step、Ollama 等）
2. API 地址（预填建议值）
3. API 密钥（本地模型可跳过）
4. 模型名称（预填默认值）

配置保存在 SKILL.md 同目录的 `config.json` 文件中。

### 3. 使用示例

```
"帮我提取这张截图里的文字 /path/to/screenshot.png"
"Review this UI design /path/to/mockup.png"
"这张图表里的数据是什么？/path/to/chart.png"
"对比一下 design-v1.png 和 design-v2.png"
"帮我把这个界面实现成代码 /path/to/ui.png"
"debug 一下图片分析的连接"
```

## 分析模式

| 模式 | 用途 | 触发示例 |
|---|---|---|
| **describe** | 通用图片理解 | "看看这是什么图", "describe this image" |
| **ocr** | 文字提取 | "提取文字", "OCR", "read this screenshot" |
| **ui-review** | UI/UX 设计评审 | "UI 设计评审", "review this mockup" |
| **chart-data** | 图表数据提取 | "图表数据", "extract chart data" |
| **object-detect** | 物体/场景识别 | "找找图里有什么", "what's in this image" |
| **compare** | 双图对比 | "对比两张图", "what changed" |
| **code-gen** | 截图转 HTML+CSS | "实现这个界面", "recreate this in code" |
| **debug** | API 连接排查 | "debug", "测试连接", "排查问题" |

## 工作原理

```
Step 0  配置（一次性完成）
        ├─ 检查 config.json
        ├─ 不存在 → 首次使用引导
        └─ 加载 provider 配置
            ↓
Step 1  检测图片 → 自动选择分析模式
            ↓
Step 2  检查文件大小 → base64 编码
            ↓
Step 3  调用多模态 API（按 API 格式分支）
            ↓
Step 3.5 验证响应（格式感知）
            ↓
Step 4  提取文本 → 按模式格式化 → 输出
```

## 配置

所有配置保存在 SKILL.md 同目录的 `config.json` 中：

```json
{
  "providers": {
    "my-provider": {
      "type": "openai",
      "base_url": "https://api.example.com/v1/chat/completions",
      "api_key": "your-key",
      "model": "model-name"
    }
  },
  "default_provider": "my-provider"
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `type` | 是 | `"openai"` 或 `"anthropic"` |
| `base_url` | 是 | API 端点完整 URL |
| `api_key` | 否 | API 密钥（本地模型留空字符串） |
| `model` | 是 | 模型名称 |
| `default_provider` | 是 | 默认使用的 provider 名称 |

切换 provider：直接编辑 `config.json`，或让 Agent 重新运行配置引导。

## 运行环境要求

- 兼容 [agentskills.io](https://agentskills.io) 规范的 AI Agent 平台（Claude Code、OpenCode、Cursor、Gemini CLI 等）
- 多模态模型 API（云端或本地）
- Python 3.x（仅使用标准库：`urllib`、`json`、`base64`、`ssl`）
- 支持的图片格式：JPEG、PNG、GIF、WebP、BMP

## 常见问题

| 问题 | 解决方法 |
|---|---|
| 首次引导未触发 | 删除 `config.json` 后重试 |
| "No provider configured" | 运行配置引导，或检查 `config.json` 中的 `default_provider` |
| 图片未检测到 | 文件路径须有支持的扩展名（`.jpg`、`.png` 等） |
| API 超时 | 将图片缩至 10MB 以下，或用 debug 模式诊断 |
| 模式选择错误 | 明确表达意图："用 OCR 模式提取这张图" |
| 本地模型无响应 | 检查 Ollama/LM Studio 是否运行，模型是否加载 |

## 致谢

灵感来源于 [MiniMax vision-analysis](https://github.com/MiniMax-AI/skills/tree/main/skills/vision-analysis) 和 [mimo-vision-analysis](https://github.com/Harvey-Will/mimo-vision-analysis)。

## 许可证

[MIT](LICENSE)
