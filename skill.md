# Skill: AI Knowledge Assistant

## Objective

Implement a production-ready **RAG-based AI Knowledge Assistant** using:

**AWS Lambda + Docker + Python + LangChain + AWS Bedrock/Anthropic Claude + OpenAI Embeddings + Pinecone + Amazon RDS.**

## Architecture

```text
User
 ↓
AWS Lambda
 ↓
Python API
 ↓
LangChain
 ├──→ OpenAI Embeddings → Pinecone → Relevant Context
 ├──→ Amazon RDS → Conversation History
 ↓
Context Builder
 ↓
AWS Bedrock → Anthropic Claude
 ↓
Response
 ↓
Amazon RDS
 ↓
User
```

## Implementation Requirements

Build the solution with:

* **REST API:** `/health`, `/chat`, `/conversations`
* **RAG:** embedding → vector search → top-K context → LLM
* **Memory:** store/retrieve conversation history in RDS
* **LLM:** Anthropic Claude through AWS Bedrock
* **Embeddings:** OpenAI
* **Vector Store:** Pinecone
* **Orchestration:** LangChain
* **Runtime:** Dockerized Python application deployed to Lambda
* **Configuration:** environment variables / AWS Secrets Manager
* **Logging:** request/correlation ID and structured logs
* **Error Handling:** standardized errors, timeout and controlled retries
* **Security:** IAM least privilege, TLS, secret management, input validation
* **Testing:** unit, integration, and end-to-end tests
* **Documentation:** setup, configuration, local execution, testing, and AWS deployment

## Code Structure

```text
app/
 ├── api/
 ├── core/
 ├── llm/
 ├── embeddings/
 ├── vectorstore/
 ├── memory/
 ├── rag/
 └── services/

ingestion/
tests/
infrastructure/
Dockerfile
docker-compose.yml
requirements.txt
.env.example
README.md
```

## Design Rules

1. Keep API, business logic, RAG, LLM, database, and vector-store logic separated.
2. Use service abstractions and dependency injection.
3. Never hard-code credentials or secrets.
4. Keep Lambda handlers thin.
5. Make RAG parameters configurable (`top_k`, similarity threshold, chunk size).
6. Do not expose sensitive information in logs or API errors.
7. Mock external services in unit tests.
8. Use type hints, clean code, and reusable components.
9. Make the implementation scalable and cloud-ready.
10. Do not overwrite existing repository code without first inspecting it.

## Expected Workflow

```text
1. Receive user query
2. Load conversation history
3. Generate query embedding
4. Search Pinecone
5. Build context from history + retrieved knowledge
6. Invoke Claude through Bedrock
7. Return generated response
8. Persist conversation
9. Log metrics and request details
```

## Definition of Done

The implementation is complete when:

* API works end-to-end
* RAG retrieval works
* Claude/Bedrock integration works
* Pinecone integration works
* RDS memory works
* Docker build succeeds
* Lambda deployment is supported
* Secrets are externalized
* Logging and error handling are implemented
* Automated tests pass
* README contains setup and deployment instructions

**Output:** Generate the actual working implementation, tests, configuration, Docker setup, and deployment documentation—not just architecture descriptions.
