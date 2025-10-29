# Rahul Parihar — GenAI / Cloud Architect (AWS)

**AWS-focused GenAI & Cloud Architect | Event-Driven Microservices | Bedrock & RAG | SRE/Cost Guardrails | Pre-sales to Production**

[GitHub](https://github.com/rahulpariharcopilot) · [Email](mailto:rahulpariharaws@gmail.com)

---

## Summary

I’m an AWS-focused GenAI / Cloud Architect. I’ve spent the last several years building production GenAI platforms: **RAG, prompt governance, and agentic workflows on Bedrock**. I wrap those capabilities in secure microservices, event-driven data pipelines, and **SRE guardrails — latency SLOs, IAM/KMS, audit trails, cost control** — so multiple product teams can ship safely, not just run a demo. I also work directly with stakeholders in **pre-sales and delivery**, translating use cases into reference architectures, effort estimates, and a path to production.

---

## Takeaways from Experience

1) **Customer engagement first.** I lead with questions and listening before solutioning — consultative discovery beats “architecting on the spot.”

2) **Understand the customer’s end goal.** (Shaped at Hitachi Consulting) 
   - Cost efficiency → return infrastructure savings to customers → improve retention → reinvest in innovation → deliver an **awesome** user experience → **stay ahead of competition**.

3) **Deep domain knowledge** across:
   - **EdTech**: 10+ years (NWEA — *28% Assessment, 70% Curriculum*).  
   - **Financial Services**: Barclays (2 programs).  
   - **Telecom**: Amdocs (2 programs).  
   - **Derivatives/Capital Markets**: BSE – CDSL/NSDL, Moody’s (5 programs).  
   - **Insurance**: Skandia (1 year).

4) **Critical thinker — domain + architecture perspective.** This drive led me to pursue **Gen-AI / AI Architect Lead** roles at Hitachi, collaborating with leaders such as **Rajesh Devani, Paul Watson, and Vikas**.

5) **Experience snapshot (Products & Consulting):**
   - **Product companies**: 2001–2005 CMC (*Test Lead*); 2005–2007 Amdocs (*SSME* — Israel/UK for Vodafone UAT); 2007–2010 Cybage; 2011–2012 Accenture Manila (*Testing & Infrastructure, travel assignments*).
   - **Consulting**: Capita/Skandia; **Hitachi Consulting** (*breakthrough to the U.S. for EPP*).

6) **Ability to articulate + deliver at scale (Toyota Motor Sales).**  
   **Cloud Lead** for scalability, performance efficiency, and cost optimization in a multi-vendor environment (Infosys lead; Cognizant, Mindtree, HCC engaged). We formalized NFRs around the **Four Golden Signals** (response time, latency, error rate, saturation) and modeled throughput under concurrency (think-time, pacing, coordination). We defined **Peak vs. Non-Peak** scale-up criteria, aligned **observability** for progress tracking, and produced **cost estimates** and post-incident **tuning + isolation perf test** strategies.

7) **Last decade in EdTech (NWEA → HMH).**  
   Joined via Hitachi Consulting (2016) to lay out the **cloud migration** to a **microservice, event-driven** architecture; led **ETL/ELT** modernization (Postgres → **Snowflake**, 5–7 PB transformation). After acquisition, moved into **AI/Gen-AI transformation** at HMH.

---

## Project Spotlight — “Turn & Talk” Summarization (EdTech)

### 30,000-ft (Business)
- **What it does:** A teacher clicks *“Use AI to summarize your students’ ideas”* and instantly gets a clean summary of **20–30** student responses, plus quick thumbs-up/down feedback to tell the system if it helped.
- **Why it matters:** Saves teacher time, surfaces class-wide themes & outliers, and improves instruction in the moment. This **AI-assisted workflow** is a differentiator that drives **renewals and upsell** of the core curriculum.
- **Success signals:** Teacher adoption & satisfaction, time saved per activity, summary quality (feedback score), and impact on lesson completion/assessment outcomes.

### 10,000-ft (Architecture Overview)
- **UI & GraphQL:** Classcraft micro-frontend calls **Apollo Federation (GraphQL)** with a mutation `summarizeTurnAndTalk(sessionId, promptId)`.
- **Domain API:** Classcraft **Summarization API** (Spring Boot) validates teacher/session, rate-limits, and adds a correlation ID.
- **Gen-AI Platform (FastAPI):**
  - **Prompt Mgmt** fetches the right prompt template & version.
  - **Gateway** builds the LLM request, strips PII, enforces guardrails/validation, and logs prompts/responses for audit.
- **Model Provider (Azure):** Requests go through **Azure API Management** to **Azure OpenAI (GPT-4)**. If provisioned capacity is full, APIM can spill to **PAYG** to protect latency.
- **Data & Async:** Results cached in **Redis**, stored in **Aurora/S3**; an **event** is emitted for analytics/evals without delaying the teacher’s screen.
- **Teacher feedback loop:** Thumbs up/down posts back to GraphQL → stored and used to retrain prompts/evals.

### 100-ft (Concrete Request Path)
1. Teacher clicks CTA → UI sends responses (or an **S3 claim-check** for large payloads) + session metadata.
2. **Summarization API** checks auth (OAuth/SSO), pulls any context, adds `corrId`.
3. **Prompt Mgmt** returns `{prompt_id, version, guardrail_policy}`.
4. **Gateway**:  
   • builds final prompt with in-context data,  
   • **PII scrub** (student names, emails),  
   • attaches **APIM** subscription key,  
   • logs `prompt_id/version/model/tokens`.
5. **Azure APIM → GPT-4** returns a summary.
6. **Gateway** validates (JSON schema, groundedness), stores **Aurora/S3**, warms **Redis**, emits event (`summary.created`).
7. **API → GraphQL → UI** renders the summary and thumbs feedback controls.

---

## Core Skills & Tooling
- **GenAI:** AWS **Bedrock**, RAG, prompt governance, agentic workflows; evaluation harnesses & safety guardrails.  
- **Cloud & Data:** AWS (Lambda, API GW, EventBridge, Kinesis, SQS/SNS, Step Functions, ECS/EKS), **Snowflake**, Postgres/Aurora, Redis, S3.  
- **Services & APIs:** Secure microservices (Java/Spring Boot, Python/FastAPI), GraphQL (Apollo Federation), OAuth/SSO, rate-limits, audit logging.  
- **SRE & Observability:** Latency SLOs, cost controls, IAM/KMS, audit trails; Datadog/New Relic; load/perf testing.  
- **Delivery:** Pre-sales discovery, reference architectures, effort estimates, roadmaps; CI/CD, Terraform, GitHub Actions/Jenkins.

---

## What I’m Looking For
**AI/GenAI Architect • Cloud Architect • MLOps/SRE Leadership** roles where I can take a real use case from discovery → reference architecture → MVP → scaled, governed production — with measurable business impact and cost transparency.

---

### Contact
- 📧 **rahulpariharaws@gmail.com**
- 🔗 **GitHub:** https://github.com/rahulpariharcopilot

---

> *If you’d like a one-pager with architecture diagrams, eval metrics, and safety/PII controls for the projects above, I’m happy to share.*
EOF
