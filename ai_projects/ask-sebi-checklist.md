# Ask SEBI: build and interview checklist

A public RAG app over SEBI circulars, then an agent on top of it. Every feature answers one production question.

**Start: Mon 1 Mar 2027. Target finish: Sun 9 May 2027.** One item a week. If a week slips, move the dates and keep the order.

**Tick a box only when it is built, measured, and explained aloud in 2 minutes.**

## Answer format: PCNF

**P**roblem → **C**hoice (and what I rejected) → **N**umber → **F**ailure I hit.

The number and the failure are hard to fake, so they show real hands-on work.

## Part 1: RAG (first demo ready after item 5)

### [ ] 1. Ingestion (1–7 Mar)
- **Question:** A circular was amended. How do you avoid giving the old answer?
- **Build:** store version, date and "superseded by" for each document
- **Proof:** a question on an amended circular returns the current rule
- **My PCNF:**

### [ ] 2. Chunking (8–14 Mar)
- **Question:** Why this chunk size?
- **Build:** try 2–3 chunk sizes on the same questions; write the first 15–20 test questions now
- **Proof:** a small table of retrieval scores by chunk size
- **My PCNF:**

### [ ] 3. Retrieval (15–21 Mar)
- **Question:** The right document isn't being found. What do you do?
- **Build:** keyword + vector search, then reranking
- **Proof:** recall@5 before and after each step
- **My PCNF:**

### [ ] 4. Grounding (22–28 Mar)
- **Question:** How do you reduce hallucination?
- **Build:** cite the exact clause; say "not found" when the evidence is weak
- **Proof:** share of answers whose citation really supports them
- **My PCNF:**

### [ ] 5. Evals (29 Mar – 4 Apr)
- **Question:** How do you know it works?
- **Build:** grow the test set to 50 questions, including some it should refuse; rerun on every change
- **Proof:** published pass rate, plus a list of what still fails
- **My PCNF:**

**Checkpoint, Sun 4 Apr:** [ ] live link  [ ] README with scores  [ ] project added to CV

## Part 2: Agent and production

### [ ] 6. Agent (5–11 Apr)
- **Question:** Why an agent and not plain RAG?
- **Build:** 3 tools and a step limit
- **Proof:** one type of question where plain RAG fails and the agent passes
- **My PCNF:**

### [ ] 7. Security (12–18 Apr)
- **Question:** What if a document contains hidden instructions?
- **Build:** treat documents as data; limit what each tool may do
- **Proof:** a planted attack document, and what the app did with it
- **My PCNF:**

### [ ] 8. Failures (19–25 Apr)
- **Question:** The LLM API is down. Now what?
- **Build:** timeout, retry with backoff and jitter, fallback, idempotent actions
- **Proof:** switch the API off on purpose and record the behaviour
- **My PCNF:**

### [ ] 9. Cost and speed (26 Apr – 2 May)
- **Question:** What happens with 1 lakh users?
- **Build:** caching; a smaller model for the easy steps
- **Proof:** p95 latency and cost per query, before and after
- **My PCNF:**

### [ ] 10. Monitoring (3–9 May)
- **Question:** Quality dropped last week. How do you find out why?
- **Build:** trace every step, collect feedback, version the prompts
- **Proof:** one real bad answer traced to its cause
- **My PCNF:**

**Checkpoint, Sun 9 May:** [ ] demo works  [ ] "What failed and how I fixed it" write-up  [ ] all 10 PCNF answers filled

## The project does not cover these

- [ ] DSA and Python: 20 minutes daily
- [ ] One LLD and one system design problem a week
- [ ] Main work impact story: 2-minute STAR version
- [ ] LoRA thesis: 2-minute version without jargon
- [ ] Mock 1  [ ] Mock 2  [ ] Mock 3  [ ] Mock 4  [ ] Mock 5 (spoken aloud)

## Interview week: quick self-test

1. Pick 3 of the 10 questions at random.
2. Answer each aloud in 2 minutes using PCNF.
3. No number or no failure in the answer? Revise that item.
