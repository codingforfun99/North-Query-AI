<div align="center">

# NorthQuery AI

**Natural-language business intelligence using a schema-aware AI agent, SQL and visual analytics**

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1--mini-10A37F?logo=openai&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20Search-DC244C)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Data%20Queries-4169E1?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-UI%20Preview-61DAFB?logo=react&logoColor=black)

</div>

**Project maintainer:** Fatima Ali  
**University:** Middlesex University Dubai  
**Degree:** BSc Artificial Intelligence and Data Science

## Overview

NorthQuery AI is a workflow-driven business intelligence prototype that lets users ask questions in natural language and receive data-backed responses about the Northwind sample business dataset. It combines AI-assisted SQL generation, schema retrieval through vector search, PostgreSQL query execution and metadata for presenting results as tables or charts.

The n8n workflow coordinates the AI agent and its database tools. A separate React demonstration interface, shown in the supplied screenshots, illustrates how a chat-style client can display query results and visualizations.

**Repository scope:** This archive includes the complete exported n8n workflow and six original screenshots. React frontend source code, the Northwind database dump, the schema PDF and deployed services are not included. The supplied workflow is preserved without changes.

## Features

| Feature | Description |
| --- | --- |
| Natural-language questions | Accepts a user question through an HTTP POST webhook. |
| Schema ingestion | Loads PDF documentation, splits the text and embeds schema information into Qdrant. |
| Retrieval-augmented generation | Provides the agent with retrieved schema context before it generates SQL. |
| SQL execution | Uses a PostgreSQL tool within the agent and a downstream SQL execution node. |
| Structured responses | Returns query rows alongside the agent's original response text. |
| Visualization selection | The agent is prompted to choose a table, bar chart, line chart or pie chart based on the question. |
| Business analysis | Supports illustrative customer filtering, employee performance comparisons and order trends when matching data is available. |
| Workflow portability | Includes an importable n8n JSON definition with node configuration and connections. |

## System architecture

```mermaid
flowchart LR
    subgraph ING["Schema ingestion"]
        PDF["Schema PDF"] --> FORM["n8n form"]
        FORM --> LOAD["PDF loader and text splitter"]
        LOAD --> EMB["OpenAI embeddings"]
        EMB --> Q[("Qdrant northwind_schema")]
    end
    subgraph QUERY["Business query workflow"]
        UI["Client / React demo"] -->|POST message| W["n8n webhook"]
        W --> A["AI agent"]
        A <-->|Schema retrieval| Q
        A <-->|SQL tool| DB[("PostgreSQL / Northwind")]
        A --> PARSE["Code: extract SQL"]
        PARSE --> SQL["Execute SQL query"]
        SQL --> DB
        SQL --> R["Respond to Webhook"]
        R -->|rows + fullOutput| UI
    end
    MODEL["GPT-4.1-mini"] --> A
```

### Data flow

The workflow comprises two connected paths: preparation of a schema knowledge base and live business-question processing. The AI agent's instructions require schema retrieval before querying the database; this is prompt-level guidance rather than an enforced execution policy.

## Workflow structure

The exported JSON contains 16 nodes: 14 functional nodes and two sticky-note annotations.

### A. Schema ingestion

| Node | Function |
| --- | --- |
| On form submission | Receives a PDF uploaded through an n8n form. |
| Default Data Loader | Reads the binary PDF input. |
| Recursive Character Text Splitter | Splits document content into chunks. |
| Embeddings OpenAI | Converts chunks into embeddings. |
| Qdrant Vector Store | Inserts vectors into `northwind_schema`. |

The source does not bundle the PDF itself. Provide documentation matching your authorized database's actual table and column layout. The collection configuration must be compatible with the chosen embeddings service.

### B. Question processing

| Node | Function |
| --- | --- |
| Webhook | Accepts HTTP POST requests and delegates the reply to the response node. |
| AI Agent | Plans an answer and coordinates schema retrieval, SQL execution and visualization metadata. |
| OpenAI Chat Model | Uses the existing `gpt-4.1-mini` model configuration. |
| Qdrant Vector Store1 | Retrieves schema context as an agent tool using the `northwind_schema` collection; `topK` is 3. |
| Embeddings OpenAI1 | Embeds the retrieval query. |
| Postgres Tool | Executes the SQL proposed by the AI agent. |
| Code Block1 | Extracts SQL from the designated structured response block, retaining the complete text. |
| Execute a SQL query | Executes the extracted SQL against PostgreSQL. |
| Respond to Webhook | Formats the result rows and original agent output in a JSON response. |

## AI agent and visualization logic

The original prompt guides the agent through five stages:

1. **Schema discovery:** retrieve matching table and column information from Qdrant.
2. **Query planning:** choose filtering, aggregation, joins, comparison or ordering as appropriate for the question.
3. **SQL execution:** use the PostgreSQL tool to obtain the results.
4. **Visualization selection:** choose the presentation type that suits the requested answer.
5. **Response formatting:** output a concise summary followed by structured metadata.

| Question type | Intended visualization |
| --- | --- |
| Specific records or customer lists | Table |
| Performance rankings or category comparisons | Bar chart |
| Monthly sales or order trends | Line chart |
| Proportion or distribution | Pie chart |
| Single-value or summary response | Table |

The visualization type is a model-generated suggestion. The actual rendering component belongs to the separate frontend, which is demonstrated in screenshots but is not bundled in this repository.

### Agent output convention

The agent is instructed to return a short plain-text summary and a delimited metadata block:

```text
[Short business summary]
---DATA---
{"sql":"SELECT ...","visualType":"table","xKey":null,"yKey":null}
---END---
```

For a chart, `xKey` refers to the returned label field and `yKey` refers to the numeric field. The prompt asks for exact lowercase result-column names. Permitted `visualType` values in the prompt are `table`, `bar`, `line` and `pie`.

The Code node locates the data block, parses the JSON, extracts `sql` and passes the full original output forward. If the block is missing or malformed, the existing code defaults to `SELECT 1`. This fallback is a placeholder result and must not be interpreted as a successful analytical answer.

## Project preview

The six screenshots below are the original interface and configuration captures included in the archive. They have not been edited or recreated. They demonstrate the previous workflow and UI state, not newly executed tests.

### 1. n8n workflow

The canvas shows schema-document ingestion and the webhook-driven agent, including its connected model, vector-search and PostgreSQL tools.

![n8n schema ingestion and agent query workflow](screenshots/n8n-workflow-schema-ingestion-and-ai-agent-query-engine.png)

### 2. Qdrant vector collection

This view shows the Northwind schema vector collection configured for retrieval.

![Qdrant Northwind schema collection dashboard](screenshots/qdrant-dashboard-northwind-schema-vector-collection.png)

### 3. PostgreSQL database interface

The supplied Supabase Table Editor capture displays the Northwind data environment, including the monthly-sales data view.

![Supabase Northwind monthly sales data](screenshots/supabase-table-editor-northwind-monthly-sales.png)

### 4. Natural-language customer filtering

A React chat interface demonstrates a question about customers in Germany, with results rendered as a data table.

![React natural language customer query with table results](screenshots/react-ui-natural-language-query-customers-germany-table.png)

### 5. Employee performance comparison

A second capture illustrates employee revenue comparisons with a bar chart and accompanying results table.

![Employee performance bar chart and results table](screenshots/react-ui-employee-performance-bar-chart-with-results-table.png)

### 6. Monthly order analysis

The third client-side demonstration presents monthly order counts through a line chart.

![Monthly order counts line chart](screenshots/react-ui-monthly-order-counts-line-chart-visualization.png)

## Technology stack

| Layer | Technologies |
| --- | --- |
| Workflow orchestration | n8n, Form Trigger, Webhook, Code and Respond to Webhook nodes |
| AI orchestration | n8n LangChain AI Agent |
| Language model | OpenAI GPT-4.1-mini, as configured in the workflow |
| Embedding service | OpenAI Embeddings |
| Schema retrieval | Qdrant vector database, collection `northwind_schema` |
| Relational data | PostgreSQL, demonstrated using Supabase |
| Business dataset | Northwind-style sample data |
| Demonstrated client | React chat interface and chart/table visualizations |

## Repository layout

```text
NorthQuery-AI/
├── .gitignore
├── README.md
├── NorthQuery-AI-workflow.json
└── screenshots/
    ├── n8n-workflow-schema-ingestion-and-ai-agent-query-engine.png
    ├── qdrant-dashboard-northwind-schema-vector-collection.png
    ├── supabase-table-editor-northwind-monthly-sales.png
    ├── react-ui-natural-language-query-customers-germany-table.png
    ├── react-ui-employee-performance-bar-chart-with-results-table.png
    └── react-ui-monthly-order-counts-line-chart-visualization.png
```

The exported workflow filename and repository presentation have been updated. Internal workflow identifiers, node logic, prompts and connections retain their original values.

## Getting started

### Prerequisites

- An n8n instance compatible with the node types and versions in the exported workflow.
- An OpenAI API account for the chat and embeddings nodes.
- A Qdrant instance with an appropriate vector collection.
- A PostgreSQL database populated with the intended Northwind sample schema and data.
- A schema-document PDF that accurately describes that database.

The supplied workflow is an export, not a self-contained application. These external resources must be configured separately.

### 1. Import the workflow

Download the repository and import `NorthQuery-AI-workflow.json` into your n8n workspace. Review all node settings and connections before running it.

The original export contains existing credential reference names and instance identifiers, not working credentials for your own environment. Although the export's active metadata is set to true, leave the imported workflow inactive until you have configured and reviewed it.

### 2. Connect the services

| Service | Configuration |
| --- | --- |
| OpenAI | Assign credentials to the two Embeddings nodes and Chat Model node. |
| Qdrant | Assign credentials to both vector-store nodes and configure the `northwind_schema` collection. |
| PostgreSQL | Assign your own read-only database credentials to both Postgres nodes. |

Use a dedicated, isolated demo database and a least-privilege database role. Do not connect a model-generated SQL workflow to a production or sensitive database.

### 3. Ingest schema documentation

Open the Form trigger's test interface and supply the PDF describing your database. The ingestion path loads the file, splits its content, embeds it and stores the vectors in the configured Qdrant collection.

Confirm the collection contains appropriate schema documentation before testing questions. The embedding model is not explicitly selected in the supplied Embeddings node parameters; confirm that the selected node configuration matches the collection.

### 4. Test a business query

After reviewing the workflow and configuring a safe test environment, use the webhook's test URL with a JSON request. Replace the placeholder URL with the n8n-generated test endpoint for your own instance.

```bash
curl -X POST 'YOUR_N8N_TEST_WEBHOOK_URL' \
  -H 'Content-Type: application/json' \
  -d '{"message":"Show the monthly order counts."}'
```

The Webhook node reads `body.message` and supplies it to the AI Agent.

### 5. Connect a client

Configure a separately developed client to send a POST request containing a `message` property. A React-style interface can consume the returned rows and parse the visualization metadata from `fullOutput`.

The archive does not contain a client package manifest or executable frontend code, so there is no React installation or npm start command provided here.

## API contract

### Request

**Method:** POST  
**Content-Type:** application/json  
**URL:** webhook endpoint generated by the configured n8n instance

```json
{
  "message": "List customers from Germany."
}
```

### Response

The Respond to Webhook node serializes an object with the following fields:

| Field | Meaning |
| --- | --- |
| `rows` | Array of result objects from the downstream Execute a SQL query node. |
| `fullOutput` | Original model-generated response text, including the summary and metadata block when present. |

The actual row fields depend on the database and SQL query. The agent may return incomplete or inconsistent metadata; a client should validate it before displaying a chart. The response does not provide a separate top-level visualization metadata object.

## Prototype boundaries

- The workflow executes model-generated SQL twice in the normal path: once through the agent tool and again through the downstream execution node.
- The current export does not implement an explicit SQL allowlist, a read-only enforcement layer or webhook authentication. Prompt instructions alone do not prevent destructive or unauthorized queries. Use restricted database permissions and appropriate access controls before any deployment.
- The supplied schema, data and third-party credentials must be configured by the maintainer. Model availability, collection compatibility and database schema may differ across environments.
- The prompt and downstream parsing fallback have been preserved exactly; invalid metadata does not necessarily produce a clearly differentiated error response.
- The frontend captures demonstrate tables and charts, but the client application source is not included.
- Review screenshots for any instance-specific project names, account or data details before publishing them.
- JSON integrity, the embedded Code node's JavaScript syntax, and screenshot references have been checked. No live API, database, or n8n execution has been performed.

## Project maintainer

**Fatima Ali**  
BSc Artificial Intelligence and Data Science  
Middlesex University Dubai
