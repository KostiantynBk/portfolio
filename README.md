# Kostiantyn Bakulin — AI & Backend Projects Portfolio

AI engineer and technical lead. Python backends, multi-agent systems, voice
agents, RAG, and automation. Commercial work on trading platforms and
multi-agent products; repos below are selected systems you can run.

## Skills

**Backend & data:** Python, FastAPI, Pydantic, asyncio, TypeScript, Node.js,
Fastify, Zod, WebSocket, Redis, PostgreSQL, TimescaleDB, SQLite, DuckDB, Polars

**Trading & research:** WebSocket, FIX, NumPy, pandas, SciPy, statsmodels,
scikit-learn, PyTorch, MATLAB, Jupyter, Parquet, S3

**Agents & RAG:** OpenAI Responses API, Meta Model API (Muse Spark, structured
outputs, background web search), n8n, MCP, Vapi.ai, LangChain, Chroma,
Sentence-Transformers, IBM Bob (IDE, Shell, custom modes, subagents),
Evolus (agents, knowledge libraries, AI Tools), Vultr Serverless Inference,
mutation testing, deterministic evidence verification

**Web & testing:** React, Vite, Vitest, deterministic state reducers, journal replay

**Open models:** Gemma 4 (vision + text), vLLM on AMD ROCm (Instinct MI300X), AMD Token Factory

**Delivery:** Docker, gVisor (runsc), Vultr Cloud Compute, Kubernetes, Terraform, AWS (EC2), Azure, Vercel, GitHub Actions, CircleCI, Prometheus, Grafana, systemd, Ubuntu

Client work (not in these repos): FIX / WebSocket ingest, Kafka, Aeron
(low-latency order messaging), Redis Streams, TimescaleDB, Postgres,
Spark, Parquet/S3, DuckDB/Polars, Docker/K8s, Terraform, AWS EC2, Azure,
Prometheus/Grafana.

These repos: FastAPI, Pydantic, TypeScript/Node.js/Fastify, React/Vite,
OpenAI, Meta Muse Spark, Gemma 4 on AMD, Vultr Serverless Inference,
SQLite, Next.js, n8n, RAG/Chroma/LangChain, Vapi, gVisor sandboxes,
systemd/Ubuntu, trading-research CLIs.

---

## Hackathons

### ThoughtPartner — An Independent Perspective on Your Idea (#BuildHybridAI 2026, Nov 2026)

**Repository & setup:** https://github.com/KostiantynBk/buildhybridai-2026-app

**Live demo:** https://buildhybridai-2026-2c9f2.web.app (desktop Chrome with built-in AI for on-device mode)

**Devpost submission:** https://devpost.com/software/thoughtpartner

**Demo video:** https://youtu.be/Bj3ygLC3UMY

**Status:** Submitted solo entry, Web/Chrome track; deployed hackathon prototype.

**Tech stack:** React, TypeScript, Vite, IndexedDB, Chrome Prompt API, Gemma 4 (tested on-device), Gemini 3.5 Flash-Lite with Google Search grounding, Firebase AI Logic, App Check, Remote Config and Hosting

I built ThoughtPartner to give solo builders an independent, source-backed perspective on their product ideas: what already exists, where their idea might differ, and what they could build on or combine. It brings related work and its sources into the planning process so builders can judge those connections for themselves.

**How it works:**

* **Research the idea.** “Research this idea” drafts a short description of the plan. The builder can edit it and must approve it before Firebase AI Logic sends it to Gemini with Google Search grounding. The response includes sources, and the Outbox shows what was sent.
* **Keep planning local.** In on-device mode, Chrome's built-in model reads Markdown, flags assumptions worth checking, and drafts research questions. Code verifies quotes against the plan, and IndexedDB keeps the notebook and history in the browser. Cloud processing of the plan is a separate opt-in, not an automatic fallback.
* **Flag outdated answers.** The app tracks which statements an answer depends on and flags it when those statements change, without sending the answer back to a model.

**Evidence & limitations:** In a small trial, the app surfaced useful related work in **4 of 4 idea-research runs**. I chose the ideas and was the only rater; this does not establish that the app reliably judges originality or improves decisions.

On one 1,333-word plan, the first build extracted **0 of 4** known risky assumptions. After fixes for Markdown structure and stalled calls, four reruns on the same plan extracted **3–4 of 4** and flagged **1–3 of 4** as worth checking. These runs used Gemma 4 on one Windows laptop and the same plan used to guide the fixes; they do not establish accuracy on unseen plans or on Gemini Nano v3. [Full results](https://github.com/KostiantynBk/buildhybridai-2026-app#results-and-limits).

**Why it matters:** ThoughtPartner shows how to combine local inference and cloud research with a clear approval boundary and deterministic checks. It builds on the Sidethought concept below, but reuses none of its code.

---

### Proof of Done — Evidence for AI's “Done” (Vultr Agent Rush Hackathon, Nov 2026)

**Repository & setup:** https://github.com/KostiantynBk/proof-of-done

**Live demo:** https://108-61-195-77.sslip.io/

**Submission, video & slides:** https://lablab.build/ai-hackathons/vultr-hackathon/zenin/proof-of-done

**Certificate of Completion:** https://lablab.build/u/@Zenin/ai-hackathons/vultr-hackathon/certificate

**Results & limitations:** https://github.com/KostiantynBk/proof-of-done/blob/main/docs/results/tuned-run-review.md

**Status:** Submitted solo entry, Challenge 1 — Blast Radius Zero; deployed hackathon prototype, not a production service or compliance certification.

**Tech stack:** Python, FastAPI, Pydantic, SQLite, React, TypeScript, Vite, Docker, gVisor (`runsc`), Vultr Cloud Compute, Vultr Serverless Inference (DeepSeek, GLM and MiniMax), Caddy, systemd

Passing tests do not necessarily guard the behavior a team cares about. Proof of Done reads a specification and review history, checks the agent's evidence, then runs AI-proposed sabotage edits against the tests in disposable sandboxes. Engineering leads can inspect the execution receipts and review proposed guard tests rather than accept an AI coverage claim.

**How it works:**

* **Extract and verify.** Model roles extract requirements, mine recurring review rules and cite implementing code and tests. Deterministic checks validate verbatim quotes, source locations and evidence from independent reviews.
* **Challenge the tests.** Targeted and test-blind agents propose mutations. An AST allowlist filters edits before fresh sandboxes execute them; only a named failing pytest test counts as a kill, not a timeout or crash. A deterministic verdict ladder separates PROVEN, WEAK and UNTESTED results.
* **Contain execution.** A Vultr VM hosts the orchestrator, web UI and runner; all agent model calls use Vultr Serverless Inference. Untrusted code runs as non-root in network-disabled gVisor containers with a read-only root filesystem, memory/CPU/PID limits, a wall-clock kill and recorded teardown. Fake credential canaries support best-effort telemetry; the runtime and configuration enforce isolation.
* **Review and export.** Candidate guard tests run against original code and surviving mutations before reviewer approval for patch inclusion. Reports, patches and hash-chained receipts preserve execution evidence; hashes check consistency, not authenticated provenance.

**Evidence & limitations:**

* One recorded, seeded refund-service audit returned **4 PROVEN, 6 WEAK and 2 UNTESTED** items, versus 10 model coverage claims. **All 65 sandbox records showed destruction.** Two guards were approved and four rejected by Craft Agent navigator under delegated review, not personally by me; no team rule reached PROVEN.
* Four gap attempts were skipped and one component-failure entry was recorded. Equivalent or off-target mutations and a rejected guard's own invalid assumption showed why a survivor or a generated failure is not automatically a product defect. These results are not benchmark accuracy or proof that defects are absent.
* A separately tested current sandbox image passed bounded real-VM checks for network isolation against a reachable control, memory/PID/time caps and cleanup. All 11 test containers (10 gVisor plus one runc control) were absent afterward; this does not revalidate the historical audit on the newer image. The submitted video includes a continuous real fake-canary containment attempt and teardown; failed DNS to an `.invalid` destination alone is not isolation proof.
* Python/pytest targets only. Audit-hook telemetry is best effort, and original audit exports are preserved snapshots with a separately published interpretation.

**Why it matters:**

This project demonstrates deployed multi-agent orchestration, constrained code execution, mutation-based evaluation, deterministic evidence checks, approval gates and auditable teardown. I directed AI coding agents through scoped implementation and review tasks. Fresh event code builds on methods from my RuleProof and Shehar Bano's SoloTrace, with both credited in the repository; no code from either was reused.

---

### Sidethought — A Second Person for Your Idea (Meta Global AI Developer Hackathon, Nov 2026)

**Repository & setup:** https://github.com/KostiantynBk/sidethought

**Demo video:** https://youtu.be/jAXqxTsp-fo

**Status:** Submitted solo entry, Indie Developer track, Build for Your World theme; early prototype, not a production service.

**Tech stack:** TypeScript, Node.js 24, Fastify, WebSocket, React, Vite, SQLite, Zod, Vitest, Meta Model API (`muse-spark-1.3`, Responses API, structured outputs, background web search)

Coding assistants help once you know what to build; working out the idea itself is often still a solo task. Sidethought is a text-first thinking partner that researches assumptions while the conversation continues and contributes its own suggestions without waiting for another prompt. It tracks changes to the plan so earlier advice can be marked outdated rather than repeatedly argued against the wrong version.

**How it works:**

* **Five model roles, one state authority.** Interpreter extracts quote-backed plan changes; Responder streams replies; Deliberator decides what merits research or a contribution; Investigator searches; Checker reviews proposed unprompted remarks. A deterministic, single-writer reducer owns each project's versioned state: models propose, application code validates and decides.
* **Research alongside conversation.** Background search does not block the foreground reply. Sidethought fetches cited pages itself and checks that supporting quotes appear in the retrieved text; finding cards distinguish verified quotes from citation-only claims. A matching quote is not proof that a claim is true or follows from it.
* **Advice tied to its basis.** Findings and queued contributions carry dependencies on plan items. Changes trigger stale checks and delivery-time validation. The submitted video shows a running-club app on Supabase Free, an unprompted restore-and-login verification suggestion, then a switch to Pro with the old finding marked as applying to an earlier version. The suggested restore test was not executed.
* **Reviewed memory, not hidden profiling.** Separate named projects can share explicitly reviewed lessons, with source attribution and recall off by default. SQLite journals and snapshots support replay-based state upgrades; optional browser read-aloud is output only.

**Evidence & limitations:**

* Typecheck, production build and **1,486 automated tests across 135 files** passed on Nov 4. These are engineering checks, not proof of reliable live judgment.
* In small, nonrandomized tuned live samples, research-backed ideas were delivered in **4 of 7 runs**; plan corrections were saved in **5 of 7 later live tests**. These are separate experiments, not benchmark accuracy or a guarantee that initiative and corrections work every time.
* A fresh two-project test recalled a source-only fact with attribution in a reply. Unprompted delivery of a cross-project lesson and improved decision quality were not established.
* Source access and model judgment remain imperfect; caveats can be lost. Voice input and spoken turn-taking, away research, and starter-repository creation remain planned. No hosted live demo is currently offered; use the video or local setup.

**Why it matters:**

This project demonstrates asynchronous agent orchestration, event-driven state management, structured-output validation, evidence provenance, version-aware invalidation and explicit memory controls. I directed AI coding agents through scoped tasks and review gates; Meta Muse Spark is the application runtime. All repository code was written for this event from Oct 27; an earlier exploration of the idea contributed no reused code.

---

### rulejudge — A Judge That Learns from an Expert (Hacktoberfest Hack Day Barcelona, Oct 2026)

**Repository:** https://github.com/KostiantynBk/metalearning-llmaaj

**Results, limitations & run instructions:** https://github.com/KostiantynBk/metalearning-llmaaj#results--full-real-public-run-24-oct-2026

**Tech stack:** Python, Gemma 4 26B-A4B via Gemini API, Docker, structured JSON assessment, automated testing

Solo entry for the Plata challenge: infer an expert's hidden review requirements from labeled bank-support conversations, then judge new whole conversations as `good` or `bad`. The design synthesizes ideas from SAJA, Support Vector Rubrics and SPEAR; it is not a reproduction of their algorithms or benchmark gains.

**How it works:**

* **Learn.** Contrast same-topic bad/good training examples to induce compact requirements, each with applicability and violation boundaries; add an explicitly fixed general correctness check, R00.
* **Assess.** One Gemma request per conversation scores all applicable rules and supplies short evidence pointers. A local non-compensating decision layer marks the conversation `bad` when an active rule meets the selected violation threshold.
* **Package.** Separate Docker `adapt` and `eval` stages persist a frozen runtime and an automatically generated, training-backed explanation; priors-first atomic checkpoints keep output complete if model calls fail.

**Results:**

* On 150 public training and 80 public test examples, macro topic accuracy was **0.833 vs 0.826** for same-model zero-shot Gemma. Both classified 65/80 correctly, with five unique wins each: **no accuracy improvement was demonstrated**.
* Detected 22/30 bad conversations versus 18/30 for zero-shot, but falsely flagged 7/50 good conversations versus 3/50, exposing a recall–false-positive trade-off.
* 204 tests passed. Docker cache replay reproduced the learned rulebook, decision head and predictions; this verifies reproduction with saved responses, not fresh-API stability.

**Limitations & next steps:**

Public-test smoke results informed R00 and model selection, so the reported result is not an untouched held-out estimate. No spending-specific rule was learned. Single-pass judgments lack independent semantic verification, and evidence pointers are not factual proof. Next experiments are controlled verification-pass and rule-ablation comparisons, training-only coverage refinement, and evaluation on untouched data—not claimed improvements.

**Why it matters:**

This project demonstrates research-to-implementation judgment, training/test separation in the runtime, structured LLM evaluation, tested container workflows and honest interpretation of a result that did not beat its baseline. Craft Agent and parallel AI coding agents assisted architecture review, implementation and tests; Gemma is the submitted runtime model. No private training or jury examples are published here.

---

### ShelfReady — Trust Layer for Product Data (AMD Developer Hackathon: ACT III, lablab.ai, Oct 2026)

**Repository:** https://github.com/KostiantynBk/shelfready  
**Live demo:** https://shelfready-liard.vercel.app  
**Submission & demo video:** https://lablab.ai/ai-hackathons/amd-developer-hackathon-act-iii/zenin/shelfready-trust-layer-for-product-data  
**Tech stack:** Gemma 4 31B (vision + text) on AMD Token Factory and an AMD Instinct MI300X (vLLM on ROCm), Python, FastAPI, Pydantic, SQLite, Next.js 16, React 19, Evolus (agent, knowledge library, email AI Tool), Vercel

Solo entry for the Reinvent Commerce and Evolus Business Agents tracks, built in under a week. Online shops copy product data from supplier emails (spec sheet PDF, photos, care label, dimension drawing) that often contradict each other: a wrong size, colour or washing instruction becomes a return, and EU product-safety law (GPSR) requires manufacturer details and safety warnings in the shopper's language. ShelfReady checks the supplier's data against its own evidence before anything goes live.

**How it works:**

* **Read.** Gemma 4 31B extracts the spec from the PDF and reads every photo, care label and dimension drawing, with bounding boxes as evidence.
* **Check.** 17 rules in plain Python compare the supplier's claims with its own evidence and EU listing rules; units and numbers are handled in code, not by the model.
* **Decide.** A review screen shows the spec sheet and the photo side by side with the contradiction highlighted. Measurements the supplier's own drawing settles collapse into one line; everything else waits for a person, and open facts are held back instead of guessed.
* **Publish.** Listing copy, safety warnings and alt text are written from verified facts only, translated into 7 languages and checked in code (numbers, units, names, glossary). A publish gate blocks anything with an open legal item.
* **Evolus agents.** Evolus writes the email that asks the supplier the open questions, and answers shoppers on the shop page from a knowledge library of verified facts, running on the same Gemma 4 31B.

**Results:**

* 57 of 59 planted defects found across 25 supplier submissions (recall 0.966, precision 0.983), with no false alarm on the 6 clean products.
* Audited 250 real Amazon Berkeley Objects listings (900 photos); a person confirmed 29 of 30 photo findings, including a wristwatch filed under chairs, logo-only listings and a brown sofa whose photos are grey.
* 1,593 live Gemma 4 31B calls on AMD; on one MI300X the model read 144 photos per minute (about €0.21 per 1,000 photos).

**Why it matters:**

This project demonstrates building a trustworthy LLM product: a vision model reads documents and photos, deterministic code makes the decisions, every flag shows its evidence, a person stays in control of every fact, and accuracy is measured against a planted ground truth and a human spot check.

---

### RuleProof — Tested Rules for AI Coding Agents (IBM Bob 2.0 Hackathon, lablab.ai, Sep 2026)

**Repository:** https://github.com/KostiantynBk/ruleproof  
**Live demo:** https://ruleproof.vercel.app  
**Submission & demo video:** https://lablab.ai/ai-hackathons/ibm-bob-2-hackathon/zenin/ruleproof-tested-rules-for-ai-coding-agents  
**Certificate:** https://lablab.ai/u/@Zenin/ai-hackathons/ibm-bob-2-hackathon/certificate
**Tech stack:** IBM Bob IDE, Bob Shell (headless), Bob custom modes and subagents, JavaScript, Node.js, GitHub REST API, static dashboard on Vercel

Solo entry built in 48 hours. Teams write rule files (AGENTS.md, `.bob/rules`) for AI coding agents by hand or generate them with `/init`, but nobody measures which rules actually change the agent's behaviour, and every rule costs tokens on every task. RuleProof turns a team's review history into rules that are proven to help.

**How it works:**

* **Mine.** A custom Bob IDE mode (`rule-miner`) runs parallel subagents over review comments, git history, and CI logs, and proposes a rule only for mistakes raised in at least two places, each backed by exact quotes.
* **Verify.** A deterministic checker rejects any rule whose quoted evidence does not appear verbatim in the sources.
* **Test.** For each rule, Bob Shell performs the same coding task headlessly on throwaway copies of the repository, with and without the rule, and a behavioural check scores every result.
* **Ship.** Only rules that measurably raise the pass rate are kept and exported for `.bob/rules/`; rules Bob already follows are flagged as redundant. A public dashboard shows each rule's evidence, pass rates, and Bob's code with and without it.

**Results:**

* 45-run head-to-head across five tasks: Bob with no rules passed 20%, with Bob's own `/init` output 33%, with RuleProof's three rules 100% (95% CIs 7–45%, 15–58%, 80–100%), using a rule file seven times smaller and about 30% cheaper per run.
* On 727 anonymized review comments from three open-source libraries (ky, Express, Fastify), RuleProof mined 23 rules enforced in at least two pull requests (80 of 81 quotes verified). Bob's `/init` for the same repositories wrote 18 KB of rules and fully captured only one of them.
* Built with Bob IDE on a 40-coin event budget (~33 used): 20 documented IDE tasks plus 75 headless Bob Shell A/B runs.

**Why it matters:**

This project demonstrates agent evaluation discipline: treating agent instructions as hypotheses, A/B-testing them against a behavioural check, reporting confidence intervals, and comparing against the vendor's own baseline — plus agent orchestration (custom modes, parallel subagents, headless runs) and evidence verification against hallucinated quotes.

---

## Featured Projects

### 1. Automated Research Multi-Agent System

**Repository:** https://github.com/KostiantynBk/automatedResearch  
**Tech stack:** Python, OpenAI API, Structured Outputs, Pydantic, FastAPI, SQLite, argparse

Automated Research Multi-Agent System is a Python backend prototype that researches a user-provided topic and generates a structured report through a sequential pipeline of specialized AI agents.

The system separates planning, research, writing, and critique into dedicated agent roles. It uses Pydantic models and OpenAI structured outputs to keep agent responses reliable and parseable, with fallback behavior when API credentials or external services are unavailable.

**Main features:**

* Planner agent breaks a research request into clear sub-tasks and success criteria.
* Researcher agent gathers and organizes findings for each task.
* Writer agent compiles findings into a readable structured report.
* Critic agent evaluates the final report for quality, completeness, clarity, and factual grounding.
* Includes an improvement loop when the critic score is below the configured quality threshold.
* Uses Pydantic models for structured data flow between agents.
* Saves research sessions, generated reports, critic feedback, and metadata in SQLite.
* Provides both a CLI interface and FastAPI endpoints with interactive docs.
* Handles missing OpenAI API keys and API failures through deterministic fallback behavior.

**Why it matters:**

This project demonstrates practical multi-agent orchestration, role-based AI system design, structured LLM outputs, local persistence, evaluation loops, CLI/API delivery, and reliability-focused backend engineering.

---

### 2. Terminal AI Trading Research Agent

**Repository:** https://github.com/KostiantynBk/terminalTradingAgent  
**Tech stack:** Python, OpenAI Responses API, SQLite, Pydantic, Binance Public Market Data API, CLI, systemd, Ubuntu VPS

Terminal AI Trading Research Agent is a terminal-based AI trading research tool that fetches crypto OHLCV market data, reads local strategy rules, stores memory in SQLite, and produces structured long, short, watch, or no-trade research decisions.

The project is designed for research and paper-trading workflows only. It does not execute real trades.

**Main features:**

* Fetches crypto OHLCV data from the Binance public market data API.
* Reads local Markdown strategy rules from files.
* Uses the OpenAI Responses API with strict structured outputs.
* Produces structured decisions including bias, confidence, entry zone, stop loss, take profit, reasoning, setup warnings, and risk notes.
* Stores market snapshots, previous decisions, agent logs, and recent symbol history in SQLite.
* Includes deterministic backtesting commands for strategy heuristics.
* Supports TP/SL simulation, timeout handling, fees, slippage, overlap controls, and JSON/Markdown backtest reports.
* Generates timestamped JSON and Markdown research reports.
* Includes Ubuntu VPS deployment preparation with a bootstrap script and systemd service.

**Why it matters:**

This project demonstrates terminal-based AI agent development, local memory management, market-data processing, structured LLM output validation, API loops, and production-style monitoring.

---

### 3. X Market Signal Monitor

**Repository:** https://github.com/KostiantynBk/copyTrading  
**Tech stack:** Python, Playwright, OpenAI Responses API, Pydantic, systemd, Ubuntu VPS

X Market Signal Monitor is an AI-powered market monitoring system that watches selected X profiles and detects posts containing trading-related views, position updates, or market commentary.

The system uses browser automation, structured LLM outputs, local persistence, and duplicate-prevention logic to create an auditable monitoring workflow.

**Main features:**

* Uses Playwright with a saved browser session to poll selected X timelines.
* Maintains login state and extracts recent post text, timestamps, links, and media metadata.
* Uses OpenAI Responses API with structured outputs.
* Extracts tickers, companies, sectors, sentiment, confidence, rationale, and supporting evidence.
* Compares new signals against recent posts from other watched accounts.
* Identifies same-ticker and same-sector opinions.
* Persists seen posts, extracted signals, analysis logs, and generated JSON reports.
* Includes Ubuntu VPS / systemd preparation for continuous monitoring.

**Why it matters:**

This project demonstrates browser automation, AI-based signal extraction, local data persistence, auditability, continuous monitoring, and practical automation around external data sources.

---

### 4. AI Email Triage & Reply Automation Agent

**Repository:** https://github.com/KostiantynBk/emailReply  
**Demo:** https://youtu.be/gN160zCNbAA  
**Tech stack:** Python, OpenAI API, email integration, database logging, Google Sheets / Telegram integration

AI Email Triage & Reply Automation Agent is an AI workflow tool that classifies incoming emails, extracts important information, generates context-aware draft replies, and logs processing results.

The project is designed to simulate a business email workflow where routine messages can be processed automatically while uncertain or sensitive emails are escalated for human review.

**Main features:**

* Classifies incoming emails into categories.
* Extracts key information from the email body.
* Generates context-aware draft replies using the OpenAI API.
* Produces structured outputs such as category, priority, summary, required action, confidence score, and draft reply.
* Adds fallback logic for uncertain, sensitive, or high-priority emails.
* Marks risky or unclear emails for human review instead of handling them automatically.
* Stores processed emails, generated replies, statuses, and error logs.
* Supports external workflow integrations such as Google Sheets and Telegram notifications.

**Why it matters:**

This project demonstrates practical AI workflow automation, structured LLM outputs, fallback logic, database-backed tracking, and real business process automation.

---

### 5. Application Process Agent

**Repository:** https://github.com/KostiantynBk/jobAnalysis  
**Demo:** https://youtu.be/-2XxQz76ZGk  
**Tech stack:** Python, OpenAI Responses API, SQLite, JavaScript

Application Process Agent is an AI-powered job application assistant that analyzes job descriptions and compares them against a predefined resume profile.

The tool helps identify matched skills, missing skills, project improvement opportunities, and generates tailored application material.

**Main features:**

* Analyzes job descriptions against a predefined resume profile.
* Supports English and Ukrainian job descriptions.
* Uses OpenAI Responses API with structured outputs.
* Extracts key requirements and role keywords.
* Identifies matched and missing skills.
* Calculates a match score.
* Suggests which project to build or improve.
* Generates tailored CV bullet points.
* Generates short application notes in the selected language.
* Stores analyzed jobs, generated CV bullets, application notes, match results, and metadata in SQLite.
* Includes a browser-based interface for pasting job descriptions, viewing analysis, copying generated text, and saving jobs.
* Includes local rule-based fallback logic if the OpenAI API key is missing or the API request fails.

**Why it matters:**

This project demonstrates AI-assisted workflow automation, structured outputs, multilingual support, SQLite persistence, browser UI development, and fallback logic.

---

### 6. Lead Processing MVP

**Repository:** https://github.com/KostiantynBk/jobTask  
**Tech stack:** Python, FastAPI, OpenAI API, SQLite, Telegram Bot API, Pydantic

Lead Processing MVP is a small backend prototype for processing landing-page lead submissions after a form is sent.

The project receives JSON lead data, normalizes it, generates an AI summary, classifies the lead, stores the result in SQLite, and sends a Telegram notification when credentials are configured.

**Main features:**

* Exposes a FastAPI endpoint for receiving lead submissions.
* Parses and validates JSON request bodies with Pydantic.
* Normalizes submitted fields such as email, budget, services, timeline, and source.
* Uses the OpenAI API to generate a concise summary of the lead.
* Classifies leads as hot, warm, or cold using a transparent rule-based score.
* Stores raw payloads, normalized payloads, AI summaries, scores, classifications, and notification status in SQLite.
* Sends Telegram notifications through the Telegram Bot API when bot credentials are configured.
* Includes example payloads and clear launch instructions for local testing.

**Why it matters:**

This project demonstrates a pragmatic MVP backend workflow: API input handling, JSON normalization, AI integration, lead scoring, local persistence, and external notification delivery.

---

### 7. MEDICA Business Analytics Dashboard

**Repository:** https://github.com/KostiantynBk/MEDICABusinessAnalyticsDashboard  
**Tech stack:** Python, pandas, SQLite, SQL, Streamlit, Plotly, OpenAI API

MEDICA Business Analytics Dashboard is a simulated end-to-end business analytics system for a scaling medical/e-commerce company. The project combines sales, CRM, marketing, payment, refund, and customer-service data into a unified SQLite analytics layer, calculates key business KPIs, visualizes them in an interactive Streamlit dashboard, and generates automated business reports.

The project uses realistic synthetic data only, so it demonstrates a complete BI workflow without relying on private company data.

**Main features:**

* Generates synthetic business data for customers, orders, order items, products, marketing spend, CRM leads, payments, refunds, and support tickets.
* Loads all datasets into a SQLite analytics database with useful indexes.
* Calculates KPIs including revenue, gross profit, gross margin, CAC, LTV, ROAS, ROMI, CPO, conversion rate, retention, refund rate, and repeat purchase rate.
* Includes reusable SQL analysis for revenue, margin, CAC, ROAS/ROMI, CPO, conversion, retention, refunds, and profit leaks.
* Builds an interactive Streamlit dashboard with executive, marketing, CRM, product profitability, customer retention, and profit-leak analysis views.
* Generates an automated weekly Markdown business report with KPI summaries and recommendations.
* Includes optional OpenAI-powered business insight generation that uses only calculated KPI data.

**Why it matters:**

This project demonstrates practical business intelligence work: data generation, data modeling, SQL analysis, KPI design, dashboarding, reporting automation, and AI-assisted executive insights for a realistic medical e-commerce scenario.

---

### 8. Law Firm Voice Intake Agent

**Repository:** https://github.com/KostiantynBk/VoiceIntakeAgent  
**Tech stack:** Python, FastAPI, Vapi.ai, OpenAI API (gpt-4o), Pydantic, SQLite, vanilla JS

Law Firm Voice Intake Agent is a Python backend that integrates with Vapi.ai to handle inbound phone calls for a personal injury law firm. An AI agent named Alex guides callers through a structured 9-stage intake flow, automatically qualifies or disqualifies them, and logs structured lead data for attorney review.

The system is designed for Morrison & Associates, a fictional personal injury firm, and demonstrates how AI voice agents can replace manual phone screening at scale.

**Main features:**

* Handles Vapi.ai webhook events: call start, mid-call transcript turns, and end-of-call reports.
* Runs a 9-stage conversation state machine: greeting, case type, incident date, injury check, fault determination, treatment, contact capture, booking, and closing.
* Automatically detects ineligible cases based on statute of limitations (3+ years), no reported physical injury, or case type outside personal injury.
* Refers callers with non-personal-injury matters (divorce, criminal, contract) to a state bar referral line and sets outcome to REFERRED_OUT.
* Uses per-stage LLM slot extraction with structured JSON outputs to capture name, case type, incident date, injury status, fault, treatment history, phone number, and appointment slot.
* Extracts a full structured lead summary at end of call using `openai.beta.chat.completions.parse()` with a Pydantic response model.
* Persists all calls, turn-by-turn transcripts, and structured lead data in SQLite.
* Includes a single-file vanilla JS dashboard: call list with color-coded outcomes, full transcript view, and structured lead card per call. Auto-refreshes every 30 seconds.
* Conversation simulation tests cover happy path, old incident, no injury, wrong practice area, and difficult caller scenarios.

**Why it matters:**

This project demonstrates voice AI integration, multi-stage conversation orchestration, structured LLM outputs, business-rule gate checking, end-to-end lead capture, and a practical admin dashboard — all within a focused, real-world use case.

---

### 9. DocsRAG — Retrieval-Augmented Documentation Assistant

**Repository:** https://github.com/KostiantynBk/ragAssistant  
**Tech stack:** Python, OpenAI API, Chroma, Sentence-Transformers, LangChain, FastAPI, Pydantic, SQLite

DocsRAG is a production-style RAG pipeline that answers questions over a technical-docs corpus (LangChain docs) with cited, schema-validated responses. The project benchmarks two chunking strategies and two retrieval configurations, measuring quality with a purpose-built evaluation harness and an LLM-as-judge faithfulness check.

**Main features:**

* Ingests markdown documentation into two Chroma vector database collections using two chunking strategies: recursive character splitting and markdown-header-aware splitting.
* Retrieves relevant chunks via OpenAI `text-embedding-3-small` embeddings and cosine similarity search, then optionally re-scores results with a `cross-encoder/ms-marco-MiniLM-L-6-v2` cross-encoder.
* Generates answers with `gpt-4o-mini` using a strict context-grounding prompt; every answer includes inline source citations referencing doc ID and chunk index.
* Validates all outputs with Pydantic v2: `RAGAnswer` carries the answer text, a `sources` list, a `grounded` boolean, and latency.
* Runs an agent loop using OpenAI function-calling, exposing retrieval as a `retrieve_docs` tool so the model decides when and what to retrieve.
* Evaluates all four configurations (2 chunking × 2 reranker) with an automated harness reporting Hit@1/5/10, MRR, faithfulness score, and average latency.
* Logs every query and every evaluation run to SQLite for reproducible benchmarking.
* Serves the full pipeline via a FastAPI endpoint (`POST /ask`, `GET /eval/latest`, `GET /health`).
* Includes 14 unit tests covering chunking, retrieval, reranking, and the API layer.

**Why it matters:**

This project demonstrates end-to-end RAG engineering: chunking strategy comparison, embedding-based dense retrieval, cross-encoder reranking, structured output validation, agent-loop design, and a rigorous evaluation harness — all wired together into a deployable FastAPI service.

---

### 10. AI Support Ticket Triage Workflow

**Tech stack:** n8n, OpenAI API, Structured Output Parser, Google Sheets, Slack, Webhook/Form triggers

AI Support Ticket Triage Workflow is a low-code AI automation pipeline built in n8n that classifies incoming support tickets, drafts context-aware replies, and routes them for automatic logging or human approval based on priority and confidence.

The system is designed to simulate a real customer-support intake process, where an AI agent handles first-pass triage and drafting while urgent or low-confidence tickets are escalated to a human before any reply goes out.

**Main features:**

* Accepts ticket submissions via a form (or webhook, for real ticketing-system integration such as Zendesk/Intercom).
* Uses an LLM classification chain with a Structured Output Parser to guarantee valid, typed JSON — including automatic re-prompting on malformed model output.
* Produces structured fields: category, priority, sentiment, one-line summary, suggested reply, and confidence score.
* Conditional routing (Switch node) sends high-priority or negative-sentiment tickets down an escalation path, distinct from routine tickets.
* Human-in-the-loop approval gate via Slack ("Send and Wait for Response") — an agent reviews and approves or rejects the AI-drafted reply before anything reaches the customer.
* Logs every processed ticket — classification, draft reply, and outcome — to Google Sheets for auditability.
* Dedicated error-handling workflow: failed LLM calls or malformed input are caught and routed to a fallback path instead of failing silently.
* Input validation step rejects or flags empty/malformed submissions before they reach the model.

**Why it matters:**

This project demonstrates practical AI-to-business-system orchestration: webhook/API integration, structured LLM output validation, conditional routing logic, human-in-the-loop review gates, and production-style error handling — built in a low-code platform (n8n) that mirrors how AI gets integrated into existing business tooling in real companies, rather than built from scratch.

---

### 11. Observable AI Content Pipeline

**Tech stack:** n8n, OpenAI API, Langfuse (LLM observability), Structured Output Parser, Google Sheets

Observable AI Content Pipeline is an n8n workflow that generates business content (e.g. support-article drafts or outreach copy) through an LLM step instrumented end-to-end with observability — every run is traced, timed, costed, and compared against alternate prompt variants.

The project is designed to show how an AI workflow is monitored and iterated on once it's in production, not just how it's built.

**Main features:**

* LLM generation step wrapped with Langfuse tracing, capturing the full input/output, token usage, latency, and per-run cost.
* Structured Output Parser enforces a consistent schema on generated content, with automatic re-prompting on invalid output.
* A/B branch that runs two prompt variants against the same input and logs both outputs side by side for comparison.
* Cost and latency metrics logged per run to Google Sheets, enabling a simple dashboard view of drift or regressions over time.
* Scheduled evaluation sub-workflow that re-runs a fixed set of test inputs periodically and flags outputs that fall below a quality threshold.
* Error handling routes failed generations or trace-logging failures to a fallback path rather than dropping data silently.

**Why it matters:**

This project demonstrates LLM observability and evaluation discipline in a low-code environment — tracing, cost/latency monitoring, and prompt A/B testing — the production-monitoring layer that most AI automation builds skip entirely, and a skill set explicitly requested across current AI-automation job listings.

---

### 12. Multi-Agent Research Desk (n8n)

**Tech stack:** n8n, OpenAI API, AI Agent nodes, Execute Workflow sub-workflows, HTTP Request / Code nodes

Multi-Agent Research Desk is an n8n workflow implementing a supervisor/router pattern: a coordinating agent decomposes an incoming query, dispatches it to specialized sub-agents built as reusable sub-workflows, and merges their outputs into a single structured brief.

The project is designed to show agent orchestration and tool-use as a visual, inspectable system rather than a single monolithic prompt.

**Main features:**

* Supervisor agent (n8n AI Agent node) receives a query and decides which specialized sub-agent(s) to invoke.
* Dedicated sub-workflows, each triggered via "Execute Workflow," act as specialized agents: a web-research agent, a data/calculation agent, and a summarizer agent.
* Cost-aware routing: simple queries are handled by a cheaper model; the supervisor escalates to a stronger model only on low-confidence outputs.
* Conflict handling when sub-agents return contradictory information — the supervisor flags disagreement rather than silently picking one answer.
* Retry logic on individual sub-agent failures before the whole run is marked failed.
* Final structured output (via Output Parser) merges sub-agent results into a single report with per-section sourcing.

**Why it matters:**

This project demonstrates multi-agent system design and orchestration — task decomposition, tool-calling, sub-workflow reuse, cost-aware model routing, and failure handling across agents — implemented visually in n8n, complementing the code-based multi-agent system in project #1 by showing the same architectural pattern built with low-code orchestration tooling.

---

## Professional Experience

### Backend Engineer — Voxum

**App Store:** https://apps.apple.com/nl/app/voxum-app/id6759362982
**Role:** Backend Engineer
**Period:** 09/2024 – 02/2026
**Type:** Hybrid, independent contractor, NDA-protected codebase

Backend engineer on Voxum, a trading-automation app for strategy signals: users build strategies from zones, filters, entry rules, stop-loss, and take-profit, and the backend turns those configs into market-data and signal workflows.

**Stack:** Python, FastAPI, Pydantic, asyncio, WebSocket, FIX, Bybit API, Redis (cache, Streams), PostgreSQL, TimescaleDB, Parquet, S3, DuckDB, Polars, Docker, Kubernetes, Terraform, AWS EC2, Azure, GitHub Actions, CircleCI, Prometheus, Grafana

**High-level responsibilities:**

* Built FastAPI services for strategy automation: live market ingest, signal workflows, and order/journal persistence.
* Ingested market data over WebSocket, FIX, and the Bybit API with asyncio; published events on Redis Streams and cached hot state in Redis.
* Stored ticks/bars in TimescaleDB and orders in Postgres; kept research datasets as Parquet on S3 and queried them with DuckDB/Polars.
* Worked on the strategy-builder path: user-defined tools, entry conditions, validation rules, stop-loss, and take-profit mapped into structured backend workflows and strategy-based signals.
* Packaged services with Docker, deployed on Kubernetes across AWS EC2 and Azure, managed and scaled with Terraform, and ran CI on GitHub Actions and CircleCI.
* Added Prometheus/Grafana dashboards and alerts for ingest lag and service health.
* Collaborated with frontend engineers on the Expo-based mobile app and communicated directly with early users about bugs and requested features.
* Worked under an NDA; private codebase and internal implementation details cannot be shared.

---

### AI Systems Developer — Mediaverse Pte. Ltd.

**Role:** AI Systems Developer  
**Period:** 03/2026 – 05/2026  
**Type:** Remote contractor, NDA-protected codebase and strategy content

Built Python services and agent workflows for a private algorithmic trading automation system, wiring LLM tools to market and application data, and translating desk requirements into backend components, ingest pipelines, and agent hand-offs.

**High-level responsibilities:**

* Built Python services and agent workflows for a multi-agent trading platform, wiring LLM tools to market/application data and automation steps.
* Translated desk requirements into backend components and specs for ingest (Kafka, Aeron for low-latency order messaging), research (Spark, Parquet), and agent hand-offs.
* Implemented statistical and ML utilities with NumPy, pandas, SciPy, statsmodels, scikit-learn, and PyTorch for residualization, regressions, and time-series checks, prototyping in Jupyter and MATLAB before productionizing.
* Worked spec-to-PR with Codex, Claude Code, and Cursor, using Perplexity for research against written contracts.
* Worked under an NDA; strategy logic, parameters, and internal implementation details cannot be shared.

**Why it matters:**

This role covers the hands-on build phase at Mediaverse — wiring agent tools to real market data and shipping backend components against desk requirements — before transitioning into architecture and delivery ownership.

---

### Technical Project Manager / Solutions Architect — Mediaverse Pte. Ltd.

**Role:** Technical Project Manager / Solutions Architect (transitioned from AI Systems Developer)  
**Period:** 05/2026 – 12/2026<br>
**Type:** Remote contractor, NDA-protected codebase and strategy content

Owned specification and architecture for a private algorithmic trading system spanning a live deterministic strategy track and a general-purpose backtesting/execution platform, translating a domain expert's informally-validated strategy logic into implementable, traceable specs.

**High-level responsibilities:**

* Owned specification and architecture for a private algorithmic trading system spanning a live deterministic strategy track and a general-purpose backtesting/execution platform; translated a domain expert's informally-validated strategy logic into implementable, traceable specs.
* Architected the platform's data and execution stack: Kafka for event streaming, Aeron for low-latency order messaging, Redis for hot-state caching, Postgres for order persistence, Docker/Kubernetes for deployment, and Spark/Parquet/pandas for research; infrastructure managed and scaled with Terraform across AWS EC2 and Azure.
* Built tick- and bar-level replay/backtesting infrastructure for futures market data, including versioned result storage and comparison harnesses across strategy variants.
* Supervised a second developer end-to-end: writing scoped task specs, reviewing deliverables, and independently validating reported defects rather than taking them at face value.
* Directed AI coding agents (Claude Code CLI) and a VPS-based autonomous agent for build, test, research, and infrastructure work, under explicit written constraints on what each may write, execute, spend, or access; treated agent output as unverified until independently confirmed.
* Worked under an NDA; strategy logic, parameters, and internal implementation details cannot be shared.

**Why it matters:**

This role demonstrates the shift from writing backend/automation code to owning delivery: architecture and stack ownership, task decomposition for another developer, agent-orchestration discipline (including deliberately constraining agent authority over authoritative documents and spend), and backtesting infrastructure for a live, ungated trading strategy under active development.

---

## Production Reliability & User Feedback

A high-level trading-platform incident example illustrates my troubleshooting approach; employer-specific configuration and confidential implementation details are omitted.

* **Detection:** Monitoring alerted on live ingestion lag while cached state still appeared current and durable persistence fell behind.
* **Investigation:** I compared messaging, database and Kubernetes telemetry and isolated a network-policy issue affecting persistence after a consumer pod was rescheduled.
* **Correction:** I documented the change and validation criteria, corrected configuration through the existing Terraform change process, and rolled the affected deployment.
* **Verification:** I independently checked sustained lag recovery, journal consistency and alert clearance using metrics and a read-only database query rather than accepting a verbal success report.
* **Prevention:** I added a synthetic connectivity check to catch a recurrence earlier.

At Voxum, I also communicated directly with early mobile-app users about bug reports and desired features. This was a practical user-feedback loop, not a claim of formal UAT sign-off or a dedicated QA role.

## Personal Trading & Earlier Development

* Personally traded NQ/ES futures for approximately 18 months and crypto for six months. This is personal market experience, separate from my commercial engineering roles; no profitability claim is implied.
* Earlier independent development included C# game projects and HTML/CSS/basic JavaScript websites. Selected repositories: [airWeb](https://github.com/KostiantynBk/airWeb), [project_farmvest](https://github.com/KostiantynBk/project_farmvest), and [project_ecocabins](https://github.com/KostiantynBk/project_ecocabins). These are earlier projects, not commercial React or .NET experience.

---

## Technical Focus Areas

### AI / LLM

* OpenAI API
* OpenAI Responses API
* structured outputs
* prompt design
* LLM-based classification
* confidence scoring
* fallback logic
* rationale extraction
* AI workflow automation
* AI coding agent direction (Claude Code) and agent guardrail design

### Backend / APIs

* Python backend logic
* REST API concepts
* HTTP / JSON
* external API integrations
* API polling loops
* data ingestion workflows
* workflow automation

### Databases / Storage

* SQLite
* local persistence
* audit logs
* database-backed workflow tracking
* duplicate-prevention logic
* generated JSON and Markdown reports

### Automation / Deployment

* Playwright
* browser session automation
* scheduled polling
* CLI applications
* systemd services
* Ubuntu VPS deployment

### Trading / Market Data

* Bybit API
* Binance Public Market Data API
* OHLCV data processing
* trading signal workflows
* strategy configuration logic
* TP/SL research workflows
* deterministic backtesting
* tick- and bar-level futures replay/backtesting infrastructure

### Project & Delivery

* task scoping and definition-of-done writing for another developer
* review gates distinguishing "passing tests" from "verified correct"
* AI agent supervision and guardrail design (spend limits, write-scope limits, stop-and-report clauses)

---
</document>
