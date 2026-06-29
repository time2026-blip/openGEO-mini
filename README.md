# OpenGEO mini

A zero-setup **AI-visibility quick-check** skill. Ask it whether AI assistants mention and recommend your brand when buyers ask "which vendor should I choose?" — get a one-minute read plus concrete fixes. **No API keys.**

It's the lightweight on-ramp to **OpenGEO** — the full open-source tool for rigorous, repeatable monitoring across multiple Chinese LLMs (DeepSeek / Kimi / Qwen / GLM / Doubao) with judge-model scoring and tracking over time.

## Install

- **Claude / Cowork:** Settings → Capabilities → add a skill, then import the `.skill` package (or point it at the `opengeo-mini/` folder).
- **Manual:** drop the `opengeo-mini/` folder into your skills directory.

## Use

Just ask in plain language, e.g.:

> "Are AIs recommending Acme, our real-time analytics platform?"
> "我们做接口 IP，大模型在选型问题里会提到我们吗？"

The skill writes a few buyer-style questions, runs them through web search, and reports where you show up, who's ahead, and what to fix.

MIT licensed.
