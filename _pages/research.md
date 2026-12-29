---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
description: "Research in Bayesian graphical models, spatial statistics, Gaussian processes, spatial transcriptomics, multimodal imaging genomics, causal inference, Bayesian methods for AI interpretability, and clinical trials and longitudinal biomedical data."
---

<span style="text-align: justify">My research falls into eight connected directions. Across them, I develop **Bayesian graphical models, global-local shrinkage methods, spatial and Gaussian-process models, causal inference, and multimodal learning**, and I apply them to cancer biology, the tumor microenvironment, clinical studies, and the internal representations of modern AI models. See [Publications]({{ "/publications/" | relative_url }}) for full citations and [Data & Projects]({{ "/datasets/" | relative_url }}) for code and model figures.</span>

<div class="domain-callout">
  <p class="domain-callout__label">Research domain guide</p>
  <h2>How the statistical and biomedical vocabulary fits together</h2>
  <p>For a literature-grounded map of terms such as precision matrices, cellular neighborhoods, spatially variable genes, ligand–receptor communication, pathomics, and radiogenomics, read the <a href="{{ '/research-domains/' | relative_url }}">research domains &amp; methods guide →</a></p>
</div>

---

## 1. Bayesian Graphical Models & Sparse Network Estimation

<span style="text-align: justify">This direction is methods work on **Bayesian Gaussian graphical models**, in which a sparse precision matrix encodes the conditional-dependence edges between variables. I study scalable covariance selection and neighborhood selection under horseshoe and spike-and-slab priors, joint estimation of related networks through shared shrinkage, and regression with a network-valued predictor ([GOV](https://github.com/sagnikbhadury/GOV)).</span>

<div class="term-row" aria-label="Bayesian graphical model topics">
  <span>sparse precision matrices</span><span>global-local shrinkage</span><span>covariance selection</span><span>differential networks</span><span>uncertainty quantification</span>
</div>

* <span style="color:red">Bhadury, S.</span>, Mitra, R., Gaskins, J. <span style="color:blue">[Fast Bayesian High-Dimensional Gaussian Graphical Model Estimation](https://arxiv.org/abs/2308.02713)</span>
* <span style="color:red">Bhadury, S.</span>, Mitra, R., Gaskins, J. <span style="color:blue">Bayesian Joint Estimation of Multiple Graphs through Shared Shrinkage</span> (in preparation)

## 2. Spatial Statistics for Multiplexed Tissue Imaging

<span style="text-align: justify">I develop spatially varying graphical models for the **tumor immune microenvironment**. The models recover shared and region-specific cell–cell interaction networks from 2D and 3D multiplexed immunofluorescence data. They use Gaussian-process structure and spatially adaptive shrinkage, so that an edge can change strength across tissue regions.</span>

<div class="term-row" aria-label="Spatial tissue imaging topics">
  <span>multiplex immunofluorescence</span><span>spatial proteomics</span><span>cellular neighborhoods</span><span>3D tissue imaging</span><span>tumor microenvironment</span>
</div>

* <span style="color:red">Bhadury, S.</span> et al. <span style="color:blue">[ISPat: Informed Spatially Aware Patterns for Multiplexed Immunofluorescence data](https://www.nature.com/articles/s41598-026-35341-8)</span>, **Nature Scientific Reports**. [Code](https://github.com/sagnikbhadury/ISPAT)
* <span style="color:red">Bhadury, S.</span>, Rao, A. <span style="color:blue">[Estimating conditional cell population associations across tumor density trajectory in three dimensional tissue images (ISPat 3D)](https://www.nature.com/articles/s41598-026-73151-0)</span>, **Nature Scientific Reports**. [Code](https://github.com/sagnikbhadury/ISPAT-3D) | [R package on CRAN](https://cran.r-project.org/web/packages/ISPAT3D/)
* <span style="color:red">Bhadury, S.</span>, Gaskins, J., Rao, A. <span style="color:blue">[Spatially Varying Graphical Models for Cell-Cell Interaction Networks in Multiplexed Tissue Imaging](https://doi.org/10.64898/2026.04.01.715977)</span> [Code](https://github.com/sagnikbhadury/GP-GHS)

## 3. Gaussian Processes & Spatial Point Patterns

<span style="text-align: justify">Spatial studies rarely measure every outcome at every location. I build **multivariate Gaussian-process models** that borrow strength across outcomes observed at misaligned locations. Shrinkage priors on the coregionalization weights decide how much to borrow. In parallel, I develop **Bayesian models for spatial point patterns**, in which the cell locations are the data.</span>

<div class="term-row" aria-label="Gaussian process topics">
  <span>multivariate Gaussian processes</span><span>coregionalization</span><span>misaligned outcomes</span><span>meshed GPs</span><span>point processes</span>
</div>

* <span style="color:red">Bhadury, S.</span> <span style="color:blue">Which Outcomes Should Borrow? A Design-Based Grouped Horseshoe for Misaligned Multivariate Spatial Data</span>. [Code](https://github.com/sagnikbhadury/meshedghs)
* Bayesian inference for point patterns in space (presented at JSM 2024 and IISA 2024).

## 4. Spatial Transcriptomics & Compositional Data

<span style="text-align: justify">Spot-level spatial transcriptomics measures mixtures of cells, so the estimated cell-type proportions are **compositional**. They sum to one, often contain exact zeros, and are spatially dependent. I am developing regression models for spatial compositional data, and shrinkage-based image-basis regression models that link tissue morphology to gene expression on the same section.</span>

<div class="term-row" aria-label="Spatial transcriptomics topics">
  <span>compositional regression</span><span>cell-type proportions</span><span>zeros in compositions</span><span>morphology–expression association</span><span>spatially variable genes</span>
</div>

* <span style="color:red">Bhadury, S.</span>, Schwob, M., Datta, J. <span style="color:blue">Spatial Active-Set Ray Regression for Compositional Data: Methodology, Validation, and Applications in Spatial Transcriptomics and Community Ecology</span> (in preparation)
* <span style="color:red">Bhadury, S.</span>, Rao, A. <span style="color:blue">SHIRE: Spatial Horseshoe Image-Basis Regression for Morphology and Gene Expression Associations in Spatial Transcriptomics</span> (in preparation)

## 5. Multi-Modal Integration & Imaging Genomics

<span style="text-align: justify">This direction combines histopathology, spatial transcriptomics, radiomics, and molecular features in one predictive or inferential model. The scientific targets include gene regulatory and ligand–receptor interactions, image–transcriptome associations, multimodal survival analysis, and the amount of molecular information carried by the embeddings of pathology foundation models.</span>

<div class="term-row" aria-label="Multimodal imaging genomics topics">
  <span>spatial multi-omics</span><span>computational pathology</span><span>pathology foundation models</span><span>radiogenomics</span><span>cell–cell communication</span>
</div>

* Tsang, A., Krishnan, S., Kulkarni, R., <span style="color:red">Bhadury, S.</span>, Rao, A., et al. <span style="color:blue">[Encoding functional edges in graphs to model spatially varying relationships in the tumor microenvironment](https://doi.org/10.1038/s44387-026-00075-5)</span>, **npj Artificial Intelligence**
* <span style="color:red">Bhadury, S.</span>, Tsang, A., Ray, D., Lagisetty, K., Kundu, S., Rao, A. <span style="color:blue">Graph-on-Vector Association Modeling of Histopathological and Transcriptomic Features in Lung Adenocarcinoma</span>, **npj Artificial Intelligence** (accepted)
* <span style="color:red">Bhadury, S.</span>, Kulkarni, R., Rao, A. <span style="color:blue">[Measuring Molecular Recoverability in Pathology Foundation Models](https://arxiv.org/abs/2612.43722)</span> (under review). [Code](https://github.com/sagnikbhadury/PathMI)
* <span style="color:red">Bhadury, S.</span>, Mohammed, S., Kurtek, S., Rao, A. <span style="color:blue">RISM: Radiomic Feature Integration with Spike-and-Slab for Multimodal Survival Analysis</span> (in preparation)

## 6. Causal Inference & Functional Data Analysis

<span style="text-align: justify">Two cell types can appear spatially close because a tissue contains more of both. I use causal mediation and sensitivity analysis to separate the part of a spatial co-occurrence explained by **tissue composition** from the part that reflects **spatial organization**, and I state the assumptions each step needs. In parallel, functional-depth classifiers turn curve-valued histopathology features into robust biomarkers for tumor subtyping.</span>

<div class="term-row" aria-label="Causal and functional data topics">
  <span>causal mediation</span><span>sensitivity analysis</span><span>compositional confounding</span><span>functional depth</span><span>interpretable biomarkers</span>
</div>

* <span style="color:red">Bhadury, S.</span>, Frankel, T.L., Rao, A. <span style="color:blue">[Cellular Proximity and Conditional Coordination in the Colorectal and Pancreatic Tumor Microenvironment: A Patient-Level Analysis of Multiplexed Imaging](https://doi.org/10.64898/2026.10.08.757632)</span>
* <span style="color:red">Bhadury, S.</span>, Frankel, T.L., Rao, A. <span style="color:blue">ABODE: Separating Tissue Organization from Cell Abundance when Comparing Patient Groups in Multiplexed Images</span> (submitted). [Code](https://github.com/sagnikbhadury/abode)
* <span style="color:red">Bhadury, S.</span>, Frankel, T.L., Rao, A. <span style="color:blue">[TERRAIN: Separating the Cellular Response from the Tumor Gradient in Multiplexed Tissue Images](https://arxiv.org/abs/2612.45208)</span> (submitted).
* <span style="color:red">Bhadury, S.</span>, Tsang, A.P., Ray, D., Lagisetty, K., Rao, A. <span style="color:blue">[Functional Depth Features of Spatial Pathway Graphs from Histology-Predicted Transcriptomics in Lung Adenocarcinoma and Squamous Cell Carcinoma](https://doi.org/10.21203/rs.3.rs-9347794/v1)</span>. [Code](https://github.com/sagnikbhadury/pathwaydepth)
* Mediation and sensitivity analyses of spatial cell-type co-occurrence patterns. [Code](https://github.com/sagnikbhadury/Causal-Inference)
* Elastic shape analysis of MRI-derived tumor contours in lower-grade glioma, released as the elasticshape MATLAB/Octave and Python packages for extracting and analyzing outlines from segmentation masks. [Code](https://github.com/sagnikbhadury/Shape-Analysis-of-LGG)

## 7. Bayesian Methods for AI & Interpretability

<span style="text-align: justify">Many questions about large neural networks are **high-dimensional variable selection** problems: which learned features carry a behavior, which components can be removed, and whether two models have learned the same thing. I apply global-local shrinkage, posterior uncertainty, and error-rate control to the **interpretability and compression of language models**. The specific tasks are selecting sparse-autoencoder features with calibrated uncertainty, testing whether the features a dictionary learns are used by the model, comparing dictionaries learned by different models, and deciding which components of a large language model can be pruned with statistical guarantees.</span>

<div class="term-row" aria-label="AI and interpretability topics">
  <span>sparse autoencoders</span><span>mechanistic interpretability</span><span>feature selection</span><span>model diffing</span><span>LLM pruning</span><span>error-rate control</span>
</div>

* <span style="color:red">Bhadury, S.</span> <span style="color:blue">Does the Route Matter? Functional Validation of Shared&ndash;Private Sparse Autoencoders</span>
* <span style="color:red">Bhadury, S.</span> <span style="color:blue">Comparing Sparse Autoencoder Dictionaries through Decoder Subspaces</span>
* Ongoing: horseshoe-based selection of sparse-autoencoder features, and Bayesian structured pruning of large language models with false-discovery control.

## 8. Clinical Trials & Longitudinal Biomedical Data

<span style="text-align: justify">At Penn Medicine, I work on **Bayesian clinical trial design** and on longitudinal modeling of repeated biomarker and outcome data. The models include joint models that link biomarker trajectories to time-to-event outcomes, mixed-effects models for serial plasma and omics measurements, and competing-risks frameworks for informative missingness due to death or dropout. This work also includes high-dimensional multi-omic integration across CyTOF, proteomics, transcriptomics, and cfDNA methylomics for biomedical phenotyping.</span>

<div class="term-row" aria-label="Clinical trials and longitudinal data topics">
  <span>Bayesian trial design</span><span>joint models</span><span>competing risks</span><span>informative missingness</span><span>multi-omic phenotyping</span>
</div>

---
