# Product Requirements Document (PRD): The Agentic Browser

**Last Updated:** 2026-03-31
**Status:** Research & Planning Phase

---

## 1. Executive Summary

**The Agentic Browser** is a highly optimized, open-source microkernel architecture designed specifically for autonomous AI agents. Unlike standard browsers (Chromium) wrapped with functional automation tools (Playwright), this system rips out the visual rendering pipeline and replaces it with semantic evaluation, stealth kernels, and memory context layers. It bridges 8 best-in-class open-source projects into a single, cohesive developer experience.

## 2. Problem Statement

1. **Token Bloat:** Large Language Models (LLMs) parse raw `<html>` strings incredibly inefficiently. Feeding a modern bloated webpage directly into a context window wastes compute and severely limits agentic autonomy.
2. **Compute Waste:** Traditional headless browsers spend CPU/Memory rendering visual pixels, calculating layout boxes, and executing CSS calculations that purely computational agents literally never "see" or utilize.
3. **Detection and Stealth Brittle-ness:** Current stealth plugins for Playwright/Puppeteer operate as JavaScript patches. They are routinely detected and blocked by enterprise anti-bot systems (Cloudflare, Distil).
4. **Context Loss:** Agents typically lose context of what they did in previous sessions. They lack native, tiered memory layers integrating directly into the browser.

## 3. Product Vision & Target Audience

*   **Vision:** To be the standard execution engine for the world's autonomous web agents. Just as Docker containerized applications, The Agentic Browser containerizes, optimizes, and secures agentic runtime loops.
*   **Target Audience:**
    *   **AI Framework Builders:** Devs working on LlamaIndex, Langchain, and PydanticAI.
    *   **Open-Source Multi-Agent Orchestrators:** Teams needing a stable, stealthy execution core (e.g., AutoGPT, BabyAGI).
    *   **Enterprise Developers:** Replacing massive automated testing suites with fast, stateless, intent-based local agents.

## 4. Why Engineers Will Love It (The Value Proposition)

*   **11x Faster Execution:** Based on the Lightpanda (Zig) core. No more waiting 3-5 seconds per page load just to run a layout reflow.
*   **Native Polyglot Modularity:** Teams can fork and optimize strictly what they know: Rust developers on memory systems (OpenViking), Zig devs on stealth kernels, Python devs on agent logic.
*   **Zero-Cost Agent Hosting:** Combined with AgenticSeek (Ollama/Local routing), the $10k/month cloud agent API bill evaporates. It runs natively and fully locally.

---

## 5. Core Innovations (Net-New Build)

### 5.1 Intent DOM
**Concept:** A semantic wrapper over the raw DOM. 
**Details:** Instead of parsing and returning `<div>` and `<span>` tags, the browser kernel translates visual layout into actionable mathematical graphs that an agent can traverse.
*   *Before:* `<button class="xyz btn-primary" onclick="buy()">Submit</button>`
*   *After:* `{"N": 1, "Type": "Action", "Intent": "Submit Payment", "Selector": "#xyz"}`
*   *Benefit:* Drops agent context usage by 95% versus raw HTML while remaining relevance-ranked.

### 5.2 Execution Mode Optimizer
**Concept:** Not every task needs a browser.
**Details:** An API-first routing layer. If the agent asks to "Check the weather in Tokyo", the Engine parses the intent. If it can be fulfilled via an HTTP/REST `GET` request (skipping DOM, JS, and CDP), it does so instantly. If it requires JavaScript injection, it passes the task to the Lightpanda headless execution core. Only the absolute heaviest visual-fallback edge cases touch the Chromium BrowserOS layer.
*   *Benefit:* Zero wasted renders. Drastic latency reduction.

---

## 6. Version 1.0 Product Scope

For **Version 1.0 (MVP)**, we are focusing squarely on establishing the initial engine and orchestration loop. Native Rust and Zig module wrappers will be incorporated in subsequent phases.

**The MVP (Python Orchestration Brain) Features:**
1.  **Project Initialization & Tool Interface:** Establishing the `Planner -> Browser -> Critique` loop in a strict Python `src/` directory.
2.  **Basic Execution Mode Optimizer:** Implementation of a smart task router capable of sending commands to raw HTTP requests or local instances of headless agents.
3.  **Local LLM Integration:** Tying in standard generic endpoints for local models (AgenticSeek pattern / Ollama integration) to prove offline capability.
4.  **Proof of Concept Intent DOM parser (V1 Proxy):** Writing a Python middleware parser that dynamically strips traditional HTML responses from tools/Playwright into the desired semantic graph format, to simulate the lower-level Zig function before we build the native wrapper.
5.  **Pre-Action Manifest Engine:** "Confirm before state change" at the protocol level. All POST requests above a threshold risk profile require internal verification loop approval.

## 7. Future Phases (v2.0 & Beyond)

*   **Phase 2:** Implement the actual Rust (OpenViking) context integration for `viking://` file URI paradigms and hierarchical context mapping.
*   **Phase 3:** Complete extraction of the Zig Microkernel (Lightpanda + Custom Stealth Patches via JA3/JA4 TLS).
*   **Phase 4:** Agent Observation UI dashboard integration mapped onto Temporal (Airweave) for enterprise durability and cross-session graphs.
