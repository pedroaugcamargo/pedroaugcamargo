### Hi, I'm Pedro 👋

Software Engineer with 18+ years building production systems: distributed backends, multi-tenant SaaS, data-intensive platforms and, more recently, **AI agents that do real work in production**.

I like the hard parts of turning a clever LLM demo into something a business can trust: tool use, failure recovery, human handoff, cost control and clear integration contracts.

---

#### 🤖 What I'm building now

**Multi-tenant CRM SaaS**
- AI agents on WhatsApp that qualify leads and book appointments, using tools against the CRM and handing off to a human seller when needed
- Voice AI agents for inbound and outbound qualification
- RAG knowledge bases so each client's agent answers from its own content
- An MCP server that exposes CRM operations (contacts, opportunities, pipeline moves, follow-ups) as tools for LLM agents
- Real-time messaging under high concurrency, event-driven workflows, caching and search on AWS
- ERP integration (Sankhya): quotes and orders flow back into sales opportunities automatically

#### 🧭 How I design agent systems

- **The agent proposes, the platform decides.** Business rules and policy live in deterministic services, not only in prompts.
- **Every tool call is idempotent.** Retries after a failure must never create a duplicate order or message.
- **External data is untrusted input.** Catalog text, documents and messages can carry prompt injection.
- **Humans stay in the loop** where value, risk or low confidence call for it, and they get the full context when they take over.
- **Measure before shipping.** Reference test sets, regression checks when a prompt or model changes, and cost per task as a design metric.
- **Contracts first.** OpenAPI and versioned events so agents and services can evolve independently.

#### 🏗️ Before that

- **Integritas Solutions (Austin, TX, remote):** enterprise systems for US clients, an email marketing and analytics platform (PostUp) and banking workflows for a credit union (Temenos), in regulated environments
- **SRM Asset (Porto Alegre):** promoted twice, from engineer to technical coordinator. Java/Spring Boot microservices (Eureka, Zuul) for a corporate credit risk platform; redesigned the analytics data model and caching, taking the main dashboard from ~20s to near real-time
- **Cyber Square (founder):** desktop + cloud product with 60,000+ users in 130+ countries, monetized through a partnership with Yahoo

#### 🛠️ Stack

`Java` `Spring Boot` `Node.js` `TypeScript` `REST` `Microservices` `Kafka` `Redis` `Elasticsearch`
`PostgreSQL` `MySQL` `SQL Server` `AWS` `Docker` `CI/CD` `React` `Angular`
`LLM agents` `RAG` `MCP` `Conversational AI` `Voice AI`

#### 📫 Contact

[LinkedIn](https://linkedin.com/in/pedro-a-camargo) · Rio Grande do Sul, Brazil (GMT-3) · Portuguese, English, Spanish
