# 🧬 Louvain vs. Leiden — Community Detection on PBMC3k

*Comparing graph-based clustering algorithms on single-cell immune data.*

# ⚡ At a Glance  

| **Category** | **Details** |
|---|---|
| **Task** | Graph-based community detection comparison |
| **Dataset** | PBMC3k processed single-cell RNA-seq dataset |
| **Cells** | 2,638 |
| **Genes** | 1,838 |
| **Methods** | Louvain · Leiden |
| **Louvain communities** | 8 |
| **Leiden @ resolution 1.0** | 8 communities |
| **Agreement @ resolution 1.0** | ARI = 0.932 · NMI = 0.911 |
| **Agreement @ resolution 0.5** | ARI = 0.866 · NMI = 0.859 |
| **Platform** | Kaggle Notebooks |
| **Compute** | CPU sufficient · GPU not required |
| **Runtime** | 1 min 14 sec on CPU |

# 🎯 What This Notebook Does  

- Explores the processed PBMC3k dataset and its existing Louvain communities.

- Examines the annotated immune-cell populations and community-size distribution.

- Visualizes Louvain structure with UMAP and checks gene-depth and mitochondrial-quality patterns.

- Runs Leiden on the same underlying KNN graph for a direct algorithmic comparison.

- Tests Leiden resolution sensitivity at 0.5 and 1.0.

- Quantifies Louvain–Leiden agreement using Adjusted Rand Index (ARI) and Normalized Mutual Information (NMI).

- Compares cell assignments directly to identify where the two partitions agree or differ.

- Interprets disagreements cautiously as clustering sensitivity rather than proof of transitional cell states.

# 📂 Dataset  

| **Category** | **Details** |
|---|---|
| **Dataset** | pbmc3k_processed() |
| **Source** | Scanpy example dataset |
| **Observations** | 2,638 human peripheral blood mononuclear cells |
| **Features** | 1,838 genes |
| **Existing structure** | Normalized expression · dimensionality reduction · KNN graph · UMAP · Louvain annotations |
| **Annotated communities** | CD4 T · CD14+ Monocytes · B · CD8 T · NK · FCGR3A+ Monocytes · Dendritic · Megakaryocytes |
| **Largest community** | CD4 T cells — 1,144 cells |
| **Smallest community** | Megakaryocytes — 15 cells |

The existing Louvain partition is used as a biologically interpretable reference structure rather than as absolute ground truth.

# 🔬 Analysis Design  

## Why compare Louvain and Leiden?

- Both algorithms operate on graph representations of the cells, allowing comparison on the same KNN structure.

- Leiden adds a refinement mechanism and stronger guarantees on community connectivity than Louvain.

- Using the same graph makes it possible to focus on differences arising from community detection rather than from fundamentally different clustering assumptions.

## Why UMAP?

UMAP is used to visualize cell-neighborhood structure. The clustering itself is defined on the KNN graph, so apparent 2D distances and overlaps are not treated as exact measures of high-dimensional similarity.

# 📊 Key Results 

| **Metric** | **Result** |
|---|---|
| **Louvain communities** | 8 |
| **Leiden communities @ 1.0** | 8 |
| **ARI @ 1.0** | 0.932 |
| **NMI @ 1.0** | 0.911 |
| **ARI @ 0.5** | 0.866 |
| **NMI @ 0.5** | 0.859 |
| **Resolution effect** | 0.5 produces broader communities and lower Louvain agreement |
| **Overall interpretation** | Strong global agreement with localized cell-level reorganization |

## Cell-level agreement

- B cells show essentially complete correspondence between the two partitions.

- CD14+ Monocytes are recovered with very high agreement.

- Megakaryocytes remain largely isolated despite their small population size.

- Most disagreements occur among related T-cell, NK-cell, and smaller myeloid populations.

- These disagreements identify candidates for further investigation but do not establish transitional or novel biological states.

# ⚙️ Method & Reproducibility 

| **Category** | **Details** |
|---|---|
| **Core framework** | Scanpy |
| **Graph basis** | Existing PBMC3k KNN graph |
| **Primary Leiden resolution** | 1.0 |
| **Alternative resolution** | 0.5 |
| **Agreement metrics** | Adjusted Rand Index · Normalized Mutual Information |
| **Visualization** | UMAP |
| **Comparison** | Community counts · UMAP structure · contingency/cell-level assignments |

# 🖥️ Technical Environment 

- Platform: Kaggle Notebooks

- Runtime: approximately 1 minute 14 seconds on CPU

- GPU: not required

- Workload: lightweight single-cell exploration, graph community detection, agreement metrics, and visualization

- Compute recommendation: CPU is sufficient for this notebook

# ⚠️ Statistical & Biological Interpretation 

- Louvain annotations provide a useful reference partition, not unquestionable biological ground truth.

- High ARI and NMI demonstrate clustering agreement but do not independently establish biological validity.

- Matching community counts do not imply identical cell-level partitions.

- UMAP is a visualization; clustering operates on the KNN graph.

- Leiden numerical cluster IDs are not biological annotations.

- Reassigned cells should not automatically be interpreted as transitional, unusual, or novel cell states.

- Marker-gene or differential-expression analysis would be needed to investigate the biological meaning of localized disagreements.

# 🏁 Final Takeaway 

- Louvain and Leiden both identify 8 communities at resolution 1.0.

- Leiden strongly agrees with Louvain at resolution 1.0: ARI 0.932 and NMI 0.911.

- Resolution 0.5 produces broader communities and lower agreement: ARI 0.866 and NMI 0.859.

- Major PBMC populations remain highly stable, while disagreements are concentrated among related immune populations.

- The comparison demonstrates stability of the major graph communities while emphasizing the importance of cell-level and biological interpretation.

**Skills:** single-cell RNA-seq · PBMC3k · Scanpy · KNN graphs · Louvain · Leiden · community detection · UMAP · resolution analysis · ARI · NMI · contingency tables · cell-level agreement · biological interpretation

# 👩‍💻 Author  

**Hajar Ibrahimi**

CBBDA Master's Student · FMPR, Mohammed V University, Morocco

GitHub: [Hajar Ibrahimi](https://github.com/Hajar-Ibrahimi)

Kaggle: [ibhajar](https://www.kaggle.com/ibhajar)

**🎯 Final Perspective:** Leiden largely confirms the community structure represented by Louvain while reorganizing a smaller subset of cells. The strong agreement between the two methods demonstrates stability of the major graph communities under these settings, while their localized disagreements show why clustering comparisons should extend beyond community counts to individual cell assignments and biological interpretation.

*Made through learning, refined through understanding, and shared in the spirit of beneficial knowledge — learned, carried, and passed forward.*