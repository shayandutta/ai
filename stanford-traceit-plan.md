# Stanford CS329Z + case studies + traceit rebuilt

Loop for every step: watch the lecture, study the real system, answer my quiz, make the design decisions, I write the code, you explain it back. A step is done when its "done when" test passes.

**traceit v2:** test a changed AI agent on recorded conversations, safely, and explain what broke. Starts from an empty repo; the old one is reference only. Course page: https://cs329z.stanford.edu/

## Part 1: Build it

### 0. Foundations
- Watch: Introduction https://youtu.be/DGI4vucR71w, LLMs for builders https://youtu.be/Vr1NzH8bT44 (if a link fails, use the course page)
- Study: https://www.anthropic.com/engineering/building-effective-agents
- Build: trace format, importer and database.
- Done when: a recorded conversation goes in and comes back out unchanged.

### 1. RAG
- Watch: https://youtu.be/psLc-46GqY0
- Study: Anthropic contextual retrieval https://www.anthropic.com/engineering/contextual-retrieval
- Build: "find past failures like this one": keyword search, vector search in Postgres with pgvector, then reranking.
- Done when: 20 hand-written questions show which search method finds the right run most often.

### 2. Tools and the agent loop
- Watch: https://youtu.be/s0S38lz6O7M
- Study: mini-SWE-agent https://github.com/SWE-agent/mini-swe-agent and https://www.anthropic.com/engineering/writing-tools-for-agents
- Build: our own agent loop, no framework. In replay, tool calls are answered from the recording and never run for real. Expose traceit as an MCP server.
- Done when: a changed prompt replays on an old conversation and an unknown call is refused.

### 3. Frameworks and durable workflows
- Watch: https://youtu.be/q0Q-Hy8TTps
- Study: Temporal AI cookbook https://docs.temporal.io/ai-cookbook and Temporal 101 https://learn.temporal.io/courses/temporal_101/typescript/
- Build: replay of many conversations as a Temporal workflow with retries, limits and resume.
- Done when: we kill the worker halfway and it finishes without repeating completed model calls.

### 4. Agent design patterns
- Watch: https://youtu.be/JC_pLC5EX_w
- Study: Manus on context engineering https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
- Build: an investigator agent that explains why a run changed, using step 1's search, with compaction for long traces.
- Done when: it names the right cause on known failures and points to the exact turn.

### 5. Memory
- Watch: https://youtu.be/qh5tP6PBZ6U
- Study: Supermemory https://supermemory.ai/research and https://github.com/supermemoryai/supermemory; compare Zep's graph memory https://arxiv.org/abs/2501.13956
- Build: remember confirmed causes and fixes, with source, update and expiry.
- Done when: memory helps on repeat failures and an outdated memory does not mislead it.

### 6. Multi-agent
- Watch: https://youtu.be/TlX_ft_PQIM
- Study both sides: Anthropic's research system https://www.anthropic.com/engineering/multi-agent-research-system and Cognition's "Don't build multi-agents" https://cognition.ai/blog/dont-build-multi-agents
- Build: one investigator against a lead plus workers.
- Done when: we have accuracy, cost and time for both, and keep the winner.

## Part 2: Prove it
Optimization moves after evals here (Stanford teaches it earlier), because you cannot optimize what you cannot measure.

### 7. Evals
- Watch: https://youtu.be/_iVIugwpiUI, Terminal-Bench https://youtu.be/7GW-9ug2nvw
- Study: tau-bench https://github.com/sierra-research/tau2-bench and https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- Build: rules, repeated trials and a CI gate that blocks a worse agent.
- Done when: a deliberately broken prompt fails the gate and a harmless change passes.

### 8. LLM judges
- Watch: https://youtu.be/J61-q-mk9y0, SWE-bench https://youtu.be/heiGKFgvJvk
- Study: https://hamel.dev/blog/posts/llm-judge/ and SWE-bench Verified https://openai.com/index/introducing-swe-bench-verified/
- Build: a judge for what rules cannot check.
- Done when: we know how often it agrees with your own labels.

### 9. Data
- Watch: https://youtu.be/HbgZFwWj4vY, https://youtu.be/y2cwbmOy12U
- Study: Hamel on error analysis https://hamel.dev/blog/posts/evals-faq/
- Build: turn real failures into regression tests, removing private data and duplicates.
- Done when: one new failure becomes a reviewed test in one command.

### 10. Optimization
- Watch: https://youtu.be/e_m99aR7_3Q
- Study: GEPA https://github.com/gepa-ai/gepa
- Build: automatic prompt improvement on training cases.
- Done when: it wins on cases it never saw, or we record that it did not.

## Part 3: Make it trustworthy

### 11. Safety
- Watch: https://youtu.be/svGRZtwuUs4
- Study: lethal trifecta https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ and "Defeating Prompt Injections by Design" https://arxiv.org/abs/2503.18813
- Build: plant attacks inside recorded tool results and check whether the agent obeys.
- Done when: we have an attack success rate before and after a defence.

### 12. Coding agents
- Watch: https://youtu.be/kx6314HoVPI
- Study: Claude Code sandboxing https://www.anthropic.com/engineering/claude-code-sandboxing
- Build: propose a fix in a sandbox, replay it, show the diff; you approve.
- Done when: it fixes a known failure without breaking other tests.

### 13. Proactive agents
- Watch: https://youtu.be/qGPH0rxoBwE
- Study: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- Build: watch new conversations and alert only when something matters.
- Done when: we know its missed alerts and false alarms.

## After Stanford
Production, model internals, serving and fine-tuning, then system design: modules 8 and 10 to 12 in [the main syllabus](ai-engineering-syllabus.md).
