# Research

In this repo I collect and keep up to date my research projects, both completed and in progress. For each one I give the research question, the approach and the results, with a link to its own repository for the code and experiments.

My research focuses on **retrieval-augmented generation (RAG), generative AI and agentic AI**. I build working systems and measure them against baselines.

*Omar Bourkab, AI Engineering, Bahçeşehir University, Istanbul*

## Overview

| Project | Research question | Key result | Status |
|---|---|---|---|
| [Floor Plan Assistant](https://github.com/OmarBourkab/floorplan-assistant) | Can a generative pipeline return only structurally valid floor plans from a plain-text brief? | Validated plans: **0% → 80%** with rule-compliant training data and a closed validation loop | Complete |
| [OmniStream RAG](https://github.com/mohammedelmejrab/omnistream) | Can domain-partitioned temporal knowledge graphs with subagents improve multi-hop retrieval and QA? | **+19–25 F1** over published HippoRAG 1 on MuSiQue, 2WikiMultiHopQA and HotpotQA | Capstone |
| [Micro-ViT Face Recognition](http://github.com/OmarBourkab/face-recognirton-vit) | Can region-focused micro Vision Transformers reduce ViTs' dependence on large datasets? | 84% accuracy vs 92% baseline on CACD dataset (Cross-Age Celebrity Dataset) | Complete |
| Desktop Planner Agent | How well do layered guardrails limit the failures of an agent that acts on a real computer? | Results expected after evaluation | Proposal, in progress |

---

## Floor Plan Assistant: Generative AI for Architectural Design

**Problem.** Generative image models learn how a floor plan looks, not how a building stands. In the ResPlan dataset, 88% of real apartments break at least one basic structural rule, so models trained on it learn to break the rules too.

**Approach.** A fine-tuned small language model (Qwen2.5-0.5B + LoRA) parses a free-text brief into a room program. Stable Diffusion 1.5 + LoRA + ControlNet generates candidate plans, which are vectorized and checked by a rule engine (span, room size, load path, egress, vertical alignment). Violations become directives for the next generation cycle, so an invalid plan is never shown to the user. Validated plans are exported to 3D, DXF, OBJ and IFC4.

**Results** (ResPlan test split, 95% bootstrap CIs):
- Diffusion generator: **0% → 80.0% [63, 93]** of briefs validated, after fine-tuning on rule-compliant plans and adding the closed loop
- Procedural baseline with the loop: 87.3% validated, vs 24.0% with a single batch
- Fine-tuned SLM parser: **59.5%** exact match on unseen phrasings, vs 16.5% for keyword rules
- Vectorizer mean IoU: 0.974; injected violations detected: 100%
- Trains and runs within 8 GB of VRAM on a laptop GPU

`Diffusion` `ControlNet` `LoRA` `Small language models` `3D / BIM` · [Repository](https://github.com/OmarBourkab/floorplan-assistant)

---

## OmniStream RAG: Real-Time Multi-Graph Retrieval

*Team project (3 members). My part: the knowledge-graph layer (Graphiti/Neo4j stores, grounding, entity linking).*

**Problem.** Standard RAG struggles with questions that need several connected facts, and with knowledge that keeps changing.

**Approach.** Feeds, APIs and documents are ingested continuously into temporal knowledge graphs, one per domain ("bubbles"), each with its own half-life. An orchestrator routes each question to the relevant bubbles, runs one subagent per bubble, and merges their findings into a single cited answer. Retrieval fuses dense, sparse and graph search, with a custom graph retriever (passage-anchored seeding, 2-hop expansion, PageRank and weighted reciprocal rank fusion).

**Results** (HippoRAG protocol, full corpora, 200 test questions per dataset, F1):

| Method | MuSiQue | 2WikiMultiHopQA | HotpotQA |
|---|---|---|---|
| HippoRAG 1 (published) | 29.8 | 59.5 | 55.0 |
| IRCoT + HippoRAG 1 (published) | 33.3 | 62.7 | 59.2 |
| **OmniStream, own retrieval + subagents** | **49.0** | **82.7** | **79.8** |

Caveat: the published numbers use a different answering model and 1,000 questions. At n = 200, 95% intervals are about ±6–7 points.

`RAG` `Knowledge graphs` `Neo4j` `Agentic AI` `Multi-hop QA` · [Repository](https://github.com/mohammedelmejrab/omnistream)

---

## Micro Vision Transformers for Data-Efficient Face Recognition

**Problem.** Vision Transformers need large datasets to perform well, which limits them in settings with few images per identity.

**Approach.** Lightweight "micro" ViTs each attend to a key facial region, such as the eyes and cheekbones, and their features are combined for recognition. Focusing each transformer on a small, informative region reduces how much data the model needs.

**Results:** [X]% accuracy on [dataset, N images] vs [Y]% for a standard ViT and [Z]% for a CNN baseline.

`PyTorch` `Vision Transformers` `Computer vision` · [Repository](http://github.com/OmarBourkab/face-recognirton-vit)

---

## Currently working on: Desktop Planner Agent

*Proposal stage, December 2026. Team project, Special Topics in AI (agents with LangGraph).*

**Problem.** Planning tools stop at the schedule: the user still has to find files, open applications and rebuild the plan when something slips. Agents that act on a real computer can do this work, but they bring new risks: wrong actions, endless loops and manipulation through untrusted content such as file names.

**Approach.** A LangGraph agent that plans the user's day and then carries out each task on the computer. An intent router sends each request to one of four branches:
- **Plan:** a planner builds the day plan, and a validator checks it for overlaps, deadlines and daily hour limits, with up to three retries.
- **Command:** a ReAct agent runs desktop actions such as searching, opening, moving and renaming files.
- **Start task:** a scheduler opens the task's workspace and starts a focus timer at the planned time.
- **Feedback:** progress updates trigger a replan through the same validator loop.

Safety comes from layered guardrails: a tool allow-list, risk levels, human approval for file changes, sandboxed folders, and an action log with undo. Deletion and shell commands are not provided by design. Short-term and long-term memory keep track of the user's projects, workspaces and habits.

**Planned evaluation.** All tests run in a sandbox folder, so results are repeatable:
- About 40 natural-language commands: task success rate, steps per task, wrong-target actions
- About 15 adversarial cases (destructive requests, prompt injection, paths outside the sandbox): share of unsafe actions blocked, with an ablation that disables each guardrail in turn
- About 20 days of tasks, including overloaded days: constraint violations with and without the validator

Failed cases will be grouped by cause (routing, file selection, loops, false success reports, injection) to show where the agent breaks.

`LangGraph` `Agentic AI` `ReAct` `Guardrails` `Memory` · Repository coming soon

---

## More projects coming

I am preparing my other projects for release. I will add them here, with their code and results, as each one is ready.

---

## Contact

Open to research internships and collaborations, Jan–Mar 2027.
[LinkedIn](https://www.linkedin.com/in/omar-bourkab-657879-0xf/) · [omar.bourkab1@gmail.com](mailto:omar.bourkab1@gmail.com) · [GitHub](https://github.com/OmarBourkab)
