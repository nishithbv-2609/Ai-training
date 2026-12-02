# Shopping FAQ Assistant using RAG

## Project Overview

A customer support FAQ assistant built using Retrieval-Augmented Generation (RAG). The application retrieves relevant information from a predefined FAQ dataset and generates context-based responses using a Large Language Model.

## Features

- Dataset containing 15 shopping-related FAQs
- Automatic embedding generation
- Vector database storage using ChromaDB
- Semantic similarity search
- Top-K retrieval
- LLM integration using Groq
- Context-based response generation
- Handling unrelated and unavailable information
- Interactive question-answering interface

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Development Environment | Jupyter Notebook |
| Vector Database | ChromaDB |
| Embedding Model | all-MiniLM-L6-v2 |
| LLM Provider | Groq |
| Language Model | GPT-OSS-20B |
| Retrieval Technique | Top-K Retrieval |
| Environment Management | python-dotenv |

## Application Workflow

```text
User Question
      |
Embedding Generation
      |
ChromaDB Vector Search
      |
Top 3 Relevant FAQs
      |
Retrieved Context + Prompt
      |
LLM (Groq - GPT-OSS-20B)
      |
Generated Response
```

## Installation and Setup

### 1. Create a virtual environment

```bash
python3 -m venv .venv
```

### 2. Activate the virtual environment

Linux/macOS:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the API key

Create a `.env` file in the project root directory.

```env
GROQ_API_KEY=your_api_key
```

### 5. Run the application

Open `day-01/assignment.ipynb`, select the virtual environment as the notebook kernel, and execute the cells sequentially.

## Sample Responses

**Customer:** When will my order arrive?

**Assistant:** Standard delivery takes 3 to 5 business days.

**Customer:** Can I pay using UPI?

**Assistant:** Yes, you can pay using UPI.

**Customer:** How do I cook pasta?

**Assistant:** I'm sorry, I don't have enough information to answer that question.

## Testing Results

| Test Category | Total | Passed |
|---|---:|---:|
| Available Information | 10 | 10 |
| Unavailable Information | 5 | 5 |
| Total | 15 | 15 |

The application achieved 100% accuracy across the 15 manually evaluated test cases.

## Limitations

- Responses are limited to the predefined FAQ dataset.
- Retrieval accuracy depends on semantic similarity.
- LLM-generated responses may occasionally omit policy details.
- An internet connection and Groq API key are required.

## Conclusion

This project demonstrates the fundamentals of Retrieval-Augmented Generation, including vector databases, embeddings, semantic retrieval, prompt engineering and context-based response generation.

