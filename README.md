<div align="center">

# Hi, I'm Dhruvil Patel 👋

**Senior AI Engineer · Agentic AI, RAG & LLM platforms**

I build AI systems that hold up in production: agents, retrieval, and the evals,
guardrails and cost controls around them.

📍 Vadodara, India &nbsp;·&nbsp; 14+ years in software &nbsp;·&nbsp; 6+ years in AI/ML &nbsp;·&nbsp; 8 years leading teams

[![Website](https://img.shields.io/badge/dhruvilpatel.com-111111?style=for-the-badge&logo=googlechrome&logoColor=white)](https://dhruvilpatel.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhruvilbpatel/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hello.dhruvil@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-4B5563?style=for-the-badge&logo=readthedocs&logoColor=white)](https://dhruvilpatel.com/resume/)

</div>

---

## 🚀 Featured project

### [Haltwatch](https://github.com/dhruvilbpatel/haltwatch) &nbsp;·&nbsp; budgets, health checks and approvals for AI agents

An agent that loops on a paid model, or waits forever on a dead tool, costs money before
anyone looks at a dashboard. Haltwatch checks **before** each model and tool call, so the limit holds.

- **Hard budgets** per run, day or month, for a workspace or a single agent
- **Health checks** for dead agents, stuck runs, missed schedules and tool loops
- **Human approval** for risky tools, on Telegram or in the dashboard. No answer means no.
- **Pause, resume, kill** from the dashboard or a Telegram button, within seconds
- Works with **LangChain / LangGraph, Pydantic AI, OpenAI Agents SDK, Google ADK, CrewAI, Claude Agent SDK** and plain Python
- Live on PyPI and self-hosted with one Docker Compose file. MIT licensed.

```bash
pip install haltwatch
```

<a href="https://github.com/dhruvilbpatel/haltwatch">
  <img src="https://raw.githubusercontent.com/dhruvilbpatel/haltwatch/main/assets/readme/agents.png" alt="Haltwatch agents dashboard" width="100%">
</a>

[![Repo](https://img.shields.io/badge/GitHub-haltwatch-181717?logo=github)](https://github.com/dhruvilbpatel/haltwatch)
[![Docs](https://img.shields.io/badge/docs-dhruvilbpatel.github.io%2Fhaltwatch-blue)](https://dhruvilbpatel.github.io/haltwatch/)
[![PyPI](https://img.shields.io/pypi/v/haltwatch)](https://pypi.org/project/haltwatch/)
![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-3776AB)
[![Stars](https://img.shields.io/github/stars/dhruvilbpatel/haltwatch?style=social)](https://github.com/dhruvilbpatel/haltwatch)

---

## 🧠 What I work on

- **Agentic AI:** multi-step agent workflows with LangGraph and LangChain, tool calling, guardrails
- **RAG:** ingestion, chunking, embeddings, vector search, re-ranking, semantic and response caching
- **Evals and observability:** retrieval quality, groundedness and toxicity evals wired into tracing and metrics
- **LLM platforms:** multi-tenant architecture, auth, PII controls, audit trails, and SLOs for latency, cost and reliability

## 🛠️ Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Bedrock-01A88D?style=flat-square&logo=amazonwebservices&logoColor=white)
![SageMaker](https://img.shields.io/badge/SageMaker-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

---

## 💼 Experience

| Role | Where | When |
| --- | --- | --- |
| **Senior AI/ML Engineer** | WebChipArmor, Vadodara | Apr 2024 – now |
| **Data Scientist** | Odysseus Solutions, Vadodara | 2020 – 2024 |
| **Sr. Android Developer / Project Manager** | Codeblaze Technologies | 2017 – 2020 |
| **Sr. Android Developer / Team Lead** | Webmyne Systems | 2014 – 2017 |
| **Android Developer** | Geekyways, Taxsmart Technologies | 2012 – 2014 |

<details>
<summary><b>Highlights</b></summary>

<br>

- **LLM cost and latency:** cut LLM cost and improved p95 latency with semantic and response caching in front of model calls.
- **Evals as a standard:** standardised LLM evaluation (retrieval quality, groundedness, toxicity) across projects, wired into tracing so regressions show up before release.
- **Multi-tenant document QA on AWS:** S3 + Glue ingestion with tenant-level access via Lake Formation, OpenSearch / pgvector retrieval, Step Functions orchestration, Cognito auth, Terraform and SageMaker CI/CD.
- **Support knowledge-base assistant:** a production RAG assistant with a feedback loop and eval harness that deflected support tickets.
- **Demand forecasting:** a monitored time-series pipeline and planning dashboards that made booking forecasts more stable for operations.
- **Leadership:** 8 years leading engineers through planning, design and code reviews, and mentoring.

</details>

🎓 B.E., Information Technology, Sardar Patel University (2011)

---

<div align="center">

**Open to Senior AI Engineer and LLM platform roles.** &nbsp;Say hi at [hello.dhruvil@gmail.com](mailto:hello.dhruvil@gmail.com).

![Profile views](https://komarev.com/ghpvc/?username=dhruvilbpatel&color=blueviolet&style=flat-square&label=Profile+views)

</div>
