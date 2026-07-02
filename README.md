📄 [View the poster (PDF)](./pprai_2026_baranski_poster.pdf)

# A Multi-Level Framework for Attribute Weighting

This repository contains the details and findings of the research presented as a scientific poster at the **7th Polish Conference on Artificial Intelligence (PP-RAI)** (April 20-22, 2026).

## 👥 Authors
* **Bartłomiej Barański** (Institute of Computer Science, University of Silesia in Katowice)
* **Beata Zielosko** (Institute of Computer Science, University of Silesia in Katowice)
* **Urszula Stańczyk** (Department of Computer Graphics, Vision and Digital Systems, Silesian University of Technology)

## 📖 Abstract
To overcome the lack of a universal transformation method (such as discretisation), this project proposes a hierarchical framework for attribute weighting that leverages the "wisdom of the crowd" through the Random Forest algorithm across multiple discretization algorithms. 

Experimental results in the stylometry domain demonstrate that this multi-level approach effectively reduces dimensionality while preserving or increasing predictive accuracy, enhancing both model transparency and interpretability.

## 🔬 Methodology
The proposed methodology consists of four main stages:
1. **Data preparation:** Utilizing supervised and unsupervised discretisation approaches.
2. **Ranking construction:** Based on the induction of Random Forests (RF).
3. **Assigning weights:** Using a hierarchical approach to determine the final feature importance.
4. **Verification:** Evaluating the obtained rankings at each hierarchy level.

### Base Attribute Weight
The ranking relies on Random Forest (RF) decision trees. The approach uses tree depth and root presence to emphasise predictive importance:

$$w(a)=\left(\frac{1}{|RF|}\sum_{t=1}^{|RF|_{a}}h(t)_{n}+\delta_{a}^{(t)}\right)\cdot|RF|_{a}$$

## 📊 Datasets & Features
The framework was evaluated in the stylometry domain (authorship attribution) using two datasets:
* Female writers
* Male writers

**Features:** 24 stylometric descriptors (function words and punctuation marks).  
**Discretisation Methods:** * Supervised: Fayyad & Irani, Kononenko
* Unsupervised: Equal width / Equal frequency (2–10 bins)

## 🏆 Key Results
Dimensionality reduction guided by the rankings significantly improved classification accuracy compared to using all 24 original attributes.

* **Discretisation-Specific Methods:**
  * **Female writers:** The *dsF* ranking achieved a **0.989** accuracy using only 5 attributes (baseline: 0.528). 
  * **Male writers:** The *dsK* method reached **0.922** accuracy with just 7 attributes.
* **Global Ranking (RankG):**
  * **Female writers:** Achieved **0.955** accuracy using the top 4 attributes (baseline: 0.914).
  * **Male writers:** Reached **0.904** accuracy with 6 attributes (baseline: 0.884).
* **Enhanced Interpretability:** Random Forest models trained on reduced attribute sets produced decision trees with significantly shallower average depths and fewer nodes, making the extracted stylistic patterns transparent and easy to interpret.

## 🎯 Conclusions
* A robust research methodology dedicated to constructing a ranking that accurately reflects the weights of available attributes.
* The global ranking obtained through a hierarchical approach eliminates dependence on arbitrary data transformations.
* The results validated the framework, showing noticeable accuracy improvements for reduced sets using the proposed feature weighting method.
* Provides a solid foundation for further research into ranking stability, with future work planned to explore other classifiers and aggregation mechanisms.
