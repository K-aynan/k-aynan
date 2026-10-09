<!-- GitHub profile README | Verified engineering snapshot: 2026-10-09 -->

<div align="center">

<p><strong>BACKEND ENGINEERING &nbsp; / &nbsp; DISTRIBUTED SYSTEMS &nbsp; / &nbsp; AI ENGINEERING</strong></p>

# Kaynan Nascimento

### Building reliable software and the engineering systems that make it verifiable.

Computer Science undergraduate | Brazil | Python / FastAPI | Platform & Systems Engineering

<a href="https://www.linkedin.com/in/kaynan-nascimento-5b0305268/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"></a>
<a href="https://github.com/K-aynan?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Public%20projects-24292F?style=flat-square&logo=github&logoColor=white" alt="Explore public repositories"></a>
<a href="#engineering-activity"><img src="https://img.shields.io/badge/Engineering-Verified%20activity-1875D1?style=flat-square" alt="Verified engineering activity"></a>

</div>

---

## What I work on

I build primarily in **Python**, focusing on backend infrastructure, distributed execution, and the engineering systems surrounding the software development process.

My interests converge on three practical questions: **What happens when work fails halfway through? How do we recover without duplicating effects? How can a change be validated and traced to the exact source that produced it?**

The two main projects where I explore those questions are **Khorion** and **ArcFoundry**.

<table>
<tr>
<td width="50%" valign="top">
<h3>Khorion</h3>
<p><strong>Workflow orchestration and execution infrastructure</strong></p>
<p>An evolving platform for designing, executing, and inspecting workflows. I focus on the backend and the correctness of execution under real-world failure conditions.</p>
<p><strong>Engineering areas</strong></p>
<ul>
<li>Versioned workflows and execution lifecycles</li>
<li>Asynchronous workers and task coordination</li>
<li>Transactional outbox, delivery, and replay</li>
<li>Idempotency, retries, and recovery</li>
<li>Auditability, operational visibility, and API contracts</li>
</ul>
<p><strong>Core tools:</strong> Python, FastAPI, PostgreSQL, Redis, RQ, Alembic, Docker, and pytest.</p>
</td>
<td width="50%" valign="top">
<h3>ArcFoundry</h3>
<p><strong>Engineering infrastructure for multi-repository systems</strong></p>
<p>A separate engineering system for reasoning about changes across repositories without treating GitHub, individual workers, or AI models as the final authority over architecture.</p>
<p><strong>Engineering areas</strong></p>
<ul>
<li>Explicit architecture and capability contracts</li>
<li>Source provenance and dependency analysis</li>
<li>Validation, regression evidence, and review</li>
<li>Governed automation and traceable integration</li>
<li>AI-assisted engineering with verifiable outcomes</li>
</ul>
<p><strong>Guiding principle:</strong> Models can propose changes; evidence and explicit contracts govern acceptance.</p>
</td>
</tr>
</table>

> **Project status:** These are active private engineering projects, not claims of publicly deployed products. Descriptions intentionally focus on engineering scope rather than disclosing private source or operational details. Khorion is the product; ArcFoundry is a distinct engineering system.

## Engineering activity

<div align="center">

<img src="https://raw.githubusercontent.com/K-aynan/k-aynan/main/assets/engineering-activity.svg" alt="Authenticated GitHub snapshot on 9 October 2026: 883 issues opened, 2,698 pull requests opened, and 2,617 pull requests merged" width="100%">

</div>

The old public stats card showed **2 issues** and **8 PRs** because it could not see most private organizational work. The figures above were verified using **authenticated GitHub Search on 9 October 2026**.

| Repository organization | Issues opened by my account | PRs opened by my account | PRs merged |
| :-- | --: | --: | --: |
| Khorion | 140 | 280 | 246 |
| ArcFoundry | 741 | 2,410 | 2,366 |
| **All accessible repositories** | **883** | **2,698** | **2,617** |

<sub>Counts represent GitHub events attributed to <strong>@K-aynan</strong>, including private-repository activity and AI-assisted engineering workflows. They are not counts of handwritten code, commits, independent project authorship, or deployments. This is a dated snapshot, not a live counter. <a href="docs/metrics-methodology.md">Definitions, queries, and verification notes</a>.</sub>

## How I approach engineering

**A green check is evidence, not the end of the investigation.** My preferred workflow is:

1. **Reconstruct the current state.** Read the live code, architectural contracts, open work, and exact base revision.
2. **Make the failure reproducible.** Establish a regression or an explicit invariant before changing behavior.
3. **Implement the smallest coherent boundary.** Reuse existing ownership and avoid parallel sources of truth.
4. **Validate and review adversarially.** Test failure modes, identity, compatibility, and integration, not only the happy path.
5. **Verify the integrated result.** Candidate and merged revisions are distinct validation targets.

I use AI-assisted engineering extensively while keeping architecture decisions, acceptance criteria, and verification explicit. **Automation throughput does not replace engineering accountability.**

## Selected public projects

These smaller repositories contain accessible code and show parts of the foundation behind my larger systems work.

| Project | What it demonstrates | Stack |
| :-- | :-- | :-- |
| **[Help Desk API](https://github.com/K-aynan/HelpDesk-Docker)** | Ticket management, REST endpoints, API organization, and a lightweight browser interface | FastAPI, SQLAlchemy, PostgreSQL, Vercel |
| **[E-commerce Data Visualization](https://github.com/K-aynan/datacharts)** | Exploratory analysis, distributions, correlation, and reproducible plots | Python, pandas, Matplotlib, Seaborn |
| **[Interactive E-commerce Dashboard](https://github.com/K-aynan/Dash_Application)** | Making exploratory charts usable through an interactive web application | Python, Dash, Plotly |

My [public repository list](https://github.com/K-aynan?tab=repositories) also includes coursework and experiments. These are learning artifacts, not substitutes for the private engineering programs above.

## Toolbox

| Area | Technologies and practices |
| :-- | :-- |
| **Languages** | Python, TypeScript, JavaScript, SQL; foundations in C |
| **Backend** | FastAPI, REST/OpenAPI, SQLAlchemy, Alembic, asynchronous processing, worker queues |
| **Data & state** | PostgreSQL, Redis, MySQL, relational modeling, migrations |
| **Frontend** | React, Vue, HTML/CSS, Sass |
| **Platform** | Docker, Linux, Git, GitHub Actions, CI, repeatable environments |
| **Quality** | pytest, regression testing, API/contract tests, architecture validation, observability |
| **AI & data** | LLM integration and evaluation, model-serving exploration, pandas, Plotly, data visualization |

I am especially interested in **reliable workflow systems, engineering automation, architecture analysis, and local AI infrastructure**. My current learning is driven by building and testing systems rather than decorative proficiency bars.

## Where I am heading

I am finishing my **B.Sc. in Computer Science** and building toward backend/platform engineering roles, with growing interests in AI systems and infrastructure. I am open to conversations about **Python backend engineering, platform engineering, and early-career opportunities**.

<div align="center">

**Good systems should be understandable when they work and explainable when they fail.**

[Explore my repositories](https://github.com/K-aynan?tab=repositories) | [Connect on LinkedIn](https://www.linkedin.com/in/kaynan-nascimento-5b0305268/) | [View GitHub contributions](https://github.com/K-aynan)

</div>
