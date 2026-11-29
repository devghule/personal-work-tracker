[← Testing, Docker, Git & CI/CD](18-testing-docker-git-ci-cd.md) · [← Roadmap index](README.md) · [LLM Security, Cost & Agent Reliability →](20-llm-security-cost-agent-reliability.md)

# 19. LLMs, RAG & Vector Search

*Phase 5 · Your AI Edge · Topic 19 of 23  ·  **Priority:** High (your differentiator)*

> **About:** This is what makes your profile stand out for Backend + AI roles. Expect deep questions on how your RAG assistant went from ~45% to ~80% relevance.  
> **Focus:** How LLMs work, tokens, context · Embeddings and similarity · RAG pipeline: chunking, retrieval · Hybrid search, reranking · Evaluation and hallucinations

### 19.1 What is an LLM, in simple terms?

A large language model is a neural network trained on huge amounts of text to predict the next token. That simple goal, at scale, lets it answer questions, summarize, write code and follow instructions. It doesn't look facts up; it generates likely text, which is why it can hallucinate.

### 19.2 What are tokens and context windows?

Tokens are chunks of text, roughly 3–4 characters of English each. Models are priced and limited by tokens. The context window is the maximum tokens per request, prompt plus answer. That's why I reduced prompt tokens by about 40% with intent-based context filtering: fewer tokens means lower cost and latency.

### 19.3 What is temperature?

It controls randomness. Low temperature, near 0, gives focused, repeatable answers, good for support answers or structured output. Higher temperature gives more varied, creative text.

### 19.4 What is RAG and why use it?

Retrieval-Augmented Generation: before asking the LLM, you search your own knowledge base for relevant content and put it in the prompt. The model answers from that content. It gives current, company-specific answers and fewer hallucinations, without retraining the model.

### 19.5 Walk me through your RAG pipeline.

Offline: split the knowledge base into about 300 chunks, generate embeddings with a quantized ONNX model, and store them in ChromaDB with metadata like tenant and topic. Online: classify the user's intent, check FAQ and cache, then run hybrid retrieval, lexical plus semantic, filtered by tenant. Take the top chunks, build a prompt with clear role separation, call the LLM and validate the output.

> [!TIP]
> Practise this as a 60-second whiteboard explanation. It's your strongest story.

### 19.6 What are embeddings?

Embeddings turn text into a list of numbers (a vector) so that texts with similar meaning end up close together. 'How do I apply for a job?' and 'job application steps' have nearby vectors even though the words differ.

### 19.7 How do you measure similarity between vectors?

Usually cosine similarity, which compares direction, or dot product, or Euclidean distance. With normalized vectors, cosine and dot product give the same ranking.

### 19.8 What is a vector database?

A database built to store embeddings and quickly find nearest neighbours, using approximate indexes like HNSW, plus metadata filtering. Examples are ChromaDB, Pinecone, Weaviate and pgvector for PostgreSQL. I used ChromaDB.

### 19.9 Why did you use hybrid search?

Semantic search is great at meaning but weak at exact terms like course codes, names or acronyms. Lexical search like BM25 handles exact keywords well. Combining both scores, for example with weighted scores or reciprocal rank fusion, catches both kinds of queries. That was a big part of the relevance jump.

### 19.10 How did you go from ~45% to ~80% answer relevance?

I built an internal test set of real questions with expected answers, then improved step by step: better chunking, hybrid retrieval instead of semantic alone, intent routing so each query searched the right part of the knowledge base, and filtering out irrelevant context. Measuring after each change showed what actually helped.

> [!TIP]
> Know how relevance was judged: say honestly whether it was manual review, a rubric or LLM-as-judge, and how many questions.

### 19.11 How do you choose chunk size?

Too big and chunks mix topics and waste tokens; too small and they lose context. A few hundred tokens with a little overlap is a common start. Better still, split on natural boundaries like headings or FAQ entries, then tune using your evaluation set.

### 19.12 What is intent routing?

Classifying the user's question first, like 'placement process', 'assessment help' or 'account issue', and then using a different path for each: an FAQ answer, a specific part of the knowledge base, or a smaller model. It improves relevance and cuts cost because you send only relevant context.

### 19.13 Why quantized ONNX embeddings?

ONNX lets you run a model efficiently in many runtimes, including Node or Python, without a big ML framework. Quantization stores weights in lower precision, like int8, so the model is smaller and faster with only a small accuracy loss. It let us embed locally without paying per call to an embedding API.

### 19.14 What is reranking?

After a fast first retrieval of, say, the top 20 chunks, a more accurate model like a cross-encoder scores each chunk against the question and reorders them. You then send only the best few to the LLM. It improves precision at some latency cost.

### 19.15 How do you reduce hallucinations?

Ground answers in retrieved context, instruct the model to answer only from that context and say 'I don't know' otherwise, use low temperature, ask for citations of chunk IDs, and validate the output. If retrieval returns nothing relevant, don't call the LLM at all; return a fallback.

### 19.16 How do you evaluate a RAG system?

Evaluate retrieval and generation separately. Retrieval: did the right chunk appear in the top K (recall@K, MRR). Generation: is the answer relevant, faithful to the context and complete. Use a fixed test set so you can compare changes, plus user feedback in production.

### 19.17 RAG vs fine-tuning?

RAG adds knowledge at query time; easy to update, citable, good for facts that change. Fine-tuning changes the model's weights; good for style, format or a specialised task, but expensive to update and it doesn't reliably add facts. Often you use RAG first.

### 19.18 What is structured output and why does it matter?

Making the model return JSON that matches a schema, using the provider's JSON or tool-calling modes plus validation like Zod or Pydantic. Backend code needs predictable data. In my agent project, if output doesn't match the schema, the system fails closed instead of guessing.

### 19.19 How do you handle LLM latency for users?

Stream tokens so users see the answer immediately, cache common answers, keep prompts short, use smaller models for simple intents, and run retrieval steps in parallel where possible.

### 19.20 What is prompt engineering, practically?

Writing clear instructions: define the role, the task, the constraints and the output format, give examples when helpful, and separate instructions from data. Keep system instructions in the system message and treat retrieved content and user input as data. Then test prompts against an evaluation set rather than by feel.

---

[← Testing, Docker, Git & CI/CD](18-testing-docker-git-ci-cd.md) · [← Roadmap index](README.md) · [LLM Security, Cost & Agent Reliability →](20-llm-security-cost-agent-reliability.md)
