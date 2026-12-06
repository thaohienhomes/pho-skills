# Phở Skills

527 free, openly licensed agent skills (SKILL.md) for research, clinical work, legal, finance, marketing, SEO, sales, data and engineering, collected from 16 publishers and kept unchanged. Browse them with descriptions at [labs.pho.chat/en/skills](https://labs.pho.chat/en/skills).

## Install

```bash
npx skills add thaohienhomes/pho-skills                     # pick skills interactively
npx skills add thaohienhomes/pho-skills --skill review-contract
```

**Claude Code plugins (Phở's own research skills):**

```text
/plugin marketplace add thaohienhomes/pho-skills
/plugin install pho-academic-skills@pho-skills
/plugin install pho-publishing@pho-skills
```

- `pho-academic-skills`: Phở Academic Skills: Take a manuscript through the checks before and after submission: an integrity check of references and numbers, a simulated peer review, a point-by-point response to reviewers, and an AI-use disclosure.
- `pho-publishing`: Phở Publishing: Get research ready to submit: figures sized for a journal, manuscripts in the venue's format, and the reporting checklist for the study design.

Guide to the academic skills (manuscript check, peer review simulation, response to reviewers, AI-use disclosure): [labs.pho.chat/en/academic-skills](https://labs.pho.chat/en/academic-skills).

Or copy a skill folder into `~/.claude/skills/` (Claude Code), `.cursor/skills/`, or your agent's skills directory. Keep its LICENSE file.

**From any MCP client:** connect `https://mcp.pho.chat/mcp` and call `find_skills` / `get_skill`. **In Phở:** each skill page has a "Use in Phở" button ([pho.chat/customize](https://pho.chat/customize)).

## Licences and attribution

Every skill is MIT or Apache-2.0 and stays under its publisher's licence; the LICENSE file sits in its source folder. See [NOTICE.md](NOTICE.md) for each source repository and the commit it was copied at. No publisher endorses Phở. Files are not modified; to change a skill, change it upstream.

A few names exist in more than one source (competitive-brief, start, lead-triage, content-strategy, customer-research, onboarding, seo-audit); pass the folder path to pick one.

## Skills

### AI & machine learning (29)

| Skill | What it does | Source |
|---|---|---|
| [hf-cli](skills/huggingface-skills/hub-and-models/skills/hf-cli/SKILL.md) | Hugging Face Hub CLI (`hf`) for downloading, uploading, and managing models, datasets, spaces, buckets, repos, papers, jobs, and more on the Hugging Face Hub. | Hugging Face (Apache-2.0) |
| [SageMaker Deployment Planner](skills/huggingface-skills/hub-and-models/skills/hf-cloud-sagemaker-deployment-planner/SKILL.md) | Plan and coordinate the deployment of a model to Amazon SageMaker AI. | Hugging Face (Apache-2.0) |
| [hf-mem](skills/huggingface-skills/hub-and-models/skills/hf-mem/SKILL.md) | Hugging Face CLI to estimate the required memory to load Safetensors or GGUF model weights for inference from the Hugging Face Hub | Hugging Face (Apache-2.0) |
| [HuggingFace Best Model Finder](skills/huggingface-skills/hub-and-models/skills/huggingface-best/SKILL.md) | Use when the user asks about finding the best, top, or recommended model for a task, wants to know what AI model to use, or wants to compare models by benchmark scores. | Hugging Face (Apache-2.0) |
| [Hugging Face Dataset Viewer](skills/huggingface-skills/hub-and-models/skills/huggingface-datasets/SKILL.md) | Use this skill for Hugging Face Dataset Viewer API workflows that fetch subset/split metadata, paginate rows, search text, apply filters, download parquet URLs, and read size or statistics. | Hugging Face (Apache-2.0) |
| [Hugging Face Local Models](skills/huggingface-skills/hub-and-models/skills/huggingface-local-models/SKILL.md) | Use to select models to run locally with llama.cpp and GGUF on CPU, Mac Metal, CUDA, or ROCm. | Hugging Face (Apache-2.0) |
| [Hugging Face Paper Pages](skills/huggingface-skills/hub-and-models/skills/huggingface-papers/SKILL.md) | Look up and read Hugging Face paper pages in markdown, and use the papers API for structured metadata such as authors, linked models/datasets/spaces, Github repo and project page. | Hugging Face (Apache-2.0) |
| [Trackio - Experiment Tracking for ML Training](skills/huggingface-skills/hub-and-models/skills/huggingface-trackio/SKILL.md) | Track and visualize ML training experiments with Trackio. | Hugging Face (Apache-2.0) |
| [Transformers.js - Machine Learning for JavaScript](skills/huggingface-skills/hub-and-models/skills/transformers-js/SKILL.md) | Use Transformers.js to run state-of-the-art machine learning models directly in JavaScript/TypeScript. | Hugging Face (Apache-2.0) |
| [TRL](skills/huggingface-skills/hub-and-models/skills/trl-training/SKILL.md) | Post-train LLMs with TRL (Transformers Reinforcement Learning) — SFT, DPO, GRPO, KTO, and reward-model training. | Hugging Face (Apache-2.0) |
| [Checkpoint Promotion](skills/wshobson-agents/llm-engineering/skills/checkpoint-promotion/SKILL.md) | Gate fine-tuned checkpoints with drift budgets, paired comparison, and forgetting checks before promotion. | Seth Hobson (MIT) |
| [Dataset Curation](skills/wshobson-agents/llm-engineering/skills/dataset-curation/SKILL.md) | Prepare, format, and validate datasets for supervised fine-tuning and preference training. | Seth Hobson (MIT) |
| [Embedding Strategies](skills/wshobson-agents/llm-engineering/skills/embedding-strategies/SKILL.md) | Select and optimize embedding models for semantic search and RAG applications. | Seth Hobson (MIT) |
| [Eval Harness First](skills/wshobson-agents/llm-engineering/skills/eval-harness-first/SKILL.md) | Build the evaluation harness that gates every fine-tuning run — golden sets, per-failure-mode graders, judge calibration, and base-model baselines. | Seth Hobson (MIT) |
| [Fine-Tuning Method Selection](skills/wshobson-agents/llm-engineering/skills/finetuning-method-selection/SKILL.md) | Decide whether to fine-tune at all, and route to the right method (SFT, DPO/ORPO/KTO, GRPO/RLVR, continued pretraining) and base model. | Seth Hobson (MIT) |
| [GRPO & RLVR Training](skills/wshobson-agents/llm-engineering/skills/grpo-rlvr-training/SKILL.md) | Train reasoning and verifiable-task behavior with GRPO and reinforcement learning from verifiable rewards (RLVR). | Seth Hobson (MIT) |
| [Hybrid Search Implementation](skills/wshobson-agents/llm-engineering/skills/hybrid-search-implementation/SKILL.md) | Combine vector and keyword search for improved retrieval. | Seth Hobson (MIT) |
| [LangChain & LangGraph Architecture](skills/wshobson-agents/llm-engineering/skills/langchain-architecture/SKILL.md) | Design LLM applications using LangChain 1.x and LangGraph for agents, memory, and tool integration. | Seth Hobson (MIT) |
| [LLM Evaluation](skills/wshobson-agents/llm-engineering/skills/llm-evaluation/SKILL.md) | Implement comprehensive evaluation strategies for LLM applications using automated metrics, human feedback, and benchmarking. | Seth Hobson (MIT) |
| [LoRA & QLoRA Recipes](skills/wshobson-agents/llm-engineering/skills/lora-qlora-recipes/SKILL.md) | Configure LoRA and QLoRA supervised fine-tuning with current best-practice hyperparameters. | Seth Hobson (MIT) |
| [ML Pipeline Workflow](skills/wshobson-agents/llm-engineering/skills/ml-pipeline-workflow/SKILL.md) | Build end-to-end MLOps pipelines from data preparation through model training, validation, and production deployment. | Seth Hobson (MIT) |
| [Preference Optimization](skills/wshobson-agents/llm-engineering/skills/preference-optimization/SKILL.md) | Align a fine-tuned model with preference data using DPO, ORPO, KTO, or SimPO. | Seth Hobson (MIT) |
| [Quantized Export](skills/wshobson-agents/llm-engineering/skills/quantized-export/SKILL.md) | Export a promoted fine-tuned model in the right deployment format — merged safetensors, LoRA-only, GGUF with imatrix, or FP8. | Seth Hobson (MIT) |
| [RAG Implementation](skills/wshobson-agents/llm-engineering/skills/rag-implementation/SKILL.md) | Build Retrieval-Augmented Generation (RAG) systems for LLM applications with vector databases and semantic search. | Seth Hobson (MIT) |
| [Recsys Pipeline Architect](skills/wshobson-agents/llm-engineering/skills/recsys-pipeline-architect/SKILL.md) | Design composable recommendation, ranking, and feed pipelines using the six-stage Source→Hydrator→Filter→Scorer→Selector→SideEffect framework popularized by xAI's open-sourced X For You algorithm. | Seth Hobson (MIT) |
| [Similarity Search Patterns](skills/wshobson-agents/llm-engineering/skills/similarity-search-patterns/SKILL.md) | Implement efficient similarity search with vector databases. | Seth Hobson (MIT) |
| [Trace To Training Data](skills/wshobson-agents/llm-engineering/skills/trace-to-training-data/SKILL.md) | Convert evaluation traces and production logs into SFT examples and preference pairs. | Seth Hobson (MIT) |
| [Vector Index Tuning](skills/wshobson-agents/llm-engineering/skills/vector-index-tuning/SKILL.md) | Optimize vector index performance for latency, recall, and memory. | Seth Hobson (MIT) |
| [Vision-Language SFT](skills/wshobson-agents/llm-engineering/skills/vision-sft/SKILL.md) | Fine-tune vision-language models (VLMs) with supervised learning on image+text data. | Seth Hobson (MIT) |

### Clinical & life sciences (2)

| Skill | What it does | Source |
|---|---|---|
| [Clinical-trial forecast](skills/life-sciences/clinical-trial-forecast/SKILL.md) | Forecasts one registered clinical trial's probability of success from registry records and documents the user supplies: checked research, a critiqued Monte Carlo model, a cited report and a claim ledger. | Anthropic (Apache-2.0) |
| [Clinical Trial Protocol Skill](skills/life-sciences/clinical-trial-protocol-skill/SKILL.md) | Generate clinical trial protocols for medical devices or drugs. | Anthropic (Apache-2.0) |

### Data (16)

| Skill | What it does | Source |
|---|---|---|
| [/analyze - Answer Data Questions](skills/knowledge-work-plugins/data/skills/analyze/SKILL.md) | Answer data questions -- from quick lookups to full analyses. | Anthropic (Apache-2.0) |
| [/build-dashboard - Build Interactive Dashboards](skills/knowledge-work-plugins/data/skills/build-dashboard/SKILL.md) | Build an interactive HTML dashboard with charts, filters, and tables. | Anthropic (Apache-2.0) |
| [/create-viz - Create Visualizations](skills/knowledge-work-plugins/data/skills/create-viz/SKILL.md) | Create publication-quality visualizations with Python. | Anthropic (Apache-2.0) |
| [Data Context Extractor](skills/knowledge-work-plugins/data/skills/data-context-extractor/SKILL.md) | Generate or improve a company-specific data analysis skill by extracting tribal knowledge from analysts. | Anthropic (Apache-2.0) |
| [Data Visualization Skill](skills/knowledge-work-plugins/data/skills/data-visualization/SKILL.md) | Create effective data visualizations with Python (matplotlib, seaborn, plotly). | Anthropic (Apache-2.0) |
| [/explore-data - Profile and Explore a Dataset](skills/knowledge-work-plugins/data/skills/explore-data/SKILL.md) | Profile and explore a dataset to understand its shape, quality, and patterns. | Anthropic (Apache-2.0) |
| [SQL Queries Skill](skills/knowledge-work-plugins/data/skills/sql-queries/SKILL.md) | Write correct, performant SQL across all major data warehouse dialects (Snowflake, BigQuery, Databricks, PostgreSQL, etc.). | Anthropic (Apache-2.0) |
| [Statistical Analysis Skill](skills/knowledge-work-plugins/data/skills/statistical-analysis/SKILL.md) | Apply statistical methods including descriptive stats, trend analysis, outlier detection, and hypothesis testing. | Anthropic (Apache-2.0) |
| [/validate-data - Validate Analysis Before Sharing](skills/knowledge-work-plugins/data/skills/validate-data/SKILL.md) | QA an analysis before sharing -- methodology, accuracy, and bias checks. | Anthropic (Apache-2.0) |
| [/write-query - Write Optimized SQL](skills/knowledge-work-plugins/data/skills/write-query/SKILL.md) | Write optimized SQL for your dialect with best practices. | Anthropic (Apache-2.0) |
| [Apache Airflow DAG Patterns](skills/wshobson-agents/data-engineering/skills/airflow-dag-patterns/SKILL.md) | Build production Apache Airflow DAGs with best practices for operators, sensors, testing, and deployment. | Seth Hobson (MIT) |
| [Data Quality Frameworks](skills/wshobson-agents/data-engineering/skills/data-quality-frameworks/SKILL.md) | Implement data quality validation with Great Expectations, dbt tests, and data contracts. | Seth Hobson (MIT) |
| [Data Storytelling](skills/wshobson-agents/data-engineering/skills/data-storytelling/SKILL.md) | Transform data into compelling narratives using visualization, context, and persuasive structure. | Seth Hobson (MIT) |
| [dbt Transformation Patterns](skills/wshobson-agents/data-engineering/skills/dbt-transformation-patterns/SKILL.md) | Master dbt (data build tool) for analytics engineering with model organization, testing, documentation, and incremental strategies. | Seth Hobson (MIT) |
| [KPI Dashboard Design](skills/wshobson-agents/data-engineering/skills/kpi-dashboard-design/SKILL.md) | Design effective KPI dashboards with metrics selection, visualization best practices, and real-time monitoring patterns. | Seth Hobson (MIT) |
| [Apache Spark Optimization](skills/wshobson-agents/data-engineering/skills/spark-optimization/SKILL.md) | Optimize Apache Spark jobs with partitioning, caching, shuffle optimization, and memory tuning. | Seth Hobson (MIT) |

### Design (23)

| Skill | What it does | Source |
|---|---|---|
| [Theme Factory Skill](skills/anthropic-skills/theme-factory/SKILL.md) | Toolkit for styling artifacts with a theme. | Anthropic (Apache-2.0) |
| [/accessibility-review](skills/knowledge-work-plugins/design/skills/accessibility-review/SKILL.md) | Run a WCAG 2.1 AA accessibility audit on a design or page. | Anthropic (Apache-2.0) |
| [/design-critique](skills/knowledge-work-plugins/design/skills/design-critique/SKILL.md) | Get structured design feedback on usability, hierarchy, and consistency. | Anthropic (Apache-2.0) |
| [/design-handoff](skills/knowledge-work-plugins/design/skills/design-handoff/SKILL.md) | Generate developer handoff specs from a design. | Anthropic (Apache-2.0) |
| [/design-system](skills/knowledge-work-plugins/design/skills/design-system/SKILL.md) | Audit, document, or extend your design system. | Anthropic (Apache-2.0) |
| [/research-synthesis](skills/knowledge-work-plugins/design/skills/research-synthesis/SKILL.md) | Synthesize user research into themes, insights, and recommendations. | Anthropic (Apache-2.0) |
| [User Research](skills/knowledge-work-plugins/design/skills/user-research/SKILL.md) | Plan, conduct, and synthesize user research. | Anthropic (Apache-2.0) |
| [/ux-copy](skills/knowledge-work-plugins/design/skills/ux-copy/SKILL.md) | Write or review UX copy — microcopy, error messages, empty states, CTAs. | Anthropic (Apache-2.0) |
| [Accessibility Compliance](skills/wshobson-agents/frontend-ui/skills/accessibility-compliance/SKILL.md) | Implement WCAG 2.2 compliant interfaces with mobile accessibility, inclusive design patterns, and assistive technology support. | Seth Hobson (MIT) |
| [Design System Patterns](skills/wshobson-agents/frontend-ui/skills/design-system-patterns/SKILL.md) | Build scalable design systems with design tokens, theming infrastructure, and component architecture patterns. | Seth Hobson (MIT) |
| [Interaction Design](skills/wshobson-agents/frontend-ui/skills/interaction-design/SKILL.md) | Design and implement microinteractions, motion design, transitions, and user feedback patterns. | Seth Hobson (MIT) |
| [Android Mobile Design](skills/wshobson-agents/frontend-ui/skills/mobile-android-design/SKILL.md) | Master Material Design 3 and Jetpack Compose patterns for building native Android apps. | Seth Hobson (MIT) |
| [iOS Mobile Design](skills/wshobson-agents/frontend-ui/skills/mobile-ios-design/SKILL.md) | Master iOS Human Interface Guidelines and SwiftUI patterns for building native iOS apps. | Seth Hobson (MIT) |
| [Next.js App Router Patterns](skills/wshobson-agents/frontend-ui/skills/nextjs-app-router-patterns/SKILL.md) | Master Next.js 14+ App Router with Server Components, streaming, parallel routes, and advanced data fetching. | Seth Hobson (MIT) |
| [React Native Architecture](skills/wshobson-agents/frontend-ui/skills/react-native-architecture/SKILL.md) | Build production React Native apps with Expo, navigation, native modules, offline sync, and cross-platform patterns. | Seth Hobson (MIT) |
| [React Native Design](skills/wshobson-agents/frontend-ui/skills/react-native-design/SKILL.md) | Master React Native styling, navigation, and Reanimated animations for cross-platform mobile development. | Seth Hobson (MIT) |
| [React State Management](skills/wshobson-agents/frontend-ui/skills/react-state-management/SKILL.md) | Master modern React state management with Redux Toolkit, Zustand, Jotai, and React Query. | Seth Hobson (MIT) |
| [Responsive Design](skills/wshobson-agents/frontend-ui/skills/responsive-design/SKILL.md) | Implement modern responsive layouts using container queries, fluid typography, CSS Grid, and mobile-first breakpoint strategies. | Seth Hobson (MIT) |
| [Screen Reader Testing](skills/wshobson-agents/frontend-ui/skills/screen-reader-testing/SKILL.md) | Test web applications with screen readers including VoiceOver, NVDA, and JAWS. | Seth Hobson (MIT) |
| [Tailwind Design System (v4)](skills/wshobson-agents/frontend-ui/skills/tailwind-design-system/SKILL.md) | Build scalable design systems with Tailwind CSS v4, design tokens, component libraries, and responsive patterns. | Seth Hobson (MIT) |
| [Visual Design Foundations](skills/wshobson-agents/frontend-ui/skills/visual-design-foundations/SKILL.md) | Apply typography, color theory, spacing systems, and iconography principles to create cohesive visual designs. | Seth Hobson (MIT) |
| [WCAG Audit Patterns](skills/wshobson-agents/frontend-ui/skills/wcag-audit-patterns/SKILL.md) | Conduct WCAG 2.2 accessibility audits with automated testing, manual verification, and remediation guidance. | Seth Hobson (MIT) |
| [Web Component Design](skills/wshobson-agents/frontend-ui/skills/web-component-design/SKILL.md) | Master React, Vue, and Svelte component patterns including CSS-in-JS, composition strategies, and reusable component architecture. | Seth Hobson (MIT) |

### Engineering (163)

| Skill | What it does | Source |
|---|---|---|
| [Frontend Design](skills/anthropic-skills/frontend-design/SKILL.md) | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. | Anthropic (Apache-2.0) |
| [MCP Server Development Guide](skills/anthropic-skills/mcp-builder/SKILL.md) | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through well-designed tools. | Anthropic (Apache-2.0) |
| [Cloudflare Agents SDK](skills/cloudflare-skills/cloudflare-developer/skills/agents-sdk/SKILL.md) | Build, debug, or review Cloudflare Agents SDK applications using the agents package. | Cloudflare (Apache-2.0) |
| [Cloudflare Basin](skills/cloudflare-skills/cloudflare-developer/skills/basin/SKILL.md) | Build and troubleshoot Cloudflare Basin analytics workflows with Basin Pipelines, Basin Catalog, and Basin SQL. | Cloudflare (Apache-2.0) |
| [Cloudflare CLI (`cf`)](skills/cloudflare-skills/cloudflare-developer/skills/cf-cli/SKILL.md) | Cloudflare's official cf CLI (beta) for the public Cloudflare API and Workers projects. | Cloudflare (Apache-2.0) |
| [Discover and build with Cloudflare](skills/cloudflare-skills/cloudflare-developer/skills/cloudflare/SKILL.md) | Discover and choose Cloudflare products for apps, APIs, AI agents, storage, networking, and security. | Cloudflare (Apache-2.0) |
| [Cloudflare Email Service](skills/cloudflare-skills/cloudflare-developer/skills/cloudflare-email-service/SKILL.md) | Implement or troubleshoot Cloudflare Email Sending and Email Routing integrations and their delivery configuration. | Cloudflare (Apache-2.0) |
| [Cloudflare One](skills/cloudflare-skills/cloudflare-developer/skills/cloudflare-one/SKILL.md) | Design, configure, troubleshoot, or review Cloudflare One Zero Trust and SASE deployments. | Cloudflare (Apache-2.0) |
| [Cloudflare One Migrations](skills/cloudflare-skills/cloudflare-developer/skills/cloudflare-one-migrations/SKILL.md) | Assess and plan migrations from existing VPN, SWG, or SASE platforms to Cloudflare One, including policy mapping, parity gaps, and rollout. | Cloudflare (Apache-2.0) |
| [Durable Objects](skills/cloudflare-skills/cloudflare-developer/skills/durable-objects/SKILL.md) | Build, debug, or review Cloudflare Durable Objects code for persistent state and coordination. | Cloudflare (Apache-2.0) |
| [Gateway Workers](skills/cloudflare-skills/cloudflare-developer/skills/gateway-workers/SKILL.md) | Build, debug, or review Cloudflare Workers invoked by the Forward action in Gateway HTTP policies, including the GatewayMiddleware entrypoint, Gateway types, context, and continuation. | Cloudflare (Apache-2.0) |
| [Cloudflare K2](skills/cloudflare-skills/cloudflare-developer/skills/k2/SKILL.md) | Build and troubleshoot Cloudflare K2 or K2 Streams durable logs. | Cloudflare (Apache-2.0) |
| [Next.js on Cloudflare](skills/cloudflare-skills/cloudflare-developer/skills/nextjs-on-cloudflare/SKILL.md) | Build, migrate, and deploy Next.js apps on Cloudflare Workers with vinext. | Cloudflare (Apache-2.0) |
| [Migrate stable → Sandbox SDK 1.0 preview (`@next`)](skills/cloudflare-skills/cloudflare-developer/skills/sandbox-migrate-to-next/SKILL.md) | Migrate Cloudflare Sandbox apps from stable @cloudflare/sandbox to @cloudflare/sandbox@next (SDK 1.0 preview). | Cloudflare (Apache-2.0) |
| [Sandbox SDK — `@next` (1.0 preview)](skills/cloudflare-skills/cloudflare-developer/skills/sandbox-next/SKILL.md) | Build or maintain Cloudflare Sandbox apps on @cloudflare/sandbox@next (SDK 1.0 preview). | Cloudflare (Apache-2.0) |
| [Sandbox SDK — stable package](skills/cloudflare-skills/cloudflare-developer/skills/sandbox-stable/SKILL.md) | Build or maintain Cloudflare Sandbox apps on the stable @cloudflare/sandbox package. | Cloudflare (Apache-2.0) |
| [Web Performance Audit](skills/cloudflare-skills/cloudflare-developer/skills/web-perf/SKILL.md) | Audit, diagnose, or optimize website loading and interaction performance, Core Web Vitals, and Lighthouse performance scores. | Cloudflare (Apache-2.0) |
| [workers-best-practices](skills/cloudflare-skills/cloudflare-developer/skills/workers-best-practices/SKILL.md) | Cloudflare Workers best practices for production applications. | Cloudflare (Apache-2.0) |
| [Workers profiling](skills/cloudflare-skills/cloudflare-developer/skills/workers-profiling/SKILL.md) | Profile or debug CPU usage and memory allocation in deployed Cloudflare Workers and Durable Objects. | Cloudflare (Apache-2.0) |
| [Wrangler CLI](skills/cloudflare-skills/cloudflare-developer/skills/wrangler/SKILL.md) | Run or troubleshoot Wrangler CLI commands in projects that have a wrangler.jsonc, wrangler.json, or wrangler.toml file, including local development, Previews, deployment, and resource management. | Cloudflare (Apache-2.0) |
| [App Store Deployment](skills/expo-skills/expo-apps/skills/eas-app-stores/SKILL.md) | Build and submit iOS and Android apps with EAS to TestFlight, the App Store, or Google Play. | Expo (MIT) |
| [EAS Hosting](skills/expo-skills/expo-apps/skills/eas-hosting/SKILL.md) | Deploy Expo websites and Expo Router API routes to EAS Hosting - export the web bundle, run eas deploy for production and PR preview URLs, manage environment secrets and custom domains, and work withi | Expo (MIT) |
| [EAS Observe](skills/expo-skills/expo-apps/skills/eas-observe/SKILL.md) | Use for anything related to EAS Observe - adding `expo-observe` to an Expo project (AppMetricsRoot/ObserveRoot HOC, markInteractive and ObserveInteractiveMarker, the useObserve hook, the Expo Router / | Expo (MIT) |
| [EAS Update](skills/expo-skills/expo-apps/skills/eas-update/SKILL.md) | Configure and use EAS Update for over-the-air JavaScript and asset updates with expo-updates and EAS CLI. | Expo (MIT) |
| [EAS Update Insights](skills/expo-skills/expo-apps/skills/eas-update-insights/SKILL.md) | Check the health of published EAS Update: crash rates, install/launch counts, unique users, payload size, and the split between embedded and OTA users per channel. | Expo (MIT) |
| [Building Animations in Expo](skills/expo-skills/expo-apps/skills/expo-animation/SKILL.md) | Build animations in React Native and Expo, making the decisions in the order that determines whether they feel right — should it animate, which thread it runs on, which properties, spring or timing, h | Expo (MIT) |
| [Add an App Clip to an Expo App](skills/expo-skills/expo-apps/skills/expo-app-clip/SKILL.md) | Add an iOS App Clip target to an Expo app. | Expo (MIT) |
| [Expo Brownfield](skills/expo-skills/expo-apps/skills/expo-brownfield/SKILL.md) | Integrate Expo and React Native into an existing native iOS or Android app. | Expo (MIT) |
| [Expo Networking](skills/expo-skills/expo-apps/skills/expo-data-fetching/SKILL.md) | Use when implementing or debugging ANY network request, API call, or data fetching. | Expo (MIT) |
| [Expo Design Systems](skills/expo-skills/expo-apps/skills/expo-design-system/SKILL.md) | Build and maintain a design system inside an Expo app - a reusable theme of design tokens (color, spacing, typography, radius, shadow, motion), reusable component structure with variant/size/state pro | Expo (MIT) |
| [iOS (requires Xcode)](skills/expo-skills/expo-apps/skills/expo-dev-client/SKILL.md) | Build and distribute Expo development clients locally or via TestFlight for internal testing. | Expo (MIT) |
| [expo-dom](skills/expo-skills/expo-apps/skills/expo-dom/SKILL.md) | Use Expo DOM components to run web code in a webview on native and as-is on web. | Expo (MIT) |
| [Expo Examples](skills/expo-skills/expo-apps/skills/expo-examples/SKILL.md) | Expo's official example projects - the expo/examples repo of ~70 `with-*` integrations (Stripe, Clerk, Supabase, OpenAI, maps, Reanimated, SQLite, Skia, NativeWind, and more). | Expo (MIT) |
| [Writing Expo Modules](skills/expo-skills/expo-apps/skills/expo-module/SKILL.md) | Guide for creating and writing Expo native modules and views using the Expo Modules API (Swift, Kotlin, TypeScript). | Expo (MIT) |
| [Expo Native UI Guidelines](skills/expo-skills/expo-apps/skills/expo-native-ui/SKILL.md) | Build beautiful, native-feeling Expo screens. | Expo (MIT) |
| [`expo-overview` — router & shared rules for Expo / EAS](skills/expo-skills/expo-apps/skills/expo-overview/SKILL.md) | Entry point and router for every Expo or EAS task. | Expo (MIT) |
| [Expo Project Structure](skills/expo-skills/expo-apps/skills/expo-project-structure/SKILL.md) | Folder structure for a new Expo app. | Expo (MIT) |
| [Expo Router Navigation](skills/expo-skills/expo-apps/skills/expo-router/SKILL.md) | Navigation and routing for Expo Router. | Expo (MIT) |
| [expo-upgrade](skills/expo-skills/expo-apps/skills/expo-upgrade/SKILL.md) | Guidelines for upgrading Expo SDK versions and fixing dependency issues | Expo (MIT) |
| [Web to Native](skills/expo-skills/expo-apps/skills/expo-web-to-native/SKILL.md) | Migrate an existing web React app to a native iOS/Android app with Expo. | Expo (MIT) |
| [/architecture](skills/knowledge-work-plugins/engineering/skills/architecture/SKILL.md) | Create or evaluate an architecture decision record (ADR). | Anthropic (Apache-2.0) |
| [/code-review](skills/knowledge-work-plugins/engineering/skills/code-review/SKILL.md) | Review code changes for security, performance, and correctness. | Anthropic (Apache-2.0) |
| [/debug](skills/knowledge-work-plugins/engineering/skills/debug/SKILL.md) | Structured debugging session — reproduce, isolate, diagnose, and fix. | Anthropic (Apache-2.0) |
| [/deploy-checklist](skills/knowledge-work-plugins/engineering/skills/deploy-checklist/SKILL.md) | Pre-deployment verification checklist. | Anthropic (Apache-2.0) |
| [Technical Documentation](skills/knowledge-work-plugins/engineering/skills/documentation/SKILL.md) | Write and maintain technical documentation. | Anthropic (Apache-2.0) |
| [/incident-response](skills/knowledge-work-plugins/engineering/skills/incident-response/SKILL.md) | Run an incident response workflow — triage, communicate, and write postmortem. | Anthropic (Apache-2.0) |
| [/standup](skills/knowledge-work-plugins/engineering/skills/standup/SKILL.md) | Generate a standup update from recent activity. | Anthropic (Apache-2.0) |
| [System Design](skills/knowledge-work-plugins/engineering/skills/system-design/SKILL.md) | Design systems, services, and architectures. | Anthropic (Apache-2.0) |
| [Tech Debt Management](skills/knowledge-work-plugins/engineering/skills/tech-debt/SKILL.md) | Identify, categorize, and prioritize technical debt. | Anthropic (Apache-2.0) |
| [Testing Strategy](skills/knowledge-work-plugins/engineering/skills/testing-strategy/SKILL.md) | Design test strategies and test plans. | Anthropic (Apache-2.0) |
| [Neon](skills/neon-skills/neon-postgres/skills/neon/SKILL.md) | Overview of Neon, a complete set of cloud backend primitives around Lakebase Postgres: Auth, Object Storage, Functions, the AI Gateway, and Realtime. | Neon (Apache-2.0) |
| [Neon Auth](skills/neon-skills/neon-postgres/skills/neon-auth/SKILL.md) | Add authentication to a new app. | Neon (Apache-2.0) |
| [Neon Functions](skills/neon-skills/neon-postgres/skills/neon-functions/SKILL.md) | Long-running, serverless Node.js HTTP functions deployed onto your Neon branch, with DATABASE_URL injected automatically and compute that runs next to your data. | Neon (Apache-2.0) |
| [Neon Object Storage](skills/neon-skills/neon-postgres/skills/neon-object-storage/SKILL.md) | S3-compatible object storage that branches with your database, so each branch gets its own copy of the files and the rows that point at them. | Neon (Apache-2.0) |
| [Lakebase Postgres](skills/neon-skills/neon-postgres/skills/neon-postgres/SKILL.md) | Guides and best practices for working with Lakebase Postgres on Neon: connections, pooled vs direct, schema migrations, branching (including schema-only, reset-from-parent, and branch-per-PR workflows | Neon (Apache-2.0) |
| [Neon Realtime](skills/neon-skills/neon-postgres/skills/neon-realtime/SKILL.md) | Neon Realtime makes any SQL query live. | Neon (Apache-2.0) |
| [Adversarial Code Reviewer](skills/rezvani-skills/engineering-review/skills/adversarial-reviewer/SKILL.md) | Tough, critical review of a diff or PR before merge, through hostile reviewer personas that catch shared blind spots. | Alireza Rezvani (MIT) |
| [API Test Suite Builder](skills/rezvani-skills/engineering-review/skills/api-test-suite-builder/SKILL.md) | Use when asked to write API, integration or contract tests for REST endpoints. | Alireza Rezvani (MIT) |
| [Database Schema Designer](skills/rezvani-skills/engineering-review/skills/database-schema-designer/SKILL.md) | Use when asked for an ERD, table relationships, normalization or a schema migration plan. | Alireza Rezvani (MIT) |
| [Embedded / IoT Mentor](skills/rezvani-skills/engineering-review/skills/embedded-iot-mentor/SKILL.md) | Use for any embedded or IoT hardware project (ESP32, STM32, Arduino, Pico, firmware, PCB, MQTT, Home Assistant, sensor dashboards), before buying parts. | Alireza Rezvani (MIT) |
| [Focused Fix — Deep-Dive Feature Repair](skills/rezvani-skills/engineering-review/skills/focused-fix/SKILL.md) | Use when a whole feature or module is broken and needs fixing end to end ('make X work', 'the Y module is broken'). | Alireza Rezvani (MIT) |
| [LLM Cost Optimizer](skills/rezvani-skills/engineering-review/skills/llm-cost-optimizer/SKILL.md) | Use whenever an LLM feature is being built or its costs come up (model choice, prompt caching, token limits, per-feature spend). | Alireza Rezvani (MIT) |
| [PR Review Expert](skills/rezvani-skills/engineering-review/skills/pr-review-expert/SKILL.md) | Review a pull request or diff for bugs, security and quality, file by file. | Alireza Rezvani (MIT) |
| [Prompt Governance](skills/rezvani-skills/engineering-review/skills/prompt-governance/SKILL.md) | Use when prompts run in production and need versioning, a registry, A/B tests, regression checks or an eval pipeline. | Alireza Rezvani (MIT) |
| [Security Guidance Hook](skills/rezvani-skills/engineering-review/skills/security-guidance/SKILL.md) | Use when installing or tuning the PreToolUse security hook that warns before Claude writes command injection, XSS, SQL injection, unsafe deserialization, eval or GitHub Actions injection. | Alireza Rezvani (MIT) |
| [Stripe Integration Expert](skills/rezvani-skills/engineering-review/skills/stripe-integration-expert/SKILL.md) | Use for any Stripe integration: subscriptions, trials, proration, checkout, usage billing, webhooks, customer portal or invoicing in Next.js, Express or Django. | Alireza Rezvani (MIT) |
| [Zero-Hallucination Coder](skills/rezvani-skills/engineering-review/skills/zero-hallucination-coder/SKILL.md) | Use before high-stakes or multi-file coding (auth, databases, migrations), or when asked to plan carefully and avoid invented APIs. | Alireza Rezvani (MIT) |
| [Maintaining AGENTS.md](skills/sentry-skills/engineering-practices/skills/agents-md/SKILL.md) | Creates and maintains concise AGENTS.md and CLAUDE.md project instruction files. | Sentry (Apache-2.0) |
| [Code Simplifier](skills/sentry-skills/engineering-practices/skills/code-simplifier/SKILL.md) | Simplifies and refines code for clarity, consistency, and maintainability while preserving all functionality. | Sentry (Apache-2.0) |
| [Sentry Commit Messages](skills/sentry-skills/engineering-practices/skills/commit/SKILL.md) | Use for every request to commit changes or draft a commit message. | Sentry (Apache-2.0) |
| [Find Bugs](skills/sentry-skills/engineering-practices/skills/find-bugs/SKILL.md) | Find bugs, security vulnerabilities, and code quality issues in local branch changes. | Sentry (Apache-2.0) |
| [PR Writer](skills/sentry-skills/engineering-practices/skills/pr-writer/SKILL.md) | Create or refresh reviewer-facing PR titles and descriptions. | Sentry (Apache-2.0) |
| [Prompt Optimizer](skills/sentry-skills/engineering-practices/skills/prompt-optimizer/SKILL.md) | Creates, optimizes, and iteratively refines agent prompts, system prompts, developer prompts, and reusable prompt templates. | Sentry (Apache-2.0) |
| [Supabase](skills/supabase-skills/supabase/skills/supabase/SKILL.md) | Use when doing ANY task involving Supabase. | Supabase (MIT) |
| [Supabase Postgres Best Practices](skills/supabase-skills/supabase/skills/supabase-postgres-best-practices/SKILL.md) | Postgres best practices maintained by Supabase, for Postgres running anywhere. | Supabase (MIT) |
| [Code Review Reception](skills/superpowers/dev-workflow/skills/receiving-code-review/SKILL.md) | Use when receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or technically questionable - requires technical rigor and verification, not performative | Jesse Vincent (MIT) |
| [Test-Driven Development (TDD)](skills/superpowers/dev-workflow/skills/test-driven-development/SKILL.md) | Use when implementing any feature or bugfix, before writing implementation code | Jesse Vincent (MIT) |
| [Verification Before Completion](skills/superpowers/dev-workflow/skills/verification-before-completion/SKILL.md) | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before making any success claims; evidence | Jesse Vincent (MIT) |
| [Architecture Patterns](skills/wshobson-agents/backend-architecture/skills/architecture-patterns/SKILL.md) | Implement proven backend architecture patterns including Clean Architecture, Hexagonal Architecture, and Domain-Driven Design. | Seth Hobson (MIT) |
| [Authentication & Authorization Implementation Patterns](skills/wshobson-agents/backend-architecture/skills/auth-implementation-patterns/SKILL.md) | Master authentication and authorization patterns including JWT, OAuth2, session management, and RBAC to build secure, scalable access control systems. | Seth Hobson (MIT) |
| [CQRS Implementation](skills/wshobson-agents/backend-architecture/skills/cqrs-implementation/SKILL.md) | Implement Command Query Responsibility Segregation for scalable architectures. | Seth Hobson (MIT) |
| [Database Migration](skills/wshobson-agents/backend-architecture/skills/database-migration/SKILL.md) | Execute database migrations across ORMs and platforms with zero-downtime strategies, data transformation, and rollback procedures. | Seth Hobson (MIT) |
| [.NET Backend Development Patterns](skills/wshobson-agents/backend-architecture/skills/dotnet-backend-patterns/SKILL.md) | Master C#/.NET backend development patterns for building robust APIs, MCP servers, and enterprise applications. | Seth Hobson (MIT) |
| [Error Handling Patterns](skills/wshobson-agents/backend-architecture/skills/error-handling-patterns/SKILL.md) | Master error handling patterns across languages including exceptions, Result types, error propagation, and graceful degradation to build resilient applications. | Seth Hobson (MIT) |
| [Event Store Design](skills/wshobson-agents/backend-architecture/skills/event-store-design/SKILL.md) | Design and implement event stores for event-sourced systems. | Seth Hobson (MIT) |
| [FastAPI Project Templates](skills/wshobson-agents/backend-architecture/skills/fastapi-templates/SKILL.md) | Create production-ready FastAPI projects with async patterns, dependency injection, and comprehensive error handling. | Seth Hobson (MIT) |
| [Microservices Patterns](skills/wshobson-agents/backend-architecture/skills/microservices-patterns/SKILL.md) | Design microservices architectures with service boundaries, event-driven communication, and resilience patterns. | Seth Hobson (MIT) |
| [Node.js Backend Patterns](skills/wshobson-agents/backend-architecture/skills/nodejs-backend-patterns/SKILL.md) | Build production-ready Node.js backend services with Express/Fastify, implementing middleware patterns, error handling, authentication, database integration, and API design best practices. | Seth Hobson (MIT) |
| [PostgreSQL Table Design](skills/wshobson-agents/backend-architecture/skills/postgresql-table-design/SKILL.md) | Use this skill when designing or reviewing a PostgreSQL-specific schema. | Seth Hobson (MIT) |
| [Projection Patterns](skills/wshobson-agents/backend-architecture/skills/projection-patterns/SKILL.md) | Build read models and projections from event streams. | Seth Hobson (MIT) |
| [Saga Orchestration](skills/wshobson-agents/backend-architecture/skills/saga-orchestration/SKILL.md) | Implement saga patterns for distributed transactions and cross-aggregate workflows. | Seth Hobson (MIT) |
| [SQL Optimization Patterns](skills/wshobson-agents/backend-architecture/skills/sql-optimization-patterns/SKILL.md) | Master SQL query optimization, indexing strategies, and EXPLAIN analysis to dramatically improve database performance and eliminate slow queries. | Seth Hobson (MIT) |
| [Temporal Python Testing Strategies](skills/wshobson-agents/backend-architecture/skills/temporal-python-testing/SKILL.md) | Test Temporal workflows with pytest, time-skipping, and mocking strategies. | Seth Hobson (MIT) |
| [Workflow Orchestration Patterns](skills/wshobson-agents/backend-architecture/skills/workflow-orchestration-patterns/SKILL.md) | Design durable workflows with Temporal for distributed systems. | Seth Hobson (MIT) |
| [Angular Migration](skills/wshobson-agents/code-quality/skills/angular-migration/SKILL.md) | Migrate from AngularJS to Angular using hybrid mode, incremental component rewriting, and dependency injection updates. | Seth Hobson (MIT) |
| [Architecture Decision Records](skills/wshobson-agents/code-quality/skills/architecture-decision-records/SKILL.md) | Write and maintain Architecture Decision Records (ADRs) following best practices for technical decision documentation. | Seth Hobson (MIT) |
| [Bash Defensive Patterns](skills/wshobson-agents/code-quality/skills/bash-defensive-patterns/SKILL.md) | Master defensive Bash programming techniques for production-grade scripts. | Seth Hobson (MIT) |
| [Bats Testing Patterns](skills/wshobson-agents/code-quality/skills/bats-testing-patterns/SKILL.md) | Master Bash Automated Testing System (Bats) for comprehensive shell script testing. | Seth Hobson (MIT) |
| [Bazel Build Optimization](skills/wshobson-agents/code-quality/skills/bazel-build-optimization/SKILL.md) | Optimize Bazel builds for large-scale monorepos. | Seth Hobson (MIT) |
| [Before You Build](skills/wshobson-agents/code-quality/skills/before-you-build/SKILL.md) | Pre-build product and feature risk review for founders, product managers, and AI-assisted builders. | Seth Hobson (MIT) |
| [Changelog Automation](skills/wshobson-agents/code-quality/skills/changelog-automation/SKILL.md) | Automate changelog generation from commits, PRs, and releases following Keep a Changelog format. | Seth Hobson (MIT) |
| [Code Review Excellence](skills/wshobson-agents/code-quality/skills/code-review-excellence/SKILL.md) | Master effective code review practices to provide constructive feedback, catch bugs early, and foster knowledge sharing while maintaining team morale. | Seth Hobson (MIT) |
| [Debugging Strategies](skills/wshobson-agents/code-quality/skills/debugging-strategies/SKILL.md) | Master systematic debugging techniques, profiling tools, and root cause analysis to efficiently track down bugs across any codebase or technology stack. | Seth Hobson (MIT) |
| [Dependency Upgrade](skills/wshobson-agents/code-quality/skills/dependency-upgrade/SKILL.md) | Manage major dependency version upgrades with compatibility analysis, staged rollout, and comprehensive testing. | Seth Hobson (MIT) |
| [E2E Testing Patterns](skills/wshobson-agents/code-quality/skills/e2e-testing-patterns/SKILL.md) | Master end-to-end testing with Playwright and Cypress to build reliable test suites that catch bugs, improve confidence, and enable fast deployment. | Seth Hobson (MIT) |
| [Git Advanced Workflows](skills/wshobson-agents/code-quality/skills/git-advanced-workflows/SKILL.md) | Master advanced Git workflows including rebasing, cherry-picking, bisect, worktrees, and reflog to maintain clean history and recover from any situation. | Seth Hobson (MIT) |
| [Monorepo Management](skills/wshobson-agents/code-quality/skills/monorepo-management/SKILL.md) | Master monorepo management with Turborepo, Nx, and pnpm workspaces to build efficient, scalable multi-package repositories with optimized builds and dependency management. | Seth Hobson (MIT) |
| [Nx Workspace Patterns](skills/wshobson-agents/code-quality/skills/nx-workspace-patterns/SKILL.md) | Configure and optimize Nx monorepo workspaces. | Seth Hobson (MIT) |
| [OpenAPI Spec Generation](skills/wshobson-agents/code-quality/skills/openapi-spec-generation/SKILL.md) | Generate and maintain OpenAPI 3.1 specifications from code, design-first specs, and validation patterns. | Seth Hobson (MIT) |
| [React Modernization](skills/wshobson-agents/code-quality/skills/react-modernization/SKILL.md) | Upgrade React applications to latest versions, migrate from class components to hooks, and adopt concurrent features. | Seth Hobson (MIT) |
| [ShellCheck Configuration and Static Analysis](skills/wshobson-agents/code-quality/skills/shellcheck-configuration/SKILL.md) | Master ShellCheck static analysis configuration and usage for shell script quality. | Seth Hobson (MIT) |
| [Turborepo Caching](skills/wshobson-agents/code-quality/skills/turborepo-caching/SKILL.md) | Configure Turborepo for efficient monorepo builds with local and remote caching. | Seth Hobson (MIT) |
| [Connectivity Triage](skills/wshobson-agents/devops-cloud/skills/connectivity-triage/SKILL.md) | Use this skill when debugging active macOS connectivity failures, when an API or MCP service times out or disconnects, when DNS resolution is failing or inconsistent, or when video calls or other inte | Seth Hobson (MIT) |
| [Cloud Cost Optimization](skills/wshobson-agents/devops-cloud/skills/cost-optimization/SKILL.md) | Optimize cloud costs across AWS, Azure, GCP, and OCI through resource rightsizing, tagging strategies, reserved instances, and spending analysis. | Seth Hobson (MIT) |
| [Deployment Pipeline Design](skills/wshobson-agents/devops-cloud/skills/deployment-pipeline-design/SKILL.md) | Design multi-stage CI/CD pipelines with approval gates, security checks, and deployment orchestration. | Seth Hobson (MIT) |
| [Distributed Tracing](skills/wshobson-agents/devops-cloud/skills/distributed-tracing/SKILL.md) | Implement distributed tracing with Jaeger and Tempo to track requests across microservices and identify performance bottlenecks. | Seth Hobson (MIT) |
| [GitHub Actions Templates](skills/wshobson-agents/devops-cloud/skills/github-actions-templates/SKILL.md) | Create production-ready GitHub Actions workflows for automated testing, building, and deploying applications. | Seth Hobson (MIT) |
| [GitLab CI Patterns](skills/wshobson-agents/devops-cloud/skills/gitlab-ci-patterns/SKILL.md) | Build GitLab CI/CD pipelines with multi-stage workflows, caching, and distributed runners for scalable automation. | Seth Hobson (MIT) |
| [GitOps Workflow](skills/wshobson-agents/devops-cloud/skills/gitops-workflow/SKILL.md) | Implement GitOps workflows with ArgoCD and Flux for automated, declarative Kubernetes deployments with continuous reconciliation. | Seth Hobson (MIT) |
| [Grafana Dashboards](skills/wshobson-agents/devops-cloud/skills/grafana-dashboards/SKILL.md) | Create and manage production Grafana dashboards for real-time visualization of system and application metrics. | Seth Hobson (MIT) |
| [Hybrid Cloud Networking](skills/wshobson-agents/devops-cloud/skills/hybrid-cloud-networking/SKILL.md) | Configure secure, high-performance connectivity between on-premises infrastructure and cloud platforms using VPN and dedicated connections. | Seth Hobson (MIT) |
| [Incident Runbook Templates](skills/wshobson-agents/devops-cloud/skills/incident-runbook-templates/SKILL.md) | Create structured incident response runbooks with step-by-step procedures, escalation paths, and recovery actions. | Seth Hobson (MIT) |
| [Istio Traffic Management](skills/wshobson-agents/devops-cloud/skills/istio-traffic-management/SKILL.md) | Configure Istio traffic management including routing, load balancing, circuit breakers, and canary deployments. | Seth Hobson (MIT) |
| [Kubernetes Manifest Generator](skills/wshobson-agents/devops-cloud/skills/k8s-manifest-generator/SKILL.md) | Create production-ready Kubernetes manifests for Deployments, Services, ConfigMaps, and Secrets following best practices and security standards. | Seth Hobson (MIT) |
| [Kubernetes Security Policies](skills/wshobson-agents/devops-cloud/skills/k8s-security-policies/SKILL.md) | Implement Kubernetes security policies including NetworkPolicy, PodSecurityPolicy, and RBAC for production-grade security. | Seth Hobson (MIT) |
| [Linkerd Patterns](skills/wshobson-agents/devops-cloud/skills/linkerd-patterns/SKILL.md) | Implement Linkerd service mesh patterns for lightweight, security-focused service mesh deployments. | Seth Hobson (MIT) |
| [mTLS Configuration](skills/wshobson-agents/devops-cloud/skills/mtls-configuration/SKILL.md) | Configure mutual TLS (mTLS) for zero-trust service-to-service communication. | Seth Hobson (MIT) |
| [Multi-Cloud Architecture](skills/wshobson-agents/devops-cloud/skills/multi-cloud-architecture/SKILL.md) | Design multi-cloud architectures using a decision framework to select and integrate services across AWS, Azure, GCP, and OCI. | Seth Hobson (MIT) |
| [On-Call Handoff Patterns](skills/wshobson-agents/devops-cloud/skills/on-call-handoff-patterns/SKILL.md) | Master on-call shift handoffs with context transfer, escalation procedures, and documentation. | Seth Hobson (MIT) |
| [Postmortem Writing](skills/wshobson-agents/devops-cloud/skills/postmortem-writing/SKILL.md) | Write effective blameless postmortems with root cause analysis, timelines, and action items. | Seth Hobson (MIT) |
| [Prometheus Configuration](skills/wshobson-agents/devops-cloud/skills/prometheus-configuration/SKILL.md) | Set up Prometheus for comprehensive metric collection, storage, and monitoring of infrastructure and applications. | Seth Hobson (MIT) |
| [Secrets Management](skills/wshobson-agents/devops-cloud/skills/secrets-management/SKILL.md) | Implement secure secrets management for CI/CD pipelines using Vault, AWS Secrets Manager, or native platform solutions. | Seth Hobson (MIT) |
| [Service Mesh Observability](skills/wshobson-agents/devops-cloud/skills/service-mesh-observability/SKILL.md) | Implement comprehensive observability for service meshes including distributed tracing, metrics, and visualization. | Seth Hobson (MIT) |
| [SLO Implementation](skills/wshobson-agents/devops-cloud/skills/slo-implementation/SKILL.md) | Define and implement Service Level Indicators (SLIs) and Service Level Objectives (SLOs) with error budgets and alerting. | Seth Hobson (MIT) |
| [Terraform Module Library](skills/wshobson-agents/devops-cloud/skills/terraform-module-library/SKILL.md) | Build reusable Terraform modules for AWS, Azure, GCP, and OCI infrastructure following infrastructure-as-code best practices. | Seth Hobson (MIT) |
| [Go Concurrency Patterns](skills/wshobson-agents/languages/skills/go-concurrency-patterns/SKILL.md) | Master Go concurrency with goroutines, channels, sync primitives, and context. | Seth Hobson (MIT) |
| [JavaScript Testing Patterns](skills/wshobson-agents/languages/skills/javascript-testing-patterns/SKILL.md) | Implement comprehensive testing strategies using Jest, Vitest, and Testing Library for unit tests, integration tests, and end-to-end testing with mocking, fixtures, and test-driven development. | Seth Hobson (MIT) |
| [Memory Safety Patterns](skills/wshobson-agents/languages/skills/memory-safety-patterns/SKILL.md) | Implement memory-safe programming with RAII, ownership, smart pointers, and resource management across Rust, C++, and C. | Seth Hobson (MIT) |
| [Modern JavaScript Patterns](skills/wshobson-agents/languages/skills/modern-javascript-patterns/SKILL.md) | Master ES6+ features including async/await, destructuring, spread operators, arrow functions, promises, modules, iterators, generators, and functional programming patterns for writing clean, efficient JavaScript code. | Seth Hobson (MIT) |
| [Rust Async Patterns](skills/wshobson-agents/languages/skills/rust-async-patterns/SKILL.md) | Master Rust async programming with Tokio, async traits, error handling, and concurrent patterns. | Seth Hobson (MIT) |
| [TypeScript Advanced Types](skills/wshobson-agents/languages/skills/typescript-advanced-types/SKILL.md) | Master TypeScript's advanced type system including generics, conditional types, mapped types, template literals, and utility types for building type-safe applications. | Seth Hobson (MIT) |
| [Async Python Patterns](skills/wshobson-agents/python-development/skills/async-python-patterns/SKILL.md) | Master Python asyncio, concurrent programming, and async/await patterns for high-performance applications. | Seth Hobson (MIT) |
| [Python Anti-Patterns Checklist](skills/wshobson-agents/python-development/skills/python-anti-patterns/SKILL.md) | Use this skill when reviewing Python code for common anti-patterns to avoid. | Seth Hobson (MIT) |
| [Python Background Jobs & Task Queues](skills/wshobson-agents/python-development/skills/python-background-jobs/SKILL.md) | Python background job patterns including task queues, workers, and event-driven architecture. | Seth Hobson (MIT) |
| [Python Code Style & Documentation](skills/wshobson-agents/python-development/skills/python-code-style/SKILL.md) | Python code style, linting, formatting, naming conventions, and documentation standards. | Seth Hobson (MIT) |
| [Python Configuration Management](skills/wshobson-agents/python-development/skills/python-configuration/SKILL.md) | Python configuration management via environment variables and typed settings. | Seth Hobson (MIT) |
| [Python Design Patterns](skills/wshobson-agents/python-development/skills/python-design-patterns/SKILL.md) | Python design patterns including KISS, Separation of Concerns, Single Responsibility, and composition over inheritance. | Seth Hobson (MIT) |
| [Python Error Handling](skills/wshobson-agents/python-development/skills/python-error-handling/SKILL.md) | Python error handling patterns including input validation, exception hierarchies, and partial failure handling. | Seth Hobson (MIT) |
| [Python Observability](skills/wshobson-agents/python-development/skills/python-observability/SKILL.md) | Python observability patterns including structured logging, metrics, and distributed tracing. | Seth Hobson (MIT) |
| [Python Packaging](skills/wshobson-agents/python-development/skills/python-packaging/SKILL.md) | Create distributable Python packages with proper project structure, setup.py/pyproject.toml, and publishing to PyPI. | Seth Hobson (MIT) |
| [Python Performance Optimization](skills/wshobson-agents/python-development/skills/python-performance-optimization/SKILL.md) | Profile and optimize Python code using cProfile, memory profilers, and performance best practices. | Seth Hobson (MIT) |
| [Python Project Structure & Module Architecture](skills/wshobson-agents/python-development/skills/python-project-structure/SKILL.md) | Python project organization, module architecture, and public API design. | Seth Hobson (MIT) |
| [Python Resilience Patterns](skills/wshobson-agents/python-development/skills/python-resilience/SKILL.md) | Python resilience patterns including automatic retries, exponential backoff, timeouts, and fault-tolerant decorators. | Seth Hobson (MIT) |
| [Python Resource Management](skills/wshobson-agents/python-development/skills/python-resource-management/SKILL.md) | Python resource management with context managers, cleanup patterns, and streaming. | Seth Hobson (MIT) |
| [Python Testing Patterns](skills/wshobson-agents/python-development/skills/python-testing-patterns/SKILL.md) | Implement comprehensive testing strategies with pytest, fixtures, mocking, and test-driven development. | Seth Hobson (MIT) |
| [Python Type Safety](skills/wshobson-agents/python-development/skills/python-type-safety/SKILL.md) | Python type safety with type hints, generics, protocols, and strict type checking. | Seth Hobson (MIT) |
| [UV Package Manager](skills/wshobson-agents/python-development/skills/uv-package-manager/SKILL.md) | Master the uv package manager for fast Python dependency management, virtual environments, and modern Python project workflows. | Seth Hobson (MIT) |
| [DeFi Protocol Templates](skills/wshobson-agents/web3-games/skills/defi-protocol-templates/SKILL.md) | Implement DeFi protocols with production-ready templates for staking, AMMs, governance, and flash loans. | Seth Hobson (MIT) |
| [Godot GDScript Patterns](skills/wshobson-agents/web3-games/skills/godot-gdscript-patterns/SKILL.md) | Master Godot 4 GDScript patterns including signals, scenes, state machines, and optimization. | Seth Hobson (MIT) |
| [NFT Standards](skills/wshobson-agents/web3-games/skills/nft-standards/SKILL.md) | Implement NFT standards (ERC-721, ERC-1155) with proper metadata handling, minting strategies, and marketplace integration. | Seth Hobson (MIT) |
| [Solidity Security](skills/wshobson-agents/web3-games/skills/solidity-security/SKILL.md) | Master smart contract security best practices to prevent common vulnerabilities and implement secure Solidity patterns. | Seth Hobson (MIT) |
| [Unity ECS Patterns](skills/wshobson-agents/web3-games/skills/unity-ecs-patterns/SKILL.md) | Master Unity ECS (Entity Component System) with DOTS, Jobs, and Burst for high-performance game development. | Seth Hobson (MIT) |
| [Web3 Smart Contract Testing](skills/wshobson-agents/web3-games/skills/web3-testing/SKILL.md) | Test smart contracts comprehensively using Hardhat and Foundry with unit tests, integration tests, and mainnet forking. | Seth Hobson (MIT) |

### Finance (28)

| Skill | What it does | Source |
|---|---|---|
| [Audit Support](skills/knowledge-work-plugins/finance/skills/audit-support/SKILL.md) | Support SOX 404 compliance with control testing methodology, sample selection, and documentation standards. | Anthropic (Apache-2.0) |
| [Close Management](skills/knowledge-work-plugins/finance/skills/close-management/SKILL.md) | Manage the month-end close process with task sequencing, dependencies, and status tracking. | Anthropic (Apache-2.0) |
| [/financial-statements](skills/knowledge-work-plugins/finance/skills/financial-statements/SKILL.md) | Generate financial statements (income statement, balance sheet, cash flow) with period-over-period comparison and variance analysis. | Anthropic (Apache-2.0) |
| [Journal Entry Preparation](skills/knowledge-work-plugins/finance/skills/journal-entry/SKILL.md) | Prepare journal entries with proper debits, credits, and supporting detail. | Anthropic (Apache-2.0) |
| [Journal Entry Preparation](skills/knowledge-work-plugins/finance/skills/journal-entry-prep/SKILL.md) | Prepare journal entries with proper debits, credits, and supporting documentation for month-end close. | Anthropic (Apache-2.0) |
| [Reconciliation](skills/knowledge-work-plugins/finance/skills/reconciliation/SKILL.md) | Reconcile accounts by comparing GL balances to subledgers, bank statements, or third-party data. | Anthropic (Apache-2.0) |
| [SOX Compliance Testing](skills/knowledge-work-plugins/finance/skills/sox-testing/SKILL.md) | Generate SOX sample selections, testing workpapers, and control assessments. | Anthropic (Apache-2.0) |
| [Variance Analysis](skills/knowledge-work-plugins/finance/skills/variance-analysis/SKILL.md) | Decompose financial variances into drivers with narrative explanations and waterfall analysis. | Anthropic (Apache-2.0) |
| [connect-recommend](skills/stripe-skills/stripe-integration/skills/connect-recommend/SKILL.md) | Use this skill when the user asks about Stripe Connect configuration, charge patterns, Dashboard access, or how to get started with Connect, is building a marketplace, platform, multi-vendor store, gi | Stripe (MIT) |
| [Step 1: verify the platform country is valid](skills/stripe-skills/stripe-integration/skills/connect-required-verification-information/SKILL.md) | Use this skill when the user asks what information a Stripe Connect connected account must provide for verification, onboarding, KYC, or account requirements; when they need to compare requirements be | Stripe (MIT) |
| [metronome](skills/stripe-skills/stripe-integration/skills/metronome/SKILL.md) | Guides Metronome usage-based billing integration decisions — event ingestion (single and batch, idempotency, billable metrics), contract design (rate cards, overrides, dimensional pricing, products),  | Stripe (MIT) |
| [stripe-apps](skills/stripe-skills/stripe-integration/skills/stripe-apps/SKILL.md) | Build, modify, or review Stripe Apps and extensions using the relevant documentation and reference guides. | Stripe (MIT) |
| [stripe-best-practices](skills/stripe-skills/stripe-integration/skills/stripe-best-practices/SKILL.md) | Guides Stripe integration decisions across development and test environment planning (separate sandboxes vs the shared test mode sandbox), API selection (Checkout Sessions vs PaymentIntents), Connect  | Stripe (MIT) |
| [stripe-directory](skills/stripe-skills/stripe-integration/skills/stripe-directory/SKILL.md) | Identifies external providers, merchants, nonprofits, platforms, APIs, and software services, and resolves the documented way to engage them — to pay, donate, subscribe, book, provision, or integrate with them. | Stripe (MIT) |
| [By resource name](skills/stripe-skills/stripe-integration/skills/stripe-docs/SKILL.md) | Use when the user or agent needs to read, search, or look up Stripe documentation or API reference. | Stripe (MIT) |
| [stripe-projects](skills/stripe-skills/stripe-integration/skills/stripe-projects/SKILL.md) | Use when the user wants to provision infrastructure or third-party services using Stripe Projects. | Stripe (MIT) |
| [Upgrading Stripe Versions](skills/stripe-skills/stripe-integration/skills/upgrade-stripe/SKILL.md) | Guide for upgrading Stripe API versions, webhook endpoints, server-side SDKs, Stripe.js, and mobile SDKs | Stripe (MIT) |
| [Billing Automation](skills/wshobson-agents/payments/skills/billing-automation/SKILL.md) | Build automated billing systems for recurring payments, invoicing, subscription lifecycle, and dunning management. | Seth Hobson (MIT) |
| [PayPal Integration](skills/wshobson-agents/payments/skills/paypal-integration/SKILL.md) | Integrate PayPal payment processing with support for express checkout, subscriptions, and refund management. | Seth Hobson (MIT) |
| [PCI Compliance](skills/wshobson-agents/payments/skills/pci-compliance/SKILL.md) | Implement PCI DSS compliance requirements for secure handling of payment card data and payment systems. | Seth Hobson (MIT) |
| [Stripe Integration](skills/wshobson-agents/payments/skills/stripe-integration/SKILL.md) | Implement Stripe payment processing for robust, PCI-compliant payment flows including checkout, subscriptions, and webhooks. | Seth Hobson (MIT) |
| [Backtesting Frameworks](skills/wshobson-agents/startup-analyst/skills/backtesting-frameworks/SKILL.md) | Build robust backtesting systems for trading strategies with proper handling of look-ahead bias, survivorship bias, and transaction costs. | Seth Hobson (MIT) |
| [Competitive Landscape Analysis](skills/wshobson-agents/startup-analyst/skills/competitive-landscape/SKILL.md) | Analyze competition, identify differentiation opportunities, and develop winning market positioning strategies using Porter's Five Forces, Blue Ocean Strategy, and positioning maps. | Seth Hobson (MIT) |
| [Market Sizing Analysis](skills/wshobson-agents/startup-analyst/skills/market-sizing-analysis/SKILL.md) | Calculate TAM/SAM/SOM for market opportunities using top-down, bottom-up, and value theory methodologies. | Seth Hobson (MIT) |
| [Risk Metrics Calculation](skills/wshobson-agents/startup-analyst/skills/risk-metrics-calculation/SKILL.md) | Calculate portfolio risk metrics including VaR, CVaR, Sharpe, Sortino, and drawdown analysis. | Seth Hobson (MIT) |
| [Startup Financial Modeling](skills/wshobson-agents/startup-analyst/skills/startup-financial-modeling/SKILL.md) | Build comprehensive 3-5 year financial models with revenue projections, cost structures, cash flow analysis, and scenario planning for early-stage startups. | Seth Hobson (MIT) |
| [Startup Metrics Framework](skills/wshobson-agents/startup-analyst/skills/startup-metrics-framework/SKILL.md) | Track, calculate, and optimize key performance metrics for SaaS, marketplace, consumer, and B2B startups from seed through Series A, including unit economics, growth efficiency, and cash management. | Seth Hobson (MIT) |
| [Team Composition Analysis](skills/wshobson-agents/startup-analyst/skills/team-composition-analysis/SKILL.md) | Design optimal team structures, hiring plans, compensation strategies, and equity allocation for early-stage startups from pre-seed through Series A. | Seth Hobson (MIT) |

### Legal & compliance (19)

| Skill | What it does | Source |
|---|---|---|
| [/brief -- Legal Team Briefing](skills/knowledge-work-plugins/legal/skills/brief/SKILL.md) | Generate contextual briefings for legal work — daily summary, topic research, or incident response. | Anthropic (Apache-2.0) |
| [/compliance-check -- Compliance Review](skills/knowledge-work-plugins/legal/skills/compliance-check/SKILL.md) | Run a compliance check on a proposed action, product feature, or business initiative, surfacing applicable regulations, required approvals, and risk areas. | Anthropic (Apache-2.0) |
| [/legal-response -- Generate Response from Templates](skills/knowledge-work-plugins/legal/skills/legal-response/SKILL.md) | Generate a response to a common legal inquiry using configured templates, with built-in escalation checks for situations that shouldn't use a templated reply. | Anthropic (Apache-2.0) |
| [Legal Risk Assessment Skill](skills/knowledge-work-plugins/legal/skills/legal-risk-assessment/SKILL.md) | Assess and classify legal risks using a severity-by-likelihood framework with escalation criteria. | Anthropic (Apache-2.0) |
| [Meeting Briefing Skill](skills/knowledge-work-plugins/legal/skills/meeting-briefing/SKILL.md) | Prepare structured briefings for meetings with legal relevance and track resulting action items. | Anthropic (Apache-2.0) |
| [/review-contract -- Contract Review Against Playbook](skills/knowledge-work-plugins/legal/skills/review-contract/SKILL.md) | Review a contract against your organization's negotiation playbook — flag deviations, generate redlines, provide business impact analysis. | Anthropic (Apache-2.0) |
| [/signature-request -- E-Signature Routing](skills/knowledge-work-plugins/legal/skills/signature-request/SKILL.md) | Prepare and route a document for e-signature — run a pre-signature checklist, configure signing order, and send for execution. | Anthropic (Apache-2.0) |
| [/triage-nda -- NDA Pre-Screening](skills/knowledge-work-plugins/legal/skills/triage-nda/SKILL.md) | Rapidly triage an incoming NDA and classify it as GREEN (standard approval), YELLOW (counsel review), or RED (full legal review). | Anthropic (Apache-2.0) |
| [/vendor-check -- Vendor Agreement Status](skills/knowledge-work-plugins/legal/skills/vendor-check/SKILL.md) | Check the status of existing agreements with a vendor across all connected systems — CLM, CRM, email, and document storage — with gap analysis and upcoming deadlines. | Anthropic (Apache-2.0) |
| [/compliance-os:ai-act-readiness — EU AI Act Forcing Questions](skills/rezvani-skills/regulatory-compliance/skills/ai-act-readiness/SKILL.md) | EU AI Act readiness for an AI system. | Alireza Rezvani (MIT) |
| [/compliance-os:aims-audit — AIMS ISO 42001 Forcing Questions](skills/rezvani-skills/regulatory-compliance/skills/aims-audit/SKILL.md) | ISO 42001 AI readiness check. | Alireza Rezvani (MIT) |
| [/compliance-os:compliance-readiness — Compliance Officer Forcing Questions](skills/rezvani-skills/regulatory-compliance/skills/compliance-readiness/SKILL.md) | Use for /compliance-os:compliance-readiness, or before adding a framework or planning the annual audit calendar. | Alireza Rezvani (MIT) |
| [/compliance-os:fda-qsr-audit-prep — FDA QSR Forcing Questions](skills/rezvani-skills/regulatory-compliance/skills/fda-qsr-audit-prep/SKILL.md) | Use for /compliance-os:fda-qsr-audit-prep, or before an FDA inspection, QMSR internal audit or Form 483 response. | Alireza Rezvani (MIT) |
| [/compliance-os:gdpr-audit-prep — GDPR DPO Forcing Questions](skills/rezvani-skills/regulatory-compliance/skills/gdpr-audit-prep/SKILL.md) | Use for /compliance-os:gdpr-audit-prep, or before a GDPR review, post-breach audit or DPA investigation. | Alireza Rezvani (MIT) |
| [/compliance-os:iso13485-audit-prep — ISO 13485 QMS Forcing Questions](skills/rezvani-skills/regulatory-compliance/skills/iso13485-audit-prep/SKILL.md) | Use for /compliance-os:iso13485-audit-prep, or before an ISO 13485 internal audit or DHF closure. | Alireza Rezvani (MIT) |
| [/compliance-os:iso27001-audit-prep — ISO 27001 ISMS Audit Forcing Questions](skills/rezvani-skills/regulatory-compliance/skills/iso27001-audit-prep/SKILL.md) | Use for /compliance-os:iso27001-audit-prep, or before an ISO 27001 internal, surveillance or stage 1 audit. | Alireza Rezvani (MIT) |
| [/compliance-os:soc2-audit-prep — SOC 2 Type II Forcing Questions](skills/rezvani-skills/regulatory-compliance/skills/soc2-audit-prep/SKILL.md) | Use for /compliance-os:soc2-audit-prep, or before or during a SOC 2 Type II observation period. | Alireza Rezvani (MIT) |
| [Employment Contract Templates](skills/wshobson-agents/hr-privacy/skills/employment-contract-templates/SKILL.md) | Create employment contracts, offer letters, and HR policy documents following legal best practices. | Seth Hobson (MIT) |
| [GDPR Data Handling](skills/wshobson-agents/hr-privacy/skills/gdpr-data-handling/SKILL.md) | Implement GDPR-compliant data handling with consent management, data subject rights, and privacy by design. | Seth Hobson (MIT) |

### Marketing (57)

| Skill | What it does | Source |
|---|---|---|
| [Brand Review](skills/knowledge-work-plugins/marketing/skills/brand-review/SKILL.md) | Review content against your brand voice, style guide, and messaging pillars, flagging deviations by severity with specific before/after fixes. | Anthropic (Apache-2.0) |
| [Campaign Plan](skills/knowledge-work-plugins/marketing/skills/campaign-plan/SKILL.md) | Generate a full campaign brief with objectives, audience, messaging, channel strategy, content calendar, and success metrics. | Anthropic (Apache-2.0) |
| [Competitive Brief](skills/knowledge-work-plugins/marketing/skills/competitive-brief/SKILL.md) | Research competitors and generate a positioning and messaging comparison with content gaps, opportunities, and threats. | Anthropic (Apache-2.0) |
| [Content Creation Skill](skills/knowledge-work-plugins/marketing/skills/content-creation/SKILL.md) | Draft marketing content across channels — blog posts, social media, email newsletters, landing pages, press releases, and case studies. | Anthropic (Apache-2.0) |
| [Draft Content](skills/knowledge-work-plugins/marketing/skills/draft-content/SKILL.md) | Draft blog posts, social media, email newsletters, landing pages, press releases, and case studies with channel-specific formatting and SEO recommendations. | Anthropic (Apache-2.0) |
| [Email Sequence](skills/knowledge-work-plugins/marketing/skills/email-sequence/SKILL.md) | Design and draft multi-email sequences with full copy, timing, branching logic, exit conditions, and performance benchmarks. | Anthropic (Apache-2.0) |
| [Performance Report](skills/knowledge-work-plugins/marketing/skills/performance-report/SKILL.md) | Build a marketing performance report with key metrics, trend analysis, wins and misses, and prioritized optimization recommendations. | Anthropic (Apache-2.0) |
| [/seo-audit](skills/knowledge-work-plugins/marketing/skills/seo-audit/SKILL.md) | Run a comprehensive SEO audit — keyword research, on-page analysis, content gaps, technical checks, and competitor comparison. | Anthropic (Apache-2.0) |
| [A/B Test Setup](skills/marketingskills/growth-marketing/skills/ab-testing/SKILL.md) | When the user wants to plan, design, or implement an A/B test or experiment, or build a growth experimentation program. | Corey Haines (MIT) |
| [Ad Creative](skills/marketingskills/growth-marketing/skills/ad-creative/SKILL.md) | When the user wants to generate, iterate, or scale ad creative — headlines, descriptions, primary text, or full ad variations — for any paid advertising platform. | Corey Haines (MIT) |
| [Paid Ads](skills/marketingskills/growth-marketing/skills/ads/SKILL.md) | When the user wants help with paid advertising campaigns on Google Ads, Meta (Facebook/Instagram), LinkedIn, Twitter/X, or other ad platforms. | Corey Haines (MIT) |
| [AI SEO](skills/marketingskills/growth-marketing/skills/ai-seo/SKILL.md) | When the user wants to optimize content for AI search engines, get cited by LLMs, or appear in AI-generated answers. | Corey Haines (MIT) |
| [Analytics Tracking](skills/marketingskills/growth-marketing/skills/analytics/SKILL.md) | When the user wants to set up, improve, or audit analytics tracking and measurement. | Corey Haines (MIT) |
| [ASO Audit](skills/marketingskills/growth-marketing/skills/aso/SKILL.md) | When the user wants to audit or optimize an App Store or Google Play listing. | Corey Haines (MIT) |
| [Attribution](skills/marketingskills/growth-marketing/skills/attribution/SKILL.md) | When the user wants to figure out which marketing actually drives conversions and revenue, choose or interpret an attribution model, or reconcile conflicting numbers across tools. | Corey Haines (MIT) |
| [Churn Prevention](skills/marketingskills/growth-marketing/skills/churn-prevention/SKILL.md) | When the user wants to reduce churn, build cancellation flows, set up save offers, recover failed payments, or implement retention strategies. | Corey Haines (MIT) |
| [co-marketing](skills/marketingskills/growth-marketing/skills/co-marketing/SKILL.md) | When the user wants to find co-marketing partners, plan joint campaigns, or brainstorm partnership opportunities. | Corey Haines (MIT) |
| [Cold Email Writing](skills/marketingskills/growth-marketing/skills/cold-email/SKILL.md) | Write and run B2B cold outbound that gets replies, from cold emails and follow-ups to sending setup, LinkedIn, multichannel cadences, and reply handling. | Corey Haines (MIT) |
| [Community Marketing](skills/marketingskills/growth-marketing/skills/community-marketing/SKILL.md) | Build and leverage online communities to drive product growth and brand loyalty. | Corey Haines (MIT) |
| [Competitor Profiling](skills/marketingskills/growth-marketing/skills/competitor-profiling/SKILL.md) | When the user wants to research, profile, or analyze competitors from their URLs. | Corey Haines (MIT) |
| [Competitor & Alternative Pages](skills/marketingskills/growth-marketing/skills/competitors/SKILL.md) | When the user wants to create competitor comparison or alternative pages for SEO and buyer-facing use. | Corey Haines (MIT) |
| [Content Strategy](skills/marketingskills/growth-marketing/skills/content-strategy/SKILL.md) | When the user wants to plan a content strategy, decide what content to create, or figure out what topics to cover. | Corey Haines (MIT) |
| [Copy Editing](skills/marketingskills/growth-marketing/skills/copy-editing/SKILL.md) | When the user wants to edit, review, or improve existing marketing copy, or refresh outdated content. | Corey Haines (MIT) |
| [Copywriting](skills/marketingskills/growth-marketing/skills/copywriting/SKILL.md) | When the user wants to write, rewrite, or improve marketing copy for any page, including homepage, landing pages, pricing pages, feature pages, about pages, or product pages. | Corey Haines (MIT) |
| [Conversion Rate Optimization (CRO)](skills/marketingskills/growth-marketing/skills/cro/SKILL.md) | When the user wants to optimize, improve, or increase conversions on any marketing page or form — including homepage, landing pages, pricing pages, feature pages, lead capture forms, or contact forms. | Corey Haines (MIT) |
| [Customer Research](skills/marketingskills/growth-marketing/skills/customer-research/SKILL.md) | When the user wants to conduct, analyze, or synthesize customer research. | Corey Haines (MIT) |
| [Directory Submissions](skills/marketingskills/growth-marketing/skills/directory-submissions/SKILL.md) | When the user wants to submit their product to startup, SaaS, AI, agent, MCP, no-code, or review directories for backlinks, domain rating, and discovery. | Corey Haines (MIT) |
| [Email Sequence Design](skills/marketingskills/growth-marketing/skills/emails/SKILL.md) | When the user wants to create or optimize an email sequence, drip campaign, automated email flow, or lifecycle email program. | Corey Haines (MIT) |
| [Event Marketing](skills/marketingskills/growth-marketing/skills/events/SKILL.md) | When the user wants to plan, run, sponsor, speak at, or get pipeline from events — webinars, conferences, trade shows, meetups, dinners, workshops, virtual summits, or user conferences. | Corey Haines (MIT) |
| [Free Tool Strategy (Engineering as Marketing)](skills/marketingskills/growth-marketing/skills/free-tools/SKILL.md) | When the user wants to plan, evaluate, or build a free tool for marketing purposes — lead generation, SEO value, or brand awareness. | Corey Haines (MIT) |
| [Influencer & Creator Marketing](skills/marketingskills/growth-marketing/skills/influencer-marketing/SKILL.md) | When the user wants to run influencer, creator, or ambassador partnerships to promote their product — finding and vetting partners, structuring deals, briefing creators, disclosure compliance, and measuring ROI. | Corey Haines (MIT) |
| [Launch Strategy](skills/marketingskills/growth-marketing/skills/launch/SKILL.md) | When the user wants to plan a product launch, feature announcement, or release strategy. | Corey Haines (MIT) |
| [Lead Magnets](skills/marketingskills/growth-marketing/skills/lead-magnets/SKILL.md) | When the user wants to create, plan, or optimize a lead magnet for email capture or lead generation. | Corey Haines (MIT) |
| [Link Building](skills/marketingskills/growth-marketing/skills/link-building/SKILL.md) | When the user wants to earn backlinks or third-party mentions that lift rankings and AI citations. | Corey Haines (MIT) |
| [Marketing Council](skills/marketingskills/growth-marketing/skills/marketing-council/SKILL.md) | When the user wants multiple expert perspectives on a marketing question — a simulated board of advisors staffed by legendary marketers (Seth Godin, David Ogilvy, Eugene Schwartz, April Dunford, Rory  | Corey Haines (MIT) |
| [Marketing Ideas for SaaS](skills/marketingskills/growth-marketing/skills/marketing-ideas/SKILL.md) | When the user needs marketing ideas, inspiration, or strategies for their SaaS or software product. | Corey Haines (MIT) |
| [Marketing Loops](skills/marketingskills/growth-marketing/skills/marketing-loops/SKILL.md) | When the user wants to set up a recurring, self-running marketing workflow — a repeatable loop an AI agent runs on a cadence (weekly, daily, on a trigger) rather than a one-off task. | Corey Haines (MIT) |
| [Marketing Plan](skills/marketingskills/growth-marketing/skills/marketing-plan/SKILL.md) | When the user needs a comprehensive marketing plan for a client, a company they advise, or their own product. | Corey Haines (MIT) |
| [Marketing Psychology & Mental Models](skills/marketingskills/growth-marketing/skills/marketing-psychology/SKILL.md) | When the user wants to apply psychological principles, mental models, or behavioral science to marketing. | Corey Haines (MIT) |
| [Offer Design](skills/marketingskills/growth-marketing/skills/offers/SKILL.md) | When the user wants to design, construct, or improve an offer — the thing they actually sell — including value framing, bonus stacking, guarantee design, scarcity/urgency, naming, and payment structure. | Corey Haines (MIT) |
| [Onboarding CRO](skills/marketingskills/growth-marketing/skills/onboarding/SKILL.md) | When the user wants to optimize post-signup onboarding, user activation, first-run experience, or time-to-value. | Corey Haines (MIT) |
| [Paywall and Upgrade Screen CRO](skills/marketingskills/growth-marketing/skills/paywalls/SKILL.md) | When the user wants to create or optimize in-app paywalls, upgrade screens, upsell modals, or feature gates. | Corey Haines (MIT) |
| [Popup CRO](skills/marketingskills/growth-marketing/skills/popups/SKILL.md) | When the user wants to create or optimize popups, modals, overlays, slide-ins, or banners for conversion purposes. | Corey Haines (MIT) |
| [Pricing Strategy](skills/marketingskills/growth-marketing/skills/pricing/SKILL.md) | When the user wants help with pricing decisions, packaging, or monetization strategy. | Corey Haines (MIT) |
| [Product Marketing Context](skills/marketingskills/growth-marketing/skills/product-marketing/SKILL.md) | When the user wants to create or update their product marketing context document. | Corey Haines (MIT) |
| [Programmatic SEO](skills/marketingskills/growth-marketing/skills/programmatic-seo/SKILL.md) | When the user wants to create SEO-driven pages at scale using templates and data. | Corey Haines (MIT) |
| [Prospecting](skills/marketingskills/growth-marketing/skills/prospecting/SKILL.md) | When the user wants to find, qualify, and build a list of prospects to reach out to, across B2B SaaS, general B2B, or local small businesses. | Corey Haines (MIT) |
| [Public Relations & Earned Media](skills/marketingskills/growth-marketing/skills/public-relations/SKILL.md) | When the user wants help with public relations, earned media, press coverage, journalist outreach, or media strategy (not pull requests). | Corey Haines (MIT) |
| [Referral & Affiliate Programs](skills/marketingskills/growth-marketing/skills/referrals/SKILL.md) | When the user wants to create, optimize, or analyze a referral program, affiliate program, or word-of-mouth strategy. | Corey Haines (MIT) |
| [RevOps](skills/marketingskills/growth-marketing/skills/revops/SKILL.md) | When the user wants help with revenue operations, lead lifecycle management, or marketing-to-sales handoff processes. | Corey Haines (MIT) |
| [Sales Enablement](skills/marketingskills/growth-marketing/skills/sales-enablement/SKILL.md) | When the user wants to create sales collateral, pitch decks, one-pagers, objection handling docs, or demo scripts. | Corey Haines (MIT) |
| [Schema Markup](skills/marketingskills/growth-marketing/skills/schema/SKILL.md) | When the user wants to add, fix, or optimize schema markup and structured data on their site. | Corey Haines (MIT) |
| [SEO Audit](skills/marketingskills/growth-marketing/skills/seo-audit/SKILL.md) | When the user wants to audit, review, or diagnose SEO issues on their site. | Corey Haines (MIT) |
| [Signup Flow CRO](skills/marketingskills/growth-marketing/skills/signup/SKILL.md) | When the user wants to optimize signup, registration, account creation, or trial activation flows. | Corey Haines (MIT) |
| [Site Architecture](skills/marketingskills/growth-marketing/skills/site-architecture/SKILL.md) | When the user wants to plan, map, or restructure their website's page hierarchy, navigation, URL structure, or internal linking. | Corey Haines (MIT) |
| [SMS Marketing](skills/marketingskills/growth-marketing/skills/sms/SKILL.md) | When the user wants to plan, build, or optimize SMS, MMS, or WhatsApp marketing — including welcome flows, abandoned cart texts, post-purchase, win-back, promotional sends, or transactional/auth SMS. | Corey Haines (MIT) |
| [Social Content](skills/marketingskills/growth-marketing/skills/social/SKILL.md) | When the user wants help creating, scheduling, or optimizing social media content for LinkedIn, Twitter/X, Instagram, TikTok, or Facebook, or wants to do social listening and engagement triage. | Corey Haines (MIT) |

### Operations & leadership (37)

| Skill | What it does | Source |
|---|---|---|
| [/capacity-plan](skills/knowledge-work-plugins/operations/skills/capacity-plan/SKILL.md) | Plan resource capacity — workload analysis and utilization forecasting. | Anthropic (Apache-2.0) |
| [/change-request](skills/knowledge-work-plugins/operations/skills/change-request/SKILL.md) | Create a change management request with impact analysis and rollback plan. | Anthropic (Apache-2.0) |
| [Compliance Tracking](skills/knowledge-work-plugins/operations/skills/compliance-tracking/SKILL.md) | Track compliance requirements and audit readiness. | Anthropic (Apache-2.0) |
| [/process-doc](skills/knowledge-work-plugins/operations/skills/process-doc/SKILL.md) | Document a business process — flowcharts, RACI, and SOPs. | Anthropic (Apache-2.0) |
| [Process Optimization](skills/knowledge-work-plugins/operations/skills/process-optimization/SKILL.md) | Analyze and improve business processes. | Anthropic (Apache-2.0) |
| [Risk Assessment](skills/knowledge-work-plugins/operations/skills/risk-assessment/SKILL.md) | Identify, assess, and mitigate operational risks. | Anthropic (Apache-2.0) |
| [/runbook](skills/knowledge-work-plugins/operations/skills/runbook/SKILL.md) | Create or update an operational runbook for a recurring task or procedure. | Anthropic (Apache-2.0) |
| [/status-report](skills/knowledge-work-plugins/operations/skills/status-report/SKILL.md) | Generate a status report with KPIs, risks, and action items. | Anthropic (Apache-2.0) |
| [/vendor-review](skills/knowledge-work-plugins/operations/skills/vendor-review/SKILL.md) | Evaluate a vendor — cost analysis, risk assessment, and recommendation. | Anthropic (Apache-2.0) |
| [Board Deck Builder](skills/rezvani-skills/executive-advisor/skills/board-deck-builder/SKILL.md) | Use when building a board deck, investor update or QBR from all C-suite perspectives. | Alireza Rezvani (MIT) |
| [Board Meeting Protocol](skills/rezvani-skills/executive-advisor/skills/board-meeting/SKILL.md) | Use for /c-level-agents:boardroom or a strategic question that needs a structured multi-executive deliberation. | Alireza Rezvani (MIT) |
| [/executive-mentor:board-prep — Board Meeting Preparation](skills/rezvani-skills/executive-advisor/skills/board-prep/SKILL.md) | Use before a board meeting, investor update or fundraising pitch where the numbers will be challenged. | Alireza Rezvani (MIT) |
| [/executive-mentor:challenge — Pre-Mortem Plan Analysis](skills/rezvani-skills/executive-advisor/skills/challenge/SKILL.md) | Pre-mortem a plan: assume it failed in 12 months and work back to the assumptions, dependencies and execution risks. | Alireza Rezvani (MIT) |
| [Change Management Playbook](skills/rezvani-skills/executive-advisor/skills/change-management/SKILL.md) | Use when rolling out a reorg, pivot, tool switch, leadership change or product kill. | Alireza Rezvani (MIT) |
| [Chief of Staff](skills/rezvani-skills/executive-advisor/skills/chief-of-staff/SKILL.md) | Use when a founder question needs routing to the right C-suite advisor, or a cross-functional decision needs a board meeting convened. | Alireza Rezvani (MIT) |
| [Competitive Intelligence](skills/rezvani-skills/executive-advisor/skills/competitive-intel/SKILL.md) | Use for competitor analysis, battlecards, win/loss review or positioning against alternatives. | Alireza Rezvani (MIT) |
| [Culture Architect](skills/rezvani-skills/executive-advisor/skills/culture-architect/SKILL.md) | Use when defining company values, turning them into behaviors, assessing culture health or designing rituals. | Alireza Rezvani (MIT) |
| [Founder Development Coach](skills/rezvani-skills/executive-advisor/skills/founder-coach/SKILL.md) | Use when a founder is the bottleneck, can't delegate, is burning out or is moving from IC to CEO. | Alireza Rezvani (MIT) |
| [/executive-mentor:hard-call — Framework for Decisions With No Good Options](skills/rezvani-skills/executive-advisor/skills/hard-call/SKILL.md) | Use for a decision where every option hurts (layoff vs down round, killing a loved product). | Alireza Rezvani (MIT) |
| [Internal Narrative Builder](skills/rezvani-skills/executive-advisor/skills/internal-narrative/SKILL.md) | Use when preparing an all-hands, investor update, recruiting pitch or crisis message, or when stories told to different audiences drift apart. | Alireza Rezvani (MIT) |
| [International Expansion](skills/rezvani-skills/executive-advisor/skills/intl-expansion/SKILL.md) | Use when expanding to a new country: market selection, entry mode, localization, regulation and regional go-to-market. | Alireza Rezvani (MIT) |
| [M&A Playbook](skills/rezvani-skills/executive-advisor/skills/ma-playbook/SKILL.md) | Buy a company or sell yours: diligence, valuation, terms, integration. | Alireza Rezvani (MIT) |
| [/executive-mentor:postmortem — Honest Analysis of What Went Wrong](skills/rezvani-skills/executive-advisor/skills/postmortem/SKILL.md) | Use after a failed launch, missed quarter or bad hire. | Alireza Rezvani (MIT) |
| [/executive-mentor:stress-test — Business Assumption Stress Testing](skills/rezvani-skills/executive-advisor/skills/stress-test/SKILL.md) | Stress-test a plan built on untested assumptions. | Alireza Rezvani (MIT) |
| [/c-level-agents:boardroom — Multi-Role Boardroom Deliberation](skills/rezvani-skills/leadership-reviews/skills/boardroom/SKILL.md) | Use for /c-level-agents:boardroom, or a decision spanning several executive domains (a pricing change, raise vs cut). | Alireza Rezvani (MIT) |
| [/c-level-agents:caio-review — CAIO Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/caio-review/SKILL.md) | Use for /c-level-agents:caio-review, or to challenge a plan involving AI (no eval set, API vs fine-tune vs self-host, EU AI Act class). | Alireza Rezvani (MIT) |
| [/c-level-agents:cco-review — CCO Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/cco-review/SKILL.md) | Challenge a churn, retention, segment or CS hiring plan. | Alireza Rezvani (MIT) |
| [/c-level-agents:cdo-review — CDO Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/cdo-review/SKILL.md) | Use for /c-level-agents:cdo-review, or to challenge a plan touching training-data rights, data architecture or data monetization. | Alireza Rezvani (MIT) |
| [/c-level-agents:cfo-review — CFO Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/cfo-review/SKILL.md) | Challenge a plan that spends real money: hiring wave, raise, channel budget. | Alireza Rezvani (MIT) |
| [/c-level-agents:ciso-review — CISO Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/ciso-review/SKILL.md) | Challenge a plan touching customer data, compliance or prod access. | Alireza Rezvani (MIT) |
| [/c-level-agents:cmo-review — CMO Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/cmo-review/SKILL.md) | Use for /c-level-agents:cmo-review, or to challenge positioning, ICP, messaging or channel mix before a launch. | Alireza Rezvani (MIT) |
| [/c-level-agents:cpo-review — CPO Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/cpo-review/SKILL.md) | Challenge a roadmap, PMF claim or feature kill. | Alireza Rezvani (MIT) |
| [/c-level-agents:cro-review — CRO Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/cro-review/SKILL.md) | Challenge a forecast, win-rate drop or sales hires. | Alireza Rezvani (MIT) |
| [/c-level-agents:cto-review — CTO Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/cto-review/SKILL.md) | Challenge an architecture bet, 10x scaling plan or rebuild vs buy. | Alireza Rezvani (MIT) |
| [/c-level-agents:decide — Log the Decision](skills/rezvani-skills/leadership-reviews/skills/decide/SKILL.md) | Use for /c-level-agents:decide, or right after the founder approves a boardroom memo, to log it as a durable decision. | Alireza Rezvani (MIT) |
| [/c-level-agents:gc-review — General Counsel Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/gc-review/SKILL.md) | Use for /c-level-agents:gc-review, or to challenge a term sheet, customer MSA, IP assignment or regulatory exposure before signing. | Alireza Rezvani (MIT) |
| [/c-level-agents:vpe-review — VPE Forcing Questions](skills/rezvani-skills/leadership-reviews/skills/vpe-review/SKILL.md) | Challenge a plan on delivery speed, eng hiring, team structure or on-call. | Alireza Rezvani (MIT) |

### People & HR (9)

| Skill | What it does | Source |
|---|---|---|
| [/comp-analysis](skills/knowledge-work-plugins/human-resources/skills/comp-analysis/SKILL.md) | Analyze compensation — benchmarking, band placement, and equity modeling. | Anthropic (Apache-2.0) |
| [/draft-offer](skills/knowledge-work-plugins/human-resources/skills/draft-offer/SKILL.md) | Draft an offer letter with comp details and terms. | Anthropic (Apache-2.0) |
| [Interview Prep](skills/knowledge-work-plugins/human-resources/skills/interview-prep/SKILL.md) | Create structured interview plans with competency-based questions and scorecards. | Anthropic (Apache-2.0) |
| [/onboarding](skills/knowledge-work-plugins/human-resources/skills/onboarding/SKILL.md) | Generate an onboarding checklist and first-week plan for a new hire. | Anthropic (Apache-2.0) |
| [Org Planning](skills/knowledge-work-plugins/human-resources/skills/org-planning/SKILL.md) | Headcount planning, org design, and team structure optimization. | Anthropic (Apache-2.0) |
| [/people-report](skills/knowledge-work-plugins/human-resources/skills/people-report/SKILL.md) | Generate headcount, attrition, diversity, or org health reports. | Anthropic (Apache-2.0) |
| [/performance-review](skills/knowledge-work-plugins/human-resources/skills/performance-review/SKILL.md) | Structure a performance review with self-assessment, manager template, and calibration prep. | Anthropic (Apache-2.0) |
| [/policy-lookup](skills/knowledge-work-plugins/human-resources/skills/policy-lookup/SKILL.md) | Find and explain company policies in plain language. | Anthropic (Apache-2.0) |
| [Recruiting Pipeline](skills/knowledge-work-plugins/human-resources/skills/recruiting-pipeline/SKILL.md) | Track and manage recruiting pipeline stages. | Anthropic (Apache-2.0) |

### Product (8)

| Skill | What it does | Source |
|---|---|---|
| [Competitive Brief](skills/knowledge-work-plugins/product-management/skills/competitive-brief/SKILL.md) | Create a competitive analysis brief for one or more competitors or a feature area. | Anthropic (Apache-2.0) |
| [Metrics Review](skills/knowledge-work-plugins/product-management/skills/metrics-review/SKILL.md) | Review and analyze product metrics with trend analysis and actionable insights. | Anthropic (Apache-2.0) |
| [Product Brainstorming Skill](skills/knowledge-work-plugins/product-management/skills/product-brainstorming/SKILL.md) | Brainstorm product ideas, explore problem spaces, and challenge assumptions as a thinking partner. | Anthropic (Apache-2.0) |
| [Roadmap Update](skills/knowledge-work-plugins/product-management/skills/roadmap-update/SKILL.md) | Update, create, or reprioritize your product roadmap. | Anthropic (Apache-2.0) |
| [/sprint-planning](skills/knowledge-work-plugins/product-management/skills/sprint-planning/SKILL.md) | Plan a sprint — scope work, estimate capacity, set goals, and draft a sprint plan. | Anthropic (Apache-2.0) |
| [Stakeholder Update](skills/knowledge-work-plugins/product-management/skills/stakeholder-update/SKILL.md) | Generate a stakeholder update tailored to audience and cadence. | Anthropic (Apache-2.0) |
| [Synthesize Research](skills/knowledge-work-plugins/product-management/skills/synthesize-research/SKILL.md) | Synthesize user research from interviews, surveys, and feedback into structured insights. | Anthropic (Apache-2.0) |
| [Write Spec](skills/knowledge-work-plugins/product-management/skills/write-spec/SKILL.md) | Write a feature spec or PRD from a problem statement or feature idea. | Anthropic (Apache-2.0) |

### Productivity (4)

| Skill | What it does | Source |
|---|---|---|
| [Memory Management](skills/knowledge-work-plugins/productivity/skills/memory-management/SKILL.md) | Two-tier memory system that makes Claude a true workplace collaborator. | Anthropic (Apache-2.0) |
| [Start Command](skills/knowledge-work-plugins/productivity/skills/start/SKILL.md) | Initialize the productivity system and open the dashboard. | Anthropic (Apache-2.0) |
| [Task Management](skills/knowledge-work-plugins/productivity/skills/task-management/SKILL.md) | Simple task management using a shared TASKS.md file. | Anthropic (Apache-2.0) |
| [Update Command](skills/knowledge-work-plugins/productivity/skills/update/SKILL.md) | Sync tasks and refresh memory from your current activity. | Anthropic (Apache-2.0) |

### Research (35)

| Skill | What it does | Source |
|---|---|---|
| [Markdown and Mermaid Writing](skills/k-dense-scientific/research-methods/skills/markdown-mermaid-writing/SKILL.md) | Writes scientific Markdown documentation and Mermaid diagrams for workflows, relationships, timelines, and schemas. | K-Dense (MIT) |
| [Research Grant Writing](skills/k-dense-scientific/research-methods/skills/research-grants/SKILL.md) | Supports research proposal preparation and review for NSF, NIH, DOE, DARPA, and Taiwan NSTC, including opportunity-specific requirements, aims, review criteria, budgets, broader impacts, forms, and resubmissions. | K-Dense (MIT) |
| [Scientific Critical Thinking](skills/k-dense-scientific/research-methods/skills/scientific-critical-thinking/SKILL.md) | Evaluates scientific claims and evidence quality. | K-Dense (MIT) |
| [CZ CELLxGENE Census](skills/k-dense-scientific/scientific-python/skills/cellxgene-census/SKILL.md) | Queries the CZ CELLxGENE Census programmatically for versioned public single-cell and spatial transcriptomics data. | K-Dense (MIT) |
| [Cirq - Quantum Computing with Python](skills/k-dense-scientific/scientific-python/skills/cirq/SKILL.md) | Google quantum computing framework. | K-Dense (MIT) |
| [Datamol Cheminformatics Skill](skills/k-dense-scientific/scientific-python/skills/datamol/SKILL.md) | Pythonic wrapper around RDKit with simplified interface and sensible defaults. | K-Dense (MIT) |
| [Histolab](skills/k-dense-scientific/scientific-python/skills/histolab/SKILL.md) | Extracts and preprocesses whole-slide histology image tiles with Histolab. | K-Dense (MIT) |
| [LaminDB](skills/k-dense-scientific/scientific-python/skills/lamindb/SKILL.md) | Manages biological datasets and models with LaminDB, including artifact registration, lineage tracking, schema validation, Bionty ontology annotation, query/search, collections, branches, storage, and | K-Dense (MIT) |
| [Molecular Dynamics](skills/k-dense-scientific/scientific-python/skills/molecular-dynamics/SKILL.md) | Runs and analyzes molecular dynamics simulations with OpenMM and MDAnalysis. | K-Dense (MIT) |
| [Molfeat — Small-molecule featurization](skills/k-dense-scientific/scientific-python/skills/molfeat/SKILL.md) | Featurizes small molecules with Molfeat for QSAR/QSPR, chemical similarity, virtual screening, and molecular ML. | K-Dense (MIT) |
| [GPU Optimization for Python with NVIDIA](skills/k-dense-scientific/scientific-python/skills/optimize-for-gpu/SKILL.md) | GPU-accelerates scientific Python on NVIDIA hardware and verifies that the result is correct and faster. | K-Dense (MIT) |
| [PennyLane](skills/k-dense-scientific/scientific-python/skills/pennylane/SKILL.md) | Builds and differentiates PennyLane quantum circuits, hybrid PyTorch or JAX models, molecular VQE and QAOA workflows. | K-Dense (MIT) |
| [polars-bio](skills/k-dense-scientific/scientific-python/skills/polars-bio/SKILL.md) | Performs genomic interval overlap, nearest, merge, coverage, complement and subtraction on Polars DataFrames, and reads or writes BED, VCF, BCF, BAM, CRAM, GFF, GTF, FASTA and FASTQ data. | K-Dense (MIT) |
| [TileDB-VCF](skills/k-dense-scientific/scientific-python/skills/tiledbvcf/SKILL.md) | Stores and retrieves genomic variant calls with TileDB-VCF. | K-Dense (MIT) |
| [PyTorch Geometric (PyG)](skills/k-dense-scientific/scientific-python/skills/torch-geometric/SKILL.md) | Supports PyTorch Geometric (PyG) graph neural networks — node/link/graph classification, message passing (GCN, GAT, GraphSAGE, GIN), heterogeneous graphs, neighbor sampling, and custom datasets. | K-Dense (MIT) |
| [TorchDrug](skills/k-dense-scientific/scientific-python/skills/torchdrug/SKILL.md) | Builds and troubleshoots TorchDrug 0.2.1 workflows for molecular graphs, property prediction, self-supervised pretraining, molecule generation, retrosynthesis, protein representation learning, and kno | K-Dense (MIT) |
| [Transformers](skills/k-dense-scientific/scientific-python/skills/transformers/SKILL.md) | Hugging Face Transformers for loading Hub models, running pipeline inference, text generation, and Trainer fine-tuning on NLP, vision, audio, and multimodal tasks. | K-Dense (MIT) |
| [Vaex](skills/k-dense-scientific/scientific-python/skills/vaex/SKILL.md) | Processes large tabular scientific datasets with Vaex expressions, filtered views, streamed statistics, binned visualizations, and file conversion. | K-Dense (MIT) |
| [Zarr Python](skills/k-dense-scientific/scientific-python/skills/zarr-python/SKILL.md) | Stores and queries chunked N-D scientific arrays with Zarr-Python 3, including codecs, sharding, S3/GCS storage, and NumPy/Dask/Xarray integration. | K-Dense (MIT) |
| [Instrument Data to Allotrope Converter](skills/knowledge-work-plugins/bio-research/skills/instrument-data-to-allotrope/SKILL.md) | Convert laboratory instrument output files (PDF, CSV, Excel, TXT) to Allotrope Simple Model (ASM) JSON format or flattened 2D CSV. | Anthropic (Apache-2.0) |
| [nf-core Pipeline Deployment](skills/knowledge-work-plugins/bio-research/skills/nextflow-development/SKILL.md) | Run nf-core bioinformatics pipelines (rnaseq, sarek, atacseq) on sequencing data. | Anthropic (Apache-2.0) |
| [Scientific Problem Selection Skills](skills/knowledge-work-plugins/bio-research/skills/scientific-problem-selection/SKILL.md) | This skill should be used when scientists need help with research problem selection, project ideation, troubleshooting stuck projects, or strategic scientific decisions. | Anthropic (Apache-2.0) |
| [scvi-tools Deep Learning Skill](skills/knowledge-work-plugins/bio-research/skills/scvi-tools/SKILL.md) | Deep learning for single-cell analysis using scvi-tools. | Anthropic (Apache-2.0) |
| [Single-Cell RNA-seq Quality Control](skills/knowledge-work-plugins/bio-research/skills/single-cell-rna-qc/SKILL.md) | Performs quality control on single-cell RNA-seq data (.h5ad or .h5 files) using scverse best practices with MAD-based filtering and comprehensive visualizations. | Anthropic (Apache-2.0) |
| [Bio-Research Start](skills/knowledge-work-plugins/bio-research/skills/start/SKILL.md) | Set up your bio-research environment and explore available tools. | Anthropic (Apache-2.0) |
| [Academic workflow](skills/pho/pho-academic-skills/skills/academic-workflow/SKILL.md) | Pick the right academic skill for where a manuscript is (question, literature, analysis, draft, submission, reviews) and hand the output of one step to the next. | Phở (MIT) |
| [AI-use disclosure](skills/pho/pho-academic-skills/skills/ai-use-disclosure/SKILL.md) | Write the statement that discloses how AI tools were used in a manuscript, placed where the journal asks for it. | Phở (MIT) |
| [Manuscript integrity check](skills/pho/pho-academic-skills/skills/manuscript-integrity-check/SKILL.md) | Check a manuscript before submission or resubmission. | Phở (MIT) |
| [Peer review simulation](skills/pho/pho-academic-skills/skills/peer-review-simulation/SKILL.md) | Review a manuscript the way a journal would, before submitting it. | Phở (MIT) |
| [Response to reviewers](skills/pho/pho-academic-skills/skills/response-to-reviewers/SKILL.md) | Turn reviewer and editor comments into a point-by-point response letter and a revision plan. | Phở (MIT) |
| [Journal formatting](skills/pho/pho-publishing/skills/journal-formatting/SKILL.md) | Format a manuscript for a specific journal or publisher (Elsevier, IEEE, Springer Nature, ACM, APA 7, ICMJE/Vancouver, PLOS ONE, arXiv, or another). | Phở (MIT) |
| [Publication figures](skills/pho/pho-publishing/skills/publication-figures/SKILL.md) | Make a figure for a paper, thesis, poster or report that meets a journal's size, font, resolution and colour rules. | Phở (MIT) |
| [Reporting checklists](skills/pho/pho-publishing/skills/reporting-checklists/SKILL.md) | Pick and complete the reporting guideline a study needs (CONSORT, PRISMA, STROBE, STARD, TRIPOD, ARRIVE, CARE, SPIRIT, CHEERS, SRQR or COREQ) and map each item to where the manuscript reports it. | Phở (MIT) |
| [DeepRead](skills/rezvani-skills/deep-reading/skills/deepread/SKILL.md) | Use when the user asks to deeply read a book, article, PDF, or document set; extract claims and evidence; build a knowledge map; or learn through Feynman explanation and recall. | Alireza Rezvani (MIT) |
| [Meta-Research — Disciplined Multi-Source Research](skills/rezvani-skills/deep-reading/skills/meta-research/SKILL.md) | Use when a wrong answer is expensive: strategy research, comparing several products or markets, validating a hypothesis with outside data. | Alireza Rezvani (MIT) |

### Sales (36)

| Skill | What it does | Source |
|---|---|---|
| [Account Context](skills/knowledge-work-plugins/sales/skills/account-context/SKILL.md) | 360-degree view of an account - CRM data, recent email threads, docs, transcripts, and internal chat chatter, synthesized into one brief. | Anthropic (Apache-2.0) |
| [Account Plan](skills/knowledge-work-plugins/sales/skills/account-plan/SKILL.md) | Build or refresh a strategic account plan - current state, goals, stakeholder coverage, opportunity map, risks, and the action plan - written to a doc and key fields synced to the CRM. | Anthropic (Apache-2.0) |
| [Account Research](skills/knowledge-work-plugins/sales/skills/account-research/SKILL.md) | Research a target company and optionally a specific contact - company overview, recent news, likely priorities, and fit against your ICP. | Anthropic (Apache-2.0) |
| [Account Tiering](skills/knowledge-work-plugins/sales/skills/account-tiering/SKILL.md) | Score and tier a list of accounts (or your full book) against ICP fit and engagement signals to prioritize where to spend time. | Anthropic (Apache-2.0) |
| [Call Prep](skills/knowledge-work-plugins/sales/skills/call-prep/SKILL.md) | Pre-call brief for an upcoming meeting - attendees, account history, prior call context from transcripts, open opportunity status, and suggested discovery questions. | Anthropic (Apache-2.0) |
| [Call Summary and Follow-Up](skills/knowledge-work-plugins/sales/skills/call-summary/SKILL.md) | Turn a call transcript or call notes into a customer follow-up email draft, an internal chat summary, and proposed CRM updates. | Anthropic (Apache-2.0) |
| [Close Plan](skills/knowledge-work-plugins/sales/skills/close-plan/SKILL.md) | Build the business case and mutual action plan for a deal - the why-buy/why-now story, the ROI framing, and the dated step-by-step path to signature shared with the customer. | Anthropic (Apache-2.0) |
| [Competitive Intelligence](skills/knowledge-work-plugins/sales/skills/competitive-intelligence/SKILL.md) | Competitive analysis two ways - the in-deal play against a named competitor, and win/loss patterns, competitor mentions, and battlecards across the book. | Anthropic (Apache-2.0) |
| [Create an Asset](skills/knowledge-work-plugins/sales/skills/create-an-asset/SKILL.md) | Build a customer deck, one-pager or leave-behind from your account data, call notes and approved materials, with no made-up numbers. | Anthropic (Apache-2.0) |
| [CRM Hygiene Check](skills/knowledge-work-plugins/sales/skills/crm-hygiene-check/SKILL.md) | Read-only audit of your CRM opportunities for missing fields, stale dates, and stage mismatches - outputs a fix checklist to apply by hand or through update-opportunity. | Anthropic (Apache-2.0) |
| [Customer Health](skills/knowledge-work-plugins/sales/skills/customer-health/SKILL.md) | Health check on a customer account and QBR-ready prep - relationship strength, engagement trend, risk signals, value delivered, and the agenda that makes the review worth their time. | Anthropic (Apache-2.0) |
| [Customer Voice](skills/knowledge-work-plugins/sales/skills/customer-voice/SKILL.md) | Surface what customers are actually saying - direct attributed quotes on a topic across call transcripts and email, across your accounts. | Anthropic (Apache-2.0) |
| [Daily Briefing](skills/knowledge-work-plugins/sales/skills/daily-briefing/SKILL.md) | Morning rundown - today's meetings with account context, opps closing soon with stale flags, waiting customer emails, and the day's top actions. | Anthropic (Apache-2.0) |
| [Deal Advance Gap](skills/knowledge-work-plugins/sales/skills/deal-advance-gap/SKILL.md) | Forward-looking gap check on one opportunity - exactly what is missing to advance it to the next stage and to close, with who does what by when. | Anthropic (Apache-2.0) |
| [Deal Review](skills/knowledge-work-plugins/sales/skills/deal-review/SKILL.md) | Deep-dive on a single opportunity - signal-adjusted health score, risks, gaps in qualification, and recommended next actions. | Anthropic (Apache-2.0) |
| [Deal Signals](skills/knowledge-work-plugins/sales/skills/deal-signals/SKILL.md) | Proactive watch over your book - deals gone quiet, close dates slipping into view, champion changes, renewal windows opening, competitor mentions - surfaced as a short alert digest you can act on. | Anthropic (Apache-2.0) |
| [Deal Slip Scenario](skills/knowledge-work-plugins/sales/skills/deal-slip-scenario/SKILL.md) | Model what happens to your number if a deal slips, shrinks, or dies - quota impact, coverage ratio change, and the substitute pipeline needed to stay on plan. | Anthropic (Apache-2.0) |
| [Draft Outreach](skills/knowledge-work-plugins/sales/skills/draft-outreach/SKILL.md) | Draft a personalized outreach email or multi-touch sequence to a prospect, create it as an email draft for review, and add the contact to a sequence in your sales engagement tool when asked. | Anthropic (Apache-2.0) |
| [End of Day](skills/knowledge-work-plugins/sales/skills/end-of-day/SKILL.md) | The closing beat of the day - every call processed or explicitly skipped, the CRM brought current, commitments captured, and tomorrow's top three teed up. | Anthropic (Apache-2.0) |
| [Expansion Whitespace](skills/knowledge-work-plugins/sales/skills/expansion-whitespace/SKILL.md) | Find the expansion whitespace in an account or a book - what they own vs. | Anthropic (Apache-2.0) |
| [Forecast](skills/knowledge-work-plugins/sales/skills/forecast/SKILL.md) | Generate the commit / best-case / pipeline narrative for a forecast call or a 1:1 with your manager - what's closing, what's at risk, what changed since last time. | Anthropic (Apache-2.0) |
| [Handle Objection](skills/knowledge-work-plugins/sales/skills/handle-objection/SKILL.md) | Work through a live objection or competitive threat - what's really being said, the response that has worked before, and the proof points to use, grounded in your own win/loss history and customer quotes. | Anthropic (Apache-2.0) |
| [Inbox Sweep](skills/knowledge-work-plugins/sales/skills/inbox-sweep/SKILL.md) | Batch-process unread customer emails - classify, prioritize, and draft replies. | Anthropic (Apache-2.0) |
| [Lead Triage](skills/knowledge-work-plugins/sales/skills/lead-triage/SKILL.md) | Score and route an inbound lead, or rank a backlog of leads, against your ICP and qualification framework, then recommend a priority and next action. | Anthropic (Apache-2.0) |
| [Log Activity](skills/knowledge-work-plugins/sales/skills/log-activity/SKILL.md) | Log a call, meeting, or email exchange to the CRM after the fact as a completed activity on the right account, opportunity, and contact - drafted from your description or a transcript, shown with its  | Anthropic (Apache-2.0) |
| [Pipeline Review](skills/knowledge-work-plugins/sales/skills/pipeline-review/SKILL.md) | Stage-by-stage pipeline health check - coverage, aging, conversion, and at-risk deals - from CRM opportunity data. | Anthropic (Apache-2.0) |
| [Renewal Radar](skills/knowledge-work-plugins/sales/skills/renewal-radar/SKILL.md) | Upcoming renewals with timing, risk, and uplift potential - and the renewal opportunity records to keep them honest. | Anthropic (Apache-2.0) |
| [Rep Context](skills/knowledge-work-plugins/sales/skills/rep-context/SKILL.md) | Leader's prep on a single rep before a 1:1 - their pipeline, recent activity, what they've been working on per chat and calendar, and where they might need help. | Anthropic (Apache-2.0) |
| [Route Lead](skills/knowledge-work-plugins/sales/skills/route-lead/SKILL.md) | Decide who owns an unrouted lead or opportunity and manage the handoff - deterministic routing by the org's own rules, a routing card the human router accepts or overrides, and drafted handoff notes. | Anthropic (Apache-2.0) |
| [Schedule Meeting](skills/knowledge-work-plugins/sales/skills/schedule-meeting/SKILL.md) | Find a time, draft the invite, and book the meeting on Google Calendar or Outlook - then log it to the CRM as an event on the right account and opportunity. | Anthropic (Apache-2.0) |
| [Setup](skills/knowledge-work-plugins/sales/skills/setup/SKILL.md) | First-run setup - checks which tools are connected, shows what's connected and what each one unlocks, learns how you write from your sent email, and renders a starter dashboard right away with no upfront interview. | Anthropic (Apache-2.0) |
| [Stakeholder Map](skills/knowledge-work-plugins/sales/skills/stakeholder-map/SKILL.md) | Map the people in a deal or account - roles, influence, sentiment, who's missing, and your best access path to the people you haven't reached. | Anthropic (Apache-2.0) |
| [Team Pipeline](skills/knowledge-work-plugins/sales/skills/team-pipeline/SKILL.md) | Leader view - roll up a team's pipeline by rep and stage, flag at-risk deals, and surface coaching moments. | Anthropic (Apache-2.0) |
| [Update Opportunity](skills/knowledge-work-plugins/sales/skills/update-opportunity/SKILL.md) | Guided updates to an opportunity - push the stage, move the close date, set next steps, fix amount or forecast category. | Anthropic (Apache-2.0) |
| [Weekly Wrap](skills/knowledge-work-plugins/sales/skills/weekly-wrap/SKILL.md) | End-of-week summary for a rep or leader - what closed, what moved, what slipped, and what's on deck Monday. | Anthropic (Apache-2.0) |
| [Win-Loss Review](skills/knowledge-work-plugins/sales/skills/win-loss-review/SKILL.md) | Analyze recently closed opportunities to find patterns in what wins and what loses - stage of loss, common objections from transcripts, deal characteristics. | Anthropic (Apache-2.0) |

### Security (7)

| Skill | What it does | Source |
|---|---|---|
| [GitHub Actions Security Review](skills/sentry-skills/security-checks/skills/gha-security-review/SKILL.md) | GitHub Actions security review for workflow exploitation vulnerabilities. | Sentry (Apache-2.0) |
| [Secret Serialization Review](skills/sentry-skills/security-checks/skills/secret-serialization/SKILL.md) | Finds secrets, tokens, passwords, and API keys that can leak through generated serialization: Python dataclass repr and asdict, attrs, pydantic model_dump, NamedTuple, JavaScript JSON.stringify and ut | Sentry (Apache-2.0) |
| [Attack Tree Construction](skills/wshobson-agents/threat-modeling/skills/attack-tree-construction/SKILL.md) | Build comprehensive attack trees to visualize threat paths. | Seth Hobson (MIT) |
| [SAST Configuration](skills/wshobson-agents/threat-modeling/skills/sast-configuration/SKILL.md) | Configure Static Application Security Testing (SAST) tools for automated vulnerability detection in application code. | Seth Hobson (MIT) |
| [Security Requirement Extraction](skills/wshobson-agents/threat-modeling/skills/security-requirement-extraction/SKILL.md) | Derive security requirements from threat models and business context. | Seth Hobson (MIT) |
| [STRIDE Analysis Patterns](skills/wshobson-agents/threat-modeling/skills/stride-analysis-patterns/SKILL.md) | Apply STRIDE methodology to systematically identify threats. | Seth Hobson (MIT) |
| [Threat Mitigation Mapping](skills/wshobson-agents/threat-modeling/skills/threat-mitigation-mapping/SKILL.md) | Map identified threats to appropriate security controls and mitigations. | Seth Hobson (MIT) |

### Small business (46)

| Skill | What it does | Source |
|---|---|---|
| [Ad Manager](skills/knowledge-work-plugins/small-business/skills/ad-manager/SKILL.md) | The ads consultant that becomes an ads agent. | Anthropic (Apache-2.0) |
| [AP Processor](skills/knowledge-work-plugins/small-business/skills/ap-processor/SKILL.md) | Works the bill pile end to end: reads bills and vendor statements out of the AP inbox or from uploaded PDFs and phone photos, pulls out vendor, amount, due date, and line detail, codes each one to the | Anthropic (Apache-2.0) |
| [Brand Style](skills/knowledge-work-plugins/small-business/skills/brand-style/SKILL.md) | Sets and updates the owner's brand look and output preferences, which every page and document the plugin produces then follows automatically. | Anthropic (Apache-2.0) |
| [Business Pulse](skills/knowledge-work-plugins/small-business/skills/business-pulse/SKILL.md) | Produces a one-page cross-functional business snapshot for SMB owners — cash position (the ledger: MYOB, NetSuite, QuickBooks, Xero, or Zoho Books), sales trend (PayPal/Square/Stripe), pipeline moveme | Anthropic (Apache-2.0) |
| [call-list](skills/knowledge-work-plugins/small-business/skills/call-list/SKILL.md) | Builds today's call list. | Anthropic (Apache-2.0) |
| [Cash Flow Snapshot](skills/knowledge-work-plugins/small-business/skills/cash-flow-snapshot/SKILL.md) | Reads AR/AP, historical cash timing, and known fixed costs from the ledger (MYOB, NetSuite, QuickBooks, Xero, or Zoho Books) or from PayPal, Square, or Stripe — or a CSV upload — and produces a 30/60/ | Anthropic (Apache-2.0) |
| [close-month](skills/knowledge-work-plugins/small-business/skills/close-month/SKILL.md) | Closes the books and turns them into a decision as a three-link chain — month-end-prep reconciles the ledger against every connected payment processor and writes the P&L narrative, cash-flow-snapshot  | Anthropic (Apache-2.0) |
| [Content Strategy](skills/knowledge-work-plugins/small-business/skills/content-strategy/SKILL.md) | Analyzes sales data from PayPal and QuickBooks to find top performers and slow movers, layers in seasonality, and produces a prioritized 30-day content brief: what to push, what offers to run, what to hold. | Anthropic (Apache-2.0) |
| [Contract Review](skills/knowledge-work-plugins/small-business/skills/contract-review/SKILL.md) | Lightweight NDA, MSA, and vendor contract review for SMBs without legal on staff. | Anthropic (Apache-2.0) |
| [CRM Autopilot](skills/knowledge-work-plugins/small-business/skills/crm-autopilot/SKILL.md) | Keeps the CRM current without the owner ever opening it. | Anthropic (Apache-2.0) |
| [Grant and RFP Writer](skills/knowledge-work-plugins/small-business/skills/grant-rfp-writer/SKILL.md) | Finds grant and solicitation opportunities the organization actually qualifies for, runs a hard go/no-go before anyone starts writing, drafts the application or response from past submissions and real | Anthropic (Apache-2.0) |
| [grow-pipeline](skills/knowledge-work-plugins/small-business/skills/grow-pipeline/SKILL.md) | Fills the funnel end to end without the owner babysitting it — reads the market and the competition for context, builds a ranked list of named prospects with a reason attached to each, writes personal | Anthropic (Apache-2.0) |
| [Growth Pulse](skills/knowledge-work-plugins/small-business/skills/growth-pulse/SKILL.md) | Answers one question for an SMB owner — is the growth engine actually working? | Anthropic (Apache-2.0) |
| [Hiring Screener](skills/knowledge-work-plugins/small-business/skills/hiring-screener/SKILL.md) | Takes a pile of applications and turns it into a ranked shortlist, scored only against the job's stated rubric, with drafted replies to every candidate, scheduled interviews, and an onboarding checkli | Anthropic (Apache-2.0) |
| [Inbox Manager](skills/knowledge-work-plugins/small-business/skills/inbox-manager/SKILL.md) | Turns a full inbox into a short, ranked list of what actually needs the owner. | Anthropic (Apache-2.0) |
| [Inventory Planner](skills/knowledge-work-plugins/small-business/skills/inventory-planner/SKILL.md) | Works out what to reorder and when, from what is actually selling: pulls sales history and stock on hand from Shopify, Square, NetSuite, or an uploaded CSV, computes 7-day and 28-day sales velocity pe | Anthropic (Apache-2.0) |
| [Invoice Chase](skills/knowledge-work-plugins/small-business/skills/invoice-chase/SKILL.md) | Drafts overdue-invoice reminder emails from the ledger (MYOB, NetSuite, QuickBooks, Xero, or Zoho Books) plus PayPal, Stripe, and Airwallex data, matched to each customer's payment history and tone (g | Anthropic (Apache-2.0) |
| [Job Post Builder](skills/knowledge-work-plugins/small-business/skills/job-post-builder/SKILL.md) | Builds end-to-end hiring packets — job post, structured interview guide with scoring rubric, and offer letter template — from a hiring brief. | Anthropic (Apache-2.0) |
| [Lead Finder](skills/knowledge-work-plugins/small-business/skills/lead-finder/SKILL.md) | Builds a ranked list of prospects worth contacting. | Anthropic (Apache-2.0) |
| [Lead Triage](skills/knowledge-work-plugins/small-business/skills/lead-triage/SKILL.md) | Scores inbound HubSpot leads by engagement signals, company fit, and urgency markers, ranks the ones worth a call today with talking points, drafts the follow-ups, and proposes calendar times for the owner to book. | Anthropic (Apache-2.0) |
| [marketing-monday](skills/knowledge-work-plugins/small-business/skills/marketing-monday/SKILL.md) | Delivers the weekly growth briefing as one merged read — whether the growth engine is working, what customers are saying in public and private, what competitors actually changed, and the three growth  | Anthropic (Apache-2.0) |
| [monday-brief](skills/knowledge-work-plugins/small-business/skills/monday-brief/SKILL.md) | Runs the owner's Monday morning briefing as a two-link chain — business-pulse for the cross-connector snapshot of cash, sales, and pipeline, and report-builder for any saved KPI reports the owner has  | Anthropic (Apache-2.0) |
| [Month End Prep](skills/knowledge-work-plugins/small-business/skills/month-end-prep/SKILL.md) | Reconciles the accounting ledger (MYOB, NetSuite, QuickBooks, Xero, or Zoho Books) against PayPal, Shopify, Square, and Stripe settlements, flags transactions that need attention, suspicious duplicate | Anthropic (Apache-2.0) |
| [Outreach Composer](skills/knowledge-work-plugins/small-business/skills/outreach-composer/SKILL.md) | Writes prospect outreach and follow-up sequences that sound like the owner wrote them, not like an AI did. | Anthropic (Apache-2.0) |
| [Pay The Bills](skills/knowledge-work-plugins/small-business/skills/pay-the-bills/SKILL.md) | Works the bill pile from the AP inbox all the way to a staged payment run — reads and codes every bill, then checks the cash position before a dollar is committed, then stages the run for one-click ap | Anthropic (Apache-2.0) |
| [Payroll Prep](skills/knowledge-work-plugins/small-business/skills/payroll-prep/SKILL.md) | Gets payroll ready to run without anyone getting shorted: pulls timesheets from Gusto, QuickBooks Payroll, or an uploaded spreadsheet, totals regular, overtime, and PTO hours by person, flags every an | Anthropic (Apache-2.0) |
| [Plan Payroll](skills/knowledge-work-plugins/small-business/skills/plan-payroll/SKILL.md) | Runs the payroll-confidence chain end to end — forecasts cash across the payroll window with cash-flow-snapshot, ranks and drafts overdue-invoice reminders with invoice-chase to close any gap, then as | Anthropic (Apache-2.0) |
| [Proposal Builder](skills/knowledge-work-plugins/small-business/skills/proposal-builder/SKILL.md) | Turns whatever came out of a discovery conversation — a call transcript, a voice memo, jobsite photos, an RFP document, a set of drawings, or scrappy notes — into a branded, costed proposal, estimate, | Anthropic (Apache-2.0) |
| [reactivate](skills/knowledge-work-plugins/small-business/skills/reactivate/SKILL.md) | Wins back customers who have quietly stopped buying — finds the ones whose gap has stretched past their own normal rhythm or who are showing churn signals, ranks them by what the relationship was wort | Anthropic (Apache-2.0) |
| [Report Builder](skills/knowledge-work-plugins/small-business/skills/report-builder/SKILL.md) | Turns a plain-English description of a recurring report into a real, repeatable report — defines the metrics, pulls them from whatever data sources are connected, delivers a chat summary plus an XLSX  | Anthropic (Apache-2.0) |
| [Report Pack](skills/knowledge-work-plugins/small-business/skills/report-pack/SKILL.md) | Delivers the owner's custom recurring report pack on a set cadence — runs the saved report definition from report-builder, wraps it in a business-pulse snapshot so the numbers have context, and hands  | Anthropic (Apache-2.0) |
| [Restock](skills/knowledge-work-plugins/small-business/skills/restock/SKILL.md) | Turns what is actually selling into a reorder decision and gets it all the way into the books — computes sales velocity and conservative stockout dates per item, sizes the reorder, drafts the purchase | Anthropic (Apache-2.0) |
| [Review and Reputation](skills/knowledge-work-plugins/small-business/skills/review-reputation/SKILL.md) | Watches what customers are saying in public and in private, then does something about it. | Anthropic (Apache-2.0) |
| [SEO and AI Visibility](skills/knowledge-work-plugins/small-business/skills/seo-ai-visibility/SKILL.md) | Audits and fixes both halves of being found — classic search and AI answers. | Anthropic (Apache-2.0) |
| [Speed to Lead](skills/knowledge-work-plugins/small-business/skills/speed-to-lead/SKILL.md) | Makes sure no inbound lead goes unanswered. | Anthropic (Apache-2.0) |
| [tax-prep](skills/knowledge-work-plugins/small-business/skills/tax-prep/SKILL.md) | Prepares tax materials as a two-link chain — month-end-prep confirms the books are closed and reconciled first, then tax-season-organizer calculates the quarterly estimated payment or builds the year- | Anthropic (Apache-2.0) |
| [Tax Season Organizer](skills/knowledge-work-plugins/small-business/skills/tax-season-organizer/SKILL.md) | Prepares tax-season materials for the owner's accountant, not tax advice. | Anthropic (Apache-2.0) |
| [Ticket Deflector](skills/knowledge-work-plugins/small-business/skills/ticket-deflector/SKILL.md) | Reads a forwarded customer email or ticket, pulls order and refund status from a payments connector (PayPal, Square, or Stripe) or Shopify, account history from the CRM, and open tickets from a suppor | Anthropic (Apache-2.0) |
| [Business Investment Advisor](skills/rezvani-skills/business-toolkit/skills/business-investment-advisor/SKILL.md) | Use when deciding whether a capital expense is worth it (equipment, property, an acquisition, hiring, technology), or for ROI, IRR, NPV, payback, build vs buy or lease vs buy. | Alireza Rezvani (MIT) |
| [Business Name Fit](skills/rezvani-skills/business-toolkit/skills/business-name-fit/SKILL.md) | Use when naming a company, brand or product, or checking whether a name works abroad, before committing to one. | Alireza Rezvani (MIT) |
| [Content Creator → Redirected](skills/rezvani-skills/business-toolkit/skills/content-creator/SKILL.md) | Use when someone asks for 'content creator' by name. | Alireza Rezvani (MIT) |
| [Contract & Proposal Writer](skills/rezvani-skills/business-toolkit/skills/contract-and-proposal-writer/SKILL.md) | Use when drafting a freelance contract, proposal, SOW, NDA or MSA for US, EU, UK or DACH jurisdictions. | Alireza Rezvani (MIT) |
| [Marketing Strategy & PMM](skills/rezvani-skills/business-toolkit/skills/marketing-strategy-pmm/SKILL.md) | Use for product positioning, ICP, competitive battlecards or a go-to-market plan, before drafting. | Alireza Rezvani (MIT) |
| [Meeting Insights Analyzer](skills/rezvani-skills/business-toolkit/skills/meeting-analyzer/SKILL.md) | Use when the user shares meeting transcripts (.vtt, .srt, .txt, Otter, Granola, Zoom) or asks how they come across in meetings. | Alireza Rezvani (MIT) |
| [Internal Comms](skills/rezvani-skills/business-toolkit/skills/team-communications/SKILL.md) | Use for any internal communication: 3P updates, weekly or status reports, newsletters, FAQs, incident reports, leadership updates ('write my update'). | Alireza Rezvani (MIT) |
| [Video Content Strategist](skills/rezvani-skills/business-toolkit/skills/video-content-strategist/SKILL.md) | Use for video strategy, scripts, YouTube SEO, short-form pipelines (Reels, TikTok, Shorts) or turning long content into video, before scripting. | Alireza Rezvani (MIT) |

### Customer support (5)

| Skill | What it does | Source |
|---|---|---|
| [/customer-escalation](skills/knowledge-work-plugins/customer-support/skills/customer-escalation/SKILL.md) | Package an escalation for engineering, product, or leadership with full context. | Anthropic (Apache-2.0) |
| [/customer-research](skills/knowledge-work-plugins/customer-support/skills/customer-research/SKILL.md) | Multi-source research on a customer question or topic with source attribution. | Anthropic (Apache-2.0) |
| [/draft-response](skills/knowledge-work-plugins/customer-support/skills/draft-response/SKILL.md) | Draft a professional customer-facing response tailored to the situation and relationship. | Anthropic (Apache-2.0) |
| [/kb-article](skills/knowledge-work-plugins/customer-support/skills/kb-article/SKILL.md) | Draft a knowledge base article from a resolved issue or common question. | Anthropic (Apache-2.0) |
| [/ticket-triage](skills/knowledge-work-plugins/customer-support/skills/ticket-triage/SKILL.md) | Triage and prioritize a support ticket or customer issue. | Anthropic (Apache-2.0) |

### Writing (3)

| Skill | What it does | Source |
|---|---|---|
| [Discernment nudge](skills/anthropic-skills/discernment-nudge/SKILL.md) | After you give a substantive answer or draft that the user may act on — advice or recommendations, drafted artifacts such as goals, plans, pitches, proposals, or emails, estimates or projections, anal | Anthropic (Apache-2.0) |
| [internal-comms](skills/anthropic-skills/internal-comms/SKILL.md) | A set of resources to help me write all kinds of internal communications, using the formats that my company likes to use. | Anthropic (Apache-2.0) |
| [Avoid AI Writing](skills/wshobson-agents/avoid-ai-writing/skills/avoid-ai-writing/SKILL.md) | Audit and rewrite prose so it stops reading as machine-generated. | Seth Hobson (MIT) |
