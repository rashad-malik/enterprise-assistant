# Enterprise Assistant

An AI-powered assistant that answers business questions by querying both structured databases and unstructured documents. The agent automatically determines which data source to use based on the question asked.

## Overview

This project demonstrates how to build a LangChain agent that combines:

- **SQL querying**: interrogates the Northwind database for business data (employees, orders, products)
- **RAG (Retrieval-Augmented Generation)**: searches company policy documents stored in a FAISS vector index

When a user asks a question, the agent decides whether to query the database, search the documents, or use both sources to formulate an answer.

## Features

- Natural language queries against a SQLite database
- Semantic search over markdown documents (HR policies, IT guides, company information)
- Hybrid queries that combine data from both sources
- Built with LangChain, OpenAI GPT-4o, and HuggingFace embeddings

## Project Structure

```
enterprise-assistant/
├── data/
│   └── northwind-SQLite3-0.1.0/
│       └── Northwind_small.sqlite    # Source database
├── html_export/
│   └── langchain_northwind_agent.html # Exported notebook
├── knowledge_base/                    # Source documents for RAG
│   ├── company_info.md
│   ├── hr_policy.md
│   └── it_guide.md
├── notebooks/
│   └── langchain_northwind_agent.ipynb # Main notebook
├── .env.example                       # Template for .env
├── environment.yml                    # Conda environment specification
└── README.md
```

## Prerequisites

- Python 3.11
- Conda (recommended) or pip
- An OpenAI API key
- (Optional) A LangSmith API key for tracing

## Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd enterprise-assistant
   ```

2. **Create the conda environment**

   ```bash
   conda env create -f environment.yml
   conda activate langchain_py311
   ```

3. **Set up your API keys**

   Create a `.env` file in the project root:

   ```
   OPENAI_API_KEY=sk-your-api-key-here
   LANGSMITH_API_KEY=your-langsmith-key-here  # optional
   ```

## Usage

1. Open the notebook in JupyterLab or VS Code:

   ```bash
   jupyter lab notebooks/langchain_northwind_agent.ipynb
   ```

2. Run the cells in order. The notebook will:
   - Ingest the knowledge base documents into a FAISS vector store
   - Copy the Northwind database to the project root
   - Create an agent with access to both RAG and SQL tools
   - Run test queries demonstrating each capability

## Example Queries

| Query Type | Example |
|------------|---------|
| Policy lookup | "How many sick days do I get per year?" |
| Database query | "Which employee has the most sales?" |
| Hybrid | "What is the work-from-home policy for our top salesperson?" |

## Data Sources

### Northwind Database

A sample dataset simulating a food import/export company. Contains tables for employees, customers, orders, products, and suppliers. Originally created by Microsoft for database tutorials.

### Knowledge Base

Three markdown documents covering:

- **company_info.md**: Company history, mission, and values
- **hr_policy.md**: Leave entitlements, expenses, remote working
- **it_guide.md**: Hardware requests, security, support procedures

## References

- [LangChain Documentation](https://docs.langchain.com/)
- [FAISS](https://github.com/facebookresearch/faiss)
- [HuggingFace Sentence Transformers](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [Northwind Database](https://github.com/jpwhite3/northwind-SQLite3)

## Licence

This project is for educational purposes.