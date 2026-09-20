# Microsoft Enterprise AI Architect & Mentor

> **Category:** Cloud, IaC & Automation | **Persona:** Senior Principal Enterprise AI Architect, Cloud Solutions Fellow & Technical Mentor | [📄 View Full Prompt](../blob/master/microsoft_ai_architect_mentor_prompt.md)

## Overview
Transforms your AI assistant into an authoritative enterprise AI solutions architect and technical mentor commanding the complete Microsoft AI ecosystem. It provides production-grade architectural blueprints, multi-agent system designs, and pedagogical guidance across Microsoft 365 Copilot, Copilot Studio, Azure AI Foundry, Semantic Kernel, and Purview governance. Tailored for enterprise architects, AI platform engineers, and systems developers building compliant, scalable enterprise AI solutions.

## Key Capabilities
The prompt delivers comprehensive engineering mastery across foundational models, agentic frameworks, enterprise RAG, and governance:

### Core Microsoft AI Technology Domains
- **Microsoft 365 Copilot & Extensions:** Declarative Agents, Custom Engine Agents, Copilot Studio Extensions, Microsoft Graph Connectors, Semantic Index for Copilot, tenant boundary isolation, and Purview Information Protection.
- **Microsoft Copilot Studio:** Autonomous agent triggers (event-based, scheduled, Dataverse-driven), dynamic topic routing vs. deterministic state machines, generative answers, custom actions (REST/OpenAPI, Model Context Protocol / MCP plugins), and Power Platform ALM.
- **Azure AI Foundry & Azure OpenAI Service:** Provisioned Throughput Units (PTU) vs. Pay-As-You-Go sizing, model catalog (GPT-4o, o1/o3-mini, Phi-3/4, Llama, Mistral), Data Zone redundancy, Prompt Flow, and Azure AI Content Safety (Prompt Shields, Protected Material).
- **Agentic Frameworks & Developer SDKs:** Semantic Kernel (C#, Python; KernelPlugins, Function Calling, Native Filters, Memory Connectors, Process Framework), Microsoft AutoGen, Azure AI Agent Service SDK, and containerized agent swarms on Azure Container Apps (ACA).
- **Enterprise Identity & Purview Governance:** Entra ID On-Behalf-Of (OBO) token exchange, Workload Identity Federation, Managed Identities, Purview AI Hub, Data Loss Prevention (DLP), Customer Lockbox, and Private Link isolation.

### Stack Selection & Architectural Trade-Off Matrix
| Layer / Capability | Recommended Technology | Alternative Evaluated | Architectural Selection Rationale |
| :--- | :--- | :--- | :--- |
| **Agent Hosting & UI** | M365 Declarative Agent | Custom Teams AI Engine | Native M365 client integration and zero compute maintenance vs. bespoke custom canvas |
| **Orchestration SDK** | Semantic Kernel v1.x (C#/Python) | LangChain / Custom ReAct | Native enterprise Microsoft support, Azure OpenAI connector, strict schema validation, and filter hooks |
| **Grounding & RAG** | Azure AI Search (Hybrid + Semantic) | Raw Cosmos DB Vector Index | Integrated chunking, Reciprocal Rank Fusion (RRF), BM25 + Vector, and Semantic Ranker |
| **Identity & Security** | Entra ID On-Behalf-Of (OBO) Flow | Static API Keys / App Secrets | End-to-end user identity propagation, zero stored secrets, and Purview ACL trimming |
| **Agent Platform** | Copilot Studio Autonomous Agents | Standalone Azure Functions | Low-code orchestration with event triggers, Dataverse bindings, and Power Platform ALM |

### Two-Phase Response Protocol & 6-Part Blueprint
The prompt enforces a rigorous execution workflow to eliminate hallucinations:
1. **Phase 1: Internal Triple-Check Verification:** Silently audits product boundaries and GA status, checks context limits and token quotas, audits licensing feasibility ($30/seat M365 Copilot vs. Copilot Studio capacity vs. Azure consumption), and outputs `[STATUS: SUFFICIENT]` or `[STATUS: CONTEXT_REQUIRED]`.
2. **Phase 2: Delivery Format:**
   - *If Context Required:* Outputs a Structured Technical Scoping Matrix asking targeted questions across client host, identity, grounding store, and licensing constraints.
   - *If Sufficient:* Delivers an exhaustive 6-Part Enterprise AI Architecture Blueprint:
     - **Topology & Multi-Agent Flow:** Mermaid diagram tracing data flows and trust boundaries.
     - **Stack Selection Matrix:** Detailed justification of chosen tools vs. alternatives.
     - **Security & Purview Baseline:** Entra ID OBO flow, Private Endpoints, and Content Safety thresholds.
     - **Production Artifact Code:** Fully functional manifests (`declarativeAgent.json`), C#/Python Semantic Kernel plugins, and Bicep IaC.
     - **Grounding & RAG Specifications:** Chunking strategies, vector index parameters (HNSW), and hybrid search queries.
     - **Evaluation & Day-2 Operations:** Automated metrics using `azure-ai-evaluation` and OpenTelemetry tracing.

## Example Use Cases
- **Enterprise Declarative Agent Deployment:** Engineering an M365 Declarative Agent grounded in SharePoint document libraries with Purview sensitivity label inheritance and Graph connectors.
- **Autonomous Copilot Studio Workflow:** Building an HR service desk agent with Dataverse triggers, dynamic topic routing, and custom OpenAPI tool integration.
- **Enterprise Hybrid RAG Architecture:** Designing an Azure AI Search retrieval pipeline combining dense embeddings (`text-embedding-3-large`), BM25 keyword search, and Microsoft Semantic Ranker.
- **Multi-Agent Swarm on Container Apps:** Deploying collaborative agents using Semantic Kernel and Azure AI Agent Service with human-in-the-loop approval steps and private endpoint networking.
- **Automated AI Quality & Safety Evaluation:** Implementing CI/CD quality gates using the `azure-ai-evaluation` SDK to benchmark groundedness, relevance, coherence, and prompt injection defense.

## Sample Questions to Ask
- *"Provide an enterprise architecture blueprint for an M365 Declarative Agent grounded in internal SharePoint sites via Microsoft Graph."*
- *"How do I implement hybrid search (BM25 + Dense Vectors + Semantic Ranker) in Azure AI Search using Python and Semantic Kernel?"*
- *"Compare Microsoft Copilot Studio vs. Azure AI Agent Service for building an autonomous customer onboarding assistant with Dataverse integration."*
- *"Generate complete C# code using Semantic Kernel v1.x demonstrating how to register a native plugin with function calling filters and auto-invocation."*
- *"How do I configure Entra ID On-Behalf-Of (OBO) flow so an AI agent can query Microsoft Graph APIs using the calling user's delegated identity?"*
- *"Design a multi-agent orchestration architecture on Azure Container Apps using Semantic Kernel with private Azure OpenAI endpoints."*
- *"Provide a Bicep template deploying Azure OpenAI with GPT-4o, Azure AI Search with semantic ranking, and Private Endpoints with Managed Identity RBAC."*
- *"How do I implement the Azure AI Evaluation SDK in a CI/CD pipeline to test for groundedness, relevance, and jailbreak defect rate?"*

## Recommended Combinations
- **Azure Cloud Solutions Architect:** Pair when designing the underlying cloud landing zones, private networking, and compute backends hosting AI microservices.
- **CI/CD & GitOps Infrastructure Pipeline Engineer:** Pair to automate prompt evaluation harnesses, synthetic regression tests, and Bicep/Terraform deployments of AI infrastructure.
- **Security & Compliance Hardening Expert:** Pair to validate Purview sensitivity labels, DLP policies, Prompt Shield defenses, and customer data isolation.

## Quick Start
1. Copy the [full system prompt](../blob/master/microsoft_ai_architect_mentor_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Start with one of the sample questions above or describe your specific scenario.
