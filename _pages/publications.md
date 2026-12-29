---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
description: "Publications and preprints by Sagnik Bhadury in Bayesian graphical models, spatial statistics, cancer genomics, multiplexed tissue imaging, and multimodal learning."
redirect_from: 
- /publications.html
---

--- 

Peer-reviewed publications, preprints, and collaborative contributions are listed below. For questions about current manuscripts or ongoing work, please [email me](mailto:bhadury@upenn.edu).

# Selected Publications

* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> et al. <span style ="color:blue"> [ISPat: Informed Spatially Aware Patterns for Multiplexed Immunofluorescence data](https://www.nature.com/articles/s41598-026-35341-8)</span>, **Nature Scientific Reports**. A Bayesian spatial graphical model that recovers shared and region-specific cell-cell interaction networks from mIF imaging.</span>

  <figure class="align-center" style="max-width: 760px; margin: 0.75rem auto 1.25rem;">
    <img src="{{ '/images/research/ispat-pipeline.gif' | relative_url }}" alt="Animated walkthrough of the ISPat pipeline: stained mIF image, cell point patterns, domain-informed network, tumor sub-regions, spatial intensities, shared and region-specific interaction networks, simulation results and the PDAC versus IPMN comparison" loading="lazy">
    <figcaption>ISPat pipeline and analyses: from the stained multiplexed image to shared and tumor-region-specific interaction networks, simulation checks, and the PDAC versus IPMN comparison across tumor-density areas.</figcaption>
  </figure>
* <span style="text-align: justify">Tsang, A., Krishnan, S., Kulkarni, R., <span style ="color:red">Bhadury, S.</span>, Rao, A., et al. <span style ="color:blue"> [Encoding functional edges in graphs to model spatially varying relationships in the tumor microenvironment](https://doi.org/10.1038/s44387-026-00075-5)</span>, **npj Artificial Intelligence**.</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Rao, A. <span style ="color:blue"> [Estimating conditional cell population associations across tumor density trajectory in three dimensional tissue images (ISPat 3D)](https://www.nature.com/articles/s41598-026-73151-0)</span>, **Nature Scientific Reports**. The method extends ISPat to three-dimensional tissue images and estimates how conditional cell population associations change along tumor density trajectories. The R package [ISPAT3D](https://cran.r-project.org/web/packages/ISPAT3D/) is available on CRAN.</span>

  <figure class="align-center" style="max-width: 760px; margin: 0.75rem auto 1.25rem;">
    <img src="{{ '/images/research/ispat3d-pipeline.gif' | relative_url }}" alt="Animated walkthrough of the ISPat 3D pipeline on a registered colorectal cancer CyCIF volume: why 3D, the volumetric neighborhoods, tumor-density trajectory, and the conditional association networks along it" loading="lazy">
    <figcaption>ISPat 3D on a registered colorectal cancer CyCIF volume: single-plane versus volumetric neighborhoods, the tumor-density trajectory, and how conditional cell population associations change along it.</figcaption>
  </figure>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Tsang, A., Ray, D., Lagisetty, K., Kundu, S., Rao, A. <span style ="color:blue">Graph-on-Vector Association Modeling of Histopathological and Transcriptomic Features in Lung Adenocarcinoma</span>, **npj Artificial Intelligence** (accepted). Graph-on-vector regression of pathway, kinase and transcription-factor activities on participant-specific histomorphological phenotype graphs in TCGA-LUAD, with node-level Bayesian variable selection.</span>

  <figure class="align-center" style="max-width: 760px; margin: 0.75rem auto 1.25rem;">
    <img src="{{ '/images/research/gov-pipeline.gif' | relative_url }}" alt="Animated walkthrough of the graph-on-vector pipeline in TCGA lung adenocarcinoma: survival-rank cohort split, H&amp;E morphology, graph construction, molecular activity scores, graph-on-vector regression, and pathway, kinase and transcription-factor results" loading="lazy">
    <figcaption>Graph-on-vector association modeling in TCGA-LUAD: survival-rank cohort split, H&amp;E-derived morphology graphs, molecular activity scores, the graph-on-vector regression, and pathway, kinase and transcription-factor results.</figcaption>
  </figure>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Mitra, R., Gaskins, J. <span style ="color:blue"> [Fast Bayesian High-Dimensional Gaussian Graphical Model Estimation](https://arxiv.org/abs/2308.02713)</span>. This methods paper underlies the spatial and multi-modal graphical models above. The R package [GGMsubho](https://github.com/sagnikbhadury/GGMsubho) is available on GitHub.</span>

  <figure class="align-center" style="max-width: 760px; margin: 0.75rem auto 1.25rem;">
    <img src="{{ '/images/research/subho-pipeline.gif' | relative_url }}" alt="Animated walkthrough of the Graphical-SUBHO pipeline: data matrix, node-wise horseshoe regression, ranking of the predictors, step-up model selection, combining neighborhoods with the AND rule, and the estimated network, followed by the seven figures of the manuscript" loading="lazy">
    <figcaption>Graphical-SUBHO pipeline and results: node-wise horseshoe regression, ranking of the predictors, step-up model selection and the AND rule, illustrated on simulated data, followed by the simulation comparisons and the METABRIC triple-negative breast cancer gene networks.</figcaption>
  </figure>

See [Research]({{ "/research/" | relative_url }}) for how these fit into the broader research program, organized by theme.

# Manuscripts and Preprints

* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Mitra, R., Gaskins, J. <span style ="color:blue">[Fast Bayesian High-Dimensional Gaussian Graphical Model Estimation](https://arxiv.org/abs/2308.02713)</span>. R package: [GGMsubho](https://github.com/sagnikbhadury/GGMsubho).</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Gaskins, J., Rao, A. <span style ="color:blue">[Spatially Varying Graphical Models for Cell-Cell Interaction Networks in Multiplexed Tissue Imaging](https://doi.org/10.64898/2026.04.01.715977)</span></span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Tsang, A.P., Ray, D., Lagisetty, K., Rao, A. <span style ="color:blue">[Functional Depth Features of Spatial Pathway Graphs from Histology-Predicted Transcriptomics in Lung Adenocarcinoma and Squamous Cell Carcinoma](https://doi.org/10.21203/rs.3.rs-9347794/v1)</span></span>

  <figure class="align-center" style="max-width: 760px; margin: 0.75rem auto 1.25rem;">
    <img src="{{ '/images/research/functional-depth-pipeline.gif' | relative_url }}" alt="Animated walkthrough of the functional depth pipeline: H&amp;E slide, DeepSpot-predicted spatial expression labelled by dominant pathway, the spatial pathway graph, edge weights, pointwise Fraiman-Muniz depth relative to the cohort or to the slide, the evaluation design, and the classification, differential, decision-rule and fusion results" loading="lazy">
    <figcaption>Functional depth pipeline and results: spatial pathway graphs from histology-predicted expression in 900 TCGA lung cancer patients, edge weights represented by Population and Patient Referenced Depth, patient-level evaluation, the pathway pairs that lie closer in each subtype, validated decision rules and the fusion of the representations. The depth illustration uses a simulated reference sample.</figcaption>
  </figure>

* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Frankel, T.L., Rao, A. <span style ="color:blue">[Cellular Proximity and Conditional Coordination in the Colorectal and Pancreatic Tumor Microenvironment: A Patient-Level Analysis of Multiplexed Imaging](https://doi.org/10.64898/2026.10.08.757632)</span></span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">Which Outcomes Should Borrow? A Design-Based Grouped Horseshoe for Misaligned Multivariate Spatial Data</span>. A prior for joint spatial models of outcomes measured at different locations, with one shrinkage scale for each outcome and each block of outcomes measured together, so that the posterior decides which outcomes borrow from which. [Code](https://github.com/sagnikbhadury/meshedghs)</span>

  <figure class="align-center" style="max-width: 760px; margin: 0.75rem auto 1.25rem;">
    <img src="{{ '/images/research/meshedghs-pipeline.gif' | relative_url }}" alt="Animated walkthrough of the design-based grouped horseshoe: a HER2-positive breast tumor imaged cell by cell in three dimensions, six epithelial and stromal markers on a voxel grid, the zero-overlap and anchor split-panel designs, the correlation between panels across depth, the coregionalization model and its loading patterns, the groups of loadings and their shrinkage, the posterior traces and the borrowing share, the synthetic designs and results, the recovered marker maps, the prediction scores, the correlations between panels never measured together, and the borrowing shares in both designs" loading="lazy">
    <figcaption>Design-based grouped horseshoe, pipeline and results: consecutive slabs of a HER2-positive breast tumor volume are assigned to an epithelial or a stromal antibody panel, and a joint spatial model predicts each marker where it was not measured. The prior ties together the loadings of one marker on the factors of one panel, so the data decide how much each marker borrows from each panel. Checks on 260 synthetic data sets and the recovered maps, correlations and borrowing shares in the tumor volume follow.</figcaption>
  </figure>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Kulkarni, R., Rao, A. <span style ="color:blue">[Measuring Molecular Recoverability in Pathology Foundation Models](https://arxiv.org/abs/2612.43722)</span>. PathMI, a Bayesian estimator of the mutual information between a foundation model's representation of a tissue slide and a binary molecular state, reported with a permutation null, a numerical tolerance and patient-level uncertainty. [Code](https://github.com/sagnikbhadury/PathMI)</span>

  <figure class="align-center" style="max-width: 760px; margin: 0.75rem auto 1.25rem;">
    <img src="{{ '/images/research/pathmi-pipeline.gif' | relative_url }}" alt="Animated walkthrough of the PathMI pipeline: a colorectal cancer slide with a microsatellite-instability-high tumor and one with a microsatellite-stable tumor, the tiles of a slide, tile embeddings pooled to one vector for each patient and projected to 50 coordinates, the patients in two coordinates colored by molecular state, mutual information as the part of the label entropy that the representation removes, the horseshoe ranking of the coordinates, the walk over nested models and the estimate at the selected size, the permutation null, the resolution threshold and the number of patients needed, the measurements for four foundation models and three molecular states, tile-level maps of specific surprise, and the Recoverability Record of the twelve model and state pairs" loading="lazy">
    <figcaption>PathMI pipeline and results: the tiles of an H&amp;E slide are embedded by a foundation model, pooled to one vector for each patient and projected to 50 coordinates. A horseshoe logistic regression ranks the coordinates, and the log Bayes factor per patient of the model selected along the ranked sequence estimates the mutual information with the molecular state. The estimate is reported with a permutation null, a numerical tolerance and a patient-level interval, for four foundation models and three molecular states in 693 TCGA patients. The embedding vectors in the animation are drawn for illustration.</figcaption>
  </figure>

* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Frankel, T.L., Rao, A. <span style ="color:blue">[TERRAIN: Separating the Cellular Response from the Tumor Gradient in Multiplexed Tissue Images](https://arxiv.org/abs/2612.45208)</span>. A two-stage Bayesian model that separates how a cell population responds to tumor density from how steeply the tumor density varies within a tissue core, and compares the response between groups of patients.</span>

  <figure class="align-center" style="max-width: 760px; margin: 0.75rem auto 1.25rem;">
    <img src="{{ '/images/research/terrain-pipeline.gif' | relative_url }}" alt="Animated walkthrough of the TERRAIN pipeline: cell maps of two colorectal cancer tissue cores, the dependence of a correlation on the tumor gradient, the grid and cell counts per bin, the estimated tumor terrain with its uncertainty, the regression of B-cell density on the terrain, the split of the density into a part that follows the tumor, a part shared with other cells and a remaining patch, the information held by each core, the comparison of patient groups, the posterior distribution of the contrast, the simulation checks against published methods, the contrasts for every cell type, and the findings for B cells in colorectal cancer and biliary cells in hepatocellular carcinoma" loading="lazy">
    <figcaption>TERRAIN pipeline and results: segmented cells of a tissue core are counted on a grid, the tumor density is estimated as a latent surface, and the density of a responder cell type is regressed on that surface to give its response. A second model compares the responses between groups of patients. Simulation checks and the contrasts in the colorectal cancer and hepatocellular carcinoma CODEX cohorts follow.</figcaption>
  </figure>

* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">Does the Route Matter? Functional Validation of Shared&ndash;Private Sparse Autoencoders</span></span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">Comparing Sparse Autoencoder Dictionaries through Decoder Subspaces</span></span>
* <span style="text-align: justify">Wahl, D., Sravya, P., Altay, L., Do, K., Freeman, J., Gokul, A., ..., <span style ="color:red">Bhadury, S.</span>, et al. <span style ="color:blue">[Microenvironment-Derived Acetylated Amino Acids Promote Glioblastoma Treatment Resistance](https://doi.org/10.21203/rs.3.rs-10976328/v1)</span></span>

# Manuscripts in Preparation

* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Schwob, M., Datta, J., Rao, A. <span style ="color:blue">ReCoDe: Reference-Calibrated Cell-Type Compositions from Deconvolved Spatial Transcriptomics</span>. Deconvolutions against different single-cell reference atlases are treated as replicate measurements of one latent composition, so the disagreement between atlases is carried into every estimate.</span>

  <figure class="align-center" style="max-width: 760px; margin: 0.75rem auto 1.25rem;">
    <img src="{{ '/images/research/recode-pipeline.gif' | relative_url }}" alt="Animated walkthrough of the ReCoDe pipeline: a colorectal cancer Visium section, deconvolution of one spot against a Korean and a Belgian single-cell atlas, the disagreement between the two atlases across all spots, the calibrated measurement-error law, the model with one latent composition and two noisy readings, the simulation comparison with published methods, the cell types associated with CMS4, and the co-occurrence networks overall and within four pathologist regions" loading="lazy">
    <figcaption>ReCoDe pipeline and results: deconvolutions of fourteen colorectal cancer Visium sections against two reference atlases are treated as replicate measurements of one latent cell-type composition. The disagreement between atlases gives the measurement error, which is carried into the CMS4 associations and into co-occurrence networks for tumor, tumor with stroma, stroma and normal mucosa.</figcaption>
  </figure>

* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Schwob, M., Datta, J. <span style ="color:blue">Spatial Active-Set Ray Regression for Compositional Data: Methodology, Validation, and Applications in Spatial Transcriptomics and Community Ecology</span></span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Frankel, T.L., Rao, A. <span style ="color:blue">ABODE: Separating Tissue Organization from Cell Abundance when Comparing Patient Groups in Multiplexed Images</span>. A Bayesian decomposition that splits the difference between two patient groups in the spatial arrangement of two cell types into an organization difference, at equal cell abundance, and an abundance-related difference. [Code](https://github.com/sagnikbhadury/abode)</span>

  <figure class="align-center" style="max-width: 760px; margin: 0.75rem auto 1.25rem;">
    <img src="{{ '/images/research/abode-pipeline.gif' | relative_url }}" alt="Animated walkthrough of the ABODE pipeline: three simulated fields in which cell numbers or arrangement change a spatial measure, the decomposition into an organization difference and an abundance-related difference, the cell table of a hepatocellular carcinoma core, the two abundance numbers of each image, regional separation from squares and a spatial field, signed asymmetry from neighbors within 30 pixels, the hierarchical Bayesian model, the posterior distribution and decision rule, false-positive rates on real tissue, and the decompositions and survival associations in pancreatic, colorectal and liver cohorts" loading="lazy">
    <figcaption>ABODE pipeline and results: segmented cells from two patient groups, the abundance of each image, the two spatial features on public hepatocellular carcinoma cores, the Bayesian model and its decision rule, the false-positive check on real tissue, and the decompositions in the pancreatic, colorectal and hepatocellular carcinoma cohorts.</figcaption>
  </figure>

* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Mohammed, S., Kurtek, S., Rao, A. <span style ="color:blue">RISM: Radiomic Feature Integration with Spike-and-Slab for Multimodal Survival Analysis</span></span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Mitra, R., Gaskins, J. <span style ="color:blue">Bayesian Joint Estimation of Multiple Graphs through Shared Shrinkage</span></span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Rao, A. <span style ="color:blue">SHIRE: Spatial Horseshoe Image-Basis Regression for Morphology and Gene Expression Associations in Spatial Transcriptomics</span></span>

# Software

* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[ISPAT3D: Spatial Conditional Association Networks in Registered Tumor Volumes](https://cran.r-project.org/web/packages/ISPAT3D/)</span>, R package on **CRAN** (v0.3.1). [GitHub](https://github.com/sagnikbhadury/ISPAT-3D)</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[ISPAT: Informed Spatially Aware Patterns for Multiplexed Immunofluorescence Data](https://github.com/sagnikbhadury/ISPAT)</span>, R package on **GitHub** (v0.1.0).</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[GOV: Graph on Vector Regression with Latent Scale Gaussian Process](https://github.com/sagnikbhadury/GOV)</span>, R package on **GitHub** (v0.2.0).</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Mitra, R., Gaskins, J. <span style ="color:blue">[GGMsubho: Sparse Gaussian Graphical Model Estimation with Step-Up Bayesian Horseshoe Selection](https://github.com/sagnikbhadury/GGMsubho)</span>, R package on **GitHub** (v0.1.0).</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[Spatial Methods Workbench]({{ "/spatial-methods-workbench/" | relative_url }})</span> (v0.4.0). [Application](https://sagnikbhadury.shinyapps.io/spatial-methods-workbench/) | [Zenodo](https://doi.org/10.5281/zenodo.23627817) | [GitHub](https://github.com/sagnikbhadury/SpatialMethodsWorkbench)</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Gaskins, J., Rao, A. <span style ="color:blue">[GPGHS: Spatially Varying Conditional-Dependence Networks with the Gaussian Process Group Horseshoe](https://github.com/sagnikbhadury/GP-GHS)</span>, R package on **GitHub** (v1.0.1).</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[meshedghs: Adaptive Borrowing Across Misaligned Outcomes in Meshed Gaussian Process Coregionalization Models](https://github.com/sagnikbhadury/meshedghs)</span>, R package on **GitHub** (v0.1.3).</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span>, Tsang, A., Rao, A. <span style ="color:blue">[pathwaydepth: Depth Features for Spatial Pathway Graphs](https://github.com/sagnikbhadury/pathwaydepth)</span>, R package on **GitHub** (v0.1.2).</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[rism: Radiomic Feature Integration with Spike-and-Slab for Multimodal Survival Analysis](https://github.com/sagnikbhadury/rism)</span>, R package on **GitHub** (v0.2.2).</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[spatialMIFtools: Patient-Level Spatial Analysis of Multiplex Tissue Imaging Data](https://github.com/sagnikbhadury/spatialMIFtools)</span>, R package with native R and Python backends on **GitHub** (v0.1.0).</span>
* <span style="text-align: justify">Chandra, N. K., <span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[PrecFact: Bayesian Precision Factor Analysis for Gaussian Graphical Models](https://github.com/sagnikbhadury/PrecFact)</span>, R package on **GitHub** (v1.1.0). Method: Chandra, Müller and Sarkar, [Bayesian Analysis](https://doi.org/10.1214/24-BA1461).</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[sblreg: Symmetric Bilinear Regression for Signal Subgraph Estimation](https://github.com/sagnikbhadury/sblreg)</span>, R/C++ package on **GitHub** (v0.1.0). Method: Wang, Zhang and Dunson, [IEEE Transactions on Signal Processing](https://doi.org/10.1109/TSP.2019.2899818) (2019).</span>
* <span style="text-align: justify">Niu, Y., Ni, Y., Pati, D., Mallick, B. K., <span style ="color:red">Bhadury, S.</span> (maintainer). <span style ="color:blue">[covassistedGM: Covariate-Assisted Bayesian Graph Learning for Heterogeneous Data](https://github.com/sagnikbhadury/cov_assistedGM)</span>, R package on **GitHub** (v0.1.0).</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[Causal-Inference: Mediation and Sensitivity Analyses of Compositional and Spatial Pathways in the Tumor Microenvironment](https://github.com/sagnikbhadury/Causal-Inference)</span>, analysis code on **GitHub**.</span>
* <span style="text-align: justify"><span style ="color:red">Bhadury, S.</span> <span style ="color:blue">[elasticshape: Elastic Shape Analysis of 2D and 3D Segmentation Masks](https://github.com/sagnikbhadury/Shape-Analysis-of-LGG)</span>, MATLAB/Octave and Python packages on **GitHub** (v1.0.0). [MATLAB](https://github.com/sagnikbhadury/Shape-Analysis-of-LGG/tree/main/matlab) | [Python](https://github.com/sagnikbhadury/Shape-Analysis-of-LGG/tree/main/python)</span>

# Published
* Pediatrics: <span style="text-align: justify"> Scott, M., Metcalf, C., <span style ="color:red">Bhadury, S.</span>, et al., <span style ="color:blue"> [Impact of COVID-19 Pandemic Healthcare Restrictions on Utilization and Diagnostic Yield of Outpatient Transthoracic Echocardiograms](https://publications.aap.org/pediatrics/article/149/1/338/185976)</span> </span>
* Journal of the Pediatric Infectious Diseases Society: <span style="text-align: justify"> Wattles, B.A. , Smith, M.J. , Feygin Y. , Jawad K.S. , <span style ="color:red">Bhadury, S.</span>, et al., <span style ="color:blue">[Recurrent antibiotic use in Kentucky children with 6 years continuous Medicaid enrollment](https://doi.org/10.1093/jpids/piac079)</span> </span>
* Nature Scientific Reports: <span style="text-align: justify"> <span style ="color:red">Bhadury, S.</span> et al. <span style ="color:blue"> [ISPat: Informed Spatially Aware Patterns for Multiplexed Immunofluorescence data](https://www.nature.com/articles/s41598-026-35341-8)  </span>
* npj Artificial Intelligence: Tsang, A., Krishnan, S., Kulkarni, R., <span style="text-align: justify"> <span style ="color:red">Bhadury, S.</span> Rao, A., et al. <span style ="color:blue"> [Encoding functional edges in graphs to model spatially varying relationships in the tumor microenvironment.](https://doi.org/10.1038/s44387-026-00075-5)  </span>
* Nature Scientific Reports: <span style="text-align: justify"> <span style ="color:red">Bhadury, S.</span>, Rao, A. <span style ="color:blue"> [Estimating conditional cell population associations across tumor density trajectory in three dimensional tissue images (ISPat 3D)](https://www.nature.com/articles/s41598-026-73151-0)  </span>
* npj Artificial Intelligence: <span style="text-align: justify"> <span style ="color:red">Bhadury, S.</span>, Tsang, A., Ray, D., Lagisetty, K., Kundu, S., Rao, A. <span style ="color:blue"> Graph-on-Vector Association Modeling of Histopathological and Transcriptomic Features in Lung Adenocarcinoma (accepted)</span>  </span>


# Others 


* <span style="text-align: justify"> Palavalasa, S., <span style ="color:red">Bhadury, S.</span>, et al.  <span style ="color:blue"> [Immune-microenvironment-derived acetylated amino acids promote treatment resistance in glioblastoma by facilitating DNA repair through histone acetylation](https://doi.org/10.1093/neuonc/noag189.1248)</span>, **Neuro-Oncology 2026** </span>

* <span style="text-align: justify"> Palavalasa, S., Freeman, J., Singer, A., Gokul, A., Baker, E., Scott, A., Wilder-Romans, K., Shankar, S., Ravikumar, V., <span style ="color:red">Bhadury, S.</span>, et al.  <span style ="color:blue"> [Microglia in the Glioblastoma Microenvironment Secrete Acetylated Amino Acids which Assist in the Repair of Radiation-Induced DNA Damage](https://doi.org/10.1093/neuonc/noae165.1203)</span>, **Neuro-Oncology 2024** </span>

* <span style="text-align: justify"> Sravya, P., Freeman, J. , Gokul, A., <span style ="color:red">Bhadury, S.</span>, et al.  <span style ="color:blue"> [Microenvironment-derived acetylated amino acids promote glioblastoma DNA repair by rerouting glucose fates and enhancing histone acetylation](https://academic.oup.com/neuro-oncology/article/27/Supplement_5/v464/8319942)</span>, **Neuro-Oncology 2025** </span>

* <span style="text-align: justify"> Shankar, S., Ravikumar, V., Tripathy, A.,  <span style ="color:red">Bhadury, S.</span>, et al.  <span style ="color:blue"> [Glioblastoma evolution and resistance is mediated by a shift in cell state and tumor microenvironmental interactions](https://aacrjournals.org/cancerres/article/84/5_Supplement_1/B001/734329)</span>, **Cancer Research 2024** </span>

* <span style="text-align: justify"> Tripathi, A., Shankar, S., Ravikumar, V., <span style ="color:red">Bhadury, S.</span>, et al.  <span style ="color:blue"> [Single Cell Sequencing of Recurrent Glioblastoma Defines Cellular States Associated with Therapy Resistance](https://academic.oup.com/neuro-oncology/article/25/Supplement_5/v292/7406172)</span>, **Neuro-Oncology 2023** </span>

* <span style="text-align: justify"> Sravya, P., Singer, A. , Scott, AJ., <span style ="color:red">Bhadury, S.</span>, et al.  <span style ="color:blue"> [Microglia in the Glioblastoma Microenvironment Assist Repair of Radiation-Induced DNA Damage in a Contact-Independent Manner](https://academic.oup.com/neuro-oncology/article/25/Supplement_5/v98/7405697)</span>, **Neuro-Oncology 2023** </span>

* <span style="text-align: justify"> Scott, M., Metcalf, C., <span style ="color:red">Bhadury, S.</span>, et al., <span style ="color:blue"> [Impact of COVID-19 Pandemic Healthcare Restrictions on Utilization and Diagnostic Yield of Outpatient Transthoracic Echocardiograms](https://doi.org/10.1017/S1047951122003535)</span>,  **Cardiology in the Young 2022** </span>


* <span style="text-align: justify"> Jackson, C.N., Duncan, S.D., Creel, L.M., Feygin, Y., <span style ="color:red">Bhadury, S.</span> et al., <span style ="color:blue"> [Using Queuing Theory to Determine Optimal Obstetrical Bed Numbers](https://academyhealth.confex.com/academyhealth/2022arm/meetingapp.cgi/Paper/53422)</span>, Accepted in Conference **Pediatric Academic Societies 2022 & Academy Health Annual Research Meeting 2022** </span>

*  <span style="text-align: justify"> Duncan, S.D., Creel, L.M., <span style ="color:red">Bhadury, S.</span> et al., <span style ="color:blue"> [Using Queuing Theory to Determine Optimal NICU Bed Numbers](https://academyhealth.confex.com/academyhealth/2022arm/meetingapp.cgi/Paper/53170)</span>, Accepted in Conference **Pediatric Academic Societies 2022 & Academy Health Annual Research Meeting 2022** </span>
  
* <span style="text-align: justify"> Duncan, S.D.,Feygin, Y., <span style ="color:red">Bhadury, S.</span> et al.,  <span style ="color:blue"> [Declining Access to Obstetrical Beds in Rural Kentucky](https://academyhealth.confex.com/academyhealth/2022arm/meetingapp.cgi/Paper/53463)</span>, Accepted in Conference **Pediatric Academic Societies 2022 & Academy Health Annual Research Meeting 2022** </span>

*  <span style="text-align: justify"> Green, J.V., Bryant, K.A., Boland, L.F., Stout, G.G., Junkins, A.D., Stahl, J.A., Feygin, Y., <span style ="color:red">Bhadury, S.</span>, Espinosa, C.,  <span style ="color:blue"> [Increased NICU mupirocin use drives MRSA mupirocin resistance but not transmission or invasive infection](https://virtual2021.pas-meeting.org/fsPopup.asp?efp=WldIRlFRV1gxNDAzOA&PosterID=365942&rnd=0.5142702&mode=posterinfo)</span>, **Poster at Annual Meeting of Pediatric Academic Societies 2021 - E-PAS2021:4909-HP-QA.478** </span>

* <span style="text-align: justify"> May, M.E. , <span style ="color:red">Bhadury, S.</span>, Gaskins, J., Dunlap, N.E. <span style ="color:blue"> [Comparison of Outcomes and Pulmonary Toxicity of Motion Management Methods in Stereotactic Body Radiation Therapy for the Treatment of Early Stage Non-Small Cell Lung Cancer](https://www.sciencedirect.com/science/article/pii/S0360301619321960)</span>, **Proceedings of the 61st Annual Meeting of the American Society for Radiation Oncology 2019** </span>

* <span style="text-align: justify">  May, M.E. , <span style ="color:red">Bhadury, S.</span>, Gaskins, J., Dunlap, N.E. <span style ="color:blue"> [Assessing the Relationship of Background Lung Density on Outcome and Toxicity after Stereotactic Body Radiation Therapy](https://www.sciencedirect.com/science/article/pii/S0360301619300768)</span>, **Proceedings of the 61st Annual Meeting of the American Society for Radiation Oncology 2019** </span>



<!---# Thesis

* <span style="text-align: justify"> <span style ="color:red">Bhadury, Sagnik K.</span> <span style ="color:blue"> [Bayesian Methods for Graphical Models with Neighborhood Selection](https://ir.library.louisville.edu/etd/4001/)</span>, PhD Dissertation Thesis Advisors: **Gaskins, Jeremy T. and Mitra, Ritendranath** </span>
--->

---







