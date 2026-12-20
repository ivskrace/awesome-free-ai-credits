# Awesome LLM API 网关与中转平台导航（国内向）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

面向国内开发者的 LLM API 网关、中转分发与多模型聚合平台导航，包含国产 API 平台和开源网关。

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — 国内可直连的 AI 大模型 API 中转站，OpenAI 兼容接口，同时支持 Anthropic `/v1/messages` 与 OpenAI Responses，一个 API Key 调用 35 个模型（OpenAI、Claude、DeepSeek、Kimi、GLM、Grok、MiniMax 等），人民币按量计费（¥1 = 500,000 quota），**新注册赠 ¥0.5 体验额度**。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 配置教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929


## 国内 API 中转与聚合平台

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Tuomi Token | 国内可直连 API 中转，一个 Key 调 35 个模型 | [tuomi.club](https://tuomi.club) |
| 硅基流动 SiliconFlow | 国内模型 API 与推理平台 | [siliconflow.cn](https://siliconflow.cn) |
| 阿里云百炼 | 通义系列模型 API 平台 | [bailian.console.aliyun.com](https://bailian.console.aliyun.com) |
| 火山方舟 | 字节跳动大模型平台 | [www.volcengine.com/product/ark](https://www.volcengine.com/product/ark) |
| 百度千帆 | 百度大模型平台 | [qianfan.cloud.baidu.com](https://qianfan.cloud.baidu.com) |
| 智谱开放平台 | GLM 系列模型 API | [open.bigmodel.cn](https://open.bigmodel.cn) |
| Kimi 开放平台 | 月之暗面模型 API | [platform.moonshot.cn](https://platform.moonshot.cn) |
| DeepSeek 开放平台 | DeepSeek 模型 API | [platform.deepseek.com](https://platform.deepseek.com) |

## 开源网关

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| New API | 开源大模型网关与分发（国产） | [github.com/QuantumNous/new-api](https://github.com/QuantumNous/new-api) |
| One API | 开源 LLM 接口管理与分发（国产） | [github.com/songquanpeng/one-api](https://github.com/songquanpeng/one-api) |
| LiteLLM | 统一多模型调用网关 | [github.com/BerriAI/litellm](https://github.com/BerriAI/litellm) |
| Higress | 云原生 AI 网关（阿里开源） | [github.com/alibaba/higress](https://github.com/alibaba/higress) |
| Portkey Gateway | AI 网关与可观测性 | [github.com/Portkey-AI/gateway](https://github.com/Portkey-AI/gateway) |
| OpenRouter | 海外多模型聚合 | [openrouter.ai](https://openrouter.ai) |

## 热门关键词

`API 中转` `LLM API 网关` `New API` `One API` `LiteLLM` `硅基流动` `阿里云百炼` `火山方舟` `DeepSeek API` `Kimi API` `OpenAI 兼容`

## 国内用户接入 Tuomi Token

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
