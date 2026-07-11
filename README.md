# Universal Vision Analysis

[中文](README_zh.md)

Give any text-only LLM the ability to see. Analyze, describe, and extract information from images using any lightweight multimodal model — MiMo, Step, Ollama, vLLM, LM Studio, and any OpenAI/Anthropic-compatible API.

## Highlights

- **Universal** — Works with any OpenAI-compatible or Anthropic-compatible multimodal API, no vendor lock-in
- **Local model support** — Run with Ollama, LM Studio, vLLM for privacy-first, zero-cost image analysis
- **First-time setup wizard** — Interactive configuration on first use, no manual config file editing
- **8 analysis modes** — Describe, OCR, UI review, chart data, object detection, image comparison, code generation, debug
- **Dual API format** — Auto-adapts to Anthropic Messages API and OpenAI Chat Completions API
- **Zero external dependencies** — Uses Python standard library only (`urllib`), no curl needed
- **Smart mode selection** — Auto-selects the best analysis mode from message context
- **Multi-image support** — Up to 4 images per request
- **Language following** — Outputs in the same language as the user's message

## Supported Providers

| Provider | Type | Recommended Model |
|---|---|---|
| [MiMo](https://platform.xiaomimimo.com) | OpenAI compatible | `mimo-v2.5` |
| [Step (StepFun)](https://platform.stepfun.com) | OpenAI compatible | `step-3.7-flash` |
| [SiliconFlow](https://siliconflow.cn) | OpenAI compatible | user's choice |
| [OpenRouter](https://openrouter.ai) | OpenAI compatible | user's choice |
| [Google Gemini](https://ai.google.dev) | OpenAI compatible | user's choice |
| [OpenAI](https://platform.openai.com) | OpenAI compatible | user's choice |
| [Claude (Anthropic)](https://console.anthropic.com) | Anthropic | user's choice |
| [Ollama](https://ollama.com) (local) | OpenAI compatible | `llava:13b`, `moondream` |
| [LM Studio](https://lmstudio.ai) (local) | OpenAI compatible | (depends on loaded model) |
| [vLLM](https://github.com/vllm-project/vllm) (local) | OpenAI compatible | (depends on served model) |
| Custom OpenAI-compatible | OpenAI compatible | (user defined) |
| Custom Anthropic-compatible | Anthropic | (user defined) |

## Quick Start

### 1. Install

**One-line install (recommended):**

```bash
npx skills add Harvey-Will/universal-vision-analysis
```

**Manual install:**

```bash
git clone https://github.com/Harvey-Will/universal-vision-analysis.git
cp -r universal-vision-analysis/skills/universal-vision-analysis ~/.claude/skills/
```

### 2. First Use — Automatic Setup

Just send an image with a request — the skill will guide you through a one-time interactive setup:

```
"Take a look at this screenshot /path/to/screenshot.png"
```

The setup will ask you:
1. Which provider you want to use (MiMo, Step, Ollama, etc.)
2. API base URL (pre-filled with suggestions)
3. API key (skipped for local models)
4. Model name (pre-filled with defaults)

Configuration is saved to `config.json` alongside the SKILL.md file.

### 3. Usage Examples

```
"Extract text from this screenshot /path/to/screenshot.png"
"Review this UI design /path/to/mockup.png"
"What data is in this chart? /path/to/chart.png"
"Compare design-v1.png and design-v2.png"
"Recreate this interface in code /path/to/ui.png"
"Debug the image analysis connection"
```

## Analysis Modes

| Mode | Use case | Trigger examples |
|---|---|---|
| **describe** | General image understanding | "What is this image?", "describe this photo" |
| **ocr** | Text extraction | "extract text", "OCR", "read this screenshot" |
| **ui-review** | UI/UX design review | "review this UI", "review this mockup" |
| **chart-data** | Chart data extraction | "chart data", "extract chart data" |
| **object-detect** | Object/scene recognition | "what's in this image", "detect objects" |
| **compare** | Side-by-side comparison | "compare these two images", "what changed" |
| **code-gen** | Screenshot to HTML+CSS | "recreate this in code", "implement this UI" |
| **debug** | API connectivity troubleshooting | "debug", "test connection", "troubleshoot" |

## How It Works

```
Step 0  Configuration (one-time)
        ├─ Check config.json
        ├─ Not found → First-time setup wizard
        └─ Load provider config
            ↓
Step 1  Detect image → Auto-select analysis mode
            ↓
Step 2  Check file size → base64 encode
            ↓
Step 3  Call multimodal API (adapts to API format)
            ↓
Step 3.5 Validate response (format-aware)
            ↓
Step 4  Extract text → Format by mode → Output
```

## Configuration

All configuration lives in `config.json` in the skill directory:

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

| Field | Required | Description |
|---|---|---|
| `type` | Yes | `"openai"` or `"anthropic"` |
| `base_url` | Yes | Full API endpoint URL |
| `api_key` | No | API key (empty string for local models) |
| `model` | Yes | Model identifier |
| `default_provider` | Yes | Which provider to use by default |

To switch providers, edit `config.json` or ask the agent to re-run setup.

## Requirements

- Any agent-compatible AI platform (Claude Code, OpenCode, Cursor, Gemini CLI, etc.)
- A multimodal model API (cloud or local)
- Python 3.x (standard library only: `urllib`, `json`, `base64`, `ssl`)
- Supported image formats: JPEG, PNG, GIF, WebP, BMP

## Troubleshooting

| Problem | Solution |
|---|---|
| First-time setup didn't trigger | Delete `config.json` and try again |
| "No provider configured" | Run setup or check `config.json` exists with valid `default_provider` |
| Image not detected | File path must have a supported extension (`.jpg`, `.png`, etc.) |
| API timeout | Resize image to <10MB, or use debug mode to diagnose |
| Mode selection wrong | Be explicit: "Use OCR mode to extract text from this image" |
| Local model not responding | Check Ollama/LM Studio is running and the model is loaded |

## Acknowledgments

Inspired by [MiniMax vision-analysis](https://github.com/MiniMax-AI/skills/tree/main/skills/vision-analysis) and [mimo-vision-analysis](https://github.com/Harvey-Will/mimo-vision-analysis).

## License

[MIT](LICENSE)
