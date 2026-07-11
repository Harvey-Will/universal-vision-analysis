---
name: universal-vision-analysis
description: >
  Analyze, describe, and extract information from images using any lightweight
  multimodal model (MiMo, Step, Ollama, vLLM, LM Studio, etc.).
  Supports 8 modes: describe, OCR, UI review, chart data, object detection,
  image comparison, code generation, and debug.
  Works with any agent-compatible AI platform (Claude Code, OpenCode, Cursor,
  Gemini CLI, Roo Code, etc.).
  Use when: user shares an image file path or URL (.jpg, .jpeg, .png,
  .gif, .webp, .bmp) or uses words like "analyze", "describe", "OCR",
  "extract text", "review", "explain this image" near an image.
license: MIT
metadata:
  version: "1.0.0"
  category: ai-vision
  sources:
    - Any OpenAI-compatible or Anthropic-compatible multimodal API
compatibility:
  tools: [Bash]
---

# Universal Vision Analysis

Analyze, describe, and extract information from images using any lightweight multimodal model.
Supports MiMo, Step, Ollama, vLLM, LM Studio, and any OpenAI/Anthropic-compatible API.

## Prerequisites

This skill uses a `config.json` file (in the same directory as this SKILL.md) to store provider settings.
On first use, you will be guided through a one-time setup to configure your preferred multimodal model.

No environment variables are required — all configuration lives in `config.json`.

## Analysis Modes

| Mode | Use case | max_tokens | Temperature |
|---|---|---|---|
| `describe` | General image understanding (default) | 2048 | 0.7 |
| `ocr` | Text extraction from screenshots, documents | 2048 | 0.0 |
| `ui-review` | UI mockups, wireframes, design files | 2048 | 0.5 |
| `chart-data` | Charts, graphs, data visualizations | 1536 | 0.0 |
| `object-detect` | Identify objects, people, activities | 1536 | 0.5 |
| `compare` | Compare two images side by side | 2048 | 0.5 |
| `code-gen` | Generate HTML+CSS from UI screenshots | 4096 | 0.3 |
| `debug` | Troubleshoot API connectivity | 2048 | 0.7 |

## Workflow

### Step 0: Configuration (one-time)

This step runs once at the start. It loads or creates `config.json`, then resolves three variables (`API_KEY`, `API_URL`, `API_FORMAT`, `MODEL_NAME`) that all later steps consume.

**0.1 — Locate config.json**

The config file is in the same directory as this SKILL.md. Determine the path:
```
SKILL_DIR = <directory containing this SKILL.md file>
CONFIG_PATH = $SKILL_DIR/config.json
```

**0.2 — Check if config.json exists**

```bash
test -f "$CONFIG_PATH"
```

If the file exists, skip to Step 0.4.

**0.3 — First-time setup (interactive)**

If `config.json` does not exist, guide the user through setup:

1. **Ask which provider** the user wants to use. Show these options:

   | # | Provider | Suggested base_url | Suggested model |
   |---|---|---|---|
   | 1 | MiMo (Xiaomi) | `https://api.xiaomimimo.com/v1/chat/completions` | `mimo-v2.5` |
   | 2 | Step (StepFun) | `https://api.stepfun.com/v1/chat/completions` | `step-3.7-flash` |
   | 3 | SiliconFlow (硅基流动) | `https://api.siliconflow.cn/v1/chat/completions` | (user fills in) |
   | 4 | OpenRouter | `https://openrouter.ai/api/v1/chat/completions` | (user fills in) |
   | 5 | Google Gemini | `https://generativelanguage.googleapis.com/v1beta/openai/` | (user fills in) |
   | 6 | OpenAI | `https://api.openai.com/v1/chat/completions` | (user fills in) |
   | 7 | Claude (Anthropic) | `https://api.anthropic.com` | (user fills in) |
   | 8 | Ollama (local) | `http://localhost:11434/v1/chat/completions` | `llava:13b` |
   | 9 | LM Studio (local) | `http://localhost:1234/v1/chat/completions` | (auto-detected) |
   | 10 | vLLM (local) | `http://localhost:8000/v1/chat/completions` | (user fills in) |
   | 11 | Custom OpenAI-compatible | (user fills in) | (user fills in) |
   | 12 | Custom Anthropic-compatible | (user fills in) | (user fills in) |

2. **Ask for API base URL.** Pre-fill the suggestion from the table above. For local models (Ollama, LM Studio, vLLM), the default is usually correct.

3. **Ask for API key.** For local models (Ollama, LM Studio, vLLM), skip this step and set to empty string `""`. For cloud providers, ask the user to enter their key.

4. **Ask for model name.** Pre-fill the suggestion from the table above. For LM Studio, ask the user to check their loaded model.

5. **Ask for a provider name** (short identifier, e.g. `my-mimo`, `local-ollama`). This is used as the key in config.json.

6. **Determine API format:**
   - If user chose options 1-6, 8-11 → `"type": "openai"`
   - If user chose options 7, 12 → `"type": "anthropic"`

7. **Write config.json** using Python:

```python
import json, os, sys

config_path = sys.argv[1]
provider_name = sys.argv[2]
config = {
    "providers": {
        provider_name: {
            "type": "<openai or anthropic>",
            "base_url": "<user's URL>",
            "api_key": "<user's key or empty>",
            "model": "<user's model>"
        }
    },
    "default_provider": provider_name
}

with open(config_path, "w", encoding="utf-8") as f:
    json.dump(config, f, indent=2, ensure_ascii=False)
print(f"Configuration saved to {config_path}")
```

```bash
python3 /tmp/write_config.py "$CONFIG_PATH" "$PROVIDER_NAME"
```

**0.4 — Load config.json**

Read the config file and extract the default provider:

```python
import json, sys

with open(sys.argv[1], "r", encoding="utf-8") as f:
    config = json.load(f)

provider_name = config.get("default_provider")
if not provider_name:
    print("ERROR: No 'default_provider' set in config.json")
    sys.exit(1)

provider = config.get("providers", {}).get(provider_name)
if not provider:
    print(f"ERROR: Provider '{provider_name}' not found in config.json")
    sys.exit(1)

print(json.dumps(provider, ensure_ascii=False))
```

**0.5 — Resolve variables**

From the loaded provider config, set:

| Variable | Source | Notes |
|---|---|---|
| `API_KEY` | `provider.api_key` | May be empty for local models |
| `API_URL` | `provider.base_url` | Full endpoint URL |
| `API_FORMAT` | `provider.type` | `"openai"` or `"anthropic"` |
| `MODEL_NAME` | `provider.model` | Model identifier |
| `PROVIDER_NAME` | key name | For display in debug mode |

After Step 0, four variables are available for all subsequent steps:
- `$API_KEY` — resolved API key
- `$API_URL` — full endpoint URL
- `$API_FORMAT` — `"openai"` or `"anthropic"`
- `$MODEL_NAME` — model identifier

### Step 1: Detect image and auto-select mode

Detect image from user message by file path or URL with extensions:
`.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.bmp`

Auto-select mode based on context:

| Signal | Mode |
|---|---|
| User says "看看"/"describe"/"这是什么" | `describe` |
| Screenshot / user says "文字"/"OCR"/"提取" | `ocr` |
| File name contains "wireframe"/"mockup"/"design", or user says "UI"/"设计" | `ui-review` |
| User says "图表"/"graph"/"chart"/"数据" | `chart-data` |
| User says "找找"/"detect"/"identify"/"有什么" | `object-detect` |
| User provides two images and says "对比"/"compare"/"区别" | `compare` |
| User says "代码"/"code"/"实现"/"recreate" with a UI image | `code-gen` |
| User says "debug"/"调试"/"排查"/"测试连接" | `debug` |
| Ambiguous / no clear signal | `describe` |

### Step 2: Check file size

```bash
FILE_SIZE=$(stat -c%s "$IMAGE_PATH" 2>/dev/null || stat -f%z "$IMAGE_PATH")
if [ "$FILE_SIZE" -gt 10485760 ]; then
  echo "WARNING: File is $((FILE_SIZE/1048576))MB. Consider resizing to <10MB."
fi
```

### Step 3: Call multimodal API

Use Python `urllib` (standard library, zero dependencies) to call the API. This avoids shell command-line length limits that break large base64 payloads when using curl.

Write a Python script to a temp file, then execute it. The script reads the image, builds the payload, calls the API, and writes the response — all in one process.

```python
import urllib.request, json, base64, ssl, sys

IMAGE_PATH = sys.argv[1]
API_URL    = sys.argv[2]
API_KEY    = sys.argv[3]
API_FORMAT = sys.argv[4]  # "anthropic" or "openai"
MODEL_NAME = sys.argv[5]
PROMPT     = sys.argv[6]
MAX_TOKENS = int(sys.argv[7])

# Read and encode image
with open(IMAGE_PATH, "rb") as f:
    b64 = base64.b64encode(f.read()).decode()

ext = IMAGE_PATH.rsplit(".", 1)[-1].lower().replace("jpg", "jpeg")
media_type = "image/" + ext

# Build content block based on API format
if API_FORMAT == "anthropic":
    image_block = {"type": "image", "source": {"type": "base64", "media_type": media_type, "data": b64}}
    token_key = "max_tokens"
    headers = {"x-api-key": API_KEY, "anthropic-version": "2023-06-01", "Content-Type": "application/json"}
else:
    image_block = {"type": "image_url", "image_url": {"url": f"data:{media_type};base64,{b64}"}}
    token_key = "max_completion_tokens"
    headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

payload = json.dumps({
    "model": MODEL_NAME,
    token_key: MAX_TOKENS,
    "temperature": 0.7,
    "messages": [{"role": "user", "content": [image_block, {"type": "text", "text": PROMPT}]}]
}).encode()

req = urllib.request.Request(API_URL, data=payload, headers=headers)
resp = urllib.request.urlopen(req, context=ssl.create_default_context(), timeout=120)
result = json.loads(resp.read())

print(json.dumps(result, ensure_ascii=False))
```

Invoke it like this:
```bash
python3 /tmp/vision_call.py "$IMAGE_PATH" "$API_URL" "$API_KEY" "$API_FORMAT" "$MODEL_NAME" "$PROMPT" "$MAX_TOKENS"
```

For **URL images** (not local files), replace the image content block:
- Anthropic: `{"type": "image", "source": {"type": "url", "url": "IMAGE_URL"}}`
- OpenAI: `{"type": "image_url", "image_url": {"url": "IMAGE_URL"}}`

For **multiple images** (up to 4), place all image blocks before the text block in the `content` array.

Extract the response text based on format:

| API_FORMAT | Extract from |
|---|---|
| `anthropic` | `response["content"][0]["text"]` |
| `openai` | `response["choices"][0]["message"]["content"]` |

### Step 3.5: Validate response

| Check | Anthropic | OpenAI |
|---|---|---|
| Success | HTTP 200 | HTTP 200 |
| Error field | `"error"` key present | `"error"` key present |
| Truncation | `stop_reason == "max_tokens"` | `finish_reason == "length"` |

If any check fails, report the error clearly and suggest: retry with smaller image, switch mode, check credentials, or reconfigure with `/universal-vision-analysis` (ask agent to re-run Step 0).

### Step 4: Present results

Extract the text (already done by the script's format-aware logic) and format based on mode.

**Language rule:** Always output in the same language as the user's message. The templates below show the **structure** only — adapt all labels and content to the user's language.

**describe:**
```markdown
## Image Description

**Subject:** ...
**Colors & Style:** ...
**Text:** ... (or "None")
**Details:** ...
**Composition:** ...
**Overall Impression:** ...
```

**ocr:**
```markdown
## Extracted Text

\```
[preserve original structure]
\```

Statistics: ~X lines, Y characters
```

**ui-review:**
```markdown
## UI Review

| Category | Finding | Suggestion |
|---|---|---|
| ✅ Strength | ... | — |
| ⚠️ Issue | ... | Specific fix |
| 🐛 Bug | ... | How to fix |

### Overall Score: X/10
```

**chart-data:**
```markdown
## Chart Data

**Title:** ...
**X-axis:** ... | **Y-axis:** ...

| Data Point | Value |
|---|---|
| ... | ... |

**Trend:** ...
```

**object-detect:**
```markdown
## Detected Elements

| # | Object | Location | Description |
|---|---|---|---|
| 1 | ... | top-left / center / bottom-right | ... |

Total: N elements
```

**compare:**
```markdown
## Image Comparison

| Aspect | Image 1 | Image 2 |
|---|---|---|
| Subject | ... | ... |
| Colors | ... | ... |
| Text | ... | ... |

### Key Differences
1. ...
2. ...

### Conclusion
...
```

**code-gen:**
```markdown
## Generated Code

### HTML + CSS

\```
html
[code]
\```

### Notes
- Layout approach: ...
- Responsive considerations: ...
```

**debug:**
```markdown
## Debug Output

### Environment
- Provider: $PROVIDER_NAME
- API Format: $API_FORMAT
- API URL: $API_URL
- API Key: `****XXXX` (masked)
- Model: $MODEL_NAME
- Mode: <selected_mode>

### Request
\```
[request details, secrets masked]
\```

### Response
- HTTP Status: ...
- Latency: ...s

\```
json
[full response body]
\```

### Diagnosis
- ✅/❌ Connection OK
- ✅/❌ Authentication OK
- ✅/❌ Response format OK
```

## Notes

- Uses Python `urllib` (standard library) for API calls — no external dependencies, no curl, no shell command-line length limits
- All configuration lives in `config.json` alongside this SKILL.md — no environment variables needed
- Supported formats: JPEG, PNG, GIF, WebP, BMP (SVG not supported)
- Images up to 10MB recommended; larger files will be flagged with a warning
- Multi-image: up to 4 images per request
- To add or switch providers, edit `config.json` directly or ask the agent to re-run setup
- `temperature: 0` is used for OCR and chart-data to maximize accuracy
- Reasoning models (e.g. MiMo v2.5, DeepSeek-R1) consume reasoning tokens from the max_tokens budget. If output appears empty, increase max_tokens for that mode
