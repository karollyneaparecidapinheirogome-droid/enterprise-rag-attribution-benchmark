# 🔍 Enterprise RAG Attribution & NLI Factuality Benchmark

**Author:** Karollyne Aparecida Pinheiro Gomes  
**Languages:** English (EN) • Portuguese (PT-BR) • Spanish (ES)  
**Domain:** Retrieval-Augmented Generation (RAG) Auditing, Natural Language Inference (NLI), Grounded Citation & Abstention Calibration

---

## 📌 Project Overview

In production Retrieval-Augmented Generation (RAG) pipelines, Large Language Models frequently synthesize fluent answers that subtly distort retrieved context—merging conditional clauses from different chunks, extrapolating unsupported claims, or failing to abstain when critical evidence is missing (*Lost in the Middle* and *Retrieval Miss*).

This repository delivers a **multilingual RAG evaluation benchmark** and **live interactive NLI audit explorer**. Every response is decomposed at the **claim level** and audited against retrieved document chunks using strict **Natural Language Inference (NLI)** labels (`ENTAILMENT`, `NEUTRAL_EXTRAPOLATION`, `CONTRADICTION`), diagnosing whether the failure originated in the **Retriever**, **Reranker**, or **Generator**.

---

## 🎯 Audited RAG & Grounding Failure Modes

1. **Cross-Chunk Clause Conflation (`CONTRADICTION`):** Merging a general rule from `Chunk-A` with an exception from `Chunk-B` to produce a factually false statement.
2. **Unfaithful Extrapolation (`NEUTRAL_EXTRAPOLATION`):** Introducing plausible external technical knowledge that is completely absent from the retrieved context.
3. **Abstention Failure (`RETRIEVAL_MISS`):** Hallucinating an answer instead of executing a calibrated refusal when the retrieved chunks lack the required evidence.
4. **False Citation Attribution (`MISATTRIBUTED_CITATION`):** Citing `[DOC-01]` for a claim that actually originated in `[DOC-03]` or nowhere in the corpus.
5. **Lost-in-the-Middle Oversight (`CONTEXT_WINDOW_NEGLECT`):** Ignoring a critical negation or threshold buried in the middle chunk of a multi-document retrieval set.

---

## 🛠️ Skills Demonstrated

* **NLI & Claim-Level Factuality Auditing:** Decomposing model outputs into atomic claims verified strictly against source evidence.
* **RAG Pipeline Diagnostics:** Isolating Retriever, Reranker, and Generator failure points across multi-chunk technical contexts.
* **Citation Grounding & Abstention:** Writing deterministic, inline-cited Golden Responses (`[DOC-ID]`) and calibrated abstentions across EN, PT-BR, and ES.
