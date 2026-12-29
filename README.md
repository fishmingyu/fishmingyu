## Hi, I'm Zhongming Yu 👋

Ph.D. candidate in CSE @ UC San Diego, advised by [Prof. Jishen Zhao](https://cseweb.ucsd.edu/~jzhao/).  
I work on **LLM agent infrastructure**: building systems where agents are first-class computational entities.

<a href="https://fishmingyu.github.io"><img alt="Homepage" src="https://img.shields.io/badge/Homepage-24292F?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjEwIi8%2BPHBhdGggZD0iTTEyIDJhMTQuNSAxNC41IDAgMCAwIDAgMjAgMTQuNSAxNC41IDAgMCAwIDAtMjAiLz48cGF0aCBkPSJNMiAxMmgyMCIvPjwvc3ZnPg%3D%3D" height="28"></a>
<a href="https://scholar.google.com/citations?user=68sFa3IAAAAJ"><img alt="Google Scholar" src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white" height="28"></a>
<a href="https://www.linkedin.com/in/fishmingyuee"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDEgMSAwLTQuMTI1IDIuMDYyIDIuMDYyIDAgMCAxIDAgNC4xMjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D" height="28"></a>
<a href="https://x.com/zhongming_yu"><img alt="X" src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" height="28"></a>

### What I'm working on

- **Agent runtimes.** The layers under the agent loop: context and memory, sandboxed tools, durable runs that survive a crash, and coordination across many agents.
- **Self-improving systems.** Agents that improve prompts, programs and training runs, and the verification infrastructure that sets how fast those loops can go ([blog post](https://fishmingyu.github.io/blog/2026/efficient-rsi/)).
- **Agents for compilers and kernels.** Compiler-agent co-design for evolving frontier GPU kernels ([CAKE](https://arxiv.org/abs/2608.12629)).

### Projects

- [**agent-infra-cookbook**](https://github.com/fishmingyu/agent-infra-cookbook): an agent runtime written in Python's standard library, one layer at a time, from a single model request to tools, sessions, sandboxes, MCP, subagents, durable runs and self-improving agents. [The Agent Lab](https://fishmingyu.github.io/agent-infra-cookbook/) walks through the same code as interactive lessons that run without an API key.
- [**CodeNib**](https://github.com/sysevol-ai/CodeNib): builds a wiki of how a repository works, with call paths on a map and the file and line behind each claim. Coding agents can query the same index over MCP. ([demo](https://demo.codenib.ai/psf__requests?p=redirects), [paper](https://huggingface.co/papers/2607.25431))

### Community

[**SysEvol-AI**](https://discord.com/invite/AtrukE7Jpx) is a Discord server for agent infrastructure and AI-driven system evolution, where the cookbook and CodeNib are discussed. Questions are welcome there; for the cookbook, [CONTRIBUTING.md](https://github.com/fishmingyu/agent-infra-cookbook/blob/main/CONTRIBUTING.md) explains how to contribute and bugs go in [issues](https://github.com/fishmingyu/agent-infra-cookbook/issues).
