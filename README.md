<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="Toshif Khan — Software Engineer, Backend and Distributed Systems. B.S. Computer Science, Minot State University, May 2027." src="assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://toshifkhan.com">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/toshifkhan/">LinkedIn</a> ·
  <a href="mailto:toshif.khan@ndus.edu">Email</a> ·
  <a href="https://arxiv.org/abs/2609.10952">arXiv</a>
</p>

I'm a CS senior at Minot State University (graduating May 2027) who builds backend and distributed systems and tests them until they break. I implemented Raft from scratch, load-tested a sharded service past 9k requests/sec, and I'm building a cited-answer RAG system over real university documents. I also publish ML security research.

**Looking for:** new-grad Software Engineer roles in backend, infrastructure, or applied AI (2027).

## Highlights

- **Zero data loss** across 3,286 writes with 4 random node kills, including a leader kill, in a 5-node Raft cluster I built in Go
- **9,275 req/s** peak reads and **4,240 req/s** writes, with 0 errors, on a sharded Spring Boot + Redis service. CI confirms **6,116 req/s** reads on every push
- **100% retrieval hit-rate@4** on a 34-question eval set. Answer F1 went from **0.25 → 0.42** after I swapped in an LLM backend on AWS Lambda
- **1st Place**, research paper competition at NCSCC 2026, and **2 MICS papers** (2025, 2026)
- **Lighthouse 62 → 91** on mobile for a production PHP/MySQL site during my 2026 internship

## Featured Projects

### [Distributed Key-Value Store](https://github.com/ToshifK12/kv-store)
`Go` `gRPC` `Protocol Buffers` `Raft`

A Raft implementation written from scratch (not a wrapper around `hashicorp/raft`) running across 5 nodes. Each node serves the client `KVStore` API and the internal Raft RPCs on one gRPC listener.

- Randomized election timeouts. Entries commit only after a majority stores them and they belong to the leader's current term (Raft §5.4.2)
- Fsync'd write-ahead log of term, vote, and log. A killed node reloads its state on restart and catches up as a follower
- Chaos harness kills random nodes mid-workload, then checks that all replicas converge. **3,286 writes, 4 kills, zero data loss**
- Found that a "regression" was actually two bugs compounding: a client retry storm, and a WAL that re-fsyncs the full log on every write. Fixed the first with the server's `leader_hint`. Log compaction is documented as the next gap

### [URL Shortener at Scale](https://github.com/ToshifK12/short-url)
`Java` `Spring Boot` `Redis` `Nginx` `Docker` `GitHub Actions`

A horizontally scaled shortener: Nginx load-balances 2 stateless app instances, and a consistent-hash ring spreads data across 3 Redis shards.

- Consistent hashing (150 virtual nodes per shard). Adding a 4th shard remaps only ~20–25% of keys, which is verified by a test
- Snowflake IDs give coordination-free, time-ordered IDs on each instance, so there's no shared `INCR` counter to bottleneck on
- `wrk` benchmarks: **9,275 req/s** reads and **4,240 req/s** writes, with **0 errors** across 186k+ requests
- The CI `load-test` job reruns the stack on a 2-vCPU runner: **6,116 req/s** reads, 0 errors. 11/11 unit tests pass

### [Campus Knowledge Assistant](https://github.com/ToshifK12/CampusKnowledgeAssistant) · *in progress*
`Python` `FastAPI` `PostgreSQL` `pgvector` `OpenAI` `Docling` `JWT`

Answers student questions about prerequisites and policies using Minot State's catalog, handbook, and financial aid guide. Every answer cites the source document and PDF page.

- Hybrid retrieval over 967 passages: pgvector HNSW for semantic search, Postgres full-text search for keywords, merged with Reciprocal Rank Fusion. Local BGE reranking picks the top 5
- Citation IDs are validated against stored metadata. Below the relevance cutoff, the system answers "I don't know" without calling the LLM
- JWT auth with Argon2 hashing. SQL-level permission filtering for student, professor, and admin roles. Picks the newest edition of a policy when versions conflict
- **Citation bug:** Docling merged paragraphs across PDF pages, and its character offsets didn't line up with the text, so citations pointed to the wrong page. I fixed it by converting each page on its own and verified the fix at the handbook's page boundaries
- Side experiment: compared BM25, dense, sparse, and hybrid retrieval in OpenSearch on a 30-question labeled set

### [Course RAG Assistant](https://github.com/ToshifK12/course-rag)
`Python` `FastAPI` `Pinecone` `Claude API` `AWS Lambda` `API Gateway` `AWS SAM`

A RAG assistant that answers questions over lecture transcripts with cited sources. Deployed serverless on AWS.

- Embeddings, vector store, and generator are each swappable (local TF-IDF/in-memory/extractive ↔ OpenAI/Pinecone/Claude), selected by environment variables
- 34-question eval: **100% hit-rate@4** with both backends. Answer F1 went from **0.25 → 0.42** with Claude
- Private per-user uploads, isolated with Pinecone namespaces and covered by a test
- Handled a credential leak: I revoked and rotated three API keys, purged the git history, and wrote up the incident in the README

### Residence Life Duty Log · *grant-supported capstone, private repo*
`Next.js` `TypeScript` `Supabase` `PostgreSQL` `Vercel`

Replaces paper duty logs and incident reports for Minot State's Residence Life department.

- Postgres Row-Level Security enforces hall-level access in the database, not just in the UI
- Passwordless magic-link/OTP login. Director, hall director, and staff roles. Admin dashboard for granting and revoking hall access
- Hall directors build custom duty-log forms for their own halls
- Tested with 9 staff stakeholders: RAs, hall directors, and the housing director

<details>
<summary><b>More projects</b></summary>
<br>

- **[Missed Order Alerts](https://github.com/ToshifK12/missed-order-alerts)** (`Python` `Streamlit`): learns each customer's ordering rhythm from parsed order emails and flags restaurants that are overdue, as a daily call list for sales reps. Built as an add-on concept for an AI order-entry startup
- **Job Discovery Bot** (`Python` `Telegram Bot API` `Firebase Firestore` `JSearch API`): a Telegram bot that surfaces new job postings automatically

</details>

## Technical Skills

| | |
|---|---|
| **Languages** | Python · Java · Go · TypeScript · JavaScript · SQL · PHP |
| **Backend & Distributed** | FastAPI · Spring Boot · gRPC · REST APIs · Raft · Redis · Nginx · consistent hashing |
| **Data** | PostgreSQL · pgvector · MySQL · Supabase · Pinecone · OpenSearch |
| **Cloud & DevOps** | AWS Lambda · API Gateway · AWS SAM · Docker · GitHub Actions · Vercel · Git |
| **AI / ML** | RAG · hybrid retrieval & reranking · LLM APIs (Claude, OpenAI) · NLP · TF-IDF · logistic regression · LDA topic modeling |
| **Frontend** | Next.js · HTML/CSS |

## Research & Publications

- **Empirical Evaluation of Data Poisoning Attacks in Supervised Learning.** T. Khan, M. Abusaqer. *Midwest Instruction and Computing Symposium (MICS) 2026.* [arXiv:2609.10952](https://arxiv.org/abs/2609.10952) · [PDF](https://toshifkhan.com/Data_Poisoning_Attacks.pdf)<br>
  A benchmark study of label-flipping and backdoor poisoning, showing that standard accuracy metrics can hide a compromised model.
- **Evaluating Quick-Commerce Platforms: A Sentiment and Topic Modeling Analysis of User Reviews.** T. Khan, M. Abusaqer. *Proceedings of MICS 2025.* [PDF](https://toshifkhan.com/Evaluating_Quick-Commerce_Platforms.pdf)<br>
  4,620 app reviews. TF-IDF + logistic regression sentiment classifier (86% accuracy) and LDA topic modeling.

## Awards

- **1st Place, research paper:** Native Computer Science & Cybersecurity Conference (NCSCC) 2026, Turtle Mountain College
- **3rd Place:** Minot State University Academic Showcase, Spring 2026
- **Vice President for Academic Affairs Honor Roll:** Spring 2026

## Experience

| Role | Organization | Dates |
|---|---|---|
| **Web Developer Intern.** PHP/MySQL production site; mobile Lighthouse 62 → 91; rebuilt the quote form, and monthly submissions rose from ~8–10 to ~15–18 afterward | B&B Insulation | May – Aug 2026 |
| **Computer Science Tutor.** Java, Python, data structures, algorithms, debugging | Minot State University | Aug 2026 – Present |
| **Research Assistant** | Global Sports Institute, Arizona State University | 1+ year |
| **Residence Hall Director.** Led hall operations, which is where the Duty Log project started | Minot State University | 2025 – Present |

## GitHub Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.shion.dev/api?username=ToshifK12&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&bg_color=0b1626&title_color=5b9bff&icon_color=5b9bff&text_color=c9d4e3">
    <img alt="GitHub stats for ToshifK12" height="165" src="https://github-readme-stats.shion.dev/api?username=ToshifK12&show_icons=true&hide_border=true&include_all_commits=true&count_private=true&bg_color=f5f8fc&title_color=1f5fd1&icon_color=1f5fd1&text_color=0b1626">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=ToshifK12&hide_border=true&background=0b1626&ring=5b9bff&fire=5b9bff&currStreakNum=e8eef7&sideNums=e8eef7&currStreakLabel=5b9bff&sideLabels=9fb0c8&dates=9fb0c8&stroke=1e2d45">
    <img alt="GitHub contribution streak for ToshifK12" height="165" src="https://streak-stats.demolab.com/?user=ToshifK12&hide_border=true&background=f5f8fc&ring=1f5fd1&fire=1f5fd1&currStreakNum=0b1626&sideNums=0b1626&currStreakLabel=1f5fd1&sideLabels=4a5b73&dates=4a5b73&stroke=d6dfeb">
  </picture>
</p>

---

<p align="center">
  <a href="https://toshifkhan.com">toshifkhan.com</a> ·
  <a href="https://www.linkedin.com/in/toshifkhan/">linkedin.com/in/toshifkhan</a> ·
  <a href="mailto:toshif.khan@ndus.edu">toshif.khan@ndus.edu</a>
</p>
