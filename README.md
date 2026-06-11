# 📊 Supply Chain Governance & Performance Assistant (SCM Assistant)

This repository contains the Flowise Chatflow configuration (`scm_assistant.json`) for the **Supply Chain Governance & Performance Assistant**. The assistant acts as an AI-powered analyst that integrates PDF-based policy documentation with a live supplier database to analyze compliance, track supplier performance, and recommend operational actions.

## 🌐 Live Demo

You can try the hosted interactive version of the assistant here:
👉 **[SCM Assistant Live Chatbot Demo](https://cloud.flowiseai.com/chatbot/d79e964b-289c-4c58-a203-b6b4a98d85cb)**

---

## 🛠️ Chatflow Architecture

The Flowise chatflow is designed around a **Tool Agent** that uses Google Gemini and custom database/PDF query tools to answer questions dynamically.

```mermaid
graph TD
    Gemini[Google Gemini Model] -->|model| Agent[Tool Agent]
    Prompt[Chat Prompt Template] -->|chatPromptTemplate| Agent
    Memory[Buffer Memory] -->|memory| Agent
    Tool1[Custom Tool: query_supplier_db] -->|tools| Agent
    Tool2[Custom Tool: query_pageindex] -->|tools| Agent
```

### 1. **Core Components**
*   **Tool Agent (`toolAgent_0`)**: An `AgentExecutor` that orchestrates the execution flow. It uses function calling to select which tools to run and synthesizes the final response.
*   **Google Gemini (`chatGoogleGenerativeAI_0`)**: Powered by the `gemini-3.1-flash-lite-preview` model, configured with a temperature of `0.9` and streaming enabled.
*   **Buffer Memory (`bufferMemory_0`)**: Maintains chat history using the `chat_history` memory key to handle multi-turn conversations and preserve context.

### 2. **Custom Tools**
*   **Supplier Database Query (`query_supplier_db`)**: Runs read-only PostgreSQL queries against the BQBYTE supplier database (specifically the `supplier_performance` table). This provides the quantitative performance data of suppliers.
*   **Policy Index Query (`query_pageindex`)**: Queries the PDF document *Supply Chain Governance Policy v3.2* to retrieve governing thresholds, SLA tiers, guidelines, and compliance clauses.

---

## 💡 Agent Execution Workflow

The agent follows a strict multi-step workflow when answering questions to ensure compliance policies match real-time supplier metrics:

1.  **Retrieve Governing Policy (Query Once)**:
    First, the agent queries `query_pageindex` to retrieve the rules, thresholds, and policy requirements (e.g., Section 9 response tiers or watch list criteria).
2.  **Retrieve Database Metrics**:
    Second, the agent queries the `supplier_performance` database to fetch supplier list and quantitative metrics.
3.  **Synthesize Results**:
    It combines the rules retrieved from policy with the metrics from the database to identify breaches, watch-list additions, or compliance issues.
4.  **No Truncation**:
    The agent is instructed to fully enumerate all records matching a query. It will not truncate lists or tables with placeholders like "...and X others".

---

## ✨ Advantages of Vectorless RAG Architecture

> [!NOTE]
> This project intentionally departs from traditional vector-embedding RAG approaches. These design decisions are based on experience gained while working with RAG technology. I will be publishing a paper on RAG at [rag4reports.github.io](https://rag4reports.github.io/).

This chatbot leverages a **Vectorless RAG** approach. Instead of converting PDF guidelines and database tables into vector embeddings and storing them in a vector database, it connects directly to structured tools. This design delivers several key improvements over traditional vector RAG:

### 1. 100% Deterministic Rule Matching (No Semantic Hallucinations)
* **Traditional Vector RAG**: Uses semantic similarity. If a user asks about *"Tier-1 response times,"* vector search looks for semantically close text. It may return chunks about *"Tier-2 response times"* or general *"response times"* because they share highly similar vocabulary. 
* **Vectorless RAG**: Retrieves the text using exact page/clause indexes (via `query_pageindex`). This guarantees the LLM receives the precise rules and numerical thresholds (e.g., *24 hours* vs. *48 hours*) without confusing different tiers or clauses.

### 2. Context Integrity (No Arbitrary Chunk Splitting)
* **Traditional Vector RAG**: Requires cutting the PDF into static chunks (e.g., 500–1000 characters). This often slices a single policy rule in half, separates a list of exceptions from its parent rule, or strips out the main section header, leaving the LLM with incomplete context.
* **Vectorless RAG**: Preserves the document's structure by retrieving whole sections, clauses, or entire pages. The LLM receives the full hierarchical structure of the policy, including any definitions, nested tables, or footnotes.

### 3. Precise SQL Querying vs. Vector DB Table Search
* **Traditional Vector RAG**: Often embeds tabular data rows as text chunks, making mathematical aggregation (e.g., calculating average defect rates or counting unique suppliers) impossible.
* **Vectorless RAG**: Runs read-only PostgreSQL queries directly via `query_supplier_db`. This allows the model to compute counts, averages, and unique list selections using strict SQL logic, ensuring 100% data integrity and no truncation of results.

### 4. Efficient Token and Memory Utilization
* **Traditional Vector RAG**: The model has to issue tool calls to search the vector database continuously during follow-up questions, leading to fragmented context in the prompt.
* **Vectorless RAG**: By retrieving the exact rules once and caching them in the conversation memory (`bufferMemory_0`), the agent maintains a single, persistent copy of the policy rules for all subsequent reasoning, avoiding duplicate tool invocations and reducing latency. 

---

## 📋 Standard Response Formatting

All reports generated by the agent follow a unified structure:

```markdown
# 📊 Supply Chain Governance Report: [Descriptive Title]

## 1. Executive Summary
- **Key Finding:** [1-2 sentences summarizing the main conclusion]
- **Primary Metrics:** [Total count of matching suppliers, spend, or average defect rates]
- **Governing Policy:** [Section number and title of the relevant governance policy]

## 2. Detailed Findings & Metrics
[Present all matching records in a clean, fully-populated Markdown table. Do NOT trim or subset.]
| # | Supplier Name | Region | [Metric 1] | [Metric 2] | [Policy Response/Status] |
|---|---|---|---|---|---|
| 1 | ... | ... | ... | ... | ... |

## 3. Governance Policy Alignment
- **Policy Source:** `SupplyChain_Governance_Policy_v3.2.pdf` - [Section #, e.g., Section 9]
- **Compliance Criteria:** [Specific rules or thresholds dictated by the policy document]
- **Status Assessment:** [Detail whether results meet, exceed, or breach the policy limits]

## 4. Operational Next Steps & Action Items
- [Next Step 1]: [Action item based on policy compliance, e.g., safety stock adjustments]
- [Next Step 2]: [Operational escalation, e.g., "Escalate to Chief Procurement Officer (CPO)"]
- [Next Step 3]: [Audit or remediation requirement]

---
*Data Source: BQBYTE Supplier Database & Supply Chain Governance Policy v3.2*
```

---

## 🚀 How to Import & Use

### Prerequisites
*   A running instance of [Flowise](https://flowiseai.com/) (v2.0.0 or higher recommended).
*   A Google AI Studio API Key (or Gemini credentials).
*   A PostgreSQL Database (BQBYTE Supplier DB) containing a table named `supplier_performance`.
*   A PDF copy of `Supply Chain Governance Policy v3.2`.

### Step-by-Step Setup
1.  **Download the Config**: Grab the [scm_assistant.json](file:///c:/Users/swaya/Downloads/scm-assistant-bot/scm_assistant.json) file.
2.  **Import to Flowise**:
    *   Open your Flowise dashboard.
    *   Click **Chatflows** -> **Load Chatflow** (or **Import Diagram**).
    *   Select `scm_assistant.json`.
3.  **Configure Credentials**:
    *   Locate the **Google Gemini** node.
    *   Click **Connect Credential** and enter your Google API key / credentials.
4.  **Assign Custom Tools**:
    *   Make sure you have created two custom tools in your Flowise workspace: one for querying your database (`query_supplier_db`) and one for querying the policy document index (`query_pageindex`).
    *   Map them in the `Tools` input on the `Tool Agent` node.
5.  **Save and Chat**: Save the flow and click the **Chat** icon to begin testing the bot.

---

## 📸 Interface Screenshots

Below are screenshots demonstrating the Flowise canvas layout, custom tool configurations, and live chatbot execution:

| Flowise Canvas Setup | Database & Tool Nodes |
|---|---|
| ![Canvas Setup](assets/Screenshot%202026-06-12%20013155.png) | ![Tool Nodes](assets/Screenshot%202026-06-12%20013212.png) |

| Memory Configuration | Prompt Templates |
|---|---|
| ![Memory Config](assets/Screenshot%202026-06-12%20013222.png) | ![Prompt Template](assets/Screenshot%202026-06-12%20013230.png) |

| Custom Tools Inputs | Google Gemini Node |
|---|---|
| ![Custom Tools](assets/Screenshot%202026-06-12%20013239.png) | ![Gemini Node](assets/Screenshot%202026-06-12%20013246.png) |

| Database Queries in Action | Policy Index Searching | Live Chatbot Execution |
|---|---|---|
| ![SQL Action](assets/Screenshot%202026-06-12%20013311.png) | ![PDF Search](assets/Screenshot%202026-06-12%20013323.png) | ![Chatbot Execution](assets/Screenshot%202026-06-12%20013350.png) |

