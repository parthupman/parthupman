<div align="center">

# Parth Upman

### AI Engineer · MSc Computer Science, University of Nottingham

I build machine learning systems and publish research on AI security and reliability.  
My work centers on machine unlearning and the questions around it: what a model leaks,
how it can be attacked, and when it can be trusted.

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=D3VJq6oAAAAJ&hl=en)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/parthupman)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:parthupman@gmail.com)

</div>

---

### Research

**Tokenizer Tokens Tell Training Tales**  
Nishita Jain, Parth Upman, Shreyas N. Gowda  
📄 arXiv:2610.39919 · 2026

Shows that a BPE tokenizer can reveal whether a candidate dataset was in its training corpus, because rare strings only become tokens when corpus frequency pushes them over the merge threshold. The resulting attack, RTAM-Fusion, calibrates rare-token mass with shadow tokenizers and beats Vocabulary Overlap on the tokenizer membership benchmark, while existing defenses still leak against adaptive attackers.

**Erasing Without Collateral Damage: Precise Concept Removal in Diffusion Models**  
Parth Upman, Nishita Jain, Shreyas N. Gowda  
📄 arXiv:2607.05274 · 2026 · [Code](https://github.com/parthupman/care)

Training-free concept erasure for text-to-image diffusion models. CARE is a closed-form operator in cross-attention value space that uses a kept-subspace-aware direction, so erasing a target concept does not damage related concepts. It works across instance, style and celebrity concepts, with a single parameter controlling the erase-preserve trade-off.

**QC-SMOTE: Quality-Controlled SMOTE for Imbalanced Classification**  
Parth Upman, Shreyas N. Gowda  
📄 [Journal article](https://www.sciencedirect.com/science/article/pii/S0925231226028900) · 2026

Quality-controlled oversampling for imbalanced classification.
