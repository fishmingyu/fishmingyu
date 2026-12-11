## Hi, I'm Zhongming Yu 👋

Ph.D. candidate in CSE @ UC San Diego, advised by [Prof. Jishen Zhao](https://cseweb.ucsd.edu/~jzhao/).  
I work on **LLM agent infrastructure**: building systems where agents are first-class computational entities.

<a href="https://fishmingyu.github.io"><img alt="Homepage" src="https://img.shields.io/badge/Homepage-24292F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjEwIi8%2BPHBhdGggZD0iTTEyIDJhMTQuNSAxNC41IDAgMCAwIDAgMjAgMTQuNSAxNC41IDAgMCAwIDAtMjAiLz48cGF0aCBkPSJNMiAxMmgyMCIvPjwvc3ZnPg%3D%3D" height="28"></a>
<a href="https://scholar.google.com/citations?user=68sFa3IAAAAJ"><img alt="Google Scholar" src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" height="28"></a>
<a href="https://www.linkedin.com/in/fishmingyuee"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDEgMSAwLTQuMTI1IDIuMDYyIDIuMDYyIDAgMCAxIDAgNC4xMjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D" height="28"></a>
<a href="https://x.com/zhongming_yu"><img alt="X" src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" height="28"></a>

### 🔭 What I'm working on

- **Agent runtimes.** The layers under the agent loop: context and memory, sandboxed tools, durable runs that survive a crash, and coordination across many agents.
- **Self-improving systems.** Agents that improve prompts, programs and training runs, and the verification infrastructure that sets how fast those loops can go ([blog post](https://fishmingyu.github.io/blog/2026/efficient-rsi/)).
- **Agents for compilers and kernels.** Compiler-agent co-design for evolving frontier GPU kernels ([CAKE](https://arxiv.org/abs/2608.12629)).

### 🧑‍🍳 Agent Infra Cookbook

<a href="https://fishmingyu.github.io/agent-infra-cookbook/"><img alt="Read The Agent Lab" src="https://raw.githubusercontent.com/fishmingyu/agent-infra-cookbook/main/docs/assets/readme/badge-agent-lab.svg" height="28"></a>
&nbsp;
<a href="https://github.com/fishmingyu/agent-infra-cookbook"><img alt="GitHub stars" src="https://img.shields.io/github/stars/fishmingyu/agent-infra-cookbook?style=for-the-badge&logo=github&label=Star" height="28"></a>

[**agent-infra-cookbook**](https://github.com/fishmingyu/agent-infra-cookbook) teaches how agents work by building one: an agent runtime in Python's standard library, one layer at a time. It starts from a single model request and adds streaming, tools, sessions and compaction, sandboxes, MCP, subagents, durable runs, orchestration of harnesses such as Claude Code and Codex, and agents that improve their own code. [The Agent Lab](https://fishmingyu.github.io/agent-infra-cookbook/) teaches the same code as 58 interactive lessons in eleven stages, and none of them need an API key.

<a href="https://fishmingyu.github.io/agent-infra-cookbook/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fishmingyu/agent-infra-cookbook/main/docs/assets/readme/lab-home-dark.webp">
    <img alt="The Agent Lab home page: the runtime map with its parts, and the eleven stages of the course" src="https://raw.githubusercontent.com/fishmingyu/agent-infra-cookbook/main/docs/assets/readme/lab-home-light.webp" width="720">
  </picture>
</a>

### 🔎 CodeNib

<a href="https://demo.codenib.ai/psf__requests?p=redirects"><img alt="Try the demo" src="https://img.shields.io/badge/Try%20the%20demo-demo.codenib.ai-2563EB?style=for-the-badge" height="28"></a>
&nbsp;
<a href="https://github.com/sysevol-ai/CodeNib"><img alt="GitHub stars" src="https://img.shields.io/github/stars/sysevol-ai/CodeNib?style=for-the-badge&logo=github&label=Star" height="28"></a>
&nbsp;
<a href="https://huggingface.co/papers/2607.25431"><img alt="Hugging Face: #1 Paper of the Day" src="https://img.shields.io/badge/Hugging%20Face-%231%20Paper%20of%20the%20Day-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" height="28"></a>

[**CodeNib**](https://github.com/sysevol-ai/CodeNib) builds a Wiki of how a repository works: read it, follow its call paths on a map, and open the file and line behind every claim. Your coding agent gets the same index over MCP, with plugins for Claude Code, Codex and other agents. In preview, it also tells Claude Code or Codex which tests reach the code it just changed.

<a href="https://codenib.ai">
  <img alt="The codenib.ai home page: 'Understand unfamiliar code with evidence', beside a map of psf/requests drawn as 468 points, one per symbol, in five colored areas, with the path from get() to HTTPAdapter.send() traced in six steps" src="./assets/codenib-hero.webp" width="720">
</a>

### 💬 Join the SysEvol community

<a href="https://discord.com/invite/AtrukE7Jpx"><img src="./assets/sysevol.png" alt="SysEvol" width="96" align="left"></a>

**SysEvol-AI** is where we talk about agent infrastructure and AI-driven system evolution, and where the cookbook and [CodeNib](https://github.com/sysevol-ai/CodeNib) are discussed. Come ask questions, share what you built, or tell us which lesson lost you.

<a href="https://discord.com/invite/AtrukE7Jpx"><img alt="Join SysEvol-AI on Discord" src="https://img.shields.io/badge/Discord-Join%20SysEvol--AI-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="28"></a>

<br clear="left">

New lessons, phases and examples are the contributions we want most; [CONTRIBUTING.md](https://github.com/fishmingyu/agent-infra-cookbook/blob/main/CONTRIBUTING.md) explains how to set up. Bugs and doc fixes go in [issues](https://github.com/fishmingyu/agent-infra-cookbook/issues).
