
# 🛡️ TruthGuard AI
### Building Trustworthy AI — Hallucination Detection and Prevention

TruthGuard AI is an AI-powered information reliability system designed to detect unsupported or potentially hallucinated factual claims using automated web discovery, semantic evidence retrieval, and Natural Language Inference (NLI).

## 🎯 Problem Statement

AI systems can generate convincing but inaccurate information. TruthGuard AI addresses this challenge by automatically discovering online articles, extracting factual claims, and evaluating them against independently retrieved web evidence.

## 🚀 Key Features

- **Automatic Internet Discovery:** Discovers online articles based on selected topics.
- **Automated Claim Extraction:** Identifies factual statements from discovered articles.
- **Independent Evidence Retrieval:** Searches for additional sources while excluding the original publisher's domain.
- **Semantic Evidence Ranking:** Uses Sentence Transformers to retrieve relevant evidence.
- **Hallucination Detection:** Uses Natural Language Inference to evaluate claims against evidence.
- **Four Verification Verdicts:**
  - SUPPORTED
  - CONTRADICTED
  - INSUFFICIENT EVIDENCE
  - CONFLICTING SOURCES
- **Evidence Transparency:** Displays evidence passages and original source links.
- **Interactive Dashboard:** Visualizes verification results and analytics using Gradio and Plotly.

## 🧠 Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| User Interface | Gradio |
| Web Discovery | DuckDuckGo Search |
| Web Extraction | BeautifulSoup |
| Semantic Retrieval | Sentence Transformers |
| NLI Verification | DeBERTa |
| Data Processing | Pandas, NumPy |
| Visualization | Plotly |

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/adityasingh-0803/TruthGuard-AI.git
cd TruthGuard-AI
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the project

Open `TruthGuard_AI.ipynb` in Jupyter Notebook and execute the cells sequentially.

An active internet connection is required for article discovery and initial model downloads.

## 🔍 System Workflow

1. Discover online articles based on a selected topic.
2. Extract article content.
3. Identify factual claims automatically.
4. Retrieve independent web evidence.
5. Rank evidence using semantic similarity.
6. Evaluate claim-evidence relationships using Natural Language Inference.
7. Generate verification verdicts and confidence estimates.
8. Display evidence and source references in the dashboard.

## 📊 Verification Categories

| Verdict | Meaning |
|---|---|
| SUPPORTED | Retrieved evidence supports the claim. |
| CONTRADICTED | Retrieved evidence contradicts the claim. |
| INSUFFICIENT EVIDENCE | Available evidence is not sufficient to establish the claim. |
| CONFLICTING SOURCES | Retrieved sources provide conflicting signals. |

## ⚠️ Limitations

TruthGuard AI is a research prototype. Its model confidence estimates are not calibrated probabilities of factual correctness. Search coverage, source independence, webpage extraction and model limitations can affect the results. A claim marked as insufficient evidence should not automatically be considered false.

## 🔮 Future Enhancements

- Source credibility assessment.
- Improved factual claim extraction.
- Calibrated confidence scoring.
- Stronger cross-source independence analysis.
- Evidence-grounded claim correction.
- Benchmark-based evaluation.

## 👨‍💻 Project Information

**Project:** TruthGuard AI  
**Theme:** Building Trustworthy AI — Hallucination Detection and Prevention  
**Event:** December Online Hackathon 2026 — AI & Cybersecurity

---
**Towards more transparent, reliable and evidence-backed AI.**
