# AI engineering syllabus

Built 2026-12-23 by cross-checking: Stanford CS329Z and CMU 11-768 (both Fall 2026), roadmap.sh (AI Engineer and AI Agents), a 20-part AI system design guide, an AI interview question bank, a skills count across 3,647 job posts at 198 companies, and the LangChain and Datadog industry reports.

**Spine:** Stanford CS329Z, Engineering AI Agents: https://cs329z.stanford.edu/ (slides, readings, video links, open homework). "L" numbers below follow the YouTube titles.
**Guide:** https://github.com/ombharatiya/ai-system-design-guide ("G07" = its folder 07).

Mark: **bold = build it and defend it**. Plain = explain it and know when to use it.

## Part A: Build agents

Order follows the Stanford lectures (L3 to L8), because each one assumes the one before.

### 1. Retrieval and data systems
**Chunking, embeddings, vector indexes, hybrid search, reranking, retrieval evals, agentic search, metadata filters, access control.** Also contextual retrieval, ColBERT, GraphRAG, text-to-SQL, multimodal RAG, document parsing and OCR, ingestion pipelines, freshness, re-embedding. Databases: **Postgres + pgvector**, Redis, search engines, graph, ClickHouse, object storage.
- Watch: L3 https://youtu.be/psLc-46GqY0
- Read: G06, G10, https://github.com/pgvector/pgvector

### 2. Agent loop and harness
**Agent loop, tool calling, tool design, tool errors, stopping rules and budgets, permissions, planning, verification, subagents, streaming, interrupts.** Also MCP, skills, hooks, sandboxes, code execution, ReAct, CodeAct, plan-and-execute, reflection.
- Watch: L4 tools https://youtu.be/s0S38lz6O7M
- Read: https://www.anthropic.com/engineering/building-effective-agents, https://www.anthropic.com/engineering/writing-tools-for-agents
- Code: https://github.com/shareAI-lab/learn-claude-code
- Test: Stanford homework 1 https://github.com/cs329z/assignment1-harness

### 3. Workflows and long-running agents
**Workflow vs agent, retries, idempotency, checkpoints, resume, timeouts, human approval, state management.** Also DAGs, graphs, state machines, sagas, queues, schedules, event triggers, background agents, Temporal, LangGraph.
- Watch: L5 frameworks https://youtu.be/q0Q-Hy8TTps, L6 design patterns https://youtu.be/JC_pLC5EX_w
- Do: Temporal 101 in TypeScript https://learn.temporal.io/courses/temporal_101/typescript/, AI cookbook https://docs.temporal.io/ai-cookbook
- Read: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents, https://github.com/humanlayer/12-factor-agents, G07 chapters 8, 11, 13

### 4. Context and memory
**Context budget, compaction, pruning, offloading tool output, prompt caching, context rot, short-term and long-term memory, what to save, update and forget.** Also semantic, episodic and procedural memory, file-based memory, graph memory, user profiles, memory poisoning.
- Watch: L7 memory https://youtu.be/qh5tP6PBZ6U, CMU 3 context https://youtu.be/AiwCCvFW1uE, CMU 4 memory and skills https://youtu.be/6zigF2a-2Pw
- Read: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

### 5. Multi-agent systems
**When one agent is better, orchestrator and workers, handoffs, context isolation, failure modes.** Also shared state, A2A, reviewer agents, parallel agents.
- Watch: L8 https://youtu.be/TlX_ft_PQIM

## Part B: Make them reliable

### 6. Evals and tracing
**Error analysis, test sets, code graders, LLM judges, judge calibration, outcome and trajectory grading, repeated trials (pass@k, pass^k), regression gates in CI, traces and spans.** Also multi-turn evals, simulated users, online evals, A/B tests, human review, benchmark design, benchmark contamination.
- Watch: L12 https://youtu.be/_iVIugwpiUI, L13 judges https://youtu.be/J61-q-mk9y0, Terminal-Bench https://youtu.be/7GW-9ug2nvw, SWE-bench https://youtu.be/heiGKFgvJvk
- Read: https://hamel.dev/blog/posts/evals-faq/, https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- Test: Stanford homework 2 https://github.com/cs329z/assignment2-harness

### 7. Security, guardrails and governance
**Prompt injection, lethal trifecta, least privilege, sandboxing, secrets, agent identity and delegated auth, approvals, data leaks, tool abuse.** Also input and output guardrails, PII, MCP security, supply chain, red teaming, audit logs, privacy law, AI regulation.
- Watch: L14 https://youtu.be/svGRZtwuUs4
- Read: https://genai.owasp.org/, https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/, G12, G13

### 8. Production and operations
**Monitoring, cost, latency, rate limits, retries, fallbacks, model routing, prompt and agent versioning, safe rollout, CI/CD.** Also AI gateways, semantic caching, batch jobs, multi-tenancy, token economics, on-call, model upgrades, feedback capture, agent UX.
- Read: G11, G13, G14, https://langfuse.com/docs
- Do: security, tracing and deployment tutorials in https://github.com/NirDiamant/agents-towards-production

### 9. Data and optimization
**Data flywheel: production traces into tests, data quality, choosing prompt vs retrieval vs fine-tuning.** Also synthetic data, labelling, automatic prompt optimization (DSPy, GEPA, MIPROv2).
- Watch: L9 https://youtu.be/e_m99aR7_3Q, L10 https://youtu.be/HbgZFwWj4vY, L11 https://youtu.be/y2cwbmOy12U

## Part C: Understand the machine

### 10. Model internals
**Tokens, attention, KV cache, sampling, reasoning models, model selection.** Also positional encoding, mixture of experts, long context, scaling laws, multimodal models, state-space and diffusion LLMs.
- Watch: Stanford CME295, 9 lectures https://www.youtube.com/playlist?list=PLoROMvodv4rOCXd21gf0CF4xr35yINeOy

### 11. Serving, fine-tuning and RL
**When not to fine-tune.** Also SFT, LoRA/QLoRA, DPO, GRPO, RL environments, reward hacking, distillation, quantization, batching, paged attention, speculative decoding, vLLM, SGLang, on-device.
- Do: https://github.com/huggingface/smol-course
- Read: G03, G04

## Part D: Put it together

### 12. AI system design
**Requirements, architecture, evals, failure handling, cost and latency estimates, tradeoffs.** Practise the 20 case studies in G16 and the question bank in G00.
- Watch: L15 how coding agents work https://youtu.be/kx6314HoVPI, L16 proactive agents https://youtu.be/qGPH0rxoBwE

### Pick one specialization later
Coding agents, browser and computer use, deep research, voice, multimodal generation, or inference engineering.

## Already assumed
Backend, APIs, SQL, Docker, cloud. Python must reach interview level.

## From engineer to respected voice
1. Read one important paper a week, starting with the CS329Z reading list, and reproduce one result a month.
2. Publish original measurements, not summaries.
3. Contribute to an open project or benchmark people use.
4. Own one narrow subject. Natural fit: testing agents that take real actions.
5. Refresh this syllabus every three months; drop what died, add what jobs and courses added.
