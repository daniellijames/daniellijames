<!-- Assets are self-contained paper cards: they read the same in GitHub light and dark mode. -->

<p>
  <a href="https://daniellijames.vercel.app/">
    <img src="./assets/header.svg" width="100%" alt="Daniel Li James, AI Platform Engineer. One door. Measured choices. Human approval. A terminal asks the same question over a 107K-token log twice: 8.7 seconds, then a cache hit at 0.3 seconds, best case.">
  </a>
</p>

**I run our AI platform and lead a team of about 10.** One gateway for our local models, GPUs only where the numbers say so, and a person approving what goes live.

### Three decisions

<p>
  <a href="https://daniellijames.vercel.app/#one-door-for-every-model"><img src="./assets/card-01.svg" width="32%" alt="01. One door for our local models. Access per key, and the models accept requests only from the gateway."></a>
  <a href="https://daniellijames.vercel.app/#nothing-ships-unchecked"><img src="./assets/card-02.svg" width="32%" alt="02. Nothing ships unchecked. Models draft, checks run, a person approves before anything is published."></a>
  <a href="https://daniellijames.vercel.app/#gpus-only-where-the-numbers-say-so"><img src="./assets/card-03.svg" width="32%" alt="03. GPUs only where the numbers say so. Configured for 22 long sessions on the same two cards, up from 4."></a>
</p>

### In the open

<a href="https://github.com/daniellijames/mcp-gpu-front-door"><img src="./assets/repo-front-door.svg" width="49%" alt="Model Front Door: one MCP endpoint for a team's AI agents to share ComfyUI GPU boxes."></a> <a href="https://github.com/daniellijames/content-gate"><img src="./assets/repo-content-gate.svg" width="49%" alt="content-gate: a deterministic, offline content-compliance gate for generated copy."></a>

- **[Model Front Door](https://github.com/daniellijames/mcp-gpu-front-door).** One MCP endpoint for a team's agents to share ComfyUI GPU boxes: reviewed workflows only, one queue per box, jobs that survive restarts, hashed per-user tokens and a call log. Prompt rewriting is graded by an eval suite that blocks a merge. First pilot: three designers, 51 calls, 9 renders.
- **[content-gate](https://github.com/daniellijames/content-gate).** A deterministic content-compliance gate for generated copy. JSON rules, warn-only by default, Python standard library only, 84 offline tests.

**Day to day:** LiteLLM gateway with per-key access · vLLM and llama.cpp serving · long-context benchmarking · MCP servers · eval gates in CI · ComfyUI on NVIDIA GPUs · Proxmox, LXC, Docker · n8n

<p>
  <img src="./assets/margin.svg" width="100%" alt="Handwritten notes: still singing, occasionally on key. Guitar basics. Cooks dinner. One Piece. The healer in co-op games.">
</p>

**[Portfolio](https://daniellijames.vercel.app/)** · **[LinkedIn](https://www.linkedin.com/in/daniel-li-james/)**
