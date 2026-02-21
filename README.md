# Dynamic RAG Assistant

![Frontend Screenshot](ragss.png)
*Caption: The RAG Assistant interface analyzing a technical document.*

![Rag Agent Demo](rag.gif)

## Overview
The Dynamic RAG (Retrieval-Augmented Generation) Assistant is a session-based, intelligent document analysis tool. It allows users to upload custom documents (PDFs, text files, code scripts) and interact with an AI model to extract information, summarize content, or debug code. 

Unlike standard static RAG pipelines, this system utilizes session isolation. Documents uploaded are tied to a unique session ID, ensuring the AI agent only retrieves context relevant to the current conversation. A dedicated memory wipe function allows users to instantly clear their temporary vector data to maintain database hygiene and privacy.

## Key Features
* **Session-Isolated Context**: Uploaded documents are tagged with unique session IDs, preventing cross-contamination of context between different chats or users.
* **Real-Time Memory Management**: Includes a functional "Clear Memory" endpoint that executes direct vector deletion in Pinecone based on metadata filters.
* **Technical Output Rendering**: The frontend natively parses Markdown, highlights syntax for multiple programming languages (via Prism.js), and renders complex mathematical equations (via KaTeX).
* **Smart Text Chunking**: The backend utilizes overlapping chunk logic (1500 characters with a 200-character overlap) to preserve context continuity, particularly useful for code blocks and long paragraphs.
* **Auto-Expanding UI**: A responsive, dark-mode frontend featuring an auto-resizing text area, shift-to-enter newline support, and typing indicators.

## Tech Stack
**Frontend**
* HTML5, CSS3, Vanilla JavaScript
* Prism.js (Syntax Highlighting)
* KaTeX (Math Rendering)
* Marked.js (Markdown Parsing)

**Backend & Infrastructure**
* [n8n](https://n8n.io/) (Workflow Automation & Logic Routing)
* [Pinecone](https://www.pinecone.io/) (Serverless Vector Database)
* [Cohere](https://cohere.com/) (Embedding Model: `embed-english-v3.0`)
* [Groq](https://groq.com/) (LLM Inference: `llama-3.3-70b-versatile`)

## Setup & Installation

### Prerequisites
1. A running instance of n8n (local or cloud).
2. API Keys for Pinecone, Cohere, and Groq.
3. A configured Pinecone Index (Dimension: 1024 for Cohere v3 embeddings).

### Backend Setup (n8n)
1. Open your n8n workspace.
2. Select **Import from File** and upload the `workflow.json` provided in this repository.
3. Once imported, authenticate the following nodes with your respective API credentials:
   * **Embeddings Cohere** (both Insert and Tool nodes)
   * **Pinecone Insert** and **Pinecone Tool**
   * **Groq Chat Model**
   * **HTTP Request** (Add your Pinecone API Key in the Header section for the delete function).
4. Save and toggle the workflow to **Active**.

### Frontend Setup
1. Open the `index.html` file in any code editor.
2. Locate the `WEBHOOK_URL` constant at the top of the `<script>` section.
3. Update the URL to point to your active n8n webhook URL. 
   *(Note: If running n8n locally, leave it as `http://localhost:5678/webhook/chat`. If using n8n cloud, replace this with your production webhook endpoint).*
4. Save the file and open `index.html` in any modern web browser.

## Usage
1. **Upload Context**: Click "Attach Context" to upload a supported document (PDF, TXT, DOCX, PY, JS).
2. **Interact**: Type your query into the text area and press Enter. The system will vectorize your document, store it in Pinecone, and generate an informed response.
3. **Clear Session**: When finished, click "Clear Memory" to purge the uploaded document vectors from the database.

