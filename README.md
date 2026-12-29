# VectorAtlas AI — Document Indexing and RAG Knowledge Assistant

**Intelligent document retrieval and knowledge-base-assisted conversational automation**

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20Database-DC244C)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1--mini-10A37F)
![RAG](https://img.shields.io/badge/RAG-Semantic%20Retrieval-2563EB)
![PDF](https://img.shields.io/badge/PDF-Document%20Ingestion-64748B)

**Project maintainer:** Fatima Ali  
**University:** Middlesex University Dubai  
**Degree:** BSc Artificial Intelligence and Data Science

## Overview

VectorAtlas AI is a workflow-based retrieval-augmented generation (RAG) system that connects document ingestion with knowledge-base-assisted conversational AI. It processes uploaded PDF documents, divides their text into smaller chunks, generates embeddings and stores the resulting vectors in Qdrant. A separate chat-triggered path retrieves relevant material from the same collection and uses a language model to formulate responses.

The supplied demonstration configures a hotel concierge assistant. Its prompt instructs the agent to consult the knowledge base for hotel services, amenities, dining, policies, bookings and nearby attractions, rather than inventing unsupported information. The same architecture can be adapted to other document-driven domains by changing the source material, retrieval description and agent prompt.

## Project objectives

- Automate the preparation and indexing of unstructured PDF documents.
- Store semantic representations of document chunks in a searchable vector database.
- Connect natural-language questions with relevant indexed material.
- Configure an AI agent to use retrieval when answering domain-specific questions.
- Demonstrate a configurable, low-code architecture for document-based assistants.

## Key features

| Feature | Implementation |
|---|---|
| Document ingestion | n8n file-upload form with a binary PDF data loader |
| Text preparation | Recursive Character Text Splitter connected to the loader |
| Vector embeddings | OpenAI embedding nodes on the ingestion and retrieval paths |
| Knowledge storage | Qdrant collection named `qdrant_database` |
| Semantic retrieval | Qdrant vector store configured as an agent tool with topK set to 3 |
| Conversational interface | n8n Chat Trigger connected to an AI Agent |
| Language model | OpenAI GPT-4.1-mini |
| Domain grounding | System prompt directing the assistant to consult the hotel knowledge base |
| Workflow portability | Importable JSON export, with instance-specific credential references removed |

## System architecture

The workflow contains two logical paths that share one vector collection.

```mermaid
flowchart LR
    subgraph Indexing["Document indexing"]
        A["PDF upload form"] --> B["Qdrant insert node"]
        C["Binary PDF loader"] --> B
        D["Recursive text splitter"] --> C
        E["OpenAI embeddings"] --> B
    end
    B --> Q[("Qdrant: qdrant_database")]
    subgraph Chat["Conversational retrieval"]
        F["Chat trigger"] --> G["AI Agent"]
        H["GPT-4.1-mini"] --> G
        I["Qdrant retrieval tool: top 3"] --> G
        J["OpenAI embeddings"] --> I
        G --> K["Assistant response"]
    end
    Q <--> I
```

The diagram represents the application's logical data and tool connections. In n8n, the data loader, splitter, embedding models, retrieval tool and chat model are connected through the corresponding AI resource ports.

### 1. Document indexing

1. The upload form accepts a file submitted to the indexing workflow.
2. The Default Data Loader reads binary PDF content.
3. The Recursive Character Text Splitter prepares smaller text segments.
4. OpenAI embeddings represent those segments as vectors.
5. The insert-mode Qdrant node stores document chunks and their vector representations.

### 2. Conversational retrieval

1. The Chat Trigger receives a natural-language question.
2. The AI Agent reads the incoming `chatInput` value.
3. Its system prompt tells it to consult the Qdrant retrieval tool for hotel-related questions.
4. The retrieval configuration requests the three most relevant results.
5. GPT-4.1-mini generates a response using the agent's prompt and available retrieved information.

```mermaid
sequenceDiagram
    actor U as User
    participant T as n8n Chat Trigger
    participant A as AI Agent
    participant V as Qdrant retrieval tool
    participant E as OpenAI embeddings
    participant M as Chat model
    U->>T: Ask a knowledge-base question
    T->>A: chatInput
    A->>V: Request relevant documents
    V->>E: Embed search query
    E-->>V: Query vector
    V-->>A: Up to three relevant results
    A->>M: Generate grounded response
    M-->>A: Response text
    A-->>U: Answer
```

This is the intended retrieval path for domain-specific questions; actual tool use is determined by the model and workflow execution.

## Technology stack

| Technology | Role |
|---|---|
| n8n | Orchestrates triggers, document processing, AI nodes and tools |
| Qdrant | Vector persistence and semantic similarity search |
| OpenAI embeddings | Converts indexed text and search queries into vector representations |
| GPT-4.1-mini | Generates conversational responses |
| Recursive Character Text Splitter | Splits documents into chunks before vectorization |
| PDF Default Data Loader | Extracts document text from binary file input |
| RAG | Combines external knowledge retrieval with language-model generation |

## Workflow reference

| n8n node | Responsibility |
|---|---|
| On form submission | Receives an uploaded PDF |
| Qdrant Vector Store | Inserts documents into the target collection |
| Default Data Loader | Extracts PDF text from binary data |
| Recursive Character Text Splitter | Prepares text chunks |
| Embeddings OpenAI | Produces ingestion embeddings |
| When chat message received | Receives chat questions |
| AI Agent | Orchestrates the conversational retrieval process |
| OpenAI Chat Model | Provides the GPT-4.1-mini language model |
| Qdrant Vector Store1 | Retrieves knowledge as an AI tool |
| Embeddings OpenAI1 | Embeds the query for retrieval |

The JSON includes ten functional nodes and two visual sticky-note nodes.

## Repository structure

```text
.
├── screenshots/
│   ├── n8n-chat-hotel-concierge-demo.png
│   ├── n8n-ingestion-form-and-workflow.png
│   ├── n8n-rag-workflow-editor-and-executions.png
│   └── qdrant-cloud-collections-dashboard.png
├── .gitignore
├── NOTICE.txt
├── README.md
└── VectorAtlas-AI-workflow.json
```

The JSON contains both workflow paths. No standalone frontend, backend application, hotel knowledge-base corpus or vector database export is included.

## Screenshots

### 1. Knowledge-base-assisted chat

The supplied chat demonstration illustrates a hotel concierge conversation and a returned response. The browser chrome has been cropped to avoid displaying its original endpoint.

![Hotel concierge chat demonstration](screenshots/n8n-chat-hotel-concierge-demo.png)

### 2. Document ingestion

The workflow editor and upload form demonstrate the indexing path. The captured form contains its earlier CSV label; the supplied loader was already configured for PDFs, so the packaged form label has been corrected to match the loader.

![Document ingestion form and workflow](screenshots/n8n-ingestion-form-and-workflow.png)

### 3. Retrieval and conversational workflow

The n8n canvas shows the knowledge-base ingestion and conversational retrieval paths, together with the supplied execution view.

![RAG workflow editor and execution history](screenshots/n8n-rag-workflow-editor-and-executions.png)

### 4. Qdrant vector collection

The example cloud dashboard shows a collection with approximately 27 points, 1,536-dimensional vectors and cosine similarity. These are properties of the captured example and are not guaranteed deployment defaults.

![Qdrant collections dashboard](screenshots/qdrant-cloud-collections-dashboard.png)

## Getting started

### Prerequisites

- An n8n instance with the AI and Qdrant nodes supported by the workflow.
- A Qdrant instance and a collection compatible with the embedding model.
- Authorized OpenAI API access.
- A text-based PDF containing information you are permitted to index.

### Import and configure

1. Open n8n and import `VectorAtlas-AI-workflow.json`.
2. Create your own Qdrant and OpenAI credentials inside n8n.
3. Assign Qdrant credentials to both Qdrant nodes.
4. Assign OpenAI credentials to both embedding nodes and the chat model.
5. Select your target Qdrant collection in both vector store nodes. The export references `qdrant_database`.
6. Explicitly select the same embedding model and compatible dimensions in both embedding nodes. Configure the collection to match those dimensions and the desired similarity metric.
7. Confirm the text splitter settings. The export relies on node defaults rather than specifying chunk size and overlap.
8. Run the form-triggered indexing path in a private test environment and upload a text-based PDF.
9. Verify that the collection receives the expected points.
10. Test the chat path with questions whose answers appear in your PDF, as well as questions it does not answer.

The exported workflow is inactive. Review access controls, credential configuration and data handling before activating it or exposing either trigger.

### Example test

Create a small synthetic PDF containing these statements:

- Example Hotel check-in begins at 3 PM.
- Breakfast is served from 7 AM to 10 AM.
- The fitness centre is open from 6 AM to 9 PM.

Upload it through the indexing path and ask the chat assistant:

| Question | Expected behaviour |
|---|---|
| What time can I check in? | Retrieve material supporting the 3 PM check-in time |
| When is breakfast served? | Retrieve the breakfast hours stated in the document |
| Is parking free? | Indicate that the available knowledge does not contain that information |

These are proposed tests, not results of a live evaluation.

## Configuration reference

| Setting | Value in export |
|---|---|
| Document type | PDF via binary data loader |
| Qdrant insertion mode | Insert |
| Qdrant search mode | Retrieve as tool |
| Collection reference | `qdrant_database` |
| Retrieval topK | 3 |
| Chat model | `gpt-4.1-mini` |
| Embedding model and dimensions | Not explicitly pinned; configure both nodes consistently |
| Splitter | Recursive character splitter, default options |
| Agent context | Hotel concierge |
| Workflow activation | Inactive |

## Practical applications

- Customer support knowledge assistants.
- Hospitality information and service enquiries.
- Internal documentation and process lookup.
- Product information and FAQ retrieval.
- Knowledge-base search for business operations.

These are potential adaptations rather than fully implemented domain-specific products.

## Implementation considerations

- The workflow demonstrates retrieval-augmented generation; it does not provide a measured accuracy or hallucination-reduction guarantee.
- The system prompt encourages retrieval and grounded responses, but model behaviour must be evaluated.
- The agent does not implement explicit source citations, conversation memory or a separate verification stage.
- The workflow does not bundle the documents used in the example screenshots.
- Scanned PDF documents may require OCR before ingestion.
- Authentication, access controls, upload validation, tenant isolation and production monitoring require further configuration or development.
- Use privately controlled data and credentials. Do not publish API keys, live trigger endpoints or confidential documents.
- Credential references and instance-specific identifiers have been removed or regenerated for portability. The original source reference is retained in `NOTICE.txt`.
- JSON structure and repository links have been checked locally; live n8n, Qdrant and OpenAI execution has not been tested.

## Future enhancements

- Metadata filtering and source citations.
- Document deduplication and update handling.
- Evaluation datasets for retrieval quality and answer grounding.
- Embedding and retrieval parameter tuning.
- Secure authenticated upload and chat access.
- Support for additional document formats and OCR.
- Monitoring for retrieval latency, token use and processing failures.
