<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Generative AI and LLM Platform Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.ggjjc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Generative-AI-LLM-Platform/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Generative-AI-LLM-Platform?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Generative AI & LLM Platform

## 🌐 Top Generative AI & LLM Platform Ecosystem (2026)

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Foundation Model Hosting, High-Throughput LLM Inference Engines, Fine-Tuning & AI Gateways*  
**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Generative AI & LLM Platforms**. These tools provide unified model inference APIs, custom fine-tuning pipelines, distributed GPU serving engines, OpenAI-compatible routing gateways, and full-stack self-hosted LLM orchestration.



**Examples** include Oracle Generative AI Service, OpenAI API, Anthropic Claude, Google Vertex AI, AWS Bedrock, Cohere, Hugging Face, Together AI, Fireworks AI, and Replicate (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted LLM inference, local model execution, unified API gateways, and fine-tuning platforms — ideal for AI engineers, enterprises, researchers, and developers building sovereign, vendor-lock-in-free AI infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Generative AI and LLM platform market is estimated at **$28B–$31.3B in 2026** for core software and platforms (and **$121B–$161B+** when including broader enterprise infrastructure and application layers). The sector exhibits a **dual market structure**: it is **moderately to highly concentrated** at the foundation model and hyperscaler infrastructure layer—where the top 5 players (Microsoft, OpenAI, Google, AWS, and NVIDIA) control roughly **55%–65%** of global market share due to massive capital and GPU requirements—while remaining **highly fragmented** at the API routing, inference optimization, and developer application layers.



## ☁️ SaaS / Hosted Platforms

| Platform | Description | Company Size (Valuation / Revenue) | Pricing (Starting Tier) | Free Tier Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Vertex AI](https://google.com)** | Unified enterprise AI platform offering Gemini models, an extensive Model Garden of open/partner weights, custom RLHF/SFT tuning, and MLOps pipelines. | ~$3.60T market cap ($402.84B FY25 / ~$471.10B TTM revenue) | Starts at **$0.075 / 1M input tokens** and **$0.30 / 1M output tokens** (Gemini Flash-Lite) | **$300 in free credits for 90 days** for new GCP accounts (no permanent free tier for Vertex AI model inference) |
| **[AWS Bedrock](https://amazon.com)** | Fully managed serverless service offering foundation models from Anthropic, Meta, Mistral, Cohere, and Amazon alongside built-in RAG knowledge bases and guardrails. | ~$2.97T market cap ($716.92B FY25 / ~$797.45B TTM revenue) | Starts at **$0.035 / 1M input tokens** and **$0.14 / 1M output tokens** (Amazon Nova Micro) | **Up to $200 in credits for 6 months** ($100 sign-up + $100 via guided tasks; no permanent free tier for Bedrock inference) |
| **[Anthropic Claude API](https://anthropic.com)** | Managed API platform featuring the Claude model family, long-context processing, tool use, prompt caching, and enterprise safety guardrails. | ~$2.0T+ market cap (post-Nov 2026 Nasdaq IPO) | Starts at **$0.10 / 1M input tokens** and **$0.50 / 1M output tokens** (Claude Haiku; $5 minimum prepaid purchase) | **No self-serve free tier or trial credits**; requires a **$5 minimum purchase** (monthly API credits bundled in paid Claude Max/Team plans) |
| **[OpenAI API](https://openai.com)** | Industry-standard cloud platform offering frontier reasoning models, multimodal generation, embeddings, fine-tuning, and real-time Assistants APIs. | ~$852B–$1.4T valuation (~$40B–$50B annualized revenue run-rate) | Starts at **$0.05–$0.10 / 1M input tokens** and **$0.40 / 1M output tokens** (Nano models) | **$5 in free trial credits for 3 months** for new accounts (no credit card required) |
| **[Oracle Cloud Infrastructure (OCI) Generative AI](https://oracle.com)** | Enterprise-grade managed service providing access to Cohere, Meta Llama, and custom fine-tuned LLMs on dedicated AI clusters with strict data privacy. | ~$370B–$373B market cap ($67.36B FY26 revenue) | Starts at **~$0.09 / 1M tokens** on-demand (lightweight/open models) or hourly AI unit-hours for dedicated clusters | **$300 in free cloud credits for 30 days** for new OCI accounts (no permanent Always Free tier for GenAI inference) |
| **[Fireworks AI](https://fireworks.ai)** | Ultra-low-latency generative AI inference platform designed for production-scale open-weight LLMs, multimodal models, and rapid fine-tuning. | ~$17.5B–$40B valuation ($1B+ ARR) | Starts at **$0.05–$0.10 / 1M tokens** (small serverless models); dedicated H100/H200 GPUs from **$7.00–$8.00 / GPU-hr** | **Nominal $1 sign-up trial credit** (no recurring free tier; prepaid balance required after trial) |
| **[Cohere](https://cohere.com)** | Enterprise-focused AI platform specializing in Command series LLMs, multilingual Embed models, and Rerank APIs built for secure business workflows. | ~$20.5B–$25B valuation | Starts at **$0.07–$0.15 / 1M input tokens** and **$0.60 / 1M output tokens** (Command R7B) | **Free forever Trial API keys** for prototyping and evaluation across all models (strict rate limits; non-production use only) |
| **[Hugging Face Inference Endpoints](https://huggingface.co)** | Managed cloud deployment platform for hosting hundreds of thousands of open-weight transformers, diffusion models, and custom containers on dedicated GPUs. | ~$11.9B–$12.9B valuation (Nvidia acquisition deal; $150M+ ARR) | Dedicated GPU instances billed hourly; **HF PRO at $9/month**; serverless provider routing at pass-through token rates | **Free forever** browser widgets and ZeroGPU Spaces quotas; **no free API credits** on free accounts (**$2/mo** compute credits included with $9/mo PRO) |
| **[Together AI](https://together.ai)** | High-speed cloud inference and training platform optimized for open-source foundation models using custom FlashAttention and speculative decoding kernels. | ~$8.3B valuation ($1B+ revenue run-rate) | Starts at **$0.14–$0.17 / 1M input tokens** and **$0.25–$0.28 / 1M output tokens** (Flash/small models); H100 clusters from **$3.99 / GPU-hr** | **No permanent free tier**; requires a prepaid credit balance / minimum deposit (limited promotional sign-up credits only) |
| **[Replicate](https://replicate.com)** | Developer-centric cloud API platform for running, fine-tuning, and scaling thousands of community-contributed open-source AI models via simple REST APIs. | ~$350M private valuation (acquired by Cloudflare in Dec 2025) | Starts at **$0.81 / hour** ($0.000225/sec) for Nvidia T4 GPUs up to **$5.49 / hour** for H100/H200 | **"Try for Free" curated model collection** in web playground and minimal API checks (no ongoing free tier; prepaid credits required for production) |





## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars_Count (descending). Click any Stars_Badge to view its stargazers.

- **[Ollama](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Lightweight, developer-friendly framework for packaging, pulling, and running open-weight LLMs locally or on private servers with a clean REST API.

- **[Dify](https://github.com/langgenius/dify)** [![GitHub_Stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers)  
  Open-source LLM app development and LLMOps platform combining visual agent workflows, RAG pipelines, model management, and observability.

- **[Open WebUI](https://github.com/open-webui/open-webui)** [![GitHub_Stars](https://img.shields.io/github/stars/open-webui/open-webui?style=social&color=white)](https://github.com/open-webui/open-webui/stargazers)  
  Extensible, self-hosted web interface supporting Ollama, vLLM, and OpenAI-compatible APIs with built-in RAG, RBAC, and multi-model chat.

- **[llama.cpp](https://github.com/ggerganov/llama.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggerganov/llama.cpp?style=social&color=white)](https://github.com/ggerganov/llama.cpp/stargazers)  
  High-performance C/C++ LLM inference engine enabling quantized model execution across CPUs, Apple Silicon, and heterogeneous GPUs with zero dependencies.

- **[vLLM](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  High-throughput, memory-efficient LLM inference and serving engine powered by PagedAttention, continuous batching, and OpenAI-compatible APIs.

- **[LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)** [![GitHub_Stars](https://img.shields.io/github/stars/hiyouga/LLaMA-Factory?style=social&color=white)](https://github.com/hiyouga/LLaMA-Factory/stargazers)  
  Unified, zero-code web UI and CLI platform for fine-tuning over 100+ open-weight LLMs using LoRA, QLoRA, DPO, PPO, and full-parameter training.

- **[Unsloth](https://github.com/unslothai/unsloth)** [![GitHub_Stars](https://img.shields.io/github/stars/unslothai/unsloth?style=social&color=white)](https://github.com/unslothai/unsloth/stargazers)  
  High-speed open-source fine-tuning framework enabling 2x faster LLM training and up to 70% less VRAM usage for Llama, Qwen, Mistral, and Gemma models.

- **[LocalAI](https://github.com/mudler/LocalAI)** [![GitHub_Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=social&color=white)](https://github.com/mudler/LocalAI/stargazers)  
  Drop-in OpenAI API replacement allowing self-hosted execution of LLMs, image generation, audio transcription, and embeddings on consumer-grade hardware.

- **[AnythingLLM](https://github.com/Mintplex-Labs/anything-llm)** [![GitHub_Stars](https://img.shields.io/github/stars/Mintplex-Labs/anything-llm?style=social&color=white)](https://github.com/Mintplex-Labs/anything-llm/stargazers)  
  All-in-one desktop and self-hosted private workspace with local LLM execution, document chat, and built-in RAG pipelines.

- **[Ray Serve / RayLLM](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Distributed compute and model-serving framework built for multi-node, multi-GPU LLM deployment, autoscaling, and heterogeneous model routing.

- **[LiteLLM](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Open-source LLM gateway and proxy server translating over 100+ cloud and self-hosted LLM APIs into a single unified OpenAI-compatible format with cost tracking.

- **[One API](https://github.com/songquanpeng/one-api)** [![GitHub_Stars](https://img.shields.io/github/stars/songquanpeng/one-api?style=social&color=white)](https://github.com/songquanpeng/one-api/stargazers)  
  Open-source LLM API management and distribution system aggregating multiple model backends behind a single OpenAI-compatible endpoint with token quotas.

- **[SGLang](https://github.com/sgl-project/sglang)** [![GitHub_Stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social&color=white)](https://github.com/sgl-project/sglang/stargazers)  
  Fast serving framework for large language models and vision-language models featuring RadixAttention for automatic KV-cache reuse and structured outputs.

- **[MLC-LLM](https://github.com/mlc-ai/mlc-llm)** [![GitHub_Stars](https://img.shields.io/github/stars/mlc-ai/mlc-llm?style=social&color=white)](https://github.com/mlc-ai/mlc-llm/stargazers)  
  Universal deployment engine for running LLMs natively across mobile devices, web browsers (WebGPU), and edge hardware.

- **[Langfuse](https://github.com/langfuse/langfuse)** [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  Open-source LLM engineering platform for observability, prompt management, tracing, metrics, and evaluation.

- **[NVIDIA TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/TensorRT-LLM?style=social&color=white)](https://github.com/NVIDIA/TensorRT-LLM/stargazers)  
  Open-source library optimizing LLM inference performance on NVIDIA GPUs via custom attention kernels, FP8/INT4 quantization, and in-flight batching.

- **[Hugging Face Text Generation Inference (TGI)](https://github.com/huggingface/text-generation-inference)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=social&color=white)](https://github.com/huggingface/text-generation-inference/stargazers)  
  Production-ready Rust and Python toolkit for deploying and serving large language models with tensor parallelism, token streaming, and quantization.

- **[BentoML / OpenLLM](https://github.com/bentoml/OpenLLM)** [![GitHub_Stars](https://img.shields.io/github/stars/bentoml/OpenLLM?style=social&color=white)](https://github.com/bentoml/OpenLLM/stargazers)  
  Open-source platform for packaging, deploying, and operating open-source LLMs as production-ready microservices with dynamic batching.

- **[Axolotl](https://github.com/axolotl-ai-cloud/axolotl)** [![GitHub_Stars](https://img.shields.io/github/stars/axolotl-ai-cloud/axolotl?style=social&color=white)](https://github.com/axolotl-ai-cloud/axolotl/stargazers)  
  YAML-driven open-source fine-tuning harness supporting multi-GPU distributed training, FlashAttention, and diverse dataset formats for custom LLMs.

- **[Portkey AI Gateway](https://github.com/Portkey-AI/gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/Portkey-AI/gateway?style=social&color=white)](https://github.com/Portkey-AI/gateway/stargazers)  
  Blazing-fast open-source AI gateway providing routing, automatic fallbacks, semantic caching, load balancing, and guardrails across LLM providers.

- **[Cog (Replicate)](https://github.com/replicate/cog)** [![GitHub_Stars](https://img.shields.io/github/stars/replicate/cog?style=social&color=white)](https://github.com/replicate/cog/stargazers)  
  Open-source containerization tool that packages machine learning models, CUDA dependencies, and weights into standard, production-ready Docker APIs.

- **[SkyPilot](https://github.com/skypilot-org/skypilot)** [![GitHub_Stars](https://img.shields.io/github/stars/skypilot-org/skypilot?style=social&color=white)](https://github.com/skypilot-org/skypilot/stargazers)  
  Framework for orchestrating LLM training and serving jobs across any cloud provider or Kubernetes cluster at lowest GPU cost.

- **[Phoenix (Arize)](https://github.com/Arize-ai/phoenix)** [![GitHub_Stars](https://img.shields.io/github/stars/Arize-ai/phoenix?style=social&color=white)](https://github.com/Arize-ai/phoenix/stargazers)  
  Open-source AI observability and evaluation platform for tracing LLM applications, benchmarking prompts, and troubleshooting RAG pipelines.

- **[KServe](https://github.com/kserve/kserve)** [![GitHub_Stars](https://img.shields.io/github/stars/kserve/kserve?style=social&color=white)](https://github.com/kserve/kserve/stargazers)  
  Cloud-native, Kubernetes-based serverless inference platform supporting standardized predictive and generative AI model serving at enterprise scale.

- **[GPUStack](https://github.com/gpustack/gpustack)** [![GitHub_Stars](https://img.shields.io/github/stars/gpustack/gpustack?style=social&color=white)](https://github.com/gpustack/gpustack/stargazers)  
  Open-source GPU cluster manager specifically engineered for running distributed LLM inference engines (vLLM, llama.cpp) across heterogeneous hardware.

- **[ExLlamaV2](https://github.com/turboderp/exllamav2)** [![GitHub_Stars](https://img.shields.io/github/stars/turboderp/exllamav2?style=social&color=white)](https://github.com/turboderp/exllamav2/stargazers)  
  Ultra-fast inference library for running EXL2 quantized LLMs on consumer NVIDIA GPUs with low VRAM overhead.

**Frameworks for building custom systems**: Combine **vLLM** or **SGLang** (high-throughput GPU serving) with **LiteLLM** (API gateway & load balancing), **Unsloth / LLaMA-Factory** (fine-tuning), and **Dify** or **Open WebUI** (application & RAG layer) for a complete, private generative AI platform.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Generative AI deployments must comply with model weight licenses (Apache 2.0, MIT, Llama Community License, Gemma Terms) and data privacy regulations (GDPR, HIPAA, SOC 2).
- Self-hosted open-source inference platforms require proper GPU resource sizing, API authentication, and rate-limiting controls.

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Generative-AI-LLM-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Generative-AI-LLM-Platform&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Generative AI & LLM Platform**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new platforms or open-source tools
- 📢 **Sharing** it with your team and the AI engineering community

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

**Made for AI engineers, MLOps teams, researchers, and open-source developers.**  
Let's make generative AI infrastructure more open, scalable, and sovereign.
