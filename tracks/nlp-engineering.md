# Track — NLP Engineering

> The track with the highest specific demand in the Saudi/Gulf market.
> Arabic NLP is genuinely under-served by skilled engineers — fluency here is rare and rewarded.

---

## Vocabulary To Own

**Foundational:**
- Tokenization (BPE, WordPiece, SentencePiece) — and Arabic tokenizer fertility
- Embeddings (word, contextual, sentence, multilingual)
- Pre-training paradigms (MLM, autoregressive, denoising)
- Fine-tuning vs prompting vs RAG — when each fits

**Production:**
- Cross-encoder vs bi-encoder
- Retrieval (BM25, dense, hybrid, rerank)
- Faithfulness measurement
- Calibration of LLM confidence

**Arabic-specific:**
- Morphological richness — root + pattern
- Dialectal variation (Gulf, Levantine, Egyptian, MSA)
- RTL script implications
- Diacritization

---

## Papers To Read

In order. One per week. Interrogate using the curriculum's 5-bullet template.

### Foundations
1. Word2Vec (Mikolov 2013)
2. GloVe (Pennington 2014)
3. FastText (Bojanowski 2017)
4. Attention Is All You Need (Vaswani 2017)
5. BERT (Devlin 2018)
6. RoBERTa (Liu 2019)

### Arabic
7. AraBERT (Antoun 2020)
8. MARBERT (Abdul-Mageed 2021)
9. CAMeLBERT (Inoue 2021)
10. Jais (Inception 2023)
11. AceGPT (2023)

### Modern
12. SimCSE (Gao 2021) — contrastive sentence embeddings
13. ColBERT (Khattab 2020) — late-interaction retrieval
14. DPR (Karpukhin 2020) — dense passage retrieval
15. LLaMA family papers (relevant for open-source LLMs)

12-paper run = ~3 months at one paper / week.

---

## Books

### Primary
**[Speech and Language Processing — Jurafsky & Martin (3rd ed)](https://web.stanford.edu/~jurafsky/slp3/)** — free draft online, the canonical text. Read Ch 6, 9, 10, 11 selectively.

### Production
**[Designing Machine Learning Systems — Chip Huyen](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/)** — already in the curriculum, re-reach for it as you scale NLP services.

---

## Hard Projects (Pick 2)

### Project 1 — Arabic Multi-Task Classifier API
- Fine-tune a model on 3 tasks simultaneously (sentiment + topic + intent)
- Deploy with explanation layer (SHAP per prediction)
- Calibrated probabilities
- A/B test against single-task models
- Public benchmark results

### Project 2 — Arabic Legal RAG with Faithfulness Evaluation
- Build RAG over Saudi legal corpus
- Hybrid retrieval (BM25 + dense + cross-encoder rerank)
- Citation-faithful generation
- 50-question eval set, faithfulness measured
- Deployed with audit logging

### Project 3 — Arabic Sentence Embedding Model
- Train a sentence embedding model on Saudi/Gulf text
- Evaluate on Arabic STS benchmarks
- Publish to HuggingFace
- Benchmark against Cohere, OpenAI, multilingual-E5

### Project 4 — Code-Mixed Arabic-English Classifier
- Build a sentiment / intent classifier on real code-mixed Arabic-English social media
- Quantify performance degradation vs monolingual
- Publish benchmark + dataset

### Project 5 — Diacritization Pipeline
- Build a model that adds diacritics to undiacritized Arabic
- Evaluate on Quranic + classical Arabic + modern news
- Compare against existing tools (Farasa, CamelTools)

---

## Interview Questions To Be Ready For

- "How would you build sentiment analysis for Saudi Twitter?"
- "What's the difference between dense and sparse retrieval, and when does each win?"
- "Why doesn't ROUGE work well for Arabic summarization?"
- "How do you evaluate the faithfulness of a RAG system's citations?"
- "Walk me through how you'd fine-tune MARBERT for a domain task."
- "How do you handle code-mixed input?"
- "What's the tradeoff between BERT-based and decoder-only LLMs for classification?"

---

## Voices To Follow

| Person | Focus |
|---|---|
| Muhammad Abdul-Mageed | Author of MARBERT, Arabic NLP frontier |
| AbdelRahim Elmadany (UBC DLNLP) | Co-author MARBERT, ARBERT |
| El Moatez Billah Nagoudi | AraT5, generative Arabic |
| Hend Al-Khalifa (KSU) | ALUE benchmark, Saudi NLP |
| Hamdy Mubarak (QCRI) | Arabic NLP veteran |
| Sebastian Ruder | Multilingual NLP (broader) |

---

## Communities

- ACL Anthology — for new Arabic NLP papers
- HuggingFace forums — Arabic-tagged discussions
- AraNLP Slack/Discord (search current invite)

---

## Definition of "Specialist"

End of 12 weeks of this track:
- 12 papers interrogated
- 2 hard projects shipped publicly
- One contribution to an open-source Arabic NLP project (HuggingFace, CamelTools, etc.)
- Recognized name in at least one Arabic NLP venue (ArabicNLP workshop, an ACL Arabic track, or a SDAIA event)
