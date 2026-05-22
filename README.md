# HYBRIDLitSearch-Retrieval  
**Enhancing Scientific Literature Retrieval: A Comprehensive Study of Hybrid and Re-ranking Approaches on LitSearch**

### Project Overview
This repository contains the complete code, results, and final report for our course project on advanced information retrieval techniques applied to the **LitSearch** benchmark – a challenging, realistic scientific literature search dataset introduced at ICLR 2025.

We systematically implement and compare:
- **Sparse Retrieval** (BM25)
- **Dense Retrieval** (all-MiniLM-L6-v2, BGE, Arctic Embed)
- **Hybrid Retrieval** (α-weighted fusion of BM25 + Dense)
- **Query Expansion** (pseudo-relevance feedback)
- **Cross-Encoder Re-ranking** (ms-marco-MiniLM-L-6-v2)

### Key Results (50-query evaluation subset)
| Method                     | Recall@5 | Recall@10 | Recall@100 | NDCG@10 | MRR    |
|----------------------------|----------|-----------|------------|---------|--------|
| BM25                       | 23.00%   | 29.70%    | 45.30%     | 0.243   | 0.209  |
| Dense (MiniLM)             | 42.30%   | 50.30%    | 75.00%     | 0.447   | 0.317  |
| **Hybrid (α=0.3)**         | **43.67%** ↑89.9% over BM25 | **55.70%** | **77.70%** | **0.471** | **0.331** |
| Query Expansion            | 23.00%   | 29.70%    | 45.30%     | 0.243   | 0.209  |
| Cross-Encoder Re-ranking   | 38.00%   | 48.00%    | 77.70%     | 0.411   | **0.351** |

**Best overall recall**: Hybrid retrieval with α=0.3 (70% dense + 30% BM25)  
**Best ranking quality (MRR)**: Cross-encoder re-ranking  
Statistical significance confirmed via paired t-tests (p < 0.01 for hybrid vs BM25)

### Repository Structure
```
├── i222049_i221922_i221974_LitSearch.ipynb     # Main Jupyter notebook with full experiments
├── I222049_I221974_I221922_Report.pdf          # Final project report (7 pages)
├── appendix.pdf                                 # Detailed LaTeX appendix with all code snippets
├── requirements.txt
└── README.md
```

### Quick Start
```bash
# Clone repository
git clone https://github.com/yourusername/LitSearch-Retrieval.git
cd LitSearch-Retrieval

# Install dependencies
pip install -r requirements.txt

# Run the notebook (uses Hugging Face datasets)
jupyter notebook i222049_i221922_i221974_LitSearch.ipynb
```

### Authors
- **Hasnat Noor Hassan** – i222049@nu.edu.pk  
- **Hamza Zahid**         – i221974@nu.edu.pk  
- **Shahroze Naveed**     – i221922@nu.edu.pk  

Department of Data Science  
National University of Computer and Emerging Sciences (NUCES-FAST), Islamabad  
December 2025

### Citation
If you use this code or find our analysis helpful, please cite our report:
```bibtex
@article{hassan2025litsearch,
  title={Enhancing Scientific Literature Retrieval: A Comprehensive Study of Hybrid and Re-ranking Approaches on LitSearch},
  author={Hassan, Hasnat Noor and Zahid, Hamza and Naveed, Shahroze},
  year={2025},
  institution={National University of Computer and Emerging Sciences}
}
```

**LitSearch Benchmark**: https://huggingface.co/datasets/livecodebench/litsearch  
**Paper**: [arXiv:2409.15233](https://arxiv.org/abs/2409.15233)
