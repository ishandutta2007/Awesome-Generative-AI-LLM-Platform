# Awesome-Generative-AI-LLM-Platform
# Awesome-Generative-AI-LLM-Platform

# Top Generative AI & LLM Platform Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Foundation Model Hosting, High-Throughput LLM Inference Engines, Fine-Tuning & AI Gateways*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Generative AI & LLM Platforms**. These tools provide unified model inference APIs, custom fine-tuning pipelines, distributed GPU serving engines, OpenAI-compatible routing gateways, and full-stack self-hosted LLM orchestration.

**Examples** include Oracle Generative AI Service, OpenAI API, Anthropic Claude, Google Vertex AI, AWS Bedrock, Cohere, Hugging Face, Together AI, Fireworks AI, and Replicate (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted LLM inference, local model execution, unified API gateways, and fine-tuning platforms — ideal for AI engineers, enterprises, researchers, and developers building sovereign, vendor-lock-in-free AI infrastructure.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Cloud Infrastructure (OCI) Generative AI](https://oracle.com)**  
  Enterprise-grade managed service providing access to Cohere, Meta Llama, and custom fine-tuned LLMs on dedicated AI clusters with strict data privacy.

- **[OpenAI API](https://openai.com)**  
  Industry-standard cloud platform offering frontier reasoning models, multimodal generation, embeddings, fine-tuning, and real-time Assistants APIs.

- **[Anthropic Claude API](https://anthropic.com)**  
  Managed API platform featuring the Claude model family, long-context processing, tool use, prompt caching, and enterprise safety guardrails.

- **[Google Cloud Vertex AI](https://google.com)**  
  Unified enterprise AI platform offering Gemini models, an extensive Model Garden of open/partner weights, custom RLHF/SFT tuning, and MLOps pipelines.

- **[AWS Bedrock](https://amazon.com)**  
  Fully managed serverless service offering foundation models from Anthropic, Meta, Mistral, Cohere, and Amazon alongside built-in RAG knowledge bases and guardrails.

- **[Cohere](https://cohere.com)**  
  Enterprise-focused AI platform specializing in Command series LLMs, multilingual Embed models, and Rerank APIs built for secure business workflows.

- **[Hugging Face Inference Endpoints](https://huggingface.co)**  
  Managed cloud deployment platform for hosting hundreds of thousands of open-weight transformers, diffusion models, and custom containers on dedicated GPUs.

- **[Together AI](https://together.ai)**  
  High-speed cloud inference and training platform optimized for open-source foundation models using custom FlashAttention and speculative decoding kernels.

- **[Fireworks AI](https://fireworks.ai)**  
  Ultra-low-latency generative AI inference platform designed for production-scale open-weight LLMs, multimodal models, and rapid fine-tuning.

- **[Replicate](https://replicate.com)**  
  Developer-centric cloud API platform for running, fine-tuning, and scaling thousands of community-contributed open-source AI models via simple REST APIs.


## Open-Source GitHub Projects

- **[vLLM](https://github.com)**  
  High-throughput, memory-efficient LLM inference and serving engine powered by PagedAttention, continuous batching, and OpenAI-compatible APIs.

- **[Ollama](https://github.com)**  
  Lightweight, developer-friendly framework for packaging, pulling, and running open-weight LLMs locally or on private servers with a clean REST API.

- **[llama.cpp](https://github.com)**  
  High-performance C/C++ LLM inference engine enabling quantized model execution across CPUs, Apple Silicon, and heterogeneous GPUs with zero dependencies.

- **[SGLang](https://github.com)**  
  Fast serving framework for large language models and vision-language models featuring RadixAttention for automatic KV-cache reuse and structured outputs.

- **[Hugging Face Text Generation Inference (TGI)](https://github.com)**  
  Production-ready Rust and Python toolkit for deploying and serving large language models with tensor parallelism, token streaming, and quantization.

- **[NVIDIA TensorRT-LLM](https://github.com)**  
  Open-source library optimizing LLM inference performance on NVIDIA GPUs via custom attention kernels, FP8/INT4 quantization, and in-flight batching.

- **[LiteLLM](https://github.com)**  
  Open-source LLM gateway and proxy server translating over 100+ cloud and self-hosted LLM APIs into a single unified OpenAI-compatible format with cost tracking.

- **[LocalAI](https://github.com)**  
  Drop-in OpenAI API replacement allowing self-hosted execution of LLMs, image generation, audio transcription, and embeddings on consumer-grade hardware.

- **[Dify](https://github.com)**  
  Open-source LLM app development and LLMOps platform combining visual agent workflows, RAG pipelines, model management, and observability.

- **[Open WebUI](https://github.com)**  
  Extensible, self-hosted web interface supporting Ollama, vLLM, and OpenAI-compatible APIs with built-in RAG, RBAC, and multi-model chat.

- **[Ray Serve / RayLLM](https://github.com)**  
  Distributed compute and model-serving framework built for multi-node, multi-GPU LLM deployment, autoscaling, and heterogeneous model routing.

- **[KServe](https://github.com)**  
  Cloud-native, Kubernetes-based serverless inference platform supporting standardized predictive and generative AI model serving at enterprise scale.

- **[BentoML / OpenLLM](https://github.com)**  
  Open-source platform for packaging, deploying, and operating open-source LLMs as production-ready microservices with dynamic batching.

- **[GPUStack](https://github.com)**  
  Open-source GPU cluster manager specifically engineered for running distributed LLM inference engines (vLLM, llama.cpp) across heterogeneous hardware.

- **[Cog (Replicate)](https://github.com)**  
  Open-source containerization tool that packages machine learning models, CUDA dependencies, and weights into standard, production-ready Docker APIs.

- **[Unsloth](https://github.com)**  
  High-speed open-source fine-tuning framework enabling 2x faster LLM training and up to 70% less VRAM usage for Llama, Qwen, Mistral, and Gemma models.

- **[LLaMA-Factory](https://github.com)**  
  Unified, zero-code web UI and CLI platform for fine-tuning over 100+ open-weight LLMs using LoRA, QLoRA, DPO, PPO, and full-parameter training.

- **[Axolotl](https://github.com)**  
  YAML-driven open-source fine-tuning harness supporting multi-GPU distributed training, FlashAttention, and diverse dataset formats for custom LLMs.

- **[Portkey AI Gateway](https://github.com)**  
  Blazing-fast open-source AI gateway providing routing, automatic fallbacks, semantic caching, load balancing, and guardrails across LLM providers.

- **[One API](https://github.com)**  
  Open-source LLM API management and distribution system aggregating multiple model backends behind a single OpenAI-compatible endpoint with token quotas.

### Additional Strong Open-Source Options

- **[LM Studio / AnythingLLM](https://github.com)** for all-in-one desktop and self-hosted private workspaces with local LLM and document chat.
- **[TabbyAPI / ExLlamaV2](https://github.com)** for ultra-fast EXL2 quantized inference on consumer NVIDIA GPUs.
- **[MLC-LLM](https://github.com)** for universal deployment of LLMs natively across mobile devices, web browsers (WebGPU), and edge hardware.
- **[SkyPilot](https://github.com)** for orchestrating LLM training and serving jobs across any cloud provider or Kubernetes cluster at lowest GPU cost.
- **[Phoenix (Arize) & Langfuse](https://github.com)** for open-source LLM observability, prompt management, tracing, and evaluation.

**Frameworks for building custom systems**: Combine **vLLM** or **SGLang** (high-throughput GPU serving) with **LiteLLM** (API gateway & load balancing), **Unsloth / LLaMA-Factory** (fine-tuning), and **Dify** or **Open WebUI** (application & RAG layer) for a complete, private generative AI platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Generative AI deployments must comply with model weight licenses (Apache 2.0, MIT, Llama Community License, Gemma Terms) and data privacy regulations (GDPR, HIPAA, SOC 2).
- Self-hosted open-source inference platforms require proper GPU resource sizing, API authentication, and rate-limiting controls.

---

**Made for AI engineers, MLOps teams, researchers, and open-source developers.**  
Let's make generative AI infrastructure more open, scalable, and sovereign.
