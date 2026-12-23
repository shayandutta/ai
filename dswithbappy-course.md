# DSwithBappy course, trimmed for a working engineer

Built 2026-12-23 from the channel's 522 videos and 66 streams. Links under "Fill the gap" are in [the main syllabus](ai-engineering-syllabus.md).

## 1. LangGraph in the least time (245 min)

- [ ] LangGraph core components, 47 min: https://youtu.be/l3cMKkLxSAU
- [ ] Iterative workflows, 31 min: https://youtu.be/gxsv1qhxqrw
- [ ] Persistence and checkpoints, 65 min: https://youtu.be/5uRVlHTXr0E
- [ ] Human approval (HITL), 59 min: https://youtu.be/9ZYxMs2pAIA
- [ ] Subgraphs, 43 min: https://youtu.be/gVrtQKuS4MM

**Fill the gap:** Stanford tools and design patterns lectures, then Stanford homework 1. Channel teaches the framework, not how to build the loop yourself.

## 2. MCP and its attacks (168 min)

- [ ] MCP crash course, 139 min: https://youtu.be/rwOYK8hk7yo
- [ ] Five MCP attacks, 29 min: https://youtu.be/o86wovGbJg0

**Fill the gap:** Anthropic's writing-tools guide for tool design.

## 3. Advanced RAG (345 min)

- [ ] Corrective RAG, 121 min: https://youtu.be/vzGrpQkvmNY
- [ ] Self-RAG, 91 min: https://youtu.be/9D_PD40ndac
- [ ] Agentic RAG, 63 min: https://youtu.be/bASVM1LVSOI
- [ ] GraphRAG with Neo4j, 70 min: https://youtu.be/rn42Hw_ukJw

**Fill the gap:** Stanford RAG lecture for hybrid search and reranking, plus pgvector. Optional: multimodal RAG https://youtu.be/ZVSBCUDr01U (88 min).

## 4. Multi-agent (77 min)

- [ ] Supervisor + MCP + guardrails + HITL, **part 3 only**, 77 min: https://youtu.be/BM39OouLNsM?t=14243

**Fill the gap:** Stanford multi-agent lecture, on when more agents hurt.

## 5. Evals and tracing (85 min)

- [ ] Tracing with LangSmith, 25 min: https://youtu.be/-ua10fOAdFQ
- [ ] Agent evaluation, 60 min: https://youtu.be/rwxcoEglXA4

**Fill the gap, the biggest one:** Stanford eval and LLM-judge lectures, Hamel's evals FAQ, Stanford homework 2.

## 6. Guardrails (78 min)

- [ ] Guardrails crash course, 78 min: https://youtu.be/28fPGpyTKYE

**Fill the gap:** Stanford safety lecture, the lethal trifecta post, OWASP GenAI. The capstone guardrails lean on text patterns, which rephrasing can bypass.

## 7. Production (118 min)

- [ ] LLM gateway: fallbacks, routing, caching, cost, 52 min: https://youtu.be/LEtUH-2Sydg
- [ ] CI/CD to AWS, 66 min: https://youtu.be/foyPwFATIC0

**Fill the gap:** Temporal 101 in TypeScript for retries and durable runs.

## 8. Capstones: study the design, do not code along (445 min)

- [ ] Production RAG on Bedrock, 263 min: https://youtu.be/q08xK7Jd1nM
- [ ] Customer support multi-agent on Bedrock, 182 min: https://youtu.be/5lpDjd347FQ

Code: https://github.com/entbappy/ATLAS-Enterprise-AI and https://github.com/entbappy/Enterprise-Multi-Agent-Customer-Support-System

## 9. Interview revision (61 min)

- [ ] Agentic AI interview session, 61 min: https://youtu.be/JMdpszLl2FI



**Total: about 27 hours at normal speed.**

## Not covered well enough here
Building a harness from scratch, context engineering, hybrid search and reranking, durable workflows, serious evals, model internals, fine-tuning, RL and model serving. Use the main syllabus for these.

## Skip
- The three "Full Course" videos (about 11 hours each): they repackage the separate videos.
- Harness engineering stream: it defines a harness as roughly "an AI agent", and stays introductory.
- Python, Pydantic and async basics, YOLO, Power BI, and tool promotions.
- The older LangChain and MLOps courses, unless a job needs them.

## Exercise per module
Pick one design decision in the video's code, say how it fails, and have Claude change it. Example: capstone 2 routes requests by matching phrases; replace that and measure whether it improves.
