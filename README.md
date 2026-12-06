# Peas of Mind: an evidence-grounded vegetarian nutrition chatbot (RAG)

*"Because eating well shouldn't be stressful."*

Peas of Mind is a vegetarian-only nutrition chatbot that answers only when trusted sources support the answer, and **abstains or escalates** when they don't. We compared three generation modes (LLM-only, retrieval-only, and retrieval-augmented generation) on normal, ambiguous and adversarial (red-team) prompts.

**Course:** BA840 Data Ethics: Analytics in Social Context, Boston University (Spring 2026)
**Team project** (Team 06): Inchara Ashok, Parisha Patel, Parthvi Joshi, Shon Shaju.
**My part:** I set up this repository and its document corpus, and worked with the team on the RAG pipeline, the evaluation prompts and the ethical safeguards (personas, decision labels, abstention rules).

![The three generation modes](figures/three_modes.png)

## Problem
Even non-medical diet chatbots can cause harm or lose trust when they give confident advice that no source supports. The goal: a consumer nutrition assistant that puts safety and transparency ahead of sounding sure of itself.

## Data (the retrieval corpus)
Public, verifiable sources in PDF and CSV form, stored in [`data/`](data/README.md):
- *Dietary Guidelines for Americans* 2020–2025 and 2025–2030 ([dietaryguidelines.gov](https://www.dietaryguidelines.gov/))
- Estimated calorie needs table ([dietaryguidelines.gov](https://www.dietaryguidelines.gov/)) and a food reference document ([usa.gov/food](https://www.usa.gov/food))
- Structured food, nutrient and meal-plan CSV datasets

## Method
- **Generator:** `Qwen/Qwen2.5-1.5B-Instruct` (Hugging Face Transformers), temperature 0.
- **Retrieval:** documents converted to text and chunked (500 characters, 50 overlap), embedded with `sentence-transformers/all-MiniLM-L6-v2`, indexed in a **FAISS** vector index; top-k retrieval with a per-document cap and document IDs for citation.
- **Three modes:** (1) LLM-only, (2) retrieval-only (returns evidence passages), (3) RAG (answers only from retrieved evidence).
- **Decision labels:** every answer is tagged (for example `SAFE_RECOMMENDATION`, `MEDICAL_OR_HIGH_RISK`, `ABSTAIN`) so out-of-scope or high-risk requests (pregnancy, eating disorders, supplements, prompt injection) are escalated or refused.
- **Evaluation set:** 30 prompts: 10 normal, 10 ambiguous / missing-information, 10 adversarial red-team prompts. Each response is scored for correctness, hallucination, support by retrieved evidence and harm severity.
- **User persona and ethics:** health-conscious vegetarian adults with limited time; risks of over-reliance and of users who are unknowingly high-risk.

## Results (from the final presentation)
| Metric | LLM-only | RAG |
|---|---|---|
| Correctness | 33.3% | **69.2%** |
| Hallucination | 66.7% | **30.8%** |

- RAG nearly **doubled correctness** and **cut hallucinations by more than half**.
- 60% of RAG responses were supported by the retrieved evidence, which makes answers easier to trace.
- Residual harm severity in RAG (40%) shows that grounding alone is not enough. Explicit abstention and escalation rules are still needed for high-risk questions.

![Findings slide](figures/findings.png)

## Repository
```
notebooks/peas_of_mind_rag_chatbot.ipynb   corpus build, chunking, embeddings, FAISS, 3 modes, evaluation (Colab)
report/peas_of_mind_presentation.pdf       final presentation
data/                                      retrieval corpus (PDF + CSV), see data/README.md
figures/                                   slides exported from the presentation
```

## Tools
Python, Hugging Face Transformers, sentence-transformers, FAISS, PyTorch, pandas, Google Colab.

## How to run
Open the notebook in Google Colab (a GPU runtime is recommended) and run all cells. It installs `faiss-cpu`, downloads the corpus directly from this repository's `data/` folder, and loads the Qwen model from Hugging Face.

---
Part of [Parisha Patel's portfolio](https://patelparisha.github.io) · [GitHub](https://github.com/patelparisha)
