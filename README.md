<img src="./assets/terminal-header.svg" alt="Daniel Li James, Local AI Infrastructure Engineer. Self-hosted LLM inference, GPU platforms, AI automation. India, remote." width="100%">

I run open-weight LLMs and image/video models on company-owned GPUs, so teams can move their AI workloads off per-token cloud APIs. Most of my day-to-day work lives in private repositories. What I build in the open:

- **[Model Front Door](https://github.com/daniellijames/mcp-gpu-front-door)** — an MCP server that lets a team's AI agents share ComfyUI GPU boxes: per-box queues, durable jobs that survive restarts, per-user tokens, full call logging, and a prompt-rewrite step graded by an offline eval suite with a CI gate
- **[Portfolio](https://daniellijames.github.io)** — measured numbers from my stack: 4 to 22 concurrent 128K sessions on the same GPUs, prefix caching cutting a long-document re-ask from 8.7 s to 0.3 s, and a cost model for deciding when self-hosting pays

My day-to-day:

- **LLM inference:** vLLM and llama.cpp serving, tensor parallelism, KV and prefix caching, speculative decoding, long-context (128K) workloads, throughput benchmarking
- **Gateway:** LiteLLM in front of every model, one OpenAI-compatible endpoint with per-key access, usage and cost visibility
- **Evaluation:** golden suites with behavioral assertions, a written judge rubric, safety cases that must pass on every run, and a CI gate that blocks regressions
- **Image and video:** ComfyUI on NVIDIA GPUs passed through to isolated containers, curated workflows agents cannot bypass
- **Platform:** Proxmox VE, LXC, Docker, systemd, GPU passthrough (VFIO), SD-WAN and WireGuard, Linux
- **Automation:** n8n pipelines, MCP servers, Open WebUI, AI coding agents

[LinkedIn](https://www.linkedin.com/in/daniel-li-james/)