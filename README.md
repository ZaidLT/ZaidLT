![Zaid Lattouf, AI engineering across products, data platforms and cloud infrastructure.](assets/banner.svg)

# Zaid Lattouf | AI Engineer

I build production AI systems and the data platforms behind them. My work spans agents that can act with permission, memory that stays useful as facts change, and pipelines that turn difficult source material into searchable documents.

## Selected work

**Production AI with persistent memory.** I co-led the agent runtime and was the primary engineer for its standalone memory service. The service retrieves the current facts as preferences and relationships change. I built the evaluation harness we used to choose a retrieval configuration. I also built messaging integrations and the outbound calling integration that lets the AI contact a repair provider, with the user’s approval, to discuss appointment times. [AI platform and memory service](https://zaidlt.github.io/work/agent-platform/)

**Document intelligence at scale.** I built and operated an eight-stage platform for manufacturer manuals and built 160 source collectors upstream. A small model classified clear cases from the first three pages after screening. I reserved longer reads and stronger models for uncertain cases, with a second model as the final cross-check. The pipeline checked brands and model numbers against the manual itself. **100,000+ manuals structured for AI search · September 2026.** [Document platform](https://zaidlt.github.io/work/appliance-knowledge-platform/)

**Cloud delivery and operations.** I owned environments, infrastructure as code, access, deployments and migrations across Azure and Google Cloud. I built shared scheduling and execution records for data workloads, led a production database recovery and diagnosed a separate failover fault. [Infrastructure and migrations](https://zaidlt.github.io/work/infrastructure-migrations/) · [Operations](https://zaidlt.github.io/work/cloud-operations/)

**Open source.** Google ADK merged my error-handling changes, and Mastra credited my regression tests and fix for a bug that counted failed or declined tool calls as results. [Merged pull request #1156](https://github.com/google/adk-js/pull/1156) · [My bug report #28163](https://github.com/mastra-ai/mastra/issues/28163) · [Credited fix #28471](https://github.com/mastra-ai/mastra/pull/28471)

## Independent projects

- **Ad Revenue Reliability.** I built a pipeline that reconciles four advertising feeds and an AI investigator that traces a revenue change to individual report rows. The single agent and the agent team each passed all six test cases. Both withheld the weekly total when a publisher report was missing. [Explore the case study](https://zaidlt.github.io/work/ad-revenue/)
- **Uncharted.** I built an exoplanet observatory from versioned NASA data. Visitors can inspect a Kepler light curve and ask the copilot for the source of a measurement. On stars held out from training, my catalog-screening model reached 0.907 average precision versus 0.698 for logistic regression. [Explore Kepler-10 b](https://uncharted-observatory.vercel.app/worlds/kepler-10-b) · [See the model evaluation](https://uncharted-observatory.vercel.app/research)
- **Agent Cost Down.** I compared five ways to run a tool-using agent and scored the outcomes independently. Starting with Nemotron Nano and escalating to Ultra produced the correct result in 57 of 60 evaluation runs at 74.5% lower estimated inference cost than Ultra alone, though responses took longer. [See the results](https://agent-cost-down-web.vercel.app/) · [Inspect the code](https://github.com/ZaidLT/agent-cost-down)

## Engineering skills

- **Agents and integrations.** Multi-agent orchestration, typed tools, structured outputs, approval steps and outbound AI calling. Google ADK, LangGraph, MCP, FastAPI, Claude API and Agent SDK, OpenAI and Gemini. Development tools include Claude Code hooks, subagents, skills and permissions, and Codex.
- **Memory and retrieval.** Fact versioning, entities and relationships, hybrid search, embeddings and source-linked retrieval. PostgreSQL, pgvector, Python and SQLAlchemy.
- **AI evaluation.** Test harnesses, adversarial examples, Recall@k and MRR, model routing, retries and budget controls. Python, pytest, SQL, NVIDIA Nemotron and Nebius Token Factory.
- **Data engineering.** Batch and streaming pipelines, provenance, schema validation, targeted recovery and release checks. Python, SQL, pandas, BigQuery, Pub/Sub, Dataflow, Azure Functions, Blob Storage and Document AI.
- **Applied ML.** I trained and shipped two vision models on Google Cloud. One learned to read appliance labels from 1,000 photos our team collected. The other sorted incoming documents by type. For Uncharted, I compared screening models on stars held out from training. scikit-learn, Parquet and DuckDB.
- **Software and cloud.** APIs, identity, private networking, migration and recovery. TypeScript, React, C#/.NET, Redis, Azure Cosmos DB, Google Cloud, Azure, Docker, Terraform, Bicep and GitHub Actions.

## Education and certifications

- BEng in Electrical and Software Engineering, McGill University.
- [Claude Certified Architect - Foundations](https://www.credly.com/badges/1a44ff97-ffb7-401e-9b99-a88629b25e9d).
- Previously held Google Cloud Professional Cloud Architect, Professional Data Engineer and Associate Cloud Engineer certifications.

Remote · Canadian and Jordanian citizen

[Portfolio](https://zaidlt.github.io/) · [Capabilities](https://zaidlt.github.io/capabilities/) · [Email](mailto:zaid.lattouf@gmail.com)
