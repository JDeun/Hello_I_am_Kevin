# Research evidence / 연구 근거 모음

[English profile](../README.md) · [한국어 프로필](../README.ko.md)

공개 출처로 확인할 수 있는 발표·수상·외부 인용을 정리합니다. 논문이 보고한 결과, 외부 문헌의 논의, 독립 재현은 구분합니다.

This log records public evidence for conference work and external citations. A review discussing a reported result is not an independent replication.

## SchemaRouter / External discussion

Original preprint: [SchemaRouter: Field-Aware Tool Routing for Efficient Heterogeneous Agentic RAG](https://arxiv.org/abs/2608.21375), Yong-eun Cho.

| Source | Where to look | What it establishes |
| --- | --- | --- |
| [Component Replacement in LLM Agents: A Critical Scoping Review of Task Benefit and Attribution](https://arxiv.org/html/2609.39989v2#S3.SS4) | v2, §3.4 | Cites SchemaRouter and discusses the reported minimal-field configuration. With tool selection held fixed, field F1 rose from 0.59 to 0.75 while answer accuracy fell from 0.71 to 0.56. |
| [What Does a Skill Actually Do?](https://arxiv.org/pdf/2609.33153v1#page=15) | v1, §4.1 and reference 52 | An earlier version also discusses and cites SchemaRouter. The citation is absent from the [v2 full text](https://arxiv.org/html/2609.33153v2). This is a version-history entry, not an additional current citation claim. |

이 수치는 원 논문의 특정 실험 조건에서 나온 결과입니다. 필드 선택 지표가 좋아져도 최종 답변이 좋아지지 않을 수 있음을 보여주는 사례로 논의됐습니다. 외부 저자가 새 실험으로 검증한 수치는 아닙니다.

## Harness sensitivity / External discussion

Original preprint: [It's Not the Capability: Harness Sensitivity Is Non-Monotone Across LLM Agent Tiers](https://arxiv.org/abs/2605.26731), Yong-eun Cho.

| Source | Where to look | What it establishes |
| --- | --- | --- |
| May et al., [Evaluating Agents Across Runtime Contracts: When Mismatch Costs Efficiency or Quality](https://arxiv.org/html/2603.01209v3#S2) | arXiv v3, §§1–2 and references | Cites the study as evidence that measured performance depends on harness configuration. Its own experiment evaluates transfer between runtimes. |
| Xu et al., [More Programs or More Rolls? Separating Coverage from Specialization in LLM Harnesses](https://arxiv.org/html/2609.35873v1#S2) | arXiv v1, §2 and references | Cites sensitivity across models to motivate task-dependent harness selection. Its experiments hold the target model fixed. |
| Lee et al., [Who Wrote the Final Decision? Auditing Decision Provenance in Small Language Model Agents](https://neurips.cc/media/neurips-2026/Slides/171207.pdf#page=3) | §2 (PDF p. 3), references (PDF p. 7) | Cites the study for non-monotonic harness sensitivity. The citing paper is listed in the [non-archival NeurIPS 2026 SLMs for Agentic Systems workshop](https://slmw2026.github.io/accepted-papers/), not the main track. |
| Zichuan Xu et al., [ToolBottleneckBench: Measuring Tool-Agent Performance under Controlled Pressures and Fixed Harness Budgets](https://arxiv.org/html/2610.21098v1#S2) | arXiv v1 (15 October 2026), §2, “Harness effects,” and references | Cites the finding that a harness change can help one model and hurt another. Its own experiments use a separate benchmark of synthetic enterprise tasks. |

These are citations of the May harness study. None independently reproduces its HEAT-24 experiment.

위 문헌들은 5월 26일 하네스 연구를 인용했습니다. 원 연구의 HEAT-24 실험을 독립 재현한 문헌은 아닙니다.

## Small-model harness stability / External discussion

Original preprint (12 May 2026): [It's Not the Size: Harness Design Determines Operational Stability in Small Language Models](https://arxiv.org/abs/2605.12129), Yong-eun Cho.

| Source | Where to look | What it establishes |
| --- | --- | --- |
| Wang and Huang, [Harness Leverage Across Model Size: A Ladder of Five Local Agent Harnesses from 0.75B to 4.7B](https://arxiv.org/html/2611.21407v1#S2) | arXiv v1 (16 November 2026), §2, “Harness and scaffold effects,” and references | Cites the finding that a minimal harness sometimes underperformed raw prompting. Their own study compares five agent harnesses on 18 artifact-producing tasks; it does not replicate Cho’s 24-task experiment. |

5월 12일 연구의 결과를 관련 연구로 인용한 사례입니다. 원 실험의 독립 재현은 아닙니다.

**Bibliographic reference only / 참고문헌 등재:** Alex Dantart (Humanizing Internet), [Skill Collapse: Degradation of skill routing in LLM agents as the library grows](https://humanizinginternet.com/pdfs/Skill_collapse_en.pdf#page=16), PDF p. 16, reference 12, lists arXiv:2605.12129. This is a public author-hosted report ([organization’s report listing](https://humanizinginternet.com/)), with no dated version specified; verified 24 December 2026. In-text discussion, peer-review status and independent replication have not been verified.

## Conference work / 학회 연구

| Year | Work | Public record |
| --- | --- | --- |
| 2025 | 「AIMI 시스템의 Agentic RAG 적용을 통한 소재 연구 효율성 증대 방안 연구」 · first author / 제1저자 | [KICS Summer Conference Outstanding Paper Award / 한국통신학회 하계 우수논문상](https://conf.kics.or.kr/2025f/supportInform) · [Proceedings / 논문집](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12360754) |
| 2025 | 「AIMI 플랫폼: 신소재 조성–공정–물성 추론을 위한 LLM 기반 RAG–SHAP 통합 아키텍처 설계」 · coauthor / 공동저자 | [KICS Summer Conference official program / 하계 프로그램](https://conf.kics.or.kr/2025s/downloadProgram?type=program#page=93), printed p. 91, 21B-1, 19 June 2025; listed as 조용은 (카이로스랩) |
| 2025 | 「멀티 프레임워크 기반 AI 워크플로우를 지원하는 AIMI 플랫폼 설계」 · coauthor / 공동저자 | [KICS Summer Conference official program](https://conf.kics.or.kr/2025s/downloadProgram?type=program#page=93), 21B-4 · [Proceedings / 논문집](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12360753) |
| 2025 | 「Materials Project를 활용한 신소재 개발 플랫폼 구축 및 데이터 주도 분석 연구」 · coauthor / 공동저자 | [KICS Summer Conference official program](https://conf.kics.or.kr/2025s/downloadProgram?type=program#page=93), 21B-6 · [Proceedings / 논문집](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12360755) |
| 2026 | 「소형 언어 모델의 안정적 운영을 위한 실행 하네스 설계: 비단조 현상 및 형식 골격 붕괴 분석」 · first author / 제1저자 | [KICS Summer Conference program / 하계 학술발표회 프로그램, 25A-1](https://conf.kics.or.kr/2026s/downloadProgram?type=program#page=100) |
| 2027 (scheduled / 발표 예정) | 「반도체 배선용 저비저항 합금 연구를 위한 온톨로지 기반 RAG 프레임워크 개발」 · coauthor / 공동저자 | [34th Korean Conference on Semiconductors / 제34회 한국반도체학술대회 공식 프로그램](https://www.kcsconference.org/2027/program.html), Final Program, undergraduate poster SP-285, 26 January 2027, 16:00–18:00 KST; listed as 조용은 (KAILOS LAB Co. Ltd.) |
| 2027 (scheduled / 발표 예정) | 「반도체 배선용 저비저항 합금 연구를 위한 온톨로지 기반 RAG 지식 데이터베이스 구축」 · coauthor / 공동저자 | [Official KCS 2027 program / 공식 프로그램](https://www.kcsconference.org/2027/program.html), Final Program, undergraduate poster SP-295, 26 January 2027, 16:00–18:00 KST; listed as 조용은 (KAILOS LAB Co. Ltd.) |

The KCS 2027 entries verify the official program listing and coauthorship as of 24 December 2026, not completed presentations, proceedings publication or first authorship.

KCS 2027 두 건은 공식 프로그램에서 공동저자 및 발표 예정임을 확인한 기록입니다. 실제 발표 완료나 논문집 출판, 제1저자 실적을 뜻하지 않습니다.

## Public use-case listing / 공개 사례 등재

- 2026: [ITU AI for Good Innovate for Impact Interim Report 2026](https://www.itu.int/pub/T-AI4G-AI4GOOD-2026-3), [official contents](https://www.itu.int/dms_pub/itu-t/opb/ai4g/T-AI4G-AI4GOOD-2026-3-TOC-HTM-E.htm), Track 9, Use Case 11, “AIMI: The Zero-Waste AI Platform Revolutionizing Materials Development.” This corroborates the public profile's report-inclusion statement for AIMI ([KAILOSLAB's platform page](https://www.kailoslab.com/aimi-platform)). It is a project-level listing, not evidence of an individual award, individual presentation, academic citation or independent performance validation.

ITU 공식 보고서 목차에서 AIMI 사례의 등재를 확인했습니다. 회사 프로젝트 차원의 기록이며, 개인 발표·수상 또는 독립적인 성능 검증을 뜻하지 않습니다.

## Updating this log / 업데이트 기준

For new citations, record the version, section, and the claim that was actually discussed. Keep historical entries if a later version removes the citation. Add work outcomes only when their scope and evidence can be shared publicly.

인용을 추가할 때 문헌 버전·절·논의된 결과를 함께 기록합니다. 이후 버전에서 인용이 빠졌다면 이전 기록은 이력으로 남깁니다. 실무 성과는 공개할 수 있는 범위와 근거가 확인된 경우에만 추가합니다.
