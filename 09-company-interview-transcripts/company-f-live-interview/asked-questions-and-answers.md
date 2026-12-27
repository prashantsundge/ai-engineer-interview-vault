# Company F: live interview and online assessment

**Status: asked.** Every question here was put to me in a live round or a timed online assessment. The wording is tidied from speech-to-text, so it is close to what was said but not word for word. Answers are the versions I would give now.

---

## 1. Walk me through your background and the AI work you have been doing most recently

**What they are checking:** can you show hands-on work that reached production, and its business impact, in two minutes.

**Answer shape:**

- One line on total experience and where it comes from (operations and automation, then GenAI engineering).
- The stack you use hands-on: Python, LangGraph, LangChain, MCP, a vector database, hybrid retrieval, reranking, evaluation.
- One project told end to end. Mine is an enterprise knowledge system on SharePoint: ingestion, extraction, chunking, embeddings, hybrid search, reranking, grounded answers.
- What you care about beyond the demo: reliability, security, observability, cost.
- Close with the strength that is specific to you. Mine is operations domain experience combined with hands-on AI engineering.

**Follow-ups that came straight after:** what have you built hands-on, how do you take a PoC to production, what business impact did it have, how do you build agents, how do you evaluate AI. Do not quote savings numbers you have not measured.

---

## 2. Coding (online assessment): return the top-k most similar documents by cosine similarity

The function takes a 2D list of document embeddings, a 1D query embedding and an integer `k`.

```python
import math

def top_k_similar_documents(doc_embeddings, query_embedding, k):
    def cosine_similarity(a, b):
        dot = sum(x * y for x, y in zip(a, b))
        norm_a = math.sqrt(sum(x * x for x in a))
        norm_b = math.sqrt(sum(x * x for x in b))
        if norm_a == 0 or norm_b == 0:
            return 0.0
        return dot / (norm_a * norm_b)

    scores = [(i, cosine_similarity(doc, query_embedding))
              for i, doc in enumerate(doc_embeddings)]
    scores.sort(key=lambda s: s[1], reverse=True)
    return [i for i, _ in scores[:k]]
```

**Points to say aloud:** handle zero vectors, say what you return (indices, sorted by score), and mention that at scale you would use a vector index instead of a full scan.

---

## 3. What are the main techniques for mitigating bias in LLMs during training and inference? How would you implement bias detection and mitigation in production?

- **Training time:** diverse and balanced data, removing toxic or discriminatory content, augmenting under-represented groups, human feedback, evaluating across demographic groups.
- **Inference time:** system prompts that set fairness constraints, guardrails and toxicity classifiers on output, output validation, human review for high-impact decisions.
- **In production:** a continuous loop. Detect with fairness tests on inputs and outputs, mitigate with prompt constraints and filters, run automated fairness test sets on every change, monitor indicators in production, feed human review back into prompts and data. Keep audit logs.

**One line to close:** bias mitigation is continuous and measured, not a one-time training activity.

---

## 4. How did you implement hybrid retrieval with semantic search, BM25 and re-ranking? How did you balance the methods, and what metrics did you use?

- **Semantic search:** embeddings stored in a vector database with cosine similarity, for meaning.
- **BM25:** exact matching for technical terms, document names, acronyms and identifiers that semantic search misses.
- **Fusion:** combine both result lists with Reciprocal Rank Fusion and remove duplicates.
- **Re-ranking:** a cross-encoder scores the top candidates against the query; only the best chunks go to the LLM.
- **Metrics:** Precision@K, Recall@K, MRR, NDCG@K for retrieval; faithfulness and context relevance for the answer.
- **Balancing:** tune retrieval weights, top-K, chunk size and re-rank thresholds against a fixed evaluation set.

---

## 5. Explain prompt engineering and three advanced techniques. When would you use few-shot versus zero-shot?

Prompt engineering is designing the instructions, context and examples given to a model so the output is accurate, consistent and structured, without changing model weights.

| Technique | Use it for |
| --- | --- |
| Chain-of-thought | Multi-step reasoning problems |
| Few-shot examples | Showing the exact format and behaviour expected |
| Role and context prompting | Enterprise and domain tasks with constraints and a set output format |

| | Zero-shot | Few-shot |
| --- | --- | --- |
| Examples | None | Included |
| Tokens | Fewer | More |
| Best for | General Q&A, summarising, simple classification | Structured extraction, domain classification, consistent formatting |

In production: prompt templates, explicit constraints, structured JSON output, and measuring accuracy, consistency and token use on every prompt change.

---

## 6. Take me through your actual retrieval pipeline. How did you measure and tune it? What failed before it worked?

The interviewer asked me to draw it. This was the deepest question of the round.

**Pipeline:** documents → extraction and normalisation → chunking with metadata → dense retrieval and BM25 in parallel → fusion → cross-encoder re-ranker → top-K context with confidence checks → grounded answer with citations.

**How to measure:**

1. Build an evaluation set of queries covering exact keywords, semantic questions, acronyms, multi-document and ambiguous queries, each with the expected document or chunk.
2. Track Recall@K first (do not miss the right chunk), then precision, MRR and nDCG after re-ranking, plus latency.
3. Change one thing at a time against the same set: chunk size and overlap, candidate count, fusion balance, re-ranker pool size, final top-K.

**What failed and the fix:**

| Problem | Change |
| --- | --- |
| Semantic search missed exact error codes and identifiers | Added BM25 alongside vector retrieval |
| Right chunks retrieved but ranked low | Added cross-encoder re-ranking |
| Chunking split procedures mid-step | Changed chunk boundaries and overlap to keep structure |

Only quote improvement numbers you measured yourself.

---

## 7. Describe an end-to-end scenario from your project across the model, orchestration, integration, security and governance layers

| Layer | What to cover |
| --- | --- |
| Model | LLM for generation, local embedding model, cross-encoder re-ranker |
| Orchestration | LangGraph nodes for intent, retrieval, re-ranking, context, generation, confidence, follow-up |
| Integration | Microsoft Graph API to SharePoint, Entra ID, FastAPI, vector database, Redis and Celery, React front end |
| Security | Access control, masking of sensitive information, restricted document categories |
| Governance and observability | Tracing, retrieval quality, latency, token use, response quality |

Give the five layers in a minute, then let the interviewer choose which one to go deep on.

---

## 8. How would you develop and implement GenAI solutions using frameworks like LangChain and LangGraph?

1. Start from the business problem and decide whether it needs RAG, an agent, a fixed workflow or a mix.
2. Design the architecture and choose the model, embedding model, vector database and integrations.
3. Use LangChain for model integrations, prompts, retrievers and tools; LangGraph for stateful, multi-step orchestration with conditional routing and human approval.
4. Expose it through Python and FastAPI with proper authentication.
5. Add evaluation, observability, security and cost tracking before calling it production.
6. Work iteratively: PoC, evaluate, deploy, monitor, improve.

---

## 9. How would you integrate AI solutions with enterprise applications, APIs and data platforms?

- Identify the systems first: document stores, ticketing, CRM, databases, monitoring.
- Access them through REST APIs, Microsoft Graph, webhooks and event-driven integrations.
- Authenticate with OAuth 2.0 and Entra ID, and apply role-based access control.
- Build integration services in Python and FastAPI, and expose them to the orchestration layer as tools.
- Connect SQL databases, vector databases and document repositories for structured and unstructured retrieval.
- Handle errors, retries, logging and monitoring like any other production integration.

---

## Pattern across interviews

Almost every interviewer asked about hands-on cloud experience, most often Azure AI Foundry: "How have you worked with it?" and "How would you deploy a GenAI application on Azure?"
