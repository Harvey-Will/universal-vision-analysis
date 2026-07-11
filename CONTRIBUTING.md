# Contributing to Universal Vision Analysis

Thank you for your interest in contributing!

## Ways to Contribute

- **Report issues** — Found a bug or have a feature request? Open an issue on GitHub.
- **Submit changes** — Fork the repo, create a branch, make your changes, and open a PR.

## Adding a New Provider

To add support for a new multimodal model provider:

1. Add the provider to the suggestions table in **Step 0.3** of SKILL.md
2. If the provider uses a non-standard API format, add format handling in **Step 3**
3. Test with the `debug` mode to verify connectivity
4. Update README.md and README_zh.md with the new provider

## Adding a New Analysis Mode

1. Add a row to the **Analysis Modes** table in SKILL.md (name, use case, max_tokens, temperature)
2. Add a trigger rule to the **Auto-select mode** table in Step 1
3. Add an output format template in Step 4
4. Update README.md and README_zh.md modes tables and examples

## Improving Prompts

When improving prompts for existing modes, explain **why** the change is better:

```
# Before
"Extract all text from this image."

# After
"Extract all text from this image verbatim, preserving line breaks and formatting."
# Why: Preserving structure makes OCR output more useful for downstream processing.
```

## Guidelines

- Keep SKILL.md under 500 lines
- Use imperative form in instructions
- Explain "why" not just "what"
- No hardcoded credentials — all secrets go through config.json
- Zero external dependencies — only Python standard library
