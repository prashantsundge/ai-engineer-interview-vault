# Question Bank

149 questions: 10 confirmed as asked in live interviews, 32 from a last-hour revision set, and 107 pulled from the interview notes in this vault (folder `09-company-interview-transcripts` and the architect-round prep), grouped by topic (topics were assigned by keyword, so a few rows may sit in the wrong group). Company names are replaced with labels.

> **Status column:** `asked` means the question was put to me in a real interview. `expected` means it came up while preparing for that company. Every row starts as `?` until confirmed.

## Asked in live interviews (confirmed)

Full answers: [`09-company-interview-transcripts/company-f-live-interview/asked-questions-and-answers.md`](09-company-interview-transcripts/company-f-live-interview/asked-questions-and-answers.md)

| # | Question | Topic | Source | Status |
| ---: | --- | --- | --- | :---: |
| 1 | Walk me through your background and the AI work you have been doing most recently. | Leadership & behavioural | Company F (live round) | asked |
| 2 | Coding: write a function that returns the top-k most similar documents to a query embedding using cosine similarity. | Python & SQL | Company F (online assessment) | asked |
| 3 | What are the main techniques for mitigating bias in LLMs during training and inference? How would you implement bias detection and mitigation in production? | Guardrails, governance & security | Company F (online assessment) | asked |
| 4 | How did you implement hybrid retrieval with semantic search, BM25 and re-ranking? How did you balance the methods and what metrics did you use? | RAG & retrieval | Company F (online assessment) | asked |
| 5 | Explain prompt engineering and three advanced techniques. When would you use few-shot versus zero-shot? | LLM fundamentals & prompting | Company F (online assessment) | asked |
| 6 | Take me through your actual retrieval pipeline. How did you measure and tune it, and what failed before it worked? | RAG & retrieval | Company F (live round) | asked |
| 7 | Describe an end-to-end scenario from your project across the model, orchestration, integration, security and governance layers. | System design & architecture | Company F (live round) | asked |
| 8 | How would you develop and implement GenAI solutions using frameworks like LangChain and LangGraph? | Agents & orchestration | Company F (live round) | asked |
| 9 | How would you integrate AI solutions with enterprise applications, APIs and data platforms? | System design & architecture | Company F (live round) | asked |
| 10 | How have you worked with Azure AI Foundry, and how would you deploy a GenAI application on Azure? (asked in almost every interview) | Cloud, MLOps & deployment | Across interviews | asked |

## Prep questions (last-hour revision set)

These came up while preparing, so they are marked `expected`.

### RAG & retrieval

| # | Question | Status |
| ---: | --- | :---: |
| 1 | Why RAG instead of fine-tuning? | expected |
| 2 | What is chunking, and which chunking strategy do you prefer for enterprise documents? | expected |
| 3 | What is an embedding? What is cosine similarity? | expected |
| 4 | What is hybrid search, and why use BM25 with vector search? | expected |
| 5 | What is reranking? Why not use a cross-encoder for the entire database? | expected |
| 6 | How do you handle large documents, duplicate documents and deleted source documents? | expected |
| 7 | How do you handle low-confidence answers? | expected |
| 8 | Why did you choose your vector database? | expected |
| 9 | How do you handle security in RAG? | expected |
| 10 | What if the chatbot gives wrong answers? | expected |

### Agents & orchestration

| # | Question | Status |
| ---: | --- | :---: |
| 1 | What is LangGraph, and why use it? | expected |
| 2 | What is the difference between a workflow and an agent? | expected |
| 3 | What is tool calling? | expected |
| 4 | How would you build an enterprise AI chatbot? | expected |

### Azure AI Foundry

| # | Question | Status |
| ---: | --- | :---: |
| 1 | What is Azure AI Foundry (Microsoft Foundry) and what does it provide? | expected |
| 2 | Is Azure OpenAI the same as AI Foundry? | expected |
| 3 | What is a Foundry project? What is the Model Catalog? | expected |
| 4 | What factors do you consider when selecting a model? | expected |
| 5 | What does deploying a model mean? What is an endpoint? What is inference? | expected |
| 6 | What is Azure AI Search? What is an index? What is semantic ranking? | expected |
| 7 | What is Foundry Agent Service, and what tools can agents use? What is a hosted agent? | expected |
| 8 | How would you use LangGraph with Azure? | expected |
| 9 | What is Managed Identity and why is it better than API keys? | expected |
| 10 | How would you secure a RAG application on Azure? | expected |
| 11 | What would you monitor in production? | expected |
| 12 | Where can you deploy an AI application on Azure, and which option would you choose? | expected |

### Agent evaluation

| # | Question | Status |
| ---: | --- | :---: |
| 1 | What do we evaluate in an AI agent? | expected |
| 2 | How do you evaluate an AI agent? (rule-based checks, LLM-as-a-judge, trajectory evaluation, human review, regression sets) | expected |
| 3 | Which metrics matter: task success, tool selection accuracy, argument accuracy, groundedness, latency, cost? | expected |
| 4 | Which tools do you use for agent evaluation (LangSmith, Ragas, DeepEval, Phoenix, Promptfoo) and for what? | expected |
| 5 | What is the difference between offline and online evaluation? | expected |
| 6 | What would your evaluation dashboard look like? | expected |

## Topic spread (first 107 questions)

| Topic | Questions | Share |
| --- | ---: | ---: |
| Agents & orchestration | 37 | 34% |
| RAG & retrieval | 18 | 16% |
| LLM fundamentals & prompting | 14 | 13% |
| Cloud, MLOps & deployment | 12 | 11% |
| Guardrails, governance & security | 9 | 8% |
| Evaluation & observability | 8 | 7% |
| System design & architecture | 3 | 2% |
| Leadership & behavioural | 3 | 2% |
| Other | 2 | 1% |
| Fine-tuning & model choice | 1 | 0% |

## Agents & orchestration

| # | Question | Source | Status |
| ---: | --- | --- | :---: |
| 1 | Why did you use LangGraph instead of LangChain chains? | Company A (IT services) | ? |
| 2 | How do you handle state persistence in LangGraph across multiple turns? | Company A (IT services) | ? |
| 3 | What is the difference between an agent and a chain? | Company A (IT services) | ? |
| 4 | How do you implement Human-in-the-Loop in LangGraph? | Company A (IT services) | ? |
| 5 | Your agent is going into infinite loops. How do you prevent this? | Company A (IT services) | ? |
| 6 | How will you plan for your agentic project? | Companies D+E (IT services) | ? |
| 7 | How to build agents? What are the building blocks? | Companies D+E (IT services) | ? |
| 8 | What are the agent types? What are the different agentic types available for orchestration? | Companies D+E (IT services) | ? |
| 9 | What will you do if your agents failed in production? | Companies D+E (IT services) | ? |
| 10 | How tools handle exceptions and when we can call HITL? | Companies D+E (IT services) | ? |
| 11 | If an agent is required to go search agent but it is going to reach agent, why is this happening? How will you rectify and fix that? | Companies D+E (IT services) | ? |
| 12 | Give me code for agent and tools. what are all the lines of code to build the agent and tool separately? | Companies D+E (IT services) | ? |
| 13 | How do you upskill solution architects in GenAI and agentic design? What's your approach to building a team's AI capability? | Company B (IT services) | ? |
| 14 | Draw out a reference architecture for enterprise-wide agentic AI. What are the key layers? | Company B (IT services) | ? |
| 15 | A client wants to build an AI sales assistant in Salesforce. Would you use Agentforce or build on top of Salesforce APIs with a custom LLM? What are the tradeoffs? | Company B (IT services) | ? |
| 16 | What is context engineering? How do you manage context window limits in long agentic workflows? | Company B (IT services) | ? |
| 17 | Walk me through how you design a multi-agent system. What patterns do you use — orchestrator-worker, peer-to-peer, hierarchical? When do you choose each? | Company B (IT services) | ? |
| 18 | How do you enforce standards for agent lifecycle and interoperability across business domains? What protocols or contracts do you define? | Company B (IT services) | ? |
| 19 | Explain ReAct, Plan-and-Execute, and Reflexion patterns. In what enterprise scenario would you use each? | Company B (IT services) | ? |
| 20 | What is Model Context Protocol (MCP)? How would you use it to build an enterprise agent ecosystem with consistent tool standards? | Company B (IT services) | ? |
| 21 | What are LangChain Tools and Toolkits, and how do you bind them to a chat model? | Company B (IT services) | ? |
| 22 | What is the difference between a Chain and an Agent in the LangChain ecosystem? | Company B (IT services) | ? |
| 23 | What is LangGraph and what specific problems does it solve that standard LangChain cyclical chains cannot? | Company B (IT services) | ? |
| 24 | How do you define and manage the global State in a LangGraph workflow? | Company B (IT services) | ? |
| 25 | What is the role of Nodes and Edges in a LangGraph architecture? | Company B (IT services) | ? |
| 26 | How do you implement conditional routing (Conditional Edges) in LangGraph based on the output of a previous node? | Company B (IT services) | ? |
| 27 | How does LangGraph handle persistence and checkpointer mechanisms for pausing and resuming agent execution? | Company B (IT services) | ? |
| 28 | How do you implement a human-in-the-loop breakout or manual approval step using LangGraph's interruption features? | Company B (IT services) | ? |
| 29 | What is the difference between a standard LangGraph StateGraph and a MessageGraph? | Company B (IT services) | ? |
| 30 | How do you handle multi-agent architectures and state sharing between independent agents in LangGraph? | Company B (IT services) | ? |
| 31 | How do you manage parallel node execution and handle state merging conflicts in LangGraph? | Company B (IT services) | ? |
| 32 | How do you deploy and scale a LangGraph application into production using LangGraph Cloud or LangGraph Engineer? | Company B (IT services) | ? |
| 33 | What is a "Reducer" function in LangGraph State, and why is it critical for handling parallel execution or lists? | Company B (IT services) | ? |
| 34 | How do you handle Subgraphs in LangGraph, and when should you break an agent into a parent-child graph architecture? | Company B (IT services) | ? |
| 35 | How does LangGraph's time-travel (rewinding or forking) feature work, and how do you implement it using checkpointers? | Company B (IT services) | ? |
| 36 | What are "Command" primitives (langgraph.types.Command) and how do they replace or improve traditional conditional edges? | Company B (IT services) | ? |
| 37 | How do you design and structure an asynchronous FastAPI backend to handle long-lived Server-Sent Events (SSE) or WebSockets when streaming chunk-by-chunk token outputs from a multi-agent LangGraph workflow? | Company B (IT services) | ? |

## RAG & retrieval

| # | Question | Source | Status |
| ---: | --- | --- | :---: |
| 1 | What is the difference between naive RAG, advanced RAG, and modular RAG? | Company A (IT services) | ? |
| 2 | When would you use fine-tuning instead of RAG? | Company A (IT services) | ? |
| 3 | What is HyDE (Hypothetical Document Embedding) and when is it useful? | Company A (IT services) | ? |
| 4 | Your vector search returns semantically similar but factually wrong chunks. How do you fix this? | Company A (IT services) | ? |
| 5 | Explain parent-child chunking and when you'd use it over regular chunking. | Company A (IT services) | ? |
| 6 | What is GraphRAG? How is it different from standard RAG? | Company A (IT services) | ? |
| 7 | How does Azure Cognitive Services integrate with a RAG pipeline? | Company A (IT services) | ? |
| 8 | Your RAG pipeline works in dev but is slow in production with 100 concurrent users. How do you scale it? | Company A (IT services) | ? |
| 9 | You have 1 million documents. How do you keep the vector index updated in real time? | Company A (IT services) | ? |
| 10 | How do you implement multi-tenancy in a RAG system — different clients, different data, same deployment? | Company A (IT services) | ? |
| 11 | Your team is split between RAG and fine-tuning. How do you make the decision? | Company A (IT services) | ? |
| 12 | Your SharePoint RAG project — what would you do differently if you started today? | Company A (IT services) | ? |
| 13 | How we can get 2 same documents with same information only with modified date is change (example: HR policy 2024 and HR policy 2026). i want both the information when user asks questions. how can i set up in RAG? | Companies D+E (IT services) | ? |
| 14 | Design a production-grade RAG pipeline for an enterprise knowledge base. What are the failure points and how do you address them? | Company B (IT services) | ? |
| 15 | How did you handle video/audio content in your RAG pipeline? What changes when you move from text-only to multimodal retrieval? | Company B (IT services) | ? |
| 16 | How do you implement a Retrieval-Augmented Generation (RAG) pipeline using LangChain's document loaders, text splitters, and vector stores? | Company B (IT services) | ? |
| 17 | How do you optimize a RAG pipeline to handle document updates, deletions, and metadata filtering efficiently? | Company B (IT services) | ? |
| 18 | How do you optimize FastAPI dependency injection (Depends) to manage scoped, async database sessions and client connections for vector stores like Qdrant or Pinecone efficiently under high concurrent load? | Company B (IT services) | ? |

## LLM fundamentals & prompting

| # | Question | Source | Status |
| ---: | --- | --- | :---: |
| 1 | What is your approach to prompt versioning and change management in production? | Company A (IT services) | ? |
| 2 | A junior engineer on your team deployed a new prompt that caused the chatbot to expose credentials. How do you handle this? | Company A (IT services) | ? |
| 3 | What is temperature, K, P in LLM? | Companies D+E (IT services) | ? |
| 4 | How does MLOps change when you move from traditional ML to LLM/GenAI workloads? What new components are needed? | Company B (IT services) | ? |
| 5 | How does ServiceNow Now Assist differ from building a custom LLM solution on top of ServiceNow APIs? When would you recommend each? | Company B (IT services) | ? |
| 6 | What are the standard message types in LangChain and how are they used? | Company B (IT services) | ? |
| 7 | How do you maintain conversation history or state across multiple turns using LangChain memory components? | Company B (IT services) | ? |
| 8 | What is the purpose of LCEL (LangChain Expression Language) and how does it improve chain composition compared to legacy chains? | Company B (IT services) | ? |
| 9 | How do you handle streaming responses from an LLM in a LangChain application? | Company B (IT services) | ? |
| 10 | What are output parsers in LangChain and how do you use them to extract structured JSON data from an LLM? | Company B (IT services) | ? |
| 11 | How do you use RunnablePassthrough and RunnableParallel in LCEL to manage data flow? | Company B (IT services) | ? |
| 12 | How do you implement fallback mechanisms and custom error handling within an LCEL chain? | Company B (IT services) | ? |
| 13 | What is the difference between astream and astream_events API in LangChain, and when would you use each? | Company B (IT services) | ? |
| 14 | How do you handle LLM context window management and token truncation when maintaining a long conversation history? | Company B (IT services) | ? |

## Cloud, MLOps & deployment

| # | Question | Source | Status |
| ---: | --- | --- | :---: |
| 1 | A pipeline incident modified 50 production tickets wrongly. How did you handle it? | Company A (IT services) | ? |
| 2 | How would you scale this system to handle 200 tickets simultaneously? | Company A (IT services) | ? |
| 3 | What is Azure AI Search and how does it compare to Qdrant? | Company A (IT services) | ? |
| 4 | How would you use Azure OpenAI vs OpenAI API — when to choose which? | Company A (IT services) | ? |
| 5 | What is Azure AI Studio and what can you do with it? | Company A (IT services) | ? |
| 6 | Explain Azure Managed Identity and how it replaces API keys in production. | Company A (IT services) | ? |
| 7 | Tell me about a production AI system you built and what went wrong. | Company A (IT services) | ? |
| 8 | If street cameras are capturing trucks moving counts and it captures the images and stores in Azure, how will you deploy this in Azure AI foundry? | Companies D+E (IT services) | ? |
| 9 | How do you take an AI PoC to production? What are the most common failure points? | Company B (IT services) | ? |
| 10 | How does the EU AI Act affect enterprise AI deployment strategy? What should a client do to be compliant? | Company B (IT services) | ? |
| 11 | When do you use AWS Bedrock vs SageMaker for an enterprise AI workload? Where does each fit in the reference architecture? | Company B (IT services) | ? |
| 12 | What is Azure AI Foundry and how does it differ from the older Azure ML / Cognitive Services approach? How would you use it in a large enterprise? | Company B (IT services) | ? |

## Guardrails, governance & security

| # | Question | Source | Status |
| ---: | --- | --- | :---: |
| 1 | How do you enforce agent autonomy boundaries? | Company A (IT services) | ? |
| 2 | How do you handle hallucination detection in production? | Company A (IT services) | ? |
| 3 | How do you explain hallucination risk to a non-technical stakeholder? | Company A (IT services) | ? |
| 4 | If a user puts 10k tokens or document file, how will you use PII in this case as a security? | Companies D+E (IT services) | ? |
| 5 | Design an enterprise AI governance model from scratch. What are the key components, roles, and processes? | Company B (IT services) | ? |
| 6 | What are the top security risks in agentic AI systems and how do you mitigate them? | Company B (IT services) | ? |
| 7 | How do you operationalize responsible AI principles — fairness, transparency, accountability — in a real enterprise project? | Company B (IT services) | ? |
| 8 | How would you integrate Microsoft 365 Copilot into an enterprise AI architecture? What are the security and data governance considerations? | Company B (IT services) | ? |
| 9 | How do you make AI agents reliable and safe in production? How do you handle hallucination, infinite loops, and tool call failures? | Company B (IT services) | ? |

## Evaluation & observability

| # | Question | Source | Status |
| ---: | --- | --- | :---: |
| 1 | What is your observability strategy? | Company A (IT services) | ? |
| 2 | How do you evaluate your RAG system's quality? | Company A (IT services) | ? |
| 3 | How do you evaluate a RAG system? What metrics do you use? | Company A (IT services) | ? |
| 4 | What is RAGAS and how do you use it to evaluate your pipeline? | Company A (IT services) | ? |
| 5 | How do you build a framework to evaluate and select AI platforms for an enterprise client? What are your top 5 criteria? | Company B (IT services) | ? |
| 6 | How do you define and measure agent performance in production? What KPIs and observability stack do you use? | Company B (IT services) | ? |
| 7 | How do you use LangSmith to trace, debug, and monitor latency or token usage in a complex LangGraph project? | Company B (IT services) | ? |
| 8 | How do you use LangSmith for creating evaluation datasets, and what is the difference between online monitoring and offline evaluation? | Company B (IT services) | ? |

## System design & architecture

| # | Question | Source | Status |
| ---: | --- | --- | :---: |
| 1 | Design a document Q&A system for 10 enterprise clients with isolated data. | Company A (IT services) | ? |
| 2 | How do you apply TOGAF ADM when defining an enterprise AI architecture? Which phases are most critical? | Company B (IT services) | ? |
| 3 | How do SAP Joule and Workday AI fit into an enterprise GenAI architecture? What can they do vs what still needs custom AI? | Company B (IT services) | ? |

## Leadership & behavioural

| # | Question | Source | Status |
| ---: | --- | --- | :---: |
| 1 | A client wants to use ChatGPT for their sensitive HR data. How do you advise them? | Company A (IT services) | ? |
| 2 | How do you measure ROI of a GenAI project for a client? | Company A (IT services) | ? |
| 3 | A client's CTO is skeptical about GenAI — they've seen failed chatbot projects. How do you rebuild trust and drive adoption? | Company B (IT services) | ? |

## Other

| # | Question | Source | Status |
| ---: | --- | --- | :---: |
| 1 | How do you estimate effort for a GenAI project? | Company A (IT services) | ? |
| 2 | How do you define a 3-year enterprise AI roadmap for a large organization starting from scratch? What are the phases? | Company B (IT services) | ? |

## Fine-tuning & model choice

| # | Question | Source | Status |
| ---: | --- | --- | :---: |
| 1 | How do you decide which base model to use? What are the parameters from the data which will decide to use which base models? | Companies D+E (IT services) | ? |
