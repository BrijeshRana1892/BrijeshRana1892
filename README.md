<div align="center">

<img src="assets/hero.svg" width="100%" alt="Brijesh Rana. I build AI systems, the services behind them, and the checks that stop a bad release. Dots run along a track; one is held at a gate until a fingerprint lets it through." />

<br><br>

<a href="https://brijesh-rana-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-6c63ff?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>&nbsp; <a href="https://www.linkedin.com/in/brijesh-tech"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge" alt="LinkedIn" /></a>&nbsp; <a href="https://x.com/Brijesh0302"><img src="https://img.shields.io/badge/Brijesh0302-110e29?style=for-the-badge&logo=x&logoColor=white" alt="X, @Brijesh0302" /></a>

</div>

I'm a software engineer with 3+ years of experience, and my current work is mostly AI: RAG, agents, and the tests that show whether they can be trusted. I just finished my M.S. in Computer Science at Cal State Long Beach, and I'm looking for a full-time software or AI engineering role.

```ts
// brijesh.config.ts

export const brijesh = {
  pronouns: "he/him",
  focus:    ["RAG", "AI agents", "LLM evaluation"],
  now:      "Testing AI agents before their changes go live",
  building: "PulseGate, Touch ID approval for risky releases",
  next:     "A multi-RAG project",
  openTo:   "Full-time software and AI engineering roles",
  funFact:  "I debug with console.log and I'm not ashamed",
};
```

## What I do with AI

| Area | What I do |
|:--|:--|
| **RAG** | Split code by function, embed it, search it, and drop any source the model cites but was never shown |
| **Agents** | Build LangChain agents that use tools, with checks on what they are allowed to change |
| **Evaluation** | Score agent behavior across 500+ test runs before anything is rolled out |
| **Models and GPUs** | Train a U-Net in PyTorch, write CUDA kernels, and measure where LLM response time goes |

## Things I've built

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/BrijeshRana1892/AI-CodeReview-Tool"><img src="assets/code-review.svg" width="100%" alt="A changed line of code is matched with two related files and the OWASP security notes, and together they produce one finding: High, SQL injection." /></a>

### [AI Code Review Tool](https://github.com/BrijeshRana1892/AI-CodeReview-Tool)

A RAG pipeline that reviews GitHub pull requests. It looks up related code in the repo and a set of security and best-practice notes, then asks an LLM for findings and shows them on the diff.

**RAG, embeddings, vector search, OpenAI API, Node.js, React, Redis**

The AI review work is in [pull request 1](https://github.com/BrijeshRana1892/AI-CodeReview-Tool/pull/1)

</td>
<td width="50%" valign="top">

<a href="https://github.com/BrijeshRana1892/COA-NOVA"><img src="assets/llama-latency.svg" width="100%" alt="Line chart of median milliseconds per token from 64 to 1024 tokens of context. OpenLLaMA 3B rises from 60 to 87 ms, TinyLlama 1.1B from 20 to 32 ms." /></a>

### [LLaMA latency study](https://github.com/BrijeshRana1892/COA-NOVA)

Measures where the time goes when a language model writes each token on Apple silicon. Memory traffic is the main limit: halving the precision made it about 1.9× faster.

**Python, PyTorch, Hugging Face, Metal**

Graduate project, with a written paper

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/BrijeshRana1892/LithoOpt-GPU"><img src="assets/lithoopt.svg" width="100%" alt="The word Litho as printed by the simulator. Uncorrected it smears and 728 pixels are wrong; with the optimized mask 240 are wrong." /></a>

### [LithoOpt](https://github.com/BrijeshRana1892/LithoOpt-GPU)

Simulates how light prints a chip, then redraws the mask so the print comes out right. My CUDA kernels run 138× faster than the NumPy version, and a U-Net predicts the corrected mask in 6.7 ms.

**Python, CUDA, C++, PyTorch, FastAPI, TypeScript**

[Try the live demo](https://lithoopt.vercel.app)

</td>
<td width="50%" valign="top">

<img src="assets/pulsegate.svg" width="100%" alt="PulseGate holding release v2.4.0 with a risk score of 60 because it touches payment code and changed no tests, with Reject and Approve buttons." />

### PulseGate

Holds a risky GitHub release until someone approves it with Touch ID. A Java service scores the risk, a Mac app signs the decision inside the Secure Enclave, and a live dashboard shows what is waiting.

**Java, Spring Boot, Swift, Next.js, TypeScript, WebSockets, Playwright**

Runs on my Mac today. The code is not public yet.

</td>
</tr>
</table>

Earlier full-stack projects: [Codetique](https://github.com/BrijeshRana1892/codetique), pair programming in the browser ([demo](https://codetique-brown.vercel.app)); [StudyTech](https://github.com/BrijeshRana1892/studyTech), a course platform with payments ([demo](https://study-tech-ashen.vercel.app)); and [Loadr](https://github.com/BrijeshRana1892/Loadr), file sharing that deletes files after a day ([demo](https://loadr-six.vercel.app)).

## Experience

| When | Role | What I did |
|:--|:--|:--|
| Jun&nbsp;2026<br>to&nbsp;now | **AI Systems Research Assistant**<br>CSU AI Research Initiative | Build Python tools that test AI agents and check their changes before rollout, across 500+ test runs |
| May&nbsp;2025<br>to&nbsp;May&nbsp;2026 | **Software Engineer**<br>Associated Students, Inc., CSULB | Shipped React and TypeScript portals for 10K+ campus users, built payment APIs where a retry can't charge twice, and took on-call shifts |
| Jun&nbsp;2023<br>to&nbsp;Jan&nbsp;2025 | **Software Engineer**<br>Zluck Solutions, India | Built backend services and kept background jobs at 99.2% completion with worker pools, retries and dead-letter queues |
| Dec&nbsp;2022<br>to&nbsp;May&nbsp;2023 | **Software Engineer Intern**<br>Crest Data Systems, India | Fixed parsing and memory bugs in a C/C++ log engine with gdb and Valgrind |

**Education:** M.S. in Computer Science, California State University, Long Beach, 2026 (GPA 3.8). B.Tech. in Computer Science and Engineering, Charotar University of Science and Technology, 2023 (GPA 3.7).

## Tech stack

<table>
<tr>
<td colspan="2" valign="top">

**AI and RAG**

<img src="https://img.shields.io/badge/LangChain-6c63ff?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" /> <img src="https://img.shields.io/badge/LangGraph-6c63ff?style=for-the-badge&logo=langgraph&logoColor=white" alt="LangGraph" /> <img src="https://img.shields.io/badge/OpenAI%20API-6c63ff?style=for-the-badge" alt="OpenAI API" /> <img src="https://img.shields.io/badge/Pinecone-6c63ff?style=for-the-badge" alt="Pinecone" /> <img src="https://img.shields.io/badge/PyTorch-6c63ff?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" /> <img src="https://img.shields.io/badge/Hugging%20Face-6c63ff?style=for-the-badge&logo=huggingface&logoColor=white" alt="Hugging Face" /> <img src="https://img.shields.io/badge/CUDA-6c63ff?style=for-the-badge&logo=nvidia&logoColor=white" alt="CUDA" />

Retrieval-augmented generation, embeddings, vector search, tool-using agents, LLM evaluation, structured output

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Languages**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=java%2Cpython%2Cts%2Cjs%2Cswift%2Ccpp%2Cc%2Cgo%2Cbash&perline=9&theme=dark" /><img src="https://skillicons.dev/icons?i=java%2Cpython%2Cts%2Cjs%2Cswift%2Ccpp%2Cc%2Cgo%2Cbash&perline=9&theme=light" alt="" /></picture>

Java, Python, TypeScript, JavaScript, Swift, C++, C, Go, Bash, SQL

</td>
<td width="50%" valign="top">

**Web and backend**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react%2Cnextjs%2Cnodejs%2Cspring%2Cfastapi&perline=9&theme=dark" /><img src="https://skillicons.dev/icons?i=react%2Cnextjs%2Cnodejs%2Cspring%2Cfastapi&perline=9&theme=light" alt="" /></picture>

React, Next.js, Node.js, Spring Boot, FastAPI, REST, gRPC, WebSockets

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Data and cloud**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=postgres%2Credis%2Ckafka%2Ccassandra%2Caws%2Cdocker%2Ckubernetes&perline=9&theme=dark" /><img src="https://skillicons.dev/icons?i=postgres%2Credis%2Ckafka%2Ccassandra%2Caws%2Cdocker%2Ckubernetes&perline=9&theme=light" alt="" /></picture>

PostgreSQL, Redis, Kafka, Cassandra, AWS, Docker, Kubernetes

</td>
<td width="50%" valign="top">

**Testing and tools**

<picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=jest%2Cgithubactions%2Clinux%2Cgit&perline=9&theme=dark" /><img src="https://skillicons.dev/icons?i=jest%2Cgithubactions%2Clinux%2Cgit&perline=9&theme=light" alt="" /></picture>

Playwright, Jest, JUnit, PyTest, OpenTelemetry, GitHub Actions, Linux, Git

</td>
</tr>
</table>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BrijeshRana1892/BrijeshRana1892/output/github-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/BrijeshRana1892/BrijeshRana1892/output/github-snake.svg" width="100%" alt="A snake eating the squares of my GitHub contribution graph" />
</picture>
