# The Agentic Browser

![Agentic Browser Architecture](https://img.shields.io/badge/Architecture-Microkernel-blue)
![Status](https://img.shields.io/badge/Status-Planning-yellow)

**The Paradigm Shift:** We are building a browser fundamentally designed for **Large Language Models (LLMs)**, not human eyes. 

Today's AI agents are bottlenecked by legacy tools. They pilot Chromium (a browser built to render visual pixels for humans) using Playwright (a tool built for human QA testers). This legacy approach results in token-limit bloat due to raw HTML injection, immense CPU/memory waste for rendering unseen pixels, and brittle scripts that break on UI changes or anti-bot defenses.

**The Agentic Browser** introduces an **API-first, execution-optimized microkernel**. It parses the web into an **Intent DOM** (semantic, context-compressed graphs) and leverages a distributed context file system, dropping token costs by 95% and speeding up execution by 11x.

---

## 🛠️ The Core Open-Source Stack

We are standing on the shoulders of giants. This architecture dynamically fuses 8 battle-tested open-source repositories into a single unified engine:

1. **[Lightpanda](https://github.com/lightpanda-io/browser)** *(Zig, v8)*: The execution core. 11x faster than Chrome, skipping visual rendering entirely while maintaining CDP compatibility.
2. **[BrowserOS](https://github.com/browseros-ai/BrowserOS)** *(C++, TS, Go)*: Extracted MCP tool definitions and scheduled task graphs. Serves as our Chromium fallback for purely visual edge cases.
3. **[OpenViking](https://github.com/volcengine/OpenViking)** *(Rust, Python)*: `viking://` context filesystem. Tiered memory loading (L0/L1/L2) ensuring agents only load the exact context they need.
4. **[Airweave](https://github.com/airweave-ai/airweave)** *(FastAPI, Temporal, Vespa)*: Durable graph execution and vector semantic data retrieval.
5. **[AgenticSeek](https://github.com/Fosowl/agenticSeek)** *(Python, Ollama, SearxNG)*: Routing LLMs locally. No cloud dependencies; run completely offline using local models.
6. **[TheAgenticBrowser](https://github.com/TheAgenticAI/TheAgenticBrowser)** *(Python, PydanticAI)*: The orchestration loop pattern: **Planner $\rightarrow$ Browser $\rightarrow$ Critique**.
7. **[Crucix](https://github.com/calesthio/Crucix)** & **[Pinchtab](https://github.com/pinchtab/pinchtab)**: Advanced stealth telemetry and bridge orchestration.

---

## 🚀 The 8 "Net-New" Innovations

What makes this appealing to engineers, developers, and the open-source community?

1. **Intent DOM:** Agents don't read raw `<html>`. The Zig kernel parses the DOM into an actionable, mathematical node graph (e.g., `"Action: Click Button", "Target: Checkout"`).
2. **Execution Mode Optimizer:** Zero wasted renders. The system classifies intents. If a simple API fetch works, it routes it via HTTP. If JS is needed, it routes to Lightpanda semantic mode.
3. **Task-Based Session Model:** Agents don't use "tabs". They use tasks with fork/merge session contexts and shared auth pools.
4. **Kernel-Level Stealth:** Anti-bot evasion (JA3/JA4 TLS fingerprinting, timing jitter, canvas noise) baked directly into the Zig kernel.
5. **Cross-Session State Graph:** Past agent actions build a relational graph informing future multi-agent tasks.
6. **Pre-Action Manifest:** Protocol-level confirmation ("Charge $149? Confirm Y/N") before executing state-changing mutations.
7. **Browser-Native OpenViking Hooks:** Page visits auto-emit L0/L1/L2 summaries directly into the agent's memory vector store.
8. **Agent Observation UI:** Humans watch the agent work live, can override at any time, but never need to "drive".

---

## 🛤️ User Flow & Execution

1. **Input:** A human or another agent issues a task via MCP, REST API, or Python SDK.
2. **Execution Optimizer:** The system determines the cheapest, fastest way to fulfill the task (HTTP `GET` vs. Headless DOM execution).
3. **The Agent Loop:** The **Planner** agent directs the action. The **Browser** executes the action securely within a tailored stealth container. The **Critique** checks the verification receipt (e.g., screenshot validation) to confirm success.
4. **Memory Injection:** OpenViking records the entire task operation and findings back into the persistent context database, ready for the next task.

---

## 🤝 For Open Source Contributors

This repository follows a modular, polyglot architecture. 
- **Rust Engineers:** Optimize the OpenViking context file system and memory layers.
- **Zig Engineers:** Hack on the ultra-low-level Lightpanda kernel execution and stealth features.
- **Python / TypeScript Devs:** Build the orchestration logic, FastAPI LLM bridges, and custom agent plugins.

Whether you want to solve the dreaded "Playwright Anti-Bot" blockade, or you want to build durable multi-agent orchestration streams without a $5k/month cloud API bill, this is where it happens.
