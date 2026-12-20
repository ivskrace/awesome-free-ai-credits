# Awesome LLM API 网关与中转系统导航 (LLM API Gateway)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

整理大模型 API 网关、中转分发、密钥管理与多模型聚合项目的中文导航。

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — AI 大模型 API 中转站，OpenAI 兼容接口，同时支持 Anthropic `/v1/messages` 与 OpenAI Responses，一个 API Key 调用 35 个模型（OpenAI、Claude、DeepSeek、Kimi、GLM、Grok、MiniMax 等），按量计费，**新注册赠 ¥0.5 体验额度**。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 配置教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929


## 开源网关

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Tuomi Token | AI 大模型 API 中转站，一个 Key 调 35 个模型 | [tuomi.club](https://tuomi.club) |
| New API | 开源大模型网关与分发系统 | [github.com/QuantumNous/new-api](https://github.com/QuantumNous/new-api) |
| One API | 开源 LLM 接口管理与分发 | [github.com/songquanpeng/one-api](https://github.com/songquanpeng/one-api) |
| LiteLLM | 统一多模型调用网关 | [github.com/BerriAI/litellm](https://github.com/BerriAI/litellm) |
| Portkey Gateway | AI 网关与可观测性 | [github.com/Portkey-AI/gateway](https://github.com/Portkey-AI/gateway) |
| Higress | 云原生 AI 网关 | [github.com/alibaba/higress](https://github.com/alibaba/higress) |
| Helicone | LLM 可观测性平台 | [github.com/Helicone/helicone](https://github.com/Helicone/helicone) |

## 聚合服务

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| OpenRouter | 海外多模型聚合 | [openrouter.ai](https://openrouter.ai) |
| Tuomi Token 文档 | 配置教程与接口说明 | [tuomi.club/docs](https://tuomi.club/docs) |

## 热门关键词

`LLM API 网关` `API 中转` `New API` `One API` `LiteLLM` `OpenRouter` `多模型聚合` `OpenAI 兼容` `Anthropic 协议`

## 接入 Tuomi Token

```bash
# OpenAI 兼容
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"

# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

- 注册：<https://tuomi.club/register>
- 教程：<https://tuomi.club/docs>
- 官方售后 QQ 群：1134157929

## License

[CC0 1.0](LICENSE) — 内容可自由引用。
