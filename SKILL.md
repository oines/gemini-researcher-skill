---
name: gemini-researcher
description: Use Gemini CLI as a dedicated web-research worker for deep research, quick summaries, comparisons, ranked lists, and forced-search queries. Trigger this whenever the user asks to "用 Gemini 搜", "联网搜", "深度研究", "做对比", "列清单", or wants Google-style web-backed answers via Gemini.
---

# Gemini Researcher Skill

一个专门把 `gemini` CLI 用成“搜索研究员”的技能。

## When to use

以下场景优先用本技能：
- 用户明确说“用 Gemini 搜一下 / 联网搜一下”
- 要“深度研究某主题”
- 要“对比 A vs B”
- 要“列清单/Top N”
- 要“强制联网搜索”

## Command entrypoint

- Script: `bin/gemini-researcher`

## Modes

- `deep <topic>`：深度研究（长文 markdown）
- `summary <url-or-topic>`：快速摘要
- `compare <A vs B>`：对比分析
- `list <topic> [N]`：列表整理
- `run <prompt>`：自定义 prompt
- `--search <query>`：强制联网搜（简洁输出）

## Output style defaults

- 先结论，后证据
- 有争议信息要标注“不确定点”
- 默认中文输出（除非用户指定其他语言）

## Notes

- 本技能依赖本机已安装并可用的 `gemini` CLI。
- 若遇到认证问题，先让用户完成一次 `gemini` 交互登录。
