<p align="center">
  <img src="assets/header.svg" alt="Pranay Tej — Applied AI and full-stack engineering. From source data to reviewed actions." width="1080">
</p>

<h1 align="center">Lakshmi Pranay Tej Ravulakol</h1>

<p align="center">
  <strong>Applied AI &amp; full-stack engineering</strong><br>
  Local document intelligence · MCP tools · Retrieval and voice workflows
</p>

<p align="center">
  <a href="https://rlptej.vercel.app/"><img src="assets/portfolio.svg" alt="Explore my portfolio" width="158"></a>
  <a href="https://www.linkedin.com/in/ravulakollakshmipranaytej"><img src="assets/linkedin.svg" alt="Connect on LinkedIn" width="148"></a>
  <a href="mailto:lakshmipranaytej@gmail.com"><img src="assets/email.svg" alt="Email me" width="124"></a>
</p>

<p align="center">
  <a href="#selected-systems">Selected systems</a> ·
  <a href="#how-i-build">How I build</a> ·
  <a href="#beyond-the-featured-work">More projects</a> ·
  <a href="#background">Background</a> ·
  <a href="#lets-build">Connect</a>
</p>

I build around inputs that need careful interpretation: a scanned table, a spoken
question, a conflicting repair update, or a support ticket. I connect the model
or parser to the rest of the workflow—source evidence, persistent state, review
controls, and an interface people can inspect.

I'm a Computer Science undergraduate at **KG Reddy College of Engineering and
Technology**, based in **Hyderabad, India**. I'm open to **AI software engineering
internships, full-stack opportunities, and research collaborations**.

## Selected systems

### 01 / Truecell
**Document intelligence · Python · FastAPI · React · Local OCR**

Convert PDFs and scans into reviewable spreadsheets while retaining the source
of each value. The engineering work covers table reconstruction, page
continuations, validation, explicit corrections, and verified checkpoint recovery.

**Inside the system:** source boxes and evidence states, immutable extraction
baselines, review fingerprints, and separate Draft/Reviewed exports.

**Recorded evidence:** 23/23 generated development cases; 304 Python and 16 frontend
tests passed in the documented release checks.

[Engineering deep dive](https://github.com/Pranay207/Truecell/blob/main/ENGINEERING_DEEP_DIVE.md) ·
[Code](https://github.com/Pranay207/Truecell) ·
[Verification](https://github.com/Pranay207/Truecell/blob/main/reports/BUILD_VERIFICATION.md) ·
[Demo](https://pranay207.github.io/Truecell/demo/)

<details>
  <summary><strong>See the product: source evidence beside the extracted data</strong></summary>
  <br>
  <a href="https://github.com/Pranay207/Truecell">
    <img src="assets/truecell-preview.png" alt="Truecell review workspace showing an extracted table, source evidence, and validation controls. Demonstration data." width="1080">
  </a>
  <p><sub>Actual application capture from the Truecell repository; generated demonstration data.</sub></p>
</details>

### 02 / MobilityRelay
**Assistive repair coordination · TypeScript · MCP · SQLite · Ollama**

Keep conflicting wheelchair-repair reports attributed to their sources, turn
missing information into a question, and prepare a follow-up the user can review.
An independent Alexa+ experience simulator calls six real MCP tools over
Streamable HTTP.

**Inside the system:** transactional reply review, approvals tied to the exact
message and case version, stale-draft rejection, and persistent case histories.

**Recorded evidence:** 231 backend/integration tests and 142 desktop/mobile browser
checks passed in the documented verification. Approved messages use local capture
by default.

[Engineering deep dive](https://github.com/Pranay207/MobilityRelay/blob/main/ENGINEERING_DEEP_DIVE.md) ·
[Code](https://github.com/Pranay207/MobilityRelay) ·
[Verification](https://github.com/Pranay207/MobilityRelay/blob/main/docs/project-guide.md#4-testing-and-latest-results) ·
[Video walkthrough](https://youtu.be/5D_LI0jyQ2o)

<details>
  <summary><strong>See the product: one case, its sources, and reviewed actions</strong></summary>
  <br>
  <a href="https://github.com/Pranay207/MobilityRelay">
    <img src="assets/mobilityrelay-preview.png" alt="MobilityRelay desktop workspace with the repair question, attributed evidence, reviewed actions, and Relay conversation. Fictional demonstration case." width="1080">
  </a>
  <p><sub>Actual application capture from the MobilityRelay repository; fictional case records.</sub></p>
</details>

<sub>The figures above are recorded development checks from October 2026. The linked reports explain synthetic fixtures, tested environments, earlier failures, and remaining validation.</sub>

### 03 / Resolvox
**Conversational retrieval · Python · Streamlit · Gnani · Ollama / Groq**

A multilingual retail-support agent with one conversation across voice and text.
Policy retrieval, verified order access, and confirmed ticket handovers stay
separate, with source context retained for inspection.

**Engineering focus:** hybrid retrieval, conversation state, privacy gates,
bounded repair, and explicit uncertainty.

[Engineering deep dive](https://github.com/Pranay207/Resolvox/blob/main/ENGINEERING_DEEP_DIVE.md) ·
[Code](https://github.com/Pranay207/Resolvox) ·
[Evaluation scope](https://github.com/Pranay207/Resolvox/blob/main/VERIFICATION.md)

### 04 / ShopAssist
**Support copilot & cost lab · Python · Prompt-prefix caching · Token accounting**

A support-decision pipeline and simulated LLM billing harness for studying prompt
prefix reuse, compact structured output, and deterministic routing. The lab makes
the relationship between prompt design and its modeled cost inspectable.

**Engineering focus:** static prompt prefixes, focused policy context,
Python triage/audit stages, and repeatable point-based benchmarks.

[Implementation](https://github.com/Pranay207/shopassist-llm-cost-optimization) ·
[Benchmark and technical report](https://github.com/Pranay207/shopassist-llm-cost-optimization/blob/main/SUBMISSION.md)

## How I build

| Principle | What it looks like in the work |
| --- | --- |
| **Retain the source** | Keep original readings, document locations, attributed reports, and tool results available for review. |
| **Make state changes explicit** | Separate a preview from a saved correction, a draft from approval, and a tool result from a generated claim. |
| **Handle failure as part of the workflow** | Test interrupted operations, stale state, recovery, and rejected actions alongside successful paths. |
| **Explain the evidence** | Publish design trade-offs, reproducible checks, and the limits of each result in engineering deep dives. |

## Beyond the featured work

| Project | Area explored | Read more |
| --- | --- | --- |
| [EduTrackX AI](https://github.com/Pranay207/EDUTRACKX-AI) | Student, teacher, parent, and administrator workflows with Supabase and Gemini | [Architecture and setup](https://github.com/Pranay207/EDUTRACKX-AI#architecture) |
| [DhvaniVyapar](https://github.com/Pranay207/dhvani-vyapar) | A browser voice-ledger prototype with deterministic parsing and documented behavior limits | [Engineering deep dive](https://github.com/Pranay207/dhvani-vyapar/blob/main/ENGINEERING_DEEP_DIVE.md) |
| [ProofPilot AI](https://github.com/Pranay207/ProofPilot-AI) | Merchant dispute evidence, webhook handling, and review workflows | [Repository](https://github.com/Pranay207/ProofPilot-AI) |
| [DeFang](https://github.com/Pranay207/DeFang) | Contract red-flag analysis and rule-based policy checks | [Repository](https://github.com/Pranay207/DeFang) |
| [RetroScan AI](https://github.com/Pranay207/RetroScan-AI) | Computer vision and dashboards for road assets | [Repository](https://github.com/Pranay207/RetroScan-AI) |
| [Forest Guardian](https://github.com/Pranay207/Forest-Guardian) | Mobile patrol tracking, incident reporting, and operational views | [Repository](https://github.com/Pranay207/Forest-Guardian) |

## Toolkit

| Area | Tools I use |
| --- | --- |
| **Languages** | Python, TypeScript, JavaScript, SQL |
| **Applications** | React, FastAPI, Express, Streamlit, Tailwind CSS |
| **AI workflows** | OCR, ONNX Runtime, PyTorch, retrieval, MCP, Ollama, Gemini, Groq |
| **Data and persistence** | PostgreSQL, SQLite, Supabase, source-bound checkpoints |
| **Delivery and verification** | Docker, GitHub Actions, Vercel, pytest, Playwright |

## Background

- **B.Tech, Computer Science** — KG Reddy College of Engineering and Technology, 2024–2028.
- **AI Software Developer Intern** — KG Reddy College of Engineering and Technology, July 2026–present.
- **Technical Intern** — India Space Lab, February–March 2026.
- **Research Intern** — Chaitanya Bharathi Institute of Technology, June–August 2025.

[Experience and project portfolio](https://rlptej.vercel.app/)

## Let's build

I'm interested in AI applications where model behavior, backend state, and the
user's next action need to work together. For an opportunity or collaboration,
I'm happy to walk through the implementation, the decisions, and the checks.

**[Explore my portfolio](https://rlptej.vercel.app/) ·
[Connect on LinkedIn](https://www.linkedin.com/in/ravulakollakshmipranaytej) ·
[Email me](mailto:lakshmipranaytej@gmail.com) ·
[Browse all repositories](https://github.com/Pranay207?tab=repositories)**
