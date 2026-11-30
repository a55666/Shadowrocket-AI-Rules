# Shadowrocket-AI-Rules

Public remote rule sets for Shadowrocket.

## Rule files

- [Google.list](https://raw.githubusercontent.com/a55666/Shadowrocket-AI-Rules/main/Google.list) — Google services, Gemini and Google AI
- [GitHub.list](https://raw.githubusercontent.com/a55666/Shadowrocket-AI-Rules/main/GitHub.list) — GitHub, GitHub assets, packages and Copilot
- [GPT.list](https://raw.githubusercontent.com/a55666/Shadowrocket-AI-Rules/main/GPT.list) — ChatGPT, OpenAI and Sora

## Shadowrocket policy groups

Create these policy groups in your main configuration:

```ini
GEMINI策略组 = select, 美国组
GitHub策略组 = select, 美国组
GPT策略组 = select, 美国组
```

Add the following rules near the top of the `[Rule]` section, before broad catch-all rules:

```ini
RULE-SET,https://raw.githubusercontent.com/a55666/Shadowrocket-AI-Rules/main/Google.list,GEMINI策略组
RULE-SET,https://raw.githubusercontent.com/a55666/Shadowrocket-AI-Rules/main/GitHub.list,GitHub策略组
RULE-SET,https://raw.githubusercontent.com/a55666/Shadowrocket-AI-Rules/main/GPT.list,GPT策略组
```

The policy groups above use the existing `美国组` in the user's configuration. These rules do not change other media, China-direct, or final routing policies.
