<img src="./assets/terminal-header.svg" alt="Daniel Li James, AI Platform Engineer. MCP servers, agent pipelines, LLM evaluation, self-hosted inference. India, remote." width="100%">

I build the layer that runs AI agents safely: MCP servers that put GPU image and video models behind one reviewed endpoint, evaluation gates that block a bad release, durable job state that survives a restart, and open-weight LLMs served on company GPUs. Most of my day-to-day work lives in private repositories. What I build in the open:

- **[Model Front Door](https://github.com/daniellijames/mcp-gpu-front-door)** — an MCP server that lets a team's AI agents share ComfyUI GPU boxes: one queue per box, durable jobs that survive restarts, per-user tokens stored as hashes, full call logging, and a prompt-rewrite step graded by a golden eval suite that blocks a merge below the threshold. First pilot: three designers, 51 agent calls, 9 renders completed, no failures
- **[content-gate](https://github.com/daniellijames/content-gate)** — a deterministic content-compliance gate for generated copy: JSON rules, warn-only by default, zero dependencies, 84-test offline suite
- **[Portfolio](https://daniellijames.github.io)** — measured numbers from my stack: 4 to 22 concurrent 128K sessions on the same GPUs, prefix caching cutting a long-document re-ask from 8.7 s to 0.3 s, and a cost model for deciding when self-hosting pays

My day-to-day:

- **Agents and evaluation:** event-triggered pipelines, durable job state, golden suites with behavioral assertions, a written judge rubric, safety cases that must pass on every run, and a CI gate that blocks regressions
- **MCP and tooling:** MCP servers over Streamable HTTP, reviewed workflow registries, per-user tokens, call logging, Open WebUI
- **Gateway:** LiteLLM in front of every model, one OpenAI-compatible endpoint with per-key access, usage and cost visibility
- **LLM inference:** vLLM and llama.cpp serving, tensor parallelism, KV and prefix caching, speculative decoding, long-context (128K) workloads, throughput benchmarking
- **Image and video:** ComfyUI on NVIDIA GPUs passed through to isolated containers, curated workflows agents cannot bypass
- **Platform:** Proxmox VE, LXC, Docker, systemd, GPU passthrough (VFIO), SD-WAN and WireGuard, Linux
- **Automation:** n8n pipelines, Firecrawl, AI coding agents

[LinkedIn](https://www.linkedin.com/in/daniel-li-james/)
