<div align="center">

# Parth Upman

### AI Engineer · MSc Computer Science, University of Nottingham

I build machine learning systems and publish research on AI safety and privacy.  
My work focuses on machine unlearning: removing knowledge from trained models, then checking<br/>
that it is really gone, that nothing else broke, and that it does not come back.

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=D3VJq6oAAAAJ&hl=en)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/parthupman)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:parthupman@gmail.com)

</div>

---

### Research

**[Erasing Without Collateral Damage: Precise Concept Removal in Diffusion Models](https://arxiv.org/abs/2607.05274)**  
Parth Upman, Nishita Jain, Shreyank N. Gowda  
📄 arXiv:2607.05274 · 2026 · [Code](https://github.com/parthupman/care)

Training-free concept erasure for Stable Diffusion. CARE edits the cross-attention values in closed form, along a direction
that accounts for a small set of concepts that must be kept, so removing one concept leaves related ones intact.
It causes 20% less collateral damage than the previous state of the art (AdaVD) at the same inference cost.

**[QC-SMOTE: Quality-Controlled SMOTE for Imbalanced Classification](https://www.sciencedirect.com/science/article/pii/S0925231226028900)**  
Parth Upman, Shreyank N. Gowda  
📄 Published in [*Neurocomputing*](https://www.sciencedirect.com/science/article/pii/S0925231226028900) · [Code](https://github.com/parthupman/QC-SMOTE)

An oversampling method for imbalanced data that keeps a synthetic sample only where its neighbourhood is reliable,
and falls back to duplicating real minority samples in noisy regions. It achieves the best average AUC-ROC and
Macro-F1 among the compared methods on 30 imbalanced datasets.

**[Learning Dynamics-Aware Training for Long-Tailed Medical Imaging](https://github.com/parthupman/learning-dynamics-aware-training)**  
Parth Upman  
🎓 MSc dissertation, University of Nottingham · 2026 · [Code](https://github.com/parthupman/learning-dynamics-aware-training)

A closed-loop training method that reweights each class's loss based on how fast the model is learning it.
It reaches 84.0% on ISIC2018 in 50 epochs, against 200 to 1,000 epochs for prior methods.
