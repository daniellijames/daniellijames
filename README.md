## Daniel Li James

**Local AI Infrastructure Engineer** · India · remote (overlaps US and EU hours)

I run open-weight LLMs and image/video models on company-owned GPUs, so teams can move their AI workloads off per-token cloud APIs. My day-to-day:

- **LLM inference:** vLLM and llama.cpp serving, tensor parallelism, KV and prefix caching, speculative decoding, long-context (128K) workloads, throughput benchmarking
- **Gateway:** LiteLLM in front of every model, one OpenAI-compatible endpoint with per-key access
- **Image and video:** ComfyUI on NVIDIA GPUs passed through to isolated containers
- **Platform:** Proxmox VE, LXC, Docker, systemd, GPU passthrough (VFIO), SD-WAN and WireGuard, Linux
- **Automation:** n8n pipelines, MCP servers, Open WebUI, AI coding agents

Most of my work lives in private company repositories. Public projects on Kubernetes-based LLM serving and inference benchmarking are on the way.

**Stack:** vLLM · llama.cpp · LiteLLM · ComfyUI · CUDA · ROCm · Proxmox · Docker · n8n · Python · Bash

[LinkedIn](https://www.linkedin.com/in/daniel-li-james/)
