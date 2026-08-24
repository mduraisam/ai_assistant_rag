**AI Knowledge Assistant Architecture**

**Overview**

This project implements an AI-powered Knowledge Assistant using a Retrieval-Augmented Generation (RAG) architecture.

**The solution combines:**

**AWS Lambda + Docker** for serverless API execution

**Python API Function** for application/business logic

**LangChain** for AI workflow orchestration

**Anthropic Claude via AWS Bedrock** for LLM-based response generation

**OpenAI Embeddings** for semantic representation of queries and documents

**Pinecone** as the vector knowledge base

**Amazon RDS** for conversational memory and chat history


The architecture enables the assistant to retrieve relevant enterprise knowledge, combine it with conversation history, and generate context-aware responses.

**Architecture**

**High-Level Components**

**Component	Purpose**

AWS Lambda	Serverless execution layer

Docker	Containerized application runtime

API Function (Python)	Handles requests and application/business logic

LangChain	Orchestrates RAG, memory, embeddings, and LLM interactions
AWS Bedrock	Managed access to foundation models
Anthropic Claude	Generates natural-language responses
OpenAI Embeddings	Converts text into vector embeddings
Pinecone	Stores vectors and performs similarity search
Amazon RDS	Stores conversation history and user/session information

Architecture Flow

User
  |
  | 1. Send Query
  v
AWS Lambda
  |
  | 2. Invoke API
  v
Python API Function
  |
  | 3. Process & Orchestrate
  v
LangChain
  |
  +--------------------+
  |                    |
  |                    v
  |              OpenAI Embeddings
  |                    |
  |                    v
  |              Pinecone
  |              Knowledge Base
  |                    |
  |          Relevant Context
  |                    |
  +--------------------+
  |
  +--------------------> Amazon RDS
  |                       Conversation History
  |
  v
Anthropic Claude
via AWS Bedrock
  |
  | Generated Response
  v
LangChain
  |
  v
Python API Function
  |
  v
AWS Lambda
  |
  v
User

<img width="1536" height="1024" alt="ChatGPT Image Aug 24, 2026, 11_40_34 PM" src="https://github.com/user-attachments/assets/7770f654-c616-4e5a-a2ff-181739c8fce4" />






<br>
<img width="1536" height="1024" alt="ChatGPT Image Aug 24, 2026, 11_43_35 PM" src="https://github.com/user-attachments/assets/431d1405-495c-440e-bb43-a808f98b6198" />

