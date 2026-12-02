# PromptPrint — Energy-Aware LLM Routing & Model Comparison

[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-087EA4?logo=react&logoColor=white)](https://react.dev/)
[![OpenRouter](https://img.shields.io/badge/Inference-OpenRouter-6366F1)](https://openrouter.ai/)
[![Status](https://img.shields.io/badge/Status-Research%20Prototype-orange)](#current-scope-and-limitations)

**Not every prompt needs the most powerful model.** PromptPrint explores how AI applications can choose an appropriate inference strategy while making the trade-offs between response quality, latency, cost, and environmental impact more visible.

Built collaboratively at [Sundai Club](https://www.sundai.club/), PromptPrint combines a prompt-complexity classifier, a preference-based routing policy, concurrent LLM comparison, and an interactive environmental impact dashboard.

## Overview

Most LLM applications send every request to a fixed model, regardless of task difficulty or resource requirements. PromptPrint investigates an alternative: analyze the request, select an appropriate model, and make the estimated resource implications transparent to the user.

The application provides two complementary workflows:

| Workflow | Purpose |
| --- | --- |
| Model Comparison | Send the same prompt to three configured LLMs through OpenRouter and compare responses, token counts, latency, and estimated electricity consumption. |
| Autonomous Routing | Classify a prompt into one of five complexity levels, apply a user-selected routing preference, and demonstrate the selected execution path. |

The comparison workflow uses provider API calls; autonomous execution is currently a simulation of the selected target model using GPT-4o, with a separate simulated search path.

## System Architecture

```mermaid
flowchart TD
    A[User prompt] --> B{Workflow}
    B -->|Model comparison| C[Comparison API]
    C --> D[Concurrent OpenRouter requests]
    D --> E[Responses, token usage and latency]
    B -->|Autonomous routing| F[Agent 1: Model Selector]
    P[Latency, cost and energy preferences] --> F
    F --> G[GPT-4o complexity classification]
    G --> H[Rule-based routing policy]
    H --> I[Agent 2: Execution handler]
    I --> J[GPT-4o emulation or simulated search]
    E --> K[Impact estimation and visualization]
    J --> K
    R[Regional emission factors and model coefficients] --> K
    K --> L[Interactive dashboard]
```

The architecture separates task analysis from execution so that the routing policy and execution backend can evolve independently. The comparison workflow provides a separate way to inspect model behavior using actual provider requests.

## Core Features

### 1. Autonomous model selection

The first stage uses GPT-4o to categorize the prompt across five levels: very simple, simple, moderate, complex, and very complex. A deterministic lookup policy then selects a target based on complexity and the user's preferences.

| Prompt complexity | Default route | Example task |
| --- | --- | --- |
| Very simple | Search (simulated) | Basic factual lookup |
| Simple | Llama 2 70B | Short explanation |
| Moderate | Llama 3.1 405B | Contextual, multi-step question |
| Complex | DeepSeek R1 | Advanced reasoning |
| Very complex | DeepSeek R1 | Specialized problem solving |

Preferences are applied in the order **latency → cost → energy → default** when multiple options are enabled. The policy is deliberately explicit rather than a learned optimizer, allowing routing decisions to be inspected and adjusted.

The analyzer returns the selected model, complexity class, and a short decision rationale. The execution stage consumes that decision and returns a response with usage and timing metadata.

### 2. Concurrent multi-model inference

The comparison endpoint issues independent requests to the configured OpenRouter models in parallel, rather than waiting for each one sequentially.

- Llama 2 70B Chat
- Llama 3.1 405B (configured provider variant)
- DeepSeek R1 (configured provider variant)

Each result includes the model identifier, generated response, prompt and completion token counts, and response time. Individual request failures are handled separately so that one unavailable model does not discard the entire comparison.

The model identifiers reflect the original prototype configuration; availability depends on the provider's current model catalog.

### 3. Environmental impact estimation

PromptPrint translates token usage into approximate electricity consumption and uses regional emissions factors to illustrate how the electricity mix can change the estimated carbon impact of inference.

```text
Total tokens = input tokens + output tokens
Estimated electricity (Wh) = total tokens / 1,000 × model energy rate
Estimated emissions (gCO₂e) = electricity (Wh) / 1,000 × grid carbon intensity
```

The prototype uses these energy coefficients:

| Model | Assumed energy rate (Wh / 1,000 tokens) |
| --- | ---: |
| Llama 2 70B | 1.12 |
| Llama 3.1 (405B route) | 15.33 |
| DeepSeek R1 | 2.72 |

For example, applying the Llama 2 coefficient to 2,000 tokens gives an estimated 2.24 Wh. At the configured global-average factor of 463 gCO₂e/kWh, the corresponding estimate is approximately 1.04 gCO₂e.

The dashboard also provides hypothetical data-center comparisons and water consumption estimates based on fixed assumptions. These are educational estimates, not measured hardware telemetry or confirmed provider deployment locations. They should not be interpreted as validated energy savings or a complete accounting of inference infrastructure.

### 4. Explainability and reliability

- Separate analysis and execution endpoints with visible selection rationale.
- Prompt validation and checks on the classifier's returned complexity category.
- JSON extraction for classifier outputs that contain surrounding formatting.
- Request timeouts and per-model error handling in the comparison workflow.
- Responsive charts, loading states, response-time indicators, and user-visible errors.

## Technology Stack

| Layer | Technology |
| --- | --- |
| Application | Next.js 15, React 19, TypeScript |
| Server | Next.js App Router API handlers |
| Prompt analysis | GPT-4o via Vercel AI SDK and OpenAI provider |
| Model comparison | OpenRouter Chat Completions API |
| Visualization | Recharts |
| Interface | Tailwind CSS, Radix UI, Lucide |
| Package management | pnpm |

## Getting Started

### Prerequisites

- Node.js (20 or newer recommended)
- pnpm
- An OpenAI API key and an OpenRouter API key for their respective workflows

### Installation

```bash
git clone https://github.com/akshay-menta/PromptPrint-v2.0.git
cd PromptPrint-v2.0
pnpm install
```

Create a `.env.local` file in the project root:

```dotenv
OPENAI_API_KEY=your_openai_api_key
OPENROUTER_API_KEY=your_openrouter_api_key
```

Keep API keys local and never commit them to version control. API usage may incur charges.

Start the development server:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

For a production build:

```bash
pnpm build
pnpm start
```

These commands follow the repository's package scripts. The original model IDs and dependency versions may require updates before running against current provider APIs.

## Try It Out

1. Open **Home**, enter a prompt, and compare the returned model responses and resource estimates.
2. Open **Autonomous Routing**, select an optimization preference, and submit a prompt.
3. Inspect the predicted complexity, selected target model, and explanation.
4. Change the data-center region to explore how different carbon intensity assumptions affect the displayed footprint.

Try a factual question, a multi-step explanation, and a more complex reasoning task to see how the routing policy behaves. Complexity classifications are model-generated and can vary between requests.

## API Reference

All three endpoints accept JSON via `POST`.

| Endpoint | Responsibility | Request fields |
| --- | --- | --- |
| `/api/compare` | Concurrent provider calls and response metadata | `prompt` |
| `/api/smart-route/analyze` | Classify complexity and select target | `prompt`, `preferences` |
| `/api/smart-route/execute` | Demonstrate execution of the routing decision | `prompt`, `selectedModel`, `complexity`, `reasoning` |

Example analysis request (with the application running locally):

```bash
curl -X POST http://localhost:3000/api/smart-route/analyze \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"Explain binary search with an example","preferences":{"lowLatency":false,"lowCost":false,"lowEnergy":true}}'
```

The response includes a complexity label, a target model identifier, and an explanation. The chosen route depends on the classifier output.

## Code Walkthrough

Start with these files to understand the implementation:

| File | Responsibility |
| --- | --- |
| [`app/api/smart-route/analyze/route.ts`](app/api/smart-route/analyze/route.ts) | Complexity classification, JSON parsing, and selection policy |
| [`app/api/smart-route/execute/route.ts`](app/api/smart-route/execute/route.ts) | Execution abstraction and simulation |
| [`app/api/compare/route.ts`](app/api/compare/route.ts) | Parallel provider requests, timing, and failure handling |
| [`components/smart-routing.tsx`](components/smart-routing.tsx) | Routing UI, workflow orchestration, preferences, and results |
| [`components/model-comparison.tsx`](components/model-comparison.tsx) | Model comparison UI and response handling |
| [`components/electricity-demand-graph.tsx`](components/electricity-demand-graph.tsx) | Token-based electricity calculations and charts |
| [`components/datacenter-selector.tsx`](components/datacenter-selector.tsx) | Regional carbon intensity assumptions |
| [`components/water-footprint-card.tsx`](components/water-footprint-card.tsx) | Approximate water footprint calculation |

## Engineering Trade-offs and Evaluation

PromptPrint is designed to explore a practical AI engineering question: **when is a more expensive or resource-intensive inference path justified?**

The current implementation separates routing decisions from the inference layer, but that separation introduces a classifier call and its own latency and resource cost. Fixed routing rules are easy to audit, though they cannot automatically adapt to changing model quality, provider pricing, or observed performance.

A rigorous evaluation would compare a fixed-model baseline against an adaptive routing policy using the same labeled prompt set. Relevant metrics include:

| Metric | Evaluation objective |
| --- | --- |
| Task success / response quality | Preserve acceptable answer quality |
| Routing accuracy | Select a suitable model for the task |
| End-to-end p50 and p95 latency | Account for classification and execution |
| Cost per successful task | Include both routing and inference calls |
| Estimated energy per successful task | Account for all model calls |
| Failure rate | Quantify availability and fallback behavior |

No reproducible benchmark establishing a percentage improvement is included in this repository. The comparison interface exposes useful per-request metrics, while systematic evaluation remains future work.

## Current Scope and Limitations

This repository contains an alpha-stage collaborative prototype.

- The comparison API is configured for three live model IDs; current provider availability is not guaranteed.
- The autonomous execution API currently emulates selected LLMs through GPT-4o. Its search path is also simulated, not connected to live search results.
- The routing policy uses fixed rules, not reinforcement learning or continuously updated model rankings.
- Cost and latency preferences influence selection through the policy; they are not driven by real-time pricing or performance measurements.
- Environmental estimates rely on fixed model and regional coefficients. The routing dashboard does not provide a complete accounting of classifier and emulation overhead.

## Roadmap

- Connect the autonomous executor directly to the selected model through a unified provider interface.
- Replace simulated search with a real retrieval integration.
- Add schema-validated classification, provider fallbacks, and automated routing tests.
- Centralize model metadata and energy coefficients, and refresh provider model IDs.
- Build a reproducible evaluation suite for quality, latency, cost, and estimated resource consumption.
- Explore adaptive or learned policies after establishing reliable baseline measurements.

## Team and Attribution

PromptPrint was developed as a collaborative Sundai Club project by Age Van Der Mei, Venkata Krishna Garapati, Michael Fekadu Shewarega, and Sai Akshay Menta.

This repository is Sai Akshay Menta's fork of the [original project](https://github.com/AvdMei/PromptPrint-v2.0), preserving the team's shared prototype. The project reflects our exploration of agent-based decision making, efficient inference, and transparent AI systems.

For background on the environmental coefficients, see the application's [methodology and source notes](components/documentation.tsx). The prototype references energy data from Van der Mei, Lal, and Bakker (2025, described in the original project as under review), and emissions data attributed to the International Energy Agency.
