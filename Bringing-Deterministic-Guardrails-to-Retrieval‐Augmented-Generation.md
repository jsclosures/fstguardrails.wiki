---

**Bringing Deterministic Guardrails to Retrieval-Augmented Generation**

Over the past several months, our team has been re-evaluating the pre-processing layer of our RAG pipeline. The conclusion was straightforward: a meaningful portion of the work being delegated to large language models did not require a model at all.

We have since introduced **FSTGuardrails** — a lightweight Java library built on the **Apache Lucene 9.10 Finite State Transducer (FST)** — as a deterministic guardrails and normalization layer in front of our LLM stack.

▪ No Solr dependency
▪ No embedding model
▪ No GPU infrastructure
▪ A single ~12 MB JAR with zero runtime dependencies

---

**The Problem It Solves**

Before a query reaches an embedding model or an LLM, several questions can — and should — be answered deterministically:

▪ Does the input reference a known product, SKU, or entity in our catalog?
▪ Does the input map to an intent we already have a canonical handler for?
▪ Does the input contain offensive language or personally identifiable information that must be blocked or redacted?
▪ Which entities in a long document should be normalized prior to chunking?

Delegating these decisions to an LLM is functional, but it is also slow, non-deterministic, and difficult to audit. At production scale, it is also expensive.

---

**The Approach**

Phrase dictionaries are loaded from CSV files at startup and compiled into a Lucene FST. Each incoming text is then evaluated in a single linear arc-walk, producing exact matches with character offsets and canonical output tokens.

Key operational characteristics:

▪ **Latency:** sub-millisecond per request
▪ **Precision:** exact match, no embedding-driven false positives
▪ **Footprint:** a 168-entry intent dictionary occupies under 33 KB of RAM
▪ **Correctness:** longest-match-wins semantics (e.g. "New York City" preempts "New York")
▪ **Internationalization:** ASCII folding applied consistently (e.g. "Zürich" matches "Zurich")
▪ **Auditability:** every match is traceable to a specific dictionary entry

---

**How It Fits Into Our Pipeline**

▪ Offensive language and PII are intercepted at the gateway, before any model call.
▪ Recognized intents are routed directly to canonical handlers, bypassing the LLM entirely.
▪ Identified entities are rewritten to their canonical form so that the retriever, the reranker, and the LLM all operate on consistent strings.
▪ Unmatched input falls through to the standard embedding and vector-search path.

---

**Observed Results**

▪ Significant reduction in p95 latency on intent-classified queries
▪ Lower per-request inference cost
▪ Deterministic, reproducible behavior for compliance and audit reviews
▪ Improved retrieval quality through consistent entity normalization across ingestion and query paths

---

**Closing Thought**

A substantial share of what is often framed as *"we need an LLM for this"* is, in practice, *"we need a well-curated dictionary, evaluated quickly and deterministically."* Lucene's FST has been a quietly excellent solution to that problem for more than a decade, and it deserves a place in the modern RAG architect's toolkit.

Repository (HTTP server, MCP server, REPL, and library modes included):
https://github.com/jsclosures/fstguardrails

#Lucene #RAG #LLM #Java #SearchEngineering #InformationRetrieval #AIInfrastructure #EnterpriseAI
