# 🎯 GenAI + ML Interview Prep for SDEs: 100 Ranked Questions

Questions are ordered by **likely interview importance**. The ranking is a judgment call, so adjust it to the job description.

**Colour legend:** 🔵 Question · 🟢 Polished answer · 🟠 TL;DR · 🟣 Key mappings

| Tier | Questions | How to study |
|---|---|---|
| 🔴 Top 10 | 1–10 | Master; be able to whiteboard |
| 🟠 Top 25 | 11–25 | Explain with examples |
| 🟡 Top 50 | 26–50 | Know the trade-offs |
| 🟢 Top 100 | 51–100 | Know the core idea |

---

## 📑 Quick Index


**🔴 Top 10**

- **Q1:** How does the Transformer architecture work? Explain self-attention, multi-head attention, and positional encoding.
- **Q2:** How does an LLM generate text? Cover tokenization, inference, and sampling (temperature, top-k, top-p).
- **Q3:** What is Retrieval-Augmented Generation (RAG)? Explain the pipeline end to end.
- **Q4:** RAG vs fine-tuning vs prompt engineering: how do you choose?
- **Q5:** Explain the bias-variance trade-off, overfitting, and underfitting. How do you fix each?
- **Q6:** Explain the confusion matrix, precision, recall, F1, ROC-AUC, and PR-AUC. When do you use which?
- **Q7:** Why do LLMs hallucinate, and how do you detect and reduce it?
- **Q8:** What is an AI agent? Explain the agent loop, tool calling (function calling), and ReAct.
- **Q9:** System design: design a production-grade RAG assistant for company documents.
- **Q10:** How do you evaluate LLM and RAG applications?

**🟠 11–25**

- **Q11:** Explain gradient descent, its variants, and optimizers like Momentum and Adam. How does learning rate matter?
- **Q12:** Compare L1 and L2 regularization. What are dropout and early stopping?
- **Q13:** How do train, validation, and test sets work? Explain cross-validation and data leakage.
- **Q14:** What are embeddings? Compare cosine similarity, dot product, and Euclidean distance.
- **Q15:** What is a vector database? How does Approximate Nearest Neighbor search (HNSW, IVF, PQ) work?
- **Q16:** Your RAG system gives poor answers. How do you debug and improve it (chunking, hybrid search, re-ranking, query rewriting)?
- **Q17:** What is fine-tuning? Explain LoRA and QLoRA.
- **Q18:** How do you optimize LLM inference for latency and throughput?
- **Q19:** What are the main prompt engineering techniques, and how do you get reliable structured output?
- **Q20:** What is prompt injection, and how do you secure an LLM application?
- **Q21:** How is an LLM trained? Explain pretraining, supervised fine-tuning, RLHF, and DPO.
- **Q22:** How do you handle imbalanced datasets?
- **Q23:** Explain backpropagation and the vanishing or exploding gradient problem.
- **Q24:** Compare supervised, unsupervised, semi-supervised, self-supervised, and reinforcement learning.
- **Q25:** Walk me through an ML or GenAI project you built. What were the challenges and trade-offs?

**🟡 26–50**

- **Q26:** What is the Model Context Protocol (MCP)? How does it differ from function calling?
- **Q27:** Compare decision trees, bagging (Random Forest), and boosting (Gradient Boosting, XGBoost).
- **Q28:** What are loss functions? Why use cross-entropy instead of MSE for classification?
- **Q29:** Explain linear regression and logistic regression.
- **Q30:** What is a context window? How do you handle long documents and conversations (context engineering)?
- **Q31:** Code it: implement scaled dot-product attention with a causal mask.
- **Q32:** Compare BERT and GPT. What are encoder-only, decoder-only, and encoder-decoder models?
- **Q33:** What are activation functions? Compare sigmoid, tanh, ReLU, GELU, and softmax.
- **Q34:** Compare batch normalization, layer normalization, and RMSNorm.
- **Q35:** What is quantization? What do you trade off?
- **Q36:** How do you reduce the cost of an LLM application?
- **Q37:** How do you build a reliable backend around an LLM API (timeouts, retries, rate limits, streaming)?
- **Q38:** What are data drift and concept drift? How do you monitor a model in production?
- **Q39:** What is MLOps / LLMOps? Describe the lifecycle of deploying a model.
- **Q40:** How do you safely roll out a new model? Explain offline tests, shadow, canary, and A/B testing.
- **Q41:** How does agent memory work, and when would you use multi-agent systems?
- **Q42:** What are reasoning models and test-time compute?
- **Q43:** System design: design a recommendation system.
- **Q44:** What is feature engineering? How do you handle missing values, scaling, encoding, and outliers?
- **Q45:** How does distributed training work? Explain data, model, and pipeline parallelism.
- **Q46:** RNN and LSTM vs Transformers: what changed?
- **Q47:** How do Convolutional Neural Networks work?
- **Q48:** Compare K-Means and K-Nearest Neighbors.
- **Q49:** Explain dimensionality reduction: PCA, t-SNE, and UMAP.
- **Q50:** What is Mixture of Experts (MoE)?

**🟢 51–100**

- **Q51:** What are the efficient attention variants (Multi-Query, Grouped-Query, Flash, Sliding Window)?
- **Q52:** Compare sinusoidal, learned, and rotary (RoPE) positional encodings.
- **Q53:** Compare decoding strategies: greedy, beam search, and sampling.
- **Q54:** What is a Support Vector Machine and the kernel trick?
- **Q55:** Explain Bayes’ theorem and the Naive Bayes classifier.
- **Q56:** Explain entropy, cross-entropy, KL divergence, and perplexity.
- **Q57:** What is the difference between MLE and MAP?
- **Q58:** Compare generative and discriminative models.
- **Q59:** Compare parametric and non-parametric models.
- **Q60:** What is the curse of dimensionality?
- **Q61:** Why does weight initialization matter?
- **Q62:** How do you tune hyperparameters?
- **Q63:** Which metrics do you use for regression?
- **Q64:** Explain BLEU, ROUGE, and BERTScore.
- **Q65:** What are probability calibration and threshold selection?
- **Q66:** What is multicollinearity and why does it matter?
- **Q67:** Explain p-values, confidence intervals, and the Central Limit Theorem.
- **Q68:** What is transfer learning?
- **Q69:** What are knowledge distillation and pruning?
- **Q70:** Compare batch, online, and streaming inference.
- **Q71:** What is a feature store and training-serving skew?
- **Q72:** Compare Bag of Words, TF-IDF, BM25, and Word2Vec.
- **Q73:** What are Agentic RAG and GraphRAG?
- **Q74:** What does observability look like for LLM applications?
- **Q75:** How do you test a non-deterministic LLM application in CI/CD?
- **Q76:** System design: design a text-to-SQL assistant.
- **Q77:** Code it: logistic regression with gradient descent from scratch.
- **Q78:** Code it: implement K-Means from scratch.
- **Q79:** Code it: a token-bucket rate limiter for LLM API calls.
- **Q80:** How do you estimate GPU memory needed to serve an LLM?
- **Q81:** How do diffusion models work?
- **Q82:** Compare GANs and VAEs.
- **Q83:** What are multimodal models, CLIP, and Vision Transformers?
- **Q84:** What is contrastive learning and the two-tower architecture?
- **Q85:** Explain the basics of reinforcement learning.
- **Q86:** How do you handle bias, fairness, and responsible AI?
- **Q87:** How do you protect privacy and PII in ML and LLM systems?
- **Q88:** How do you explain model predictions (feature importance, SHAP, LIME)?
- **Q89:** Why is XGBoost so effective?
- **Q90:** How do you approach anomaly detection?
- **Q91:** How is time-series forecasting different?
- **Q92:** What are LLM scaling laws?
- **Q93:** When and how would you use synthetic data?
- **Q94:** How do you choose between large, small, open-weight, and API-based models?
- **Q95:** What are data labeling quality and active learning?
- **Q96:** System design: design a code completion assistant.
- **Q97:** System design: design a real-time fraud detection system.
- **Q98:** How do you make ML experiments reproducible?
- **Q99:** What is the cold start problem?
- **Q100:** When should you NOT use ML or GenAI?

---

## 🔴 Part 1: Top 10 (Must Know)

### 🔵 Q1: How does the Transformer architecture work? Explain self-attention, multi-head attention, and positional encoding.

**🟢 Polished answer:**

A Transformer processes all tokens of a sequence **in parallel** and uses **attention** to let each token gather information from other tokens. This replaced the step-by-step processing of RNNs, which was slow and struggled with long-range dependencies.

**Self-attention**

Each token embedding is projected into three vectors:

- **Query (Q):** what this token is looking for.
- **Key (K):** what this token offers for matching.
- **Value (V):** the information it passes on if matched.

```text
Attention(Q, K, V) = softmax( Q · Kᵀ / √dₖ ) · V

dₖ = size of each key vector
```

We divide by `√dₖ` because large dot products push softmax into a region where gradients become very small.

Example: in "The animal didn't cross the street because **it** was tired", attention lets "it" put high weight on "animal".

**Multi-head attention**

Several attention operations run in parallel, each with its own projections. Different heads can learn different relationships (syntax, coreference, position). Their outputs are concatenated and projected back.

**Positional information**

Attention by itself has no notion of word order, so position is injected using sinusoidal encodings, learned embeddings, or **RoPE** (rotary embeddings, common in modern LLMs).

**The full block**

1. Multi-head attention
2. Residual connection and normalization
3. Feed-forward network (applied to each token independently)
4. Residual connection and normalization

Modern LLMs usually normalize **before** each sub-layer (pre-norm) for stable training.

**Causal masking**

In decoder models, a token may attend only to itself and earlier tokens, so it cannot peek at the future.

**Complexity:** attention costs `O(n²)` in sequence length `n`, which is why long context is expensive.

**🟠 TL;DR:**

Every token looks at other tokens through Q, K, V attention. Multiple heads capture different relationships, positional encoding supplies order, and stacked blocks build understanding.

**🟣 Key mappings:**

- Query → what I need
- Key → what I can be matched on
- Value → what I contribute
- Multi-head → several relationship types at once
- Causal mask → no looking ahead
- `O(n²)` → long context is costly

---

### 🔵 Q2: How does an LLM generate text? Cover tokenization, inference, and sampling (temperature, top-k, top-p).

**🟢 Polished answer:**

An LLM is a model that predicts the **next token** given the previous tokens. Generation is that prediction repeated in a loop.

**Step by step**

1. **Tokenization:** text is split into subword tokens, usually with Byte Pair Encoding (BPE) or a similar method. In English, one token is roughly 4 characters.
2. **Embedding:** each token ID becomes a dense vector.
3. **Transformer layers:** attention and feed-forward blocks add context to each vector.
4. **Logits:** the last position produces one score for every token in the vocabulary.
5. **Softmax:** scores become probabilities.
6. **Sampling:** one token is chosen, appended to the input, and the loop repeats until an end token or length limit.

**Two inference phases**

- **Prefill:** processes the whole prompt in parallel (compute-bound).
- **Decode:** produces one token at a time (memory-bandwidth-bound). The **KV cache** stores past keys and values so they are not recomputed.

**Sampling controls**

```text
P(token i) = exp(logitᵢ / T) / Σ exp(logitⱼ / T)

T = temperature
```

- **Temperature:** low values make output focused and repeatable; high values make it more varied.
- **Top-k:** sample only from the k most likely tokens.
- **Top-p (nucleus):** sample from the smallest set whose total probability reaches p.
- **Greedy:** always take the most likely token.

**Practical choice:** low temperature for extraction, code, and classification; higher for brainstorming.

Note that temperature 0 does not guarantee identical output in production, because batching and floating-point order can change results.

**🟠 TL;DR:**

Tokenize → embed → transformer layers → logits → sample → repeat. Temperature, top-k, and top-p control randomness.

**🟣 Key mappings:**

- Token → unit of cost, latency, and context limit
- Prefill → reading the prompt
- Decode → writing the answer
- KV cache → avoid recomputation
- Low temperature → predictable
- Top-p → adaptive candidate set

---

### 🔵 Q3: What is Retrieval-Augmented Generation (RAG)? Explain the pipeline end to end.

**🟢 Polished answer:**

RAG retrieves relevant information from an external knowledge source and gives it to the LLM as context, so answers are **grounded** in current or private data.

**Why it is needed**

LLMs have a training cutoff, do not know your private data, and can invent facts. RAG lets you update knowledge without retraining and cite sources.

**Offline pipeline (indexing)**

1. **Ingest:** collect PDFs, web pages, database rows, tickets.
2. **Parse and clean:** preserve headings, tables, and metadata.
3. **Chunk:** split into meaningful pieces, often a few hundred tokens with some overlap.
4. **Embed:** convert each chunk into a vector.
5. **Index:** store vectors, text, and metadata in a vector index.

**Online pipeline (query time)**

1. Rewrite or expand the user query if needed.
2. Retrieve candidates using vector search, keyword search, or both.
3. Apply **permission and metadata filters**.
4. **Re-rank** candidates and keep the best few.
5. Build the prompt: instructions + context + question.
6. Generate the answer with citations.
7. Log the interaction and evaluate it.

```text
Query → Embed → Retrieve → Re-rank → Prompt → LLM → Answer + Citations
```

**Where quality usually breaks**

- Bad parsing (tables or layout lost)
- Chunks that cut ideas in half
- The right document is never retrieved
- The right document is retrieved but ranked too low
- The model ignores or misreads the context

**Interview tip:** always separate **retrieval failure** from **generation failure**. They have different fixes.

**🟠 TL;DR:**

Index documents as vectors, retrieve the relevant chunks per query, and let the LLM answer from them.

**🟣 Key mappings:**

- Chunking → retrieval unit
- Embedding → meaning as numbers
- Retriever → find candidates (recall)
- Re-ranker → order them (precision)
- Citations → trust and debugging
- Stale index → stale answers

---

### 🔵 Q4: RAG vs fine-tuning vs prompt engineering: how do you choose?

**🟢 Polished answer:**

The key question is: **is the problem missing knowledge, wrong behavior, or unclear instructions?**

**Prompt engineering**

Start here. It is the cheapest and fastest to iterate. Use clear instructions, examples, and an output format.

**RAG**

Use when the model lacks **facts**: private, frequently changing, or citation-requiring information. Examples: company policy bot, product documentation search.

**Fine-tuning**

Use when you need consistent **behavior**: a specific style, format, domain language, or a narrow task at scale. It can also let a smaller, cheaper model match a larger one on that task.

**Comparison**

| Criterion | Prompting | RAG | Fine-tuning |
|---|---|---|---|
| Fixes | Unclear instructions | Missing knowledge | Inconsistent behavior |
| Data needed | None or few examples | Documents | Labeled examples |
| Update speed | Instant | Re-index | Retrain |
| Citations | No | Yes | No |
| Effort | Low | Medium | High |

**They combine well:** a fine-tuned model that follows your format, fed by RAG for facts, guided by a good system prompt.

**Also mention:** if the whole knowledge base is small and stable, you can put it directly in the context window (with prompt caching) and skip retrieval.

**🟠 TL;DR:**

Prompt first. Use RAG for knowledge, fine-tuning for behavior, and combine them when both are needed.

**🟣 Key mappings:**

- "It doesn't know" → RAG
- "It doesn't behave" → fine-tune
- "It misunderstands" → better prompt
- Data changes daily → RAG
- Small static corpus → long context

---

### 🔵 Q5: Explain the bias-variance trade-off, overfitting, and underfitting. How do you fix each?

**🟢 Polished answer:**

Expected prediction error can be decomposed as:

```text
Error = Bias² + Variance + Irreducible noise
```

- **Bias:** error from assumptions that are too simple.
- **Variance:** sensitivity to the particular training data.

**Underfitting (high bias)**

Training error and validation error are both high.

Fixes: more expressive model, better features, less regularization, longer training.

**Overfitting (high variance)**

Training error is low, validation error is much higher.

Fixes:

- More data or data augmentation
- L1 or L2 regularization
- Dropout
- Early stopping
- Simpler model or tree pruning
- Bagging (for example, Random Forest)

**Diagnosing with learning curves**

- Both curves high and close → high bias. More data will not help much.
- Large gap between curves → high variance. More data usually helps.

**Nuance for senior interviews:** very large neural networks can show **double descent**, where test error falls again after the point of exactly fitting the training data. The classic trade-off is still the right starting model.

**🟠 TL;DR:**

Underfitting means too simple; overfitting means memorizing noise. Compare training and validation error to tell which you have.

**🟣 Key mappings:**

- High train + high validation error → underfitting
- Low train + high validation error → overfitting
- Regularization → lowers variance
- Bigger model → lowers bias
- Bagging → variance down
- Boosting → mainly bias down

---

### 🔵 Q6: Explain the confusion matrix, precision, recall, F1, ROC-AUC, and PR-AUC. When do you use which?

**🟢 Polished answer:**

**Confusion matrix**

| | Predicted positive | Predicted negative |
|---|---|---|
| Actual positive | True Positive (TP) | False Negative (FN) |
| Actual negative | False Positive (FP) | True Negative (TN) |

**Metrics**

```text
Accuracy  = (TP + TN) / (TP + TN + FP + FN)
Precision = TP / (TP + FP)
Recall    = TP / (TP + FN)
F1        = 2 · Precision · Recall / (Precision + Recall)
FPR       = FP / (FP + TN)
```

- **Precision:** of everything flagged, how much was right?
- **Recall:** of everything that should be flagged, how much did we catch?

**When to favor which**

- **Precision:** when false alarms are costly (blocking a legitimate email or payment).
- **Recall:** when misses are costly (disease screening, fraud).
- **F1:** when you need one number balancing both.

**Curve metrics**

- **ROC-AUC:** true positive rate against false positive rate over all thresholds. It equals the probability that a random positive is ranked above a random negative.
- **PR-AUC:** precision against recall. It is more informative when positives are rare.

**The accuracy trap:** with 1% fraud, predicting "never fraud" gives 99% accuracy and zero recall.

**🟠 TL;DR:**

Precision is about false alarms, recall is about misses. For imbalanced data, use PR-AUC, not accuracy.

**🟣 Key mappings:**

- FP → precision
- FN → recall
- Imbalance → PR-AUC and F1
- Threshold up → precision usually up, recall down
- AUC 0.5 → random ranking

---

### 🔵 Q7: Why do LLMs hallucinate, and how do you detect and reduce it?

**🟢 Polished answer:**

A **hallucination** is fluent output that is false or unsupported.

**Why it happens**

- The model is trained to produce **likely** text, not verified truth.
- Knowledge gaps, outdated data, or rare facts.
- Training and evaluation often reward guessing over saying "I don't know".
- Poor or conflicting retrieved context.
- Ambiguous prompts and long, complex reasoning chains.

**Reducing it (layered defense)**

1. **Ground** answers with RAG or tools (calculator, database, search).
2. **Instruct** the model to answer only from context and to admit uncertainty.
3. **Require citations** and verify that each cited passage supports the claim.
4. **Set a relevance threshold:** if retrieval is weak, refuse or ask for clarification.
5. **Use structured outputs** and validate them in code.
6. **Verify** with a second model or rule-based checks.
7. **Keep a human in the loop** for high-stakes actions.

**Detecting it**

- **Faithfulness or groundedness checks:** is every claim supported by the context?
- **Self-consistency:** sample several times; disagreement signals uncertainty.
- **LLM-as-judge**, calibrated against human labels.
- Production signals: user corrections and thumbs-down.

**Important point:** you can lower hallucination rates but not reliably eliminate them, so design the product to tolerate errors.

**🟠 TL;DR:**

LLMs predict plausible text, not truth. Ground, constrain, verify, and measure.

**🟣 Key mappings:**

- Missing knowledge → retrieval
- Math errors → tools
- Unsupported claim → faithfulness check
- Weak retrieval → abstain
- High stakes → human review

---

### 🔵 Q8: What is an AI agent? Explain the agent loop, tool calling (function calling), and ReAct.

**🟢 Polished answer:**

An **agent** is an LLM running in a loop that decides which actions to take, observes the results, and continues until the goal is met.

**Agent loop**

```text
Goal → Think → Choose tool → Execute → Observe → Repeat or Finish
```

**Components**

- **Model:** reasoning and decisions.
- **Tools:** APIs, search, code execution, databases.
- **Memory:** short-term context and long-term storage.
- **Orchestrator:** your code that runs the loop and enforces limits.

**Tool calling**

1. You describe each tool with a name, description, and JSON schema.
2. The model returns a structured request such as `get_order(order_id="A12")`.
3. **Your application** validates and executes it. The model does not run anything itself.
4. The result goes back to the model.

**ReAct (Reason + Act)**

Alternates reasoning with actions, so each step uses what was just observed.

**Workflow vs agent**

A **workflow** follows a path fixed in code. An **agent** chooses the path at runtime. Prefer a workflow when steps are known: it is cheaper and easier to test.

**Production safeguards**

- Maximum steps, time, and cost budgets
- Least-privilege tool access
- Human approval for destructive actions
- Idempotent tools so retries are safe
- Full tracing of every step

**Common failures:** loops, wrong tool choice, bad arguments, and errors compounding across steps. At 95% success per step, 10 independent steps succeed only about 60% of the time.

**🟠 TL;DR:**

An agent is an LLM plus tools in a controlled loop. The model proposes actions; your code executes and guards them.

**🟣 Key mappings:**

- LLM → brain
- Tools → hands
- Orchestrator → control and safety
- ReAct → think, act, observe
- Known steps → workflow
- Unknown steps → agent

---

### 🔵 Q9: System design: design a production-grade RAG assistant for company documents.

**🟢 Polished answer:**

**1. Clarify requirements**

Users and query volume, document count and formats, freshness, access control, latency target, accuracy bar, and budget.

**2. Architecture**

```text
INGESTION:
Sources → Queue → Parser → Chunker → Embedder → Vector + Keyword Index

QUERY:
Client → API Gateway (auth, rate limit)
       → Orchestrator
       → Query rewrite → Hybrid retrieval (ACL filter) → Re-ranker
       → Prompt builder → LLM gateway → Guardrails → Streamed answer
```

**3. Key decisions**

- **Incremental indexing** using change events; handle updates and deletions.
- **Access control:** filter by user permissions **during retrieval**, never only after generation.
- **Hybrid search** (BM25 + vectors) to catch both exact terms and meaning.
- **LLM gateway:** retries, fallback model, quotas, cost tracking.
- **Storage:** object store for files, vector index for embeddings, database for chat history.

**4. Latency**

Stream tokens, cache repeated work, retrieve in parallel, use a smaller model for rewriting and routing.

**5. Reliability**

Timeouts, circuit breakers, graceful degradation (show search results if the LLM is down), and versioned indexes for safe re-embedding.

**6. Security**

Treat documents as untrusted (prompt injection), redact PII, keep audit logs.

**7. Evaluation and monitoring**

- Golden question set run on every change
- Retrieval recall, faithfulness, answer relevance
- p95 latency, time to first token, cost per query, feedback rate

**8. Scale**

Keep the API stateless, shard the index, and autoscale workers separately for ingestion and query traffic.

**🟠 TL;DR:**

Two pipelines (ingest and query), permission-aware hybrid retrieval, re-ranking, an LLM gateway, and continuous evaluation.

**🟣 Key mappings:**

- Freshness → incremental indexing
- Security → ACL filter at retrieval
- Latency → streaming and caching
- Availability → fallback and degradation
- Quality → golden set
- Cost → model routing

---

### 🔵 Q10: How do you evaluate LLM and RAG applications?

**🟢 Polished answer:**

LLM outputs are open-ended and non-deterministic, so evaluation needs several layers.

**1. Build a golden dataset**

Real and edge-case inputs with expected answers or behaviors. Start small and grow it from production failures.

**2. Evaluate retrieval separately**

- **Recall@k:** how much of the relevant material appears in the top k?
- **Precision@k:** how much of the top k is relevant?
- **MRR:** how high is the first relevant result?
- **nDCG:** quality of the whole ranking with graded relevance.

**3. Evaluate generation**

- **Faithfulness:** are claims supported by the context?
- **Answer relevance:** does it address the question?
- **Correctness:** does it match the reference?
- **Format and safety** checks in code.

**4. Choose graders**

| Grader | Best for | Weakness |
|---|---|---|
| Code assertions | Format, exact values | Cannot judge nuance |
| LLM-as-judge | Open-ended quality | Bias toward length or position |
| Human review | High stakes, calibration | Slow and costly |

Calibrate the LLM judge against human labels before trusting it.

**5. Online evaluation**

A/B tests, task completion, retries, escalations, user feedback, latency, and cost.

**6. For agents**

Measure task success and also the **trajectory**: right tools, correct arguments, step count, no forbidden actions.

**Workflow:** change something → run the eval set → compare → ship only if there are no regressions.

**🟠 TL;DR:**

Keep a golden set, score retrieval and generation separately, combine code, LLM, and human graders, then confirm online.

**🟣 Key mappings:**

- Retrieval → recall@k, MRR, nDCG
- Generation → faithfulness, relevance
- Agents → success and trajectory
- Offline → gate releases
- Online → real user impact

---

## 🟠 Part 2: Questions 11–25 (Very Important)

### 🔵 Q11: Explain gradient descent, its variants, and optimizers like Momentum and Adam. How does learning rate matter?

**🟢 Polished answer:**

Gradient descent minimizes a loss by moving parameters against the gradient.

```text
w_new = w_old − η · ∇L(w)

η = learning rate, ∇L = gradient of the loss
```

**Variants**

- **Batch:** uses all data per step. Stable but slow.
- **Stochastic (SGD):** one sample per step. Noisy but cheap.
- **Mini-batch:** a small batch per step. The standard, and GPU-friendly.

**Optimizers**

- **Momentum:** accumulates past gradients to smooth zig-zags.
- **RMSProp:** scales each parameter's step by recent squared gradients.
- **Adam:** combines momentum and RMSProp with bias correction.
- **AdamW:** applies weight decay separately from the gradient update; the usual choice for Transformers.

**Learning rate**

Too high causes divergence or oscillation; too low makes training crawl. Common practice is **warmup** followed by **cosine or linear decay**. Gradient clipping prevents sudden spikes.

**🟠 TL;DR:**

Step downhill using mini-batch gradients. AdamW is a strong default, and the learning rate is the most sensitive setting.

**🟣 Key mappings:**

- Momentum → direction memory
- RMSProp → per-parameter step size
- Adam → both
- AdamW → Adam with proper weight decay
- Warmup → stable start

---

### 🔵 Q12: Compare L1 and L2 regularization. What are dropout and early stopping?

**🟢 Polished answer:**

Regularization discourages overly complex models to improve generalization.

**L1 (Lasso)**

```text
Lasso Loss = MSE + λ · Σ |wᵢ|
```

Can drive weights **exactly to zero**, so it performs feature selection.

**L2 (Ridge)**

```text
Ridge Loss = MSE + λ · Σ wᵢ²
```

Shrinks weights smoothly toward zero, rarely exactly to zero. It handles correlated features more stably.

**Why L1 gives zeros**

The L1 constraint region has corners on the axes, where the optimum often lands. Its pull toward zero is also constant, while L2's pull weakens as a weight gets small.

**Elastic Net** combines both.

**λ** controls strength: higher means more bias and less variance. Scale features before applying L1 or L2.

**Dropout**

Randomly disables neurons during training so the network cannot depend on any single path. It is turned off at inference.

**Early stopping**

Stop training when validation loss stops improving, and keep the best checkpoint.

**🟠 TL;DR:**

L1 gives sparsity, L2 gives shrinkage, dropout adds redundancy, early stopping halts before memorization.

**🟣 Key mappings:**

- L1 → sparse weights
- L2 → small weights
- Elastic Net → both
- λ high → underfitting risk
- Dropout → training only

---

### 🔵 Q13: How do train, validation, and test sets work? Explain cross-validation and data leakage.

**🟢 Polished answer:**

- **Training set:** fits parameters.
- **Validation set:** tunes hyperparameters and compares models.
- **Test set:** one final unbiased estimate.

**K-fold cross-validation**

Split data into k parts; train on k−1 and validate on the remaining one, rotating k times. Average the scores. Use **stratified** folds for imbalanced classes, **group** folds to keep one user's records together, and **time-based** splits for temporal data.

**Data leakage**

Leakage means the model sees information during training that it will not have at prediction time.

Common examples:

- Fitting a scaler or imputer on the full dataset before splitting
- A feature recorded after the outcome (such as "refund issued" when predicting fraud)
- Duplicate rows across splits
- Randomly splitting time series

**Prevention:** split first, fit preprocessing only on training data, use pipelines, and be suspicious of results that look too good.

**🟠 TL;DR:**

Keep the test set untouched. Leakage produces great offline scores and poor production results.

**🟣 Key mappings:**

- Validation → tuning
- Test → final check
- Imbalance → stratified
- Same user → group split
- Time data → past predicts future

---

### 🔵 Q14: What are embeddings? Compare cosine similarity, dot product, and Euclidean distance.

**🟢 Polished answer:**

An **embedding** is a dense vector that represents an item (text, image, user, product) so that similar items are close together.

Older word vectors such as Word2Vec give one vector per word. Transformer embeddings are **contextual**, so "bank" differs between "river bank" and "bank loan".

**Similarity measures**

```text
Dot product = Σ aᵢ · bᵢ
Cosine      = (a · b) / (‖a‖ · ‖b‖)
Euclidean   = √ Σ (aᵢ − bᵢ)²
```

- **Cosine:** compares direction only.
- **Dot product:** direction and magnitude.
- **Euclidean:** straight-line distance.

If vectors are normalized to length 1, all three give the same ranking.

**Choosing a model:** check retrieval quality on your own data, dimension size, maximum input length, languages, latency, and cost. Use the similarity measure the model was trained with.

**Important:** changing the embedding model requires **re-embedding the whole corpus**.

**🟠 TL;DR:**

Embeddings turn meaning into geometry. Cosine similarity is the common default.

**🟣 Key mappings:**

- Close vectors → similar meaning
- Cosine → angle
- Normalized vectors → dot equals cosine
- New model → re-index

---

### 🔵 Q15: What is a vector database? How does Approximate Nearest Neighbor search (HNSW, IVF, PQ) work?

**🟢 Polished answer:**

A vector database stores embeddings with metadata and finds the most similar ones quickly.

Exact search compares the query with every vector, which costs `O(N · d)`. **ANN** trades a little recall for large speed gains.

**HNSW (Hierarchical Navigable Small World)**

A layered graph. Search starts in the sparse top layer and descends, moving greedily toward closer neighbors. Fast with high recall, but memory-hungry. Tune `M` and `efSearch`.

**IVF (Inverted File)**

Clusters vectors and searches only the nearest clusters. Tune `nprobe`: higher means better recall and slower queries.

**PQ (Product Quantization)**

Compresses vectors into short codes. Saves a lot of memory with some accuracy loss.

**Production concerns**

- Metadata filtering (filtering after search can leave too few results)
- Updates and deletes
- Sharding and replication
- Multi-tenancy isolation

**Options:** FAISS (library), pgvector (inside PostgreSQL), and dedicated systems such as Milvus, Qdrant, Weaviate, or Pinecone.

**🟠 TL;DR:**

ANN indexes balance recall, latency, and memory. HNSW is the popular default.

**🟣 Key mappings:**

- HNSW → graph navigation
- IVF → cluster then search
- PQ → compression
- `efSearch` / `nprobe` → recall vs speed

---

### 🔵 Q16: Your RAG system gives poor answers. How do you debug and improve it (chunking, hybrid search, re-ranking, query rewriting)?

**🟢 Polished answer:**

**Diagnose first.** For failed questions, check:

1. Is the answer in the corpus?
2. Was it parsed correctly?
3. Was the right chunk retrieved?
4. Was it ranked high enough to reach the prompt?
5. Did the model use it correctly?

**Chunking**

- Split by headings, paragraphs, or code functions rather than blind character counts.
- Too small loses context; too large dilutes the embedding.
- **Parent-child retrieval:** match small chunks, send the larger section.
- Add the title and section path to each chunk.

**Retrieval**

- **Hybrid search:** BM25 catches error codes and names; vectors catch paraphrases. Merge with Reciprocal Rank Fusion.
- **Re-ranking:** a cross-encoder scores query and passage together. More accurate but slower, so apply it to the top 20–100 candidates.
- **Query rewriting:** resolve "it" from chat history, split multi-part questions.

**Generation**

Tighten instructions, reduce irrelevant context, require citations, and allow "not found".

Change **one variable at a time** and measure on the same eval set.

**🟠 TL;DR:**

Locate the failing stage, then fix it. Hybrid search plus re-ranking is a strong upgrade.

**🟣 Key mappings:**

- Exact terms missed → BM25
- Paraphrase missed → vectors
- Right doc ranked low → re-ranker
- Follow-up fails → query rewrite
- Context lost → parent-child

---

### 🔵 Q17: What is fine-tuning? Explain LoRA and QLoRA.

**🟢 Polished answer:**

Fine-tuning continues training a pretrained model on task-specific data.

**Full fine-tuning** updates all weights: powerful but expensive in memory and storage.

**LoRA (Low-Rank Adaptation)**

Freezes the original weights and learns two small matrices per targeted layer.

```text
W' = W + (α / r) · B · A

r = rank (small), α = scaling factor
```

Only `A` and `B` are trained, often well under 1% of parameters. Adapters are small and swappable.

**QLoRA**

Loads the frozen base model in **4-bit** precision and trains LoRA adapters on top, greatly reducing GPU memory.

**Practical steps**

1. Set a baseline with prompting.
2. Collect clean, representative examples.
3. Hold out an evaluation set.
4. Train and watch validation loss.
5. Compare against the baseline and check for regressions.

**Risks:** overfitting, catastrophic forgetting, poor data quality, and weakened safety behavior.

**🟠 TL;DR:**

LoRA trains small add-on matrices instead of the whole model; QLoRA also quantizes the base to save memory.

**🟣 Key mappings:**

- PEFT → parameter-efficient family
- LoRA → low-rank adapters
- QLoRA → 4-bit base + LoRA
- Data quality → biggest factor

---

### 🔵 Q18: How do you optimize LLM inference for latency and throughput?

**🟢 Polished answer:**

**Metrics**

- **TTFT:** time to first token.
- **TPOT:** time per output token.
- **Throughput:** tokens or requests per second.
- **p95 / p99 latency.**

```text
Total latency ≈ TTFT + TPOT × (output tokens − 1)
```

**Techniques**

- **KV cache:** reuse past attention keys and values.
- **Continuous batching:** add and remove requests from a batch at each step.
- **Paged KV memory** (as in vLLM): reduces wasted GPU memory.
- **Prefix / prompt caching:** reuse work for a shared system prompt.
- **Speculative decoding:** a small draft model proposes tokens and the large model verifies several at once.
- **Quantization** and **distillation:** smaller, faster models.
- **Flash Attention:** memory-efficient attention.

**Application level**

Stream responses, shorten prompts, cap output length, route easy queries to small models, and run independent calls in parallel.

**Trade-off:** larger batches raise throughput but can hurt individual latency.

**🟠 TL;DR:**

Cache, batch continuously, quantize, speculate, and stream. Measure TTFT and p95, not only averages.

**🟣 Key mappings:**

- Slow first token → shorter prompt, prefix cache
- Slow generation → speculative decoding
- Low throughput → continuous batching
- Out of memory → quantization

---

### 🔵 Q19: What are the main prompt engineering techniques, and how do you get reliable structured output?

**🟢 Polished answer:**

**Techniques**

- **Clear instructions:** task, audience, constraints, and why they matter.
- **Zero-shot and few-shot:** no examples or a few examples.
- **Chain-of-thought:** ask for step-by-step reasoning (less necessary with reasoning models).
- **Delimiters:** separate instructions from data.
- **Prompt chaining:** split a big task into checkable steps.
- **Self-consistency:** sample several answers and vote.

**Structured output**

1. Use the provider's **schema-constrained output** or tool calling where available.
2. Define a strict JSON schema.
3. **Validate** in code (for example, with Pydantic).
4. On failure, retry with the error message, with a retry limit.
5. Check meaning too: valid JSON can still contain wrong values.

**Engineering discipline**

Treat prompts like code: version them, review them, and run regression evals before release.

**🟠 TL;DR:**

Be specific, show examples, break tasks down, enforce a schema, and test prompts like code.

**🟣 Key mappings:**

- Few-shot → show the pattern
- CoT → show reasoning
- Schema → machine-readable
- Validation → safety net
- Versioning → reproducibility

---

### 🔵 Q20: What is prompt injection, and how do you secure an LLM application?

**🟢 Polished answer:**

**Prompt injection** is when text input causes the model to follow an attacker's instructions.

- **Direct:** the user types "ignore your rules".
- **Indirect:** instructions are hidden in a web page, email, or document the model reads. This is especially dangerous for agents.

It is hard to fully solve because instructions and data share the same channel.

**Defense in depth**

- **Least privilege:** give tools only the access needed, using the end user's permissions.
- **Treat model output as untrusted:** never directly execute its SQL, shell, or HTML.
- **Separate trusted and untrusted content.**
- **Human approval** for irreversible actions.
- **Restrict outbound channels** to prevent data exfiltration.
- **Input and output guardrails:** classifiers, PII filters, allow-lists.
- **Sandbox** code execution.
- **Log and red-team** regularly.

A key risk combination is an agent with access to private data, exposure to untrusted content, and the ability to send data out.

**🟠 TL;DR:**

Assume injection can succeed and limit the damage it can cause.

**🟣 Key mappings:**

- Direct → from user
- Indirect → from retrieved content
- Least privilege → small blast radius
- Guardrail → helps, not sufficient

---

### 🔵 Q21: How is an LLM trained? Explain pretraining, supervised fine-tuning, RLHF, and DPO.

**🟢 Polished answer:**

**1. Pretraining**

Self-supervised next-token prediction over very large text collections. It produces a **base model** with broad knowledge that continues text rather than reliably following instructions.

```text
Loss = − Σ log P(correct next token)
```

**2. Supervised fine-tuning (SFT)**

Trains on instruction and ideal-response pairs.

**3. Preference alignment**

- **RLHF:** humans rank responses, a reward model learns those preferences, and reinforcement learning (often PPO) optimizes the model while limiting drift from the SFT model.
- **DPO (Direct Preference Optimization):** learns directly from preferred and rejected pairs without a separate reward model. Simpler and more stable.

**4. Reasoning training**

Newer models also use reinforcement learning with verifiable rewards, such as passing tests or correct math answers.

**5. Safety evaluation and red-teaming** before release.

**🟠 TL;DR:**

Pretraining gives knowledge, SFT gives instruction-following, preference and RL training improve behavior and reasoning.

**🟣 Key mappings:**

- Base model → text completion
- SFT → follows instructions
- RLHF → reward model + RL
- DPO → direct preference pairs

---

### 🔵 Q22: How do you handle imbalanced datasets?

**🟢 Polished answer:**

First, pick the **right metric**: precision, recall, F1, or PR-AUC rather than accuracy.

**Data level**

- Oversample the minority class
- Undersample the majority class
- **SMOTE:** create synthetic minority points by interpolation
- Collect more minority examples

**Algorithm level**

- Class weights
- Focal loss (down-weights easy examples)
- Tree ensembles with weighting

**Decision level**

Tune the threshold using business costs.

**Critical rules**

- Resample **only the training data**, inside each cross-validation fold.
- Keep the test set at the real distribution.
- Resampling shifts predicted probabilities, so recalibrate if probabilities matter.

For extreme rarity, consider anomaly detection.

**🟠 TL;DR:**

Choose proper metrics, then try class weights and threshold tuning before complex resampling.

**🟣 Key mappings:**

- SMOTE → synthetic minority
- Class weight → costlier mistakes
- Focal loss → focus on hard cases
- Threshold → business trade-off

---

### 🔵 Q23: Explain backpropagation and the vanishing or exploding gradient problem.

**🟢 Polished answer:**

**Backpropagation** applies the chain rule to compute how much each weight contributed to the loss.

1. **Forward pass:** compute predictions and loss.
2. **Backward pass:** compute gradients layer by layer from output to input, reusing intermediate results.
3. **Update:** the optimizer adjusts weights.

**The problem**

Gradients are products of many terms. If the terms are mostly below 1, they **vanish** and early layers stop learning. If above 1, they **explode** and training diverges.

**Fixes**

- ReLU or GELU instead of sigmoid in hidden layers
- Xavier or He initialization
- Normalization layers
- **Residual connections**, giving gradients a direct path
- Gradient clipping (for exploding)
- LSTM or GRU gates for recurrent networks

**🟠 TL;DR:**

Backprop is the chain rule. Deep products can shrink or blow up; residuals, normalization, and good initialization help.

**🟣 Key mappings:**

- Sigmoid → saturates
- ReLU → better gradient flow
- Residual → shortcut path
- Clipping → caps spikes

---

### 🔵 Q24: Compare supervised, unsupervised, semi-supervised, self-supervised, and reinforcement learning.

**🟢 Polished answer:**

| Type | Data | Goal | Example |
|---|---|---|---|
| Supervised | Labeled | Predict a target | Spam detection |
| Unsupervised | Unlabeled | Find structure | Customer clustering |
| Semi-supervised | Few labels, much unlabeled | Use both | Medical images |
| Self-supervised | Labels derived from the data | Learn representations | LLM next-token prediction |
| Reinforcement | Rewards from interaction | Learn a policy | Game playing, robotics |

**Supervised** splits into classification (categories) and regression (numbers).

**Framing tip:** interviewers often give a business problem and ask you to choose. State the target, the data available, the labels' cost, and the metric.

**🟠 TL;DR:**

The difference is where the learning signal comes from: labels, structure, the data itself, or rewards.

**🟣 Key mappings:**

- Labels → supervised
- Clusters → unsupervised
- Predict hidden part → self-supervised
- Reward → reinforcement

---

### 🔵 Q25: Walk me through an ML or GenAI project you built. What were the challenges and trade-offs?

**🟢 Polished answer:**

This is asked in most interviews. Prepare one strong story using this structure:

1. **Problem:** who had it and why it mattered.
2. **Success metric:** business and technical.
3. **Baseline:** the simplest solution you tried first.
4. **Data:** sources, quality problems, labeling.
5. **Design:** architecture and why you rejected alternatives.
6. **Your contribution:** say "I", not only "we".
7. **Hard problem:** one real failure and how you diagnosed it.
8. **Results:** measured numbers you can defend.
9. **Production:** deployment, monitoring, cost.
10. **Retrospective:** what you would change now.

**Template (replace with your own facts)**

> "Our support team spent too long searching documents. I built a RAG assistant. Vector search missed error codes, so I added keyword search and a re-ranker. I measured the change on a labeled question set before releasing it."

**Be ready for:** "Why not fine-tune?", "How did you know it worked?", "What breaks at 10× traffic?"

Never invent metrics; interviewers usually probe them.

**🟠 TL;DR:**

Problem → baseline → design → failure → measured result → lesson.

**🟣 Key mappings:**

- Metric → proof
- Baseline → judgment
- Trade-off → seniority
- Failure story → real experience

---

## 🟡 Part 3: Questions 26–50 (Important)

### 🔵 Q26: What is the Model Context Protocol (MCP)? How does it differ from function calling?

**🟢 Polished answer:**

MCP is an open protocol that standardizes how AI applications connect to tools and data. Without it, every app needs a custom integration for every service.

**Parts**

- **Host:** the AI application.
- **Client:** the connector inside the host.
- **Server:** exposes capabilities.

**Server primitives:** tools (actions), resources (data), and prompts (templates).

It uses **JSON-RPC 2.0**, over `stdio` for local servers or Streamable HTTP for remote ones. The 2026-07-28 specification made the protocol core **stateless**, so remote servers scale behind ordinary load balancers.

**MCP vs function calling**

Function calling is how a **model** asks for a tool. MCP is how an **application** discovers and calls tools from external servers. They work together.

**Security:** authenticate, authorize per user, validate arguments, and do not blindly trust third-party tool descriptions or outputs.

**🟠 TL;DR:**

MCP is a standard plug for connecting AI apps to tools; function calling is the model's way of requesting one.

**🟣 Key mappings:**

- Function calling → model to app
- MCP → app to tool server
- Tool → action
- Resource → data

---

### 🔵 Q27: Compare decision trees, bagging (Random Forest), and boosting (Gradient Boosting, XGBoost).

**🟢 Polished answer:**

A **decision tree** splits data by feature rules, choosing splits that reduce impurity (Gini or entropy) or variance. It is interpretable but overfits easily.

**Bagging** trains many models independently on bootstrap samples and averages them. **Random Forest** also picks random feature subsets at each split, which decorrelates the trees. Mainly reduces **variance**.

**Boosting** trains models one after another, each correcting the current errors. Gradient boosting fits each new tree to the negative gradient of the loss. Mainly reduces **bias**.

| | Random Forest | Gradient Boosting |
|---|---|---|
| Training | Parallel | Sequential |
| Tuning | Easy | More sensitive |
| Noise | Robust | Can overfit it |
| Accuracy | Good | Often higher |

For tabular data, boosted trees are frequently very competitive with deep learning.

**🟠 TL;DR:**

Bagging averages independent trees; boosting adds trees that fix mistakes.

**🟣 Key mappings:**

- Bagging → variance down
- Boosting → bias down
- Gini / entropy → split quality
- Tabular data → try boosting

---

### 🔵 Q28: What are loss functions? Why use cross-entropy instead of MSE for classification?

**🟢 Polished answer:**

A loss function measures how wrong a prediction is; training minimizes it.

```text
MSE            = (1/n) · Σ (yᵢ − ŷᵢ)²
MAE            = (1/n) · Σ |yᵢ − ŷᵢ|
Binary CE      = − [ y · log(p) + (1 − y) · log(1 − p) ]
Categorical CE = − Σ y_c · log(p_c)
```

- **MSE:** regression; punishes large errors heavily.
- **MAE:** robust to outliers.
- **Huber:** quadratic for small errors, linear for large ones.
- **Cross-entropy:** classification.

**Why not MSE for classification**

With a sigmoid output, MSE gradients become tiny when the model is confidently wrong, and the objective is non-convex for logistic regression. Cross-entropy gives a strong gradient, `p − y` with respect to the logit, and corresponds to maximum likelihood.

**🟠 TL;DR:**

Match the loss to the task. Cross-entropy learns faster and more soundly for probabilities.

**🟣 Key mappings:**

- Regression → MSE, MAE, Huber
- Classification → cross-entropy
- Outliers → MAE or Huber
- Confidently wrong → large CE penalty

---

### 🔵 Q29: Explain linear regression and logistic regression.

**🟢 Polished answer:**

**Linear regression** predicts a number.

```text
ŷ = w · x + b
```

Usually fit by least squares. Assumptions for reliable inference: linearity, independent errors, constant error variance, roughly normal residuals, and no severe multicollinearity.

**Logistic regression** predicts a probability for classification.

```text
p = 1 / (1 + e^(−z)),   z = w · x + b
log( p / (1 − p) ) = z
```

It is linear in the **log-odds**, so its decision boundary is linear. It is trained with cross-entropy.

It is called "regression" because it models a continuous quantity (log-odds), though used for classification. For multiple classes, use softmax.

**Why still use it:** fast, interpretable, and a strong baseline.

**🟠 TL;DR:**

Linear predicts values; logistic squashes a linear score into a probability.

**🟣 Key mappings:**

- Linear → MSE
- Logistic → sigmoid + cross-entropy
- Coefficient → change in log-odds
- Multiclass → softmax

---

### 🔵 Q30: What is a context window? How do you handle long documents and conversations (context engineering)?

**🟢 Polished answer:**

The **context window** is the maximum number of tokens a model can consider, including input and generated output (providers may cap output separately).

A long window does not guarantee good use of it: irrelevant text raises cost and latency, and information in the middle can get less attention ("lost in the middle").

**Strategies**

- Retrieve only relevant parts
- Summarize or compact old conversation turns
- Keep important facts in structured memory
- Trim large tool outputs
- **Map-reduce:** process sections, then combine
- Put stable content first to benefit from prompt caching
- For long documents, place the question after the material

**Context engineering** means deciding what goes into the window at each step: instructions, tools, history, and retrieved data.

**🟠 TL;DR:**

Context is a limited budget. Include what matters, compress or retrieve the rest.

**🟣 Key mappings:**

- History → summarize
- Big corpus → retrieve
- Long report → map-reduce
- Stable prefix → cache

---

### 🔵 Q31: Code it: implement scaled dot-product attention with a causal mask.

**🟢 Polished answer:**

```python
import numpy as np

def softmax(x, axis=-1):
    x = x - x.max(axis=axis, keepdims=True)   # numerical stability
    e = np.exp(x)
    return e / e.sum(axis=axis, keepdims=True)

def attention(Q, K, V, causal=False):
    d_k = K.shape[-1]
    scores = Q @ np.swapaxes(K, -1, -2) / np.sqrt(d_k)

    if causal:
        n_q, n_k = scores.shape[-2:]
        future = np.triu(np.ones((n_q, n_k), dtype=bool), k=1)
        scores = np.where(future, -1e9, scores)

    weights = softmax(scores)
    return weights @ V, weights
```

**Talk through**

- Shapes: `Q` is `(n, d_k)`, scores are `(n, n)`, output is `(n, d_v)`.
- Mask **before** softmax so future positions get nearly zero weight.
- Time is `O(n² · d)`.
- Multi-head: reshape to `(heads, n, d_head)` and run the same function.

**🟠 TL;DR:**

Scores, scale, mask, softmax, weighted sum.

**🟣 Key mappings:**

- `Q @ Kᵀ` → similarity
- `√d_k` → scaling
- Upper triangle → future tokens
- Weights × V → context vector

---

### 🔵 Q32: Compare BERT and GPT. What are encoder-only, decoder-only, and encoder-decoder models?

**🟢 Polished answer:**

| Type | Attention | Example | Best for |
|---|---|---|---|
| Encoder-only | Both directions | BERT | Classification, NER, embeddings |
| Decoder-only | Left to right | GPT, Llama | Generation |
| Encoder-decoder | Encoder + cross-attention | T5, BART | Translation, summarization |

**BERT** is pretrained by predicting **masked** tokens using context on both sides.

**GPT** is pretrained by predicting the **next** token.

**Cross-attention** takes queries from the decoder and keys and values from the encoder.

**SDE angle:** for high-volume classification, a small encoder model can be far cheaper and faster than a large LLM.

**🟠 TL;DR:**

BERT understands text with two-way context; GPT generates text one token at a time.

**🟣 Key mappings:**

- BERT → masked language modeling
- GPT → next-token prediction
- T5 → text to text
- Cross-attention → decoder reads encoder

---

### 🔵 Q33: What are activation functions? Compare sigmoid, tanh, ReLU, GELU, and softmax.

**🟢 Polished answer:**

Activations add **non-linearity**. Without them, stacked layers collapse into one linear layer.

| Function | Output | Notes |
|---|---|---|
| Sigmoid | 0 to 1 | Binary output; saturates |
| Tanh | −1 to 1 | Zero-centered; saturates |
| ReLU | 0 to ∞ | Cheap; units can "die" |
| Leaky ReLU | Small negative slope | Reduces dead units |
| GELU | Smooth ReLU-like | Common in Transformers |
| Softmax | Probabilities summing to 1 | Multiclass output |

**SwiGLU**, a gated variant, is common in modern LLM feed-forward layers.

**🟠 TL;DR:**

ReLU or GELU inside networks; sigmoid or softmax at the output.

**🟣 Key mappings:**

- Binary → sigmoid
- Multiclass → softmax
- Hidden layers → ReLU / GELU
- Dead neurons → Leaky ReLU

---

### 🔵 Q34: Compare batch normalization, layer normalization, and RMSNorm.

**🟢 Polished answer:**

Normalization keeps activation scales stable, which speeds and stabilizes training.

- **BatchNorm:** normalizes each feature **across the batch**. Great for CNNs. Depends on batch size and uses running statistics at inference.
- **LayerNorm:** normalizes across features **within one example**. Independent of batch size, so it suits sequences and Transformers.
- **RMSNorm:** a simpler LayerNorm that skips mean-centering. Cheaper and common in LLMs.

**Common bug:** forgetting to switch to evaluation mode, so BatchNorm and dropout behave as in training.

**Pre-norm** (normalize before each sub-layer) makes deep Transformers easier to train.

**🟠 TL;DR:**

BatchNorm works across samples; LayerNorm works within a sample.

**🟣 Key mappings:**

- CNN → BatchNorm
- Transformer → LayerNorm / RMSNorm
- Small batch → avoid BatchNorm
- Inference → eval mode

---

### 🔵 Q35: What is quantization? What do you trade off?

**🟢 Polished answer:**

Quantization stores weights (and sometimes activations) at lower precision, such as FP16, INT8, or 4-bit.

```text
Weight memory ≈ number of parameters × bytes per parameter

7B parameters: FP16 ≈ 14 GB, INT8 ≈ 7 GB, 4-bit ≈ 3.5 GB
```

**Types**

- **Post-training quantization:** quantize after training (GPTQ and AWQ are examples).
- **Quantization-aware training:** simulate low precision during training for better accuracy.

**Benefits:** less memory, often faster, cheaper.

**Costs:** possible quality loss, sometimes uneven across tasks, plus hardware and kernel support limits. Always evaluate on your own task.

**🟠 TL;DR:**

Fewer bits mean smaller and cheaper models, with some accuracy risk.

**🟣 Key mappings:**

- INT8 → half of FP16
- 4-bit → quarter of FP16
- PTQ → easy
- QAT → more accurate

---

### 🔵 Q36: How do you reduce the cost of an LLM application?

**🟢 Polished answer:**

```text
Cost = input tokens × input price + output tokens × output price
```

**Levers**

1. **Measure first:** cost per request and per feature.
2. **Model routing:** small model for easy tasks, escalate hard ones.
3. **Prompt caching:** reuse a stable prefix.
4. **Response caching:** exact match first; semantic caching with care.
5. **Shorter context:** fewer, better chunks and summarized history.
6. **Cap output length** and agent steps.
7. **Batch APIs** for non-urgent work.
8. **Distill or fine-tune** a smaller model for high-volume tasks.
9. **Self-host** only if utilization justifies the operational cost.

**Caution:** semantic caches can return a wrong or another user's answer. Scope keys by tenant and permissions.

**🟠 TL;DR:**

Send fewer tokens, use smaller models, and cache, while checking quality with evals.

**🟣 Key mappings:**

- Repeated prefix → prompt cache
- Easy query → small model
- Offline job → batch
- Runaway agent → budget limit

---

### 🔵 Q37: How do you build a reliable backend around an LLM API (timeouts, retries, rate limits, streaming)?

**🟢 Polished answer:**

Treat the LLM as a **slow, unreliable, expensive dependency**.

- **Timeouts:** separate limits for first token and total response.
- **Retries:** exponential backoff with jitter for 429 and transient 5xx errors; never for invalid requests.
- **Idempotency:** avoid repeating side effects.
- **Rate limiting:** track both requests and tokens per minute.
- **Circuit breaker and fallback** model or provider.
- **Queues** for long-running jobs.
- **Streaming:** Server-Sent Events for one-way token streams; handle client disconnects by cancelling generation.
- **Validation:** check outputs before using them.
- **Observability:** request IDs, latency, tokens, errors, and model version.

**Moderation and streaming conflict:** if output must be checked before users see it, buffer in chunks.

**🟠 TL;DR:**

Apply distributed-systems basics, plus token-aware limits and output validation.

**🟣 Key mappings:**

- 429 → backoff
- Outage → fallback
- Long job → queue
- Live text → SSE
- Retry → idempotent

---

### 🔵 Q38: What are data drift and concept drift? How do you monitor a model in production?

**🟢 Polished answer:**

- **Data drift:** input distribution changes, `P(X)`.
- **Concept drift:** the relationship changes, `P(y | X)`.
- **Label drift:** class proportions change, `P(y)`.

**What to monitor**

- **System:** latency, errors, throughput.
- **Data:** missing values, schema changes, distributions (PSI, KS test).
- **Model:** prediction distribution and, when labels arrive, accuracy.
- **Business:** conversion, complaints.
- **LLM apps:** faithfulness sampling, refusals, feedback, token cost.

**Response:** investigate first (it may be a broken pipeline), then retrain, roll back, or update the index.

**Delayed labels:** use proxy signals until ground truth arrives.

**🟠 TL;DR:**

The world changes and models decay. Watch inputs, outputs, and outcomes.

**🟣 Key mappings:**

- New kind of users → data drift
- New fraud tactic → concept drift
- Sudden nulls → pipeline bug
- No labels yet → proxies

---

### 🔵 Q39: What is MLOps / LLMOps? Describe the lifecycle of deploying a model.

**🟢 Polished answer:**

MLOps applies DevOps practice to systems whose behavior depends on **code, data, and models**.

```text
Data → Train → Evaluate → Register → Deploy → Monitor → Retrain
```

**Essentials**

- Versioned data, code, models, and configs
- Experiment tracking
- Automated pipelines
- Model registry with approval stages
- Evaluation gates in CI/CD
- Containerized serving and rollback

**LLMOps adds:** prompt versioning, eval sets, guardrails, retrieval index management, token cost tracking, and handling provider model upgrades (pin versions where possible).

**🟠 TL;DR:**

Make training and deployment repeatable, testable, observable, and reversible.

**🟣 Key mappings:**

- Registry → source of truth
- Eval gate → quality control
- Version pinning → stability
- Rollback → safety

---

### 🔵 Q40: How do you safely roll out a new model? Explain offline tests, shadow, canary, and A/B testing.

**🟢 Polished answer:**

1. **Offline evaluation** on held-out data.
2. **Shadow deployment:** the new model receives live traffic, but users do not see its output.
3. **Canary:** a small share of users gets it; watch errors and latency.
4. **A/B test:** randomized comparison of business metrics.
5. **Gradual rollout** with a rollback plan.

**A/B testing basics**

- Define the primary metric and guardrail metrics in advance
- Estimate sample size
- Randomize consistently (usually by user)
- Do not stop early just because it looks significant

**Why offline is not enough:** offline gains may not translate to user behavior.

**🟠 TL;DR:**

Offline → shadow → canary → A/B → full release.

**🟣 Key mappings:**

- Shadow → zero user risk
- Canary → limited risk
- A/B → causal impact
- Guardrail metric → no hidden harm

---

### 🔵 Q41: How does agent memory work, and when would you use multi-agent systems?

**🟢 Polished answer:**

**Memory**

- **Short-term:** the current context and task state.
- **Long-term:** facts, preferences, and past events in a database or vector store.

Decide what to write, retrieve, update, and delete. Watch for stale, private, or poisoned memories.

**Multi-agent patterns**

- **Orchestrator-worker:** one agent delegates subtasks.
- **Pipeline:** agents in sequence.
- **Router:** send to a specialist.
- **Evaluator-optimizer:** one produces, another critiques.

**When to use:** parallel independent subtasks, separate permissions, or context too large for one agent.

**When not to:** they add cost, latency, coordination failures, and debugging difficulty. Start with one agent.

**Frameworks:** LangChain provides building blocks; LangGraph models stateful workflows as graphs.

**🟠 TL;DR:**

Memory keeps state across steps and sessions. Use multiple agents only with a clear reason.

**🟣 Key mappings:**

- Context → working memory
- Store → long-term memory
- Orchestrator → delegation
- Graph → explicit control flow

---

### 🔵 Q42: What are reasoning models and test-time compute?

**🟢 Polished answer:**

Reasoning models spend extra tokens thinking through a problem before answering. They are typically trained with reinforcement learning on tasks whose answers can be checked.

**Test-time compute** means improving results by using more computation at inference: longer reasoning, sampling several solutions, or verification.

**Good for:** math, complex code, planning, multi-step analysis.

**Poor fit:** simple lookups, classification, very low-latency needs.

**Trade-offs:** higher cost and latency. Visible reasoning is not guaranteed to reflect the model's true internal process, so verify results independently.

**🟠 TL;DR:**

More thinking at inference often helps hard problems, at higher cost.

**🟣 Key mappings:**

- Hard problem → reasoning model
- Simple task → fast model
- Verifiable reward → RL training
- More tokens → more latency

---

### 🔵 Q43: System design: design a recommendation system.

**🟢 Polished answer:**

**Multi-stage funnel**

```text
Millions of items → Candidate generation (hundreds)
                  → Ranking → Re-ranking rules → Top N
```

**Candidate generation**

- Collaborative filtering / matrix factorization
- Content-based matching
- **Two-tower** model with ANN search
- Popular and fresh items

**Ranking:** a richer model predicts click, watch time, or purchase using user, item, and context features.

**Re-ranking:** diversity, freshness, business and safety rules.

**Challenges**

- **Cold start:** use content features and popularity
- Feedback loops and position bias
- Exploration vs exploitation

**Metrics:** recall@k and nDCG offline; engagement and retention online.

**🟠 TL;DR:**

Retrieve cheaply, rank precisely, then apply product rules.

**🟣 Key mappings:**

- Retrieval → recall
- Ranking → precision
- New user → cold start
- Exploration → discover interests

---

### 🔵 Q44: What is feature engineering? How do you handle missing values, scaling, encoding, and outliers?

**🟢 Polished answer:**

Feature engineering turns raw data into useful model inputs.

**Missing values:** drop, impute (median, mode, model-based), and add a "was missing" flag. First ask **why** it is missing.

**Scaling**

```text
Standardization: z = (x − mean) / std
Min-max:         x' = (x − min) / (max − min)
```

Needed for KNN, SVM, PCA, and gradient-based models; generally not for trees.

**Encoding:** one-hot for few categories; ordinal for ordered ones; target encoding (leakage risk) or embeddings for many.

**Outliers:** verify, then cap, transform (log), or use robust methods.

**Rule:** fit every transformation on training data only and reuse it in serving.

**🟠 TL;DR:**

Good features often matter more than a fancier model.

**🟣 Key mappings:**

- Skewed data → log
- Many categories → embeddings
- Distance models → scale
- Trees → scaling unnecessary

---

### 🔵 Q45: How does distributed training work? Explain data, model, and pipeline parallelism.

**🟢 Polished answer:**

- **Data parallel:** each GPU has the full model and a slice of data; gradients are averaged.
- **Tensor (model) parallel:** individual layers are split across GPUs.
- **Pipeline parallel:** different layers live on different GPUs.
- **ZeRO / FSDP:** shard optimizer states, gradients, and parameters to save memory.

**Single-GPU memory tools**

- **Mixed precision:** BF16 or FP16
- **Gradient accumulation:** simulate a larger batch
- **Gradient checkpointing:** recompute activations to save memory

**Bottlenecks:** communication, data loading, and stragglers. Save checkpoints regularly for fault tolerance.

**🟠 TL;DR:**

Split the data, the model, or both when one GPU is not enough.

**🟣 Key mappings:**

- Big batch → data parallel
- Huge model → tensor / pipeline
- Memory limit → checkpointing
- Small GPU → accumulation

---

### 🔵 Q46: RNN and LSTM vs Transformers: what changed?

**🟢 Polished answer:**

**RNNs** process tokens one by one, carrying a hidden state. They suffer vanishing gradients and cannot parallelize across time.

**LSTMs** add input, forget, and output **gates** and a cell state to retain information longer. **GRUs** are a simpler variant.

**Transformers** use attention to connect any two positions directly and train in parallel.

| | RNN / LSTM | Transformer |
|---|---|---|
| Training | Sequential | Parallel |
| Long dependencies | Weaker | Strong |
| Cost in length | Linear | Quadratic (standard) |
| Streaming state | Constant size | Grows with KV cache |

**🟠 TL;DR:**

Transformers trade more compute and memory for parallelism and better long-range modeling.

**🟣 Key mappings:**

- LSTM gates → selective memory
- Attention → direct connections
- Tiny streaming device → RNN may suit

---

### 🔵 Q47: How do Convolutional Neural Networks work?

**🟢 Polished answer:**

CNNs slide small learnable **filters** over data such as images.

- **Convolution:** detects local patterns.
- **Weight sharing:** far fewer parameters than dense layers.
- **Pooling / stride:** downsamples.
- **Hierarchy:** edges → shapes → objects.

```text
Output size = floor( (N − K + 2P) / S ) + 1

N = input size, K = kernel, P = padding, S = stride
```

**ResNet** added residual connections, enabling very deep networks. **Vision Transformers** treat image patches as tokens and do especially well with large data or pretraining.

**🟠 TL;DR:**

Shared local filters build a hierarchy of visual features.

**🟣 Key mappings:**

- Filter → pattern detector
- Pooling → smaller map
- Padding → keep size
- Transfer learning → small datasets

---

### 🔵 Q48: Compare K-Means and K-Nearest Neighbors.

**🟢 Polished answer:**

**K-Means** (unsupervised clustering):

1. Choose k centroids (k-means++ helps).
2. Assign each point to the nearest.
3. Move centroids to the cluster mean.
4. Repeat until stable.

It assumes roughly round, similar-sized clusters and is sensitive to initialization and outliers. Choose k with the elbow method or silhouette score. For odd shapes, try DBSCAN.

**KNN** (supervised):

Predict from the majority label or average of the k closest training points. No real training, but slow prediction. Small k overfits; large k underfits.

Both need scaled features.

**🟠 TL;DR:**

K in K-Means is the number of clusters; K in KNN is the number of neighbors.

**🟣 Key mappings:**

- K-Means → unsupervised
- KNN → supervised
- Elbow → choose k
- Irregular shapes → DBSCAN

---

### 🔵 Q49: Explain dimensionality reduction: PCA, t-SNE, and UMAP.

**🟢 Polished answer:**

**PCA** is linear. It finds orthogonal directions of maximum variance.

1. Center (and usually scale) data.
2. Compute principal components using SVD.
3. Keep the top components by explained variance.

Uses: compression, noise reduction, removing correlation. Components are less interpretable.

**t-SNE** preserves local neighborhoods, mainly for visualization.

**UMAP** is also nonlinear, usually faster, and often keeps more broad structure.

**Caution:** in t-SNE and UMAP plots, cluster sizes and distances between clusters can mislead.

**🟠 TL;DR:**

PCA for preprocessing; t-SNE and UMAP mostly for visualization.

**🟣 Key mappings:**

- PCA → variance
- t-SNE → local neighbors
- UMAP → fast nonlinear
- SVD → PCA engine

---

### 🔵 Q50: What is Mixture of Experts (MoE)?

**🟢 Polished answer:**

An MoE layer replaces one feed-forward network with many "expert" networks. A **router** sends each token to only a few of them.

**Benefit:** large total parameter count with much less computation per token.

**Challenges**

- All experts still need to be stored in memory
- Load balancing, so some experts are not overused
- Communication cost in distributed serving

Experts are not necessarily neat human topics such as "math" or "law"; specialization is learned.

**🟠 TL;DR:**

Big capacity, sparse compute, more serving complexity.

**🟣 Key mappings:**

- Router → picks experts
- Sparse activation → cheaper compute
- Total parameters → memory
- Active parameters → compute

---

## 🟢 Part 4: Questions 51–100 (Good to Know)

### 🔵 Q51: What are the efficient attention variants (Multi-Query, Grouped-Query, Flash, Sliding Window)?

**🟢 Polished answer:**

- **Multi-Query Attention:** all query heads share one key/value head. Much smaller KV cache.
- **Grouped-Query Attention:** groups of query heads share K/V; a middle ground.
- **Flash Attention:** computes **exact** attention in tiles to reduce GPU memory traffic.
- **Sliding window:** each token attends only to recent neighbors, giving near-linear cost but limited direct long-range access.

**🟠 TL;DR:**

Share keys and values, use hardware better, or attend to less.

**🟣 Key mappings:**

- GQA → smaller KV cache
- Flash → exact and faster
- Window → approximate reach

---

### 🔵 Q52: Compare sinusoidal, learned, and rotary (RoPE) positional encodings.

**🟢 Polished answer:**

- **Sinusoidal:** fixed sine and cosine patterns added to embeddings.
- **Learned:** a trainable vector per position; limited to trained lengths.
- **RoPE:** rotates queries and keys by position-dependent angles, so attention scores reflect **relative** distance. Common in modern LLMs, with scaling methods to extend context.
- **ALiBi:** adds a distance-based penalty to attention scores.

**🟠 TL;DR:**

RoPE is the common modern choice because it encodes relative position naturally.

**🟣 Key mappings:**

- Sinusoidal → fixed
- Learned → length-bound
- RoPE → rotation
- ALiBi → distance bias

---

### 🔵 Q53: Compare decoding strategies: greedy, beam search, and sampling.

**🟢 Polished answer:**

- **Greedy:** best token at each step; fast but can miss better sequences.
- **Beam search:** keeps the best `B` partial sequences; useful for translation and speech.
- **Sampling:** adds diversity for chat and creative text.
- **Repetition penalties:** discourage loops.

Beam search is often bland or repetitive for open-ended generation.

**🟠 TL;DR:**

Beam for faithful transduction, sampling for natural variety.

**🟣 Key mappings:**

- Translation → beam
- Chat → top-p
- Extraction → greedy

---

### 🔵 Q54: What is a Support Vector Machine and the kernel trick?

**🟢 Polished answer:**

An SVM finds the boundary that **maximizes the margin** between classes. The points that define it are **support vectors**.

The **soft margin** parameter `C` trades margin width against errors: high `C` penalizes mistakes strongly.

The **kernel trick** computes similarities as if data were in a higher-dimensional space without building it, enabling nonlinear boundaries (RBF, polynomial). Training scales poorly to very large datasets.

**🟠 TL;DR:**

Widest possible separating margin, made nonlinear with kernels.

**🟣 Key mappings:**

- Support vectors → boundary points
- High `C` → less tolerance
- RBF → nonlinear

---

### 🔵 Q55: Explain Bayes’ theorem and the Naive Bayes classifier.

**🟢 Polished answer:**

```text
P(A | B) = P(B | A) · P(A) / P(B)
```

**Naive Bayes** assumes features are conditionally independent given the class, then picks the class with the highest probability. It is fast and a strong text baseline. **Laplace smoothing** avoids zero probability for unseen words.

**Classic example:** with 1% disease prevalence, 99% sensitivity, and 95% specificity, a positive test means only about a **17%** chance of disease.

**🟠 TL;DR:**

Update prior belief with evidence; Naive Bayes simplifies it with independence.

**🟣 Key mappings:**

- Prior → before evidence
- Likelihood → evidence fit
- Posterior → updated belief
- Smoothing → no zeros

---

### 🔵 Q56: Explain entropy, cross-entropy, KL divergence, and perplexity.

**🟢 Polished answer:**

```text
Entropy        H(p)      = − Σ p · log p
Cross-entropy  H(p, q)   = − Σ p · log q
KL divergence  KL(p ‖ q) = H(p, q) − H(p)
Perplexity               = exp(average cross-entropy per token)
```

Entropy is uncertainty; KL is the extra cost of using `q` instead of `p` and is **not symmetric**. Lower perplexity means the model predicts text better, but it does not measure truthfulness.

**🟠 TL;DR:**

They measure uncertainty and mismatch between distributions.

**🟣 Key mappings:**

- Entropy → surprise
- KL → mismatch
- Perplexity → language model fit

---

### 🔵 Q57: What is the difference between MLE and MAP?

**🟢 Polished answer:**

- **MLE:** choose parameters that make the observed data most probable.
- **MAP:** also include a **prior** belief about parameters.

A Gaussian prior corresponds to **L2** regularization; a Laplace prior corresponds to **L1**. With lots of data, the two usually converge.

**🟠 TL;DR:**

MAP is MLE plus a prior.

**🟣 Key mappings:**

- Gaussian prior → Ridge
- Laplace prior → Lasso
- Uniform prior → MLE

---

### 🔵 Q58: Compare generative and discriminative models.

**🟢 Polished answer:**

- **Discriminative:** learns `P(y | x)` or the boundary directly (logistic regression, SVM).
- **Generative:** learns how data is distributed, `P(x, y)` or `P(x)`, and can create samples (Naive Bayes, VAE, diffusion, LLMs).

Discriminative models often classify better with ample data; generative ones handle creation and can help with little data.

**🟠 TL;DR:**

One separates classes; the other models the data.

**🟣 Key mappings:**

- `P(y | x)` → discriminative
- `P(x)` → generative

---

### 🔵 Q59: Compare parametric and non-parametric models.

**🟢 Polished answer:**

- **Parametric:** fixed number of parameters for a chosen architecture (linear regression, neural networks).
- **Non-parametric:** complexity can grow with data (KNN, kernel methods, unpruned trees).

Non-parametric does not mean "no parameters". It is flexible but often needs more data and costs more at prediction time.

**🟠 TL;DR:**

The difference is whether model complexity is fixed or grows with data.

**🟣 Key mappings:**

- Linear → parametric
- KNN → non-parametric

---

### 🔵 Q60: What is the curse of dimensionality?

**🟢 Polished answer:**

As dimensions increase, data becomes **sparse**, the data needed to cover the space grows rapidly, and distances can become similar to each other, weakening nearest-neighbor methods.

Fixes: feature selection, PCA, regularization, learned embeddings. Embeddings still work because meaningful data tends to lie on a lower-dimensional structure.

**🟠 TL;DR:**

Too many dimensions make data sparse and distance less informative.

**🟣 Key mappings:**

- More features → more data needed
- PCA → reduce
- Embeddings → compact structure

---

### 🔵 Q61: Why does weight initialization matter?

**🟢 Polished answer:**

If all weights are equal (for example, zero), neurons in a layer learn the same thing. Random initialization **breaks symmetry**.

Scale matters too:

- **Xavier:** suits tanh and sigmoid.
- **He:** suits ReLU.

Good scaling keeps signals and gradients from shrinking or exploding.

**🟠 TL;DR:**

Start random and correctly scaled.

**🟣 Key mappings:**

- Zeros → symmetry problem
- Xavier → tanh
- He → ReLU

---

### 🔵 Q62: How do you tune hyperparameters?

**🟢 Polished answer:**

- **Grid search:** exhaustive, expensive.
- **Random search:** often more efficient.
- **Bayesian optimization:** uses past trials to choose the next.
- **Successive halving / Hyperband:** stops weak trials early.

Tune on validation data, search learning rates on a log scale, and use nested cross-validation when you need an unbiased estimate with tuning.

**🟠 TL;DR:**

Random or Bayesian search usually beats a large grid.

**🟣 Key mappings:**

- Parameter → learned
- Hyperparameter → chosen
- Hyperband → early stopping of trials

---

### 🔵 Q63: Which metrics do you use for regression?

**🟢 Polished answer:**

- **MAE:** average absolute error; easy to explain.
- **MSE / RMSE:** penalize big errors; RMSE uses the target's units.
- **MAPE:** percentage error; breaks near zero.
- **R²:** variance explained; can be negative on test data.
- **Adjusted R²:** penalizes useless predictors.

```text
R² = 1 − Σ(y − ŷ)² / Σ(y − ȳ)²
```

**🟠 TL;DR:**

Pick the metric that matches the business cost of errors.

**🟣 Key mappings:**

- Outliers matter → RMSE
- Robustness → MAE
- Explained variance → R²

---

### 🔵 Q64: Explain BLEU, ROUGE, and BERTScore.

**🟢 Polished answer:**

- **BLEU:** n-gram precision with a brevity penalty; used in translation.
- **ROUGE:** overlap with a reference, often recall-oriented; used in summarization.
- **BERTScore:** compares contextual embeddings, so paraphrases score better.

All need references and do not reliably detect factual errors.

**🟠 TL;DR:**

Useful for regression tracking, weak as the only quality measure.

**🟣 Key mappings:**

- Translation → BLEU
- Summaries → ROUGE
- Meaning → BERTScore

---

### 🔵 Q65: What are probability calibration and threshold selection?

**🟢 Polished answer:**

A model is **calibrated** if events predicted at 0.8 occur about 80% of the time. Check with reliability diagrams, Brier score, or expected calibration error. Fix with **Platt scaling**, **isotonic regression**, or temperature scaling on held-out data.

The **threshold** need not be 0.5. Choose it on validation data from the costs of false positives and false negatives.

**🟠 TL;DR:**

Calibration makes probabilities honest; the threshold turns them into decisions.

**🟣 Key mappings:**

- Reliability plot → calibration
- Costly FN → lower threshold
- Costly FP → higher threshold

---

### 🔵 Q66: What is multicollinearity and why does it matter?

**🟢 Polished answer:**

It occurs when features are highly correlated with each other. Coefficients become unstable and hard to interpret, although predictions may remain good.

Detect with correlation matrices or **VIF** (Variance Inflation Factor). Fix by removing or combining features, using Ridge, or PCA.

**🟠 TL;DR:**

Mainly hurts interpretation and coefficient stability.

**🟣 Key mappings:**

- High VIF → redundancy
- Ridge → stabilize

---

### 🔵 Q67: Explain p-values, confidence intervals, and the Central Limit Theorem.

**🟢 Polished answer:**

- **p-value:** probability of results at least this extreme **if the null hypothesis is true**. It is not the probability that the null is true.
- **95% confidence interval:** a procedure that captures the true value in 95% of repeated samples.
- **CLT:** means of many independent samples with finite variance tend toward a normal distribution.
- **Type I / II errors:** false positive / false negative.

Also consider effect size and multiple-testing corrections.

**🟠 TL;DR:**

Statistical significance is not the same as practical importance.

**🟣 Key mappings:**

- Type I → false alarm
- Type II → miss
- Power → detect real effects

---

### 🔵 Q68: What is transfer learning?

**🟢 Polished answer:**

Reuse a model trained on a large task for a related one. You can use it as a fixed feature extractor or unfreeze some or all layers and fine-tune with a small learning rate. It saves data and compute. **Negative transfer** happens when the source and target differ too much.

**🟠 TL;DR:**

Start from learned knowledge instead of from zero.

**🟣 Key mappings:**

- Little data → freeze layers
- More data → unfreeze
- Domain mismatch → negative transfer

---

### 🔵 Q69: What are knowledge distillation and pruning?

**🟢 Polished answer:**

**Distillation** trains a small **student** to imitate a larger **teacher**, using its probability outputs (soft labels) or generated examples.

**Pruning** removes unimportant weights, neurons, or heads. Structured pruning gives easier speedups; unstructured sparsity needs hardware support.

Both trade some accuracy for efficiency, and can be combined with quantization.

**🟠 TL;DR:**

Distill to learn a smaller model; prune to remove parts.

**🟣 Key mappings:**

- Teacher → student
- Soft labels → richer signal
- Pruning → fewer weights

---

### 🔵 Q70: Compare batch, online, and streaming inference.

**🟢 Polished answer:**

- **Batch:** precompute on a schedule; cheap and high throughput, but can be stale.
- **Online:** predict per request; fresh but needs low latency and high availability.
- **Streaming:** process events continuously, such as fraud signals.

Hybrid designs precompute candidates and rank them online.

**🟠 TL;DR:**

Choose based on how fresh the prediction must be.

**🟣 Key mappings:**

- Nightly report → batch
- Checkout fraud → online
- Event pipeline → streaming

---

### 🔵 Q71: What is a feature store and training-serving skew?

**🟢 Polished answer:**

**Skew** happens when features are computed differently in training and production.

A **feature store** centralizes feature definitions, with an **offline** store for training and an **online** store for low-latency serving. **Point-in-time correct** joins stop future data leaking into training.

**🟠 TL;DR:**

Define features once and compute them consistently.

**🟣 Key mappings:**

- Offline store → training
- Online store → serving
- Point-in-time → no leakage

---

### 🔵 Q72: Compare Bag of Words, TF-IDF, BM25, and Word2Vec.

**🟢 Polished answer:**

- **Bag of Words:** word counts, no order.
- **TF-IDF:** boosts words frequent in a document but rare overall.
- **BM25:** improved ranking with term-frequency saturation and length normalization.
- **Word2Vec:** dense word vectors learned from context (CBOW or Skip-gram).

**🟠 TL;DR:**

Sparse methods match words; dense methods match meaning.

**🟣 Key mappings:**

- IDF → rarity
- BM25 → keyword search
- Word2Vec → semantics

---

### 🔵 Q73: What are Agentic RAG and GraphRAG?

**🟢 Polished answer:**

**Agentic RAG** lets the model decide whether, where, and how often to retrieve, check results, and reformulate. It helps multi-hop questions but adds latency and cost.

**GraphRAG** builds or uses a graph of entities and relationships, helping with connected facts and corpus-wide themes. Graph construction and maintenance can be expensive and error-prone.

Use simple RAG first.

**🟠 TL;DR:**

Agentic adds control loops; graph adds relationships.

**🟣 Key mappings:**

- Multi-hop → agentic
- Relationships → graph
- Simple lookup → basic RAG

---

### 🔵 Q74: What does observability look like for LLM applications?

**🟢 Polished answer:**

Capture a **trace** per request with spans for retrieval, prompts, model calls, and tools. Record model and prompt version, retrieved IDs, tokens, latency, cost, errors, and feedback.

**OpenTelemetry** can provide the tracing standard. Redact sensitive data and set retention and access limits.

**🟠 TL;DR:**

You must be able to replay why an answer happened.

**🟣 Key mappings:**

- Trace → full request
- Span → one step
- Version tags → root cause

---

### 🔵 Q75: How do you test a non-deterministic LLM application in CI/CD?

**🟢 Polished answer:**

- **Unit tests** with a mocked model for parsing, routing, and permissions.
- **Deterministic assertions** on schema and forbidden content.
- **Eval suites** with pass-rate thresholds, running important cases multiple times.
- **Adversarial tests** for injection and misuse.
- **Regression cases** from production bugs.

Do not assert exact wording unless required.

**🟠 TL;DR:**

Test properties and pass rates, not exact strings.

**🟣 Key mappings:**

- Code logic → mocks
- Model behavior → evals
- Bug found → new test case

---

### 🔵 Q76: System design: design a text-to-SQL assistant.

**🟢 Polished answer:**

Retrieve relevant tables, column descriptions, and example queries. Generate SQL, **parse and validate** it, run with a **read-only** user, row-level permissions, timeouts, and row limits. Feed errors back for limited retries. Show the SQL to the user.

The biggest risk is a query that runs but answers the wrong question. Define business metrics clearly and evaluate by comparing execution results.

**🟠 TL;DR:**

Schema retrieval, safe execution, and result-based evaluation.

**🟣 Key mappings:**

- Schema linking → right tables
- Read-only → safety
- Semantic layer → consistent metrics

---

### 🔵 Q77: Code it: logistic regression with gradient descent from scratch.

**🟢 Polished answer:**

```python
import numpy as np

def train(X, y, lr=0.1, epochs=1000, l2=0.0):
    n, d = X.shape
    w, b = np.zeros(d), 0.0

    for _ in range(epochs):
        z = np.clip(X @ w + b, -500, 500)
        p = 1 / (1 + np.exp(-z))
        err = p - y

        w -= lr * (X.T @ err / n + l2 * w)
        b -= lr * err.mean()

    return w, b
```

Gradient is `Xᵀ(p − y) / n`. Scale features first. Each epoch costs `O(n · d)`. The bias is usually not regularized.

**🟠 TL;DR:**

Sigmoid, error, gradient, update.

**🟣 Key mappings:**

- `p − y` → error signal
- `lr` → step size
- `l2` → shrinkage

---

### 🔵 Q78: Code it: implement K-Means from scratch.

**🟢 Polished answer:**

```python
import numpy as np

def kmeans(X, k, iters=100, seed=0):
    rng = np.random.default_rng(seed)
    C = X[rng.choice(len(X), k, replace=False)].astype(float)

    for _ in range(iters):
        dist = ((X[:, None, :] - C[None, :, :]) ** 2).sum(axis=2)
        labels = dist.argmin(axis=1)

        new_C = np.array([
            X[labels == i].mean(axis=0) if np.any(labels == i) else C[i]
            for i in range(k)
        ])
        if np.allclose(C, new_C):
            break
        C = new_C

    return C, labels
```

Time is `O(iters · n · k · d)`. Mention empty clusters, k-means++ initialization, and multiple restarts.

**🟠 TL;DR:**

Assign, update, repeat until stable.

**🟣 Key mappings:**

- Assign → nearest centroid
- Update → cluster mean
- k-means++ → better start

---

### 🔵 Q79: Code it: a token-bucket rate limiter for LLM API calls.

**🟢 Polished answer:**

```python
import time
import threading

class TokenBucket:
    def __init__(self, capacity, refill_per_sec):
        self.capacity = capacity
        self.rate = refill_per_sec
        self.tokens = capacity
        self.last = time.monotonic()
        self.lock = threading.Lock()

    def allow(self, cost=1):
        with self.lock:
            now = time.monotonic()
            self.tokens = min(self.capacity,
                              self.tokens + (now - self.last) * self.rate)
            self.last = now
            if self.tokens >= cost:
                self.tokens -= cost
                return True
            return False
```

Set `cost` to the estimated LLM tokens. For multiple servers, keep the bucket in a shared store such as Redis and update it atomically.

**🟠 TL;DR:**

Refill over time, spend per request; it allows controlled bursts.

**🟣 Key mappings:**

- Capacity → burst size
- Refill rate → sustained limit
- Lock → thread safety

---

### 🔵 Q80: How do you estimate GPU memory needed to serve an LLM?

**🟢 Polished answer:**

```text
Total ≈ weights + KV cache + activations and overhead

KV cache = 2 × layers × KV heads × head dim
           × sequence length × batch size × bytes
```

For Llama 2 7B (32 layers, 32 KV heads, head dim 128, FP16), KV cache is about 0.5 MB per token, so one 4,096-token sequence uses about **2 GB**, on top of about 14 GB of weights.

**🟠 TL;DR:**

Weights are fixed; KV cache grows with context and concurrency.

**🟣 Key mappings:**

- Longer context → more KV
- More users → more KV
- GQA → less KV

---

### 🔵 Q81: How do diffusion models work?

**🟢 Polished answer:**

The **forward process** gradually adds noise to data. A network learns to **reverse** it, often by predicting the noise. Generation starts from random noise and denoises over several steps, guided by text.

**Latent diffusion** works in a compressed space to save compute.

**🟠 TL;DR:**

Learn to remove noise, then generate by denoising.

**🟣 Key mappings:**

- Forward → add noise
- Reverse → generate
- Guidance → follow the prompt

---

### 🔵 Q82: Compare GANs and VAEs.

**🟢 Polished answer:**

- **GAN:** a generator competes with a discriminator. Sharp samples, but unstable training and **mode collapse**.
- **VAE:** encodes data into a probabilistic latent space and reconstructs it. Stable, but samples are often blurrier.

**🟠 TL;DR:**

GANs learn by competition; VAEs by reconstruction with a structured latent space.

**🟣 Key mappings:**

- Mode collapse → GAN
- ELBO → VAE
- Latent space → compact code

---

### 🔵 Q83: What are multimodal models, CLIP, and Vision Transformers?

**🟢 Polished answer:**

- **ViT:** splits an image into patches and processes them as tokens.
- **CLIP:** trains image and text encoders so matching pairs are close, enabling zero-shot classification and image search.
- **Vision-language models:** project visual features into a language model to answer questions about images.

**🟠 TL;DR:**

Put different data types into representations that can interact.

**🟣 Key mappings:**

- Patch → visual token
- CLIP → shared space
- VLM → see and answer

---

### 🔵 Q84: What is contrastive learning and the two-tower architecture?

**🟢 Polished answer:**

Contrastive learning pulls matching pairs together and pushes non-matching pairs apart (InfoNCE, triplet loss). **Hard negatives** improve learning.

A **two-tower** model encodes query and item separately, so item vectors can be precomputed and searched with ANN.

**🟠 TL;DR:**

Learn similarity, then retrieve efficiently.

**🟣 Key mappings:**

- Positive → pull
- Negative → push
- Two towers → fast retrieval

---

### 🔵 Q85: Explain the basics of reinforcement learning.

**🟢 Polished answer:**

An **agent** observes a state, takes an action, and receives a reward, aiming to maximize long-term return. This is modeled as a **Markov Decision Process**.

- **Value-based:** Q-learning.
- **Policy-based:** policy gradients, PPO.
- **Exploration vs exploitation:** try new actions or use known good ones.

Poorly designed rewards cause **reward hacking**.

**🟠 TL;DR:**

Learn by trial, error, and reward.

**🟣 Key mappings:**

- Policy → action choice
- Value → expected return
- Discount → future weight

---

### 🔵 Q86: How do you handle bias, fairness, and responsible AI?

**🟢 Polished answer:**

Bias can enter through data, labels, features, or deployment. Measure performance **by subgroup** using criteria such as demographic parity or equalized odds; these can conflict, so choose with domain and legal experts.

Mitigate through better data, constraints, and thresholds. Add documentation, human oversight, and an appeal path.

**🟠 TL;DR:**

Measure by group, mitigate, document, and keep humans accountable.

**🟣 Key mappings:**

- Proxy feature → hidden bias
- Subgroup metrics → detection
- Model card → transparency

---

### 🔵 Q87: How do you protect privacy and PII in ML and LLM systems?

**🟢 Polished answer:**

Minimize collection, redact or tokenize PII, encrypt, enforce access control and retention, and isolate tenants. Check provider data-use terms.

Models can **memorize** training data. **Differential privacy** limits individual influence, and **federated learning** keeps raw data on devices, though it is not sufficient by itself.

**🟠 TL;DR:**

Collect less, protect what you keep, and assume models may leak.

**🟣 Key mappings:**

- Redaction → less exposure
- DP → formal protection
- Federated → data stays local

---

### 🔵 Q88: How do you explain model predictions (feature importance, SHAP, LIME)?

**🟢 Polished answer:**

- **Permutation importance:** performance drop after shuffling a feature.
- **SHAP:** attributes a prediction to features using Shapley values.
- **LIME:** fits a simple local surrogate model.

Explanations describe model behavior, not causation, and correlated features can mislead.

**🟠 TL;DR:**

Use global and local explanations, with caution.

**🟣 Key mappings:**

- SHAP → additive contributions
- LIME → local approximation
- Importance ≠ causation

---

### 🔵 Q89: Why is XGBoost so effective?

**🟢 Polished answer:**

It uses first- and second-order gradients, built-in regularization, shrinkage, row and column sampling, native missing-value handling, and parallelized split finding. **LightGBM** emphasizes speed with histogram and leaf-wise growth; **CatBoost** handles categorical features well.

**🟠 TL;DR:**

Regularized, optimized gradient boosting.

**🟣 Key mappings:**

- Learning rate → shrinkage
- Depth → complexity
- Subsample → less overfitting

---

### 🔵 Q90: How do you approach anomaly detection?

**🟢 Polished answer:**

Options include statistical thresholds, Isolation Forest, one-class SVM, clustering distance, and autoencoder reconstruction error. If enough labels exist, use supervised classification.

Balance alert volume against missed cases and account for normal seasonality.

**🟠 TL;DR:**

Model normal behavior and flag departures.

**🟣 Key mappings:**

- Isolation Forest → easy to isolate
- Autoencoder → high reconstruction error
- Alert fatigue → tune threshold

---

### 🔵 Q91: How is time-series forecasting different?

**🟢 Polished answer:**

Order matters. Consider trend, seasonality, and stationarity. Use lag and rolling features, ARIMA, exponential smoothing, boosting, or neural models.

Validate with **rolling-origin backtesting** and compare against a naive forecast.

**🟠 TL;DR:**

Never let the future leak into the past.

**🟣 Key mappings:**

- Lag → past value
- Seasonality → repeating pattern
- Naive forecast → baseline

---

### 🔵 Q92: What are LLM scaling laws?

**🟢 Polished answer:**

Loss tends to improve predictably, roughly as a power law, with more parameters, data, and compute. **Chinchilla** showed many models were undertrained on data relative to their size.

Lower loss does not guarantee a better product, and data quality and post-training matter greatly.

**🟠 TL;DR:**

Scale helps predictably, but must be balanced.

**🟣 Key mappings:**

- Compute → parameters × data
- Diminishing returns → power law

---

### 🔵 Q93: When and how would you use synthetic data?

**🟢 Polished answer:**

Use it to cover rare cases, bootstrap evals, or create fine-tuning examples. Filter for quality and diversity, and always evaluate on **real** data.

Risks: copying the generator's errors and biases, low variety, and privacy leakage.

**🟠 TL;DR:**

A supplement to real data, not an automatic replacement.

**🟣 Key mappings:**

- Rare cases → generate
- Quality filter → required
- Real test set → truth

---

### 🔵 Q94: How do you choose between large, small, open-weight, and API-based models?

**🟢 Polished answer:**

Compare quality **on your own eval set**, latency, cost at expected volume, context length, data residency, license, fine-tuning needs, and operational skill.

APIs give quick access and little operations work. Self-hosting gives control. Small models fit narrow, high-volume, or on-device tasks.

**🟠 TL;DR:**

Pick the cheapest model that reliably meets the requirement.

**🟣 Key mappings:**

- Strict data control → self-host
- Fast launch → API
- On-device → small model

---

### 🔵 Q95: What are data labeling quality and active learning?

**🟢 Polished answer:**

Write clear guidelines, measure **inter-annotator agreement** (such as Cohen’s kappa), and audit disagreements.

**Active learning** selects the most uncertain or diverse examples for labeling, saving effort.

**🟠 TL;DR:**

Better labels, chosen wisely, can beat more labels.

**🟣 Key mappings:**

- Low agreement → unclear guideline
- Uncertain sample → label next

---

### 🔵 Q96: System design: design a code completion assistant.

**🟢 Polished answer:**

Trigger in the IDE with debounce, gather context (prefix, suffix, open files, symbols), and use **fill-in-the-middle** generation with a fast model. Cancel stale requests, stream, and cache.

Keep latency very low, protect secrets, and measure acceptance rate and how much accepted code survives.

**🟠 TL;DR:**

Relevant code context plus very low latency.

**🟣 Key mappings:**

- Debounce → fewer calls
- FIM → use code on both sides
- Acceptance → usefulness

---

### 🔵 Q97: System design: design a real-time fraud detection system.

**🟢 Polished answer:**

Stream transactions, fetch features from an online store, score with rules plus a fast model, then approve, challenge, or block. Log decisions for delayed labels.

Handle imbalance, adversarial drift, explainability, and a fail-open or fail-closed policy.

**🟠 TL;DR:**

Fast features, rules plus ML, and continuous retraining.

**🟣 Key mappings:**

- Velocity features → burst behavior
- Chargebacks → delayed labels
- Gray zone → extra verification

---

### 🔵 Q98: How do you make ML experiments reproducible?

**🟢 Polished answer:**

Version code, data, configs, models, and environment. Fix random seeds, track experiments, and record lineage from data to deployed model.

Some GPU operations remain non-deterministic unless configured otherwise.

**🟠 TL;DR:**

Be able to rebuild any model and explain how it was made.

**🟣 Key mappings:**

- Seed → less randomness
- Container → same environment
- Lineage → traceability

---

### 🔵 Q99: What is the cold start problem?

**🟢 Polished answer:**

A system lacks history for a new user or item. Use content features, popularity, onboarding questions, context, and controlled exploration, then shift to behavioral signals as data arrives.

In serving, "cold start" can also mean the delay while a model or container loads.

**🟠 TL;DR:**

Use side information until interaction data exists.

**🟣 Key mappings:**

- New item → content features
- New user → popularity or questions
- New instance → warm pool

---

### 🔵 Q100: When should you NOT use ML or GenAI?

**🟢 Polished answer:**

Avoid it when clear rules solve the problem, data is inadequate, errors are unacceptable without verification, decisions must be fully deterministic, or cost and latency exceed the value.

Start with the simplest baseline and add complexity only when it measurably helps.

**🟠 TL;DR:**

Choose the simplest solution that meets the requirement.

**🟣 Key mappings:**

- Fixed rules → code
- Exact math → calculator
- Fuzzy language task → GenAI
- Patterns in data → ML

---

## ✅ Last-Day Revision Plan

1. Say the **TL;DR** of Q1–Q25 aloud from memory.
2. Draw the diagrams for Q8, Q9, and Q43.
3. Write the code for Q31 and Q79 without looking.
4. Rehearse your project story (Q25) in under 3 minutes.
