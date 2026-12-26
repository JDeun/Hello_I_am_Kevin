<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1d4ed8,100:14b8a6&height=280&section=header&text=Kevin%20Cho&fontSize=64&fontAlign=50&fontColor=ffffff&desc=LLM%20%C2%B7%20RAG%20%C2%B7%20Realtime%20AI%20%C2%B7%20Backend&descAlign=50&descAlignY=68" alt="Header Banner" />
</div>

<div align="center">
  <h1>AI Systems Engineer | LLM · RAG · Realtime AI · Backend</h1>
  <p>
    I build reliable AI systems out of language models, retrieval, realtime pipelines,<br>
    and the product workflows that have to survive them.
  </p>

  <p>
    <a href="mailto:jdmeekboi@gmail.com" target="_blank">
      <img src="https://img.shields.io/badge/Email-1d4ed8?style=for-the-badge&labelColor=0f172a&logo=gmail&logoColor=white" alt="Email" />
    </a>
    <a href="https://www.linkedin.com/in/kevinthemeekboi" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-1d4ed8?style=for-the-badge&labelColor=0f172a&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <!-- arxiv-badge starts -->
    <a href="https://arxiv.org/search/?searchtype=author&query=Yong-eun+Cho" target="_blank">
      <img src="https://img.shields.io/badge/arXiv-3%20sole--author%20papers-1d4ed8?style=for-the-badge&labelColor=0f172a&logo=arxiv&logoColor=white" alt="arXiv" />
    </a>
<!-- arxiv-badge ends -->
    <a href="https://github.com/sponsors/JDeun" target="_blank">
      <img src="https://img.shields.io/badge/Sponsor-14b8a6?style=for-the-badge&labelColor=0f172a&logo=githubsponsors&logoColor=white" alt="Sponsor" />
    </a>
    <a href="https://buymeacoffee.com/jdmeekboij" target="_blank">
      <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-14b8a6?style=for-the-badge&labelColor=0f172a&logo=buymeacoffee&logoColor=white" alt="Buy Me a Coffee" />
    </a>
  </p>
  <p><strong>English</strong> · <a href="README.ko.md">한국어</a></p>
</div>

---

I came to AI systems from Korean literature, and I still think the interesting problems are about structure: what counts as the canonical source, where uncertainty gets checked, and what a system does when the model is wrong.

---

## Selected Work

- **Applied Agentic RAG:** I work on retrieval, orchestration, and document-to-structured-data pipelines for materials R&D at KAILOSLAB. See the [KICS 2025 award record](https://conf.kics.or.kr/2025f/supportInform) for our AIMI paper.
- **LLM reliability research:** I study how tool selection, field projection, and execution harnesses affect downstream answers. [Research evidence](docs/research-evidence.md) includes conference records and version-specific citations.
- **Local AI engineering:** I build [Helm](https://github.com/JDeun/Helm) for long-running agent workspaces and run the [GB10 LLM Lab](https://github.com/JDeun/gb10-llm-lab) to compare local inference configurations on the same machine.

---

## Open Source

I build tools around problems I encounter in my own work and daily life. The projects below are at different stages; my focus is on finishing their core workflows, validating them in real use, and keeping their scope manageable.

### Released tools

| Project | What it is | Status |
|---|---|---|
| **[Helm](https://github.com/JDeun/Helm)** | Local operations CLI for long-running agent workspaces | `pip install helm-agent-ops` · **v1.0.0** · MIT |
| **[local_context](https://github.com/JDeun/local_context)** | Location and timezone context for agents, built from my own OpenClaw setup; local storage with optional external weather and place lookups | **v0.1.0** · MIT · zero core dependencies |

### Applications and experimental tools

| Project | What it is | Status |
|---|---|---|
| **[GrowWise](https://github.com/JDeun/growwise)** | Family learning app that connects a child's records to the next activity | [v0.1.0-alpha.0](https://github.com/JDeun/growwise/releases/tag/v0.1.0-alpha.0) · unsigned prerelease · Apache-2.0 |
| **[AudioScoreTool](https://github.com/JDeun/audio-score-tool)** | Audio and score images into editable sheet music | source · v0.8.0 · transcription quality and signed release pending · Apache-2.0 |
| **[LangTextFlow](https://github.com/JDeun/LangTextFlow)** | Realtime multilingual captions for live events | source · pre-field alpha · Apache-2.0 |
| **[AgentWearLink](https://github.com/JDeun/AgentWearLink)** | Connect wearable devices to existing agent runtimes through a Swift interoperability layer | pre-alpha · physical-device acceptance pending · Apache-2.0 |
| **[kevin-agent-kit](https://github.com/JDeun/kevin-agent-kit)** | Local coding-agent coordination, review and candidate verification with human-controlled merging | experimental v0.3.8 · live-environment validation pending |
| **[unified-search-mcp-server](https://github.com/JDeun/unified-search-mcp-server)** | One MCP server across Google Scholar, web, and YouTube | source · MIT |
| **[SchemaRouter](https://github.com/JDeun/SchemaRouter)** | Field-aware tool routing library from the paper below, published on PyPI (0.17.0) | archived Nov 2026 · MIT |

---

## Research

My research examines how execution harnesses, tool schemas, and context affect the reliability of LLM systems. In the evaluated settings, incomplete harnesses sometimes performed worse than the base model, and the effects were not monotonic across model tiers.

<!-- papers starts -->
| Paper | arXiv | Date |
|---|---|---|
| **SchemaRouter: Field-Aware Tool Routing for Efficient Heterogeneous Agentic RAG** | [2608.21375](https://arxiv.org/abs/2608.21375) | 2026-07 |
| **It's Not the Capability: Harness Sensitivity Is Non-Monotone Across LLM Agent Tiers** | [2605.26731](https://arxiv.org/abs/2605.26731) | 2026-05 |
| **It's Not the Size: Harness Design Determines Operational Stability in Small Language Models** | [2605.12129](https://arxiv.org/abs/2605.12129) | 2026-05 |
<!-- papers ends -->

**Conference**

- **Outstanding Paper Award (우수논문상)**, KICS Summer 2025 — first author, *"Improving Materials Research Efficiency through Agentic RAG in the AIMI System"* (KAILOSLAB × Yonsei Shin Won-yong Lab)
- **Accepted**, KICS Summer 2026 — first author, *"Execution Harness Design for Stable Operation of Small Language Models: Non-Monotonicity and Formal Skeleton Collapse"* (DCP special session)

**Archived research project — [SchemaRouter](https://github.com/JDeun/SchemaRouter)**

SchemaRouter explored field-aware tool selection and projection across heterogeneous sources. The [preprint](https://arxiv.org/abs/2608.21375), source code, releases, and experimental records remain available. Active software development ended on November 27, 2026. Follow-up experiments did not establish sufficient differentiated utility to justify continued standalone development; they do not invalidate the original paper. See the [final research retrospective](https://github.com/JDeun/SchemaRouter/blob/a741088d98b368cac1b890164d182dcd13c354b3/research/agent-driven-ontology-poc/FINAL-RETROSPECTIVE.md).

**External discussion.** Six external works currently cite these papers; none independently reproduces the original experiments. The [arXiv scoping review (v2, §3.4)](https://arxiv.org/html/2609.39989v2#S3.SS4) cites SchemaRouter as a case where better field F1 coincided with lower answer accuracy. The harness-sensitivity study is cited by [May et al.](https://arxiv.org/html/2603.01209v3#S2), [Xu et al.](https://arxiv.org/html/2609.35873v1#S2), [Lee et al.](https://neurips.cc/media/neurips-2026/Slides/171207.pdf#page=3) (NeurIPS 2026 SLMs workshop), and [ToolBottleneckBench](https://arxiv.org/html/2610.21098v1#S2); the small-model stability study is cited by [Wang and Huang](https://arxiv.org/html/2611.21407v1#S2). Version, section, and what each citation actually discusses are recorded in the [citation log](docs/research-evidence.md).

**Ongoing research.** [Relational Tool Memory](https://github.com/JDeun/relational-tool-memory) explores how agents can generalize tool-use experience and revise it when evidence changes. Design v1.0 is frozen, local verification is complete, and the M4 evaluation (v1.1) is done, with 132 experiments recorded — including a Qwen3.5 physical-decoder comparison against matched text-LoRA controls. The next gate is GB10 CUDA verification; the paper target is arXiv (2027).

**Research interests**

- Agent execution reliability, field-aware retrieval, and local context arbitration.

---

## Teaching & Industry Collaboration

- **Sungkyunkwan University** — industry mentor, *Next-Generation Semiconductor Capstone Design* (three semesters); RAG course material for the industry–academia course.
- **Daelim University** — faculty seminar on building with generative AI.
- **Hanyang Women's University × KAILOSLAB** — teaching assistant, Intel AI program.

---

## Recognition & Exhibitions

- **ITU AI for Good** — KAILOSLAB's AIMI listed as Use Case 11 in the *"Innovate for Impact" Interim Report 2026*; presented the use case online in English (July 2026).
- **International exhibitions** — demonstrated AIMI and supported booth operations at Smart City Expo World Congress 2025 (Barcelona, Seoul Pavilion), PATINEX 2026 (gold booth), and nano tech, the 26th International Nanotechnology Exhibition & Conference (Tokyo Big Sight, December 2026).

---

## In Depth

The projects share a practical concern: what should happen when model output is incomplete, uncertain, or wrong?

**Helm and kevin-agent-kit** explore explicit execution boundaries, review, and durable evidence. **local_context** is a small utility extracted from my own agent workflow. **GrowWise, LangTextFlow, and AudioScoreTool** turn imperfect model output into records, captions, or scores that people can inspect and correct. **AgentWearLink** keeps wearable integration separate from the agent runtime.

The goal is useful, verifiable software rather than a new framework for every problem.

---

## Company & Private Work

Much of my production work cannot be published as a public repository. It has included multi-agent RAG and orchestration, internal AI assistants, document and structured-data pipelines, and retrieval across heterogeneous sources.

---

## How I Work

- **Explicit over magical** — make execution policies, authority boundaries, and evidence inspectable.
- **Preserve the source** — distinguish original records from model-generated interpretations and keep human correction possible.
- **Use before expanding** — prefer existing components and a small working solution; extend only when a concrete need remains.
- **Say what is not finished** — distinguish automated tests, real-world acceptance, and public release.
- **Learn from negative results** — preserve experimental evidence and stop work when further investment is not justified.

---

## Background

- **2025–present** — KAILOSLAB, agent/RAG engineering for the AIMI materials AI platform (joined as contractor in Oct 2024, building AI data-construction tools for an NIA project; converted to full-time Jan 2025).
- **Education** — B.A., Korean Language & Literature and Cultural Contents (double major), Hoseo University (2017).

## Contact

Happy to talk about LLM operational reliability, agentic RAG and routing, or local-first AI and privacy boundaries.

- Email: [jdmeekboi@gmail.com](mailto:jdmeekboi@gmail.com)
- LinkedIn: [linkedin.com/in/kevinthemeekboi](https://www.linkedin.com/in/kevinthemeekboi)

If any of the packages above are useful to you, you can [sponsor the work](https://github.com/sponsors/JDeun).
