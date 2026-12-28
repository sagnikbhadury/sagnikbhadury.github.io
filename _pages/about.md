---
layout: home
title: "Sagnik Bhadury"
seo_title: "Sagnik Bhadury: Bayesian Biostatistics and Clinical Trial Methods"
permalink: /
author_profile: false
description: "Research Associate at Penn Medicine developing Bayesian methods for clinical trials, biomedical phenotyping, graphical models, and spatial data."
schema_type: ProfilePage
redirect_from:
  - /about.html
---

<section class="home-hero">
  <div class="home-hero__copy">
    <p class="eyebrow"><span></span> Research Associate · Penn Medicine</p>
    <h1>Bayesian methods for complex biomedical data and <em>clinical trials</em>.</h1>
    <p class="home-hero__lead">I develop Bayesian statistical methods, machine-learning models, and bioinformatic pipelines for clinical trials, biomedical phenotyping, molecular cohorts, and high-dimensional spatial data.</p>
    <div class="home-actions">
      <a class="button button--primary" href="{{ '/research/' | relative_url }}">Explore my research <span aria-hidden="true">→</span></a>
      <a class="button button--quiet" href="{{ '/publications/' | relative_url }}">View publications</a>
    </div>
    <ul class="home-meta" aria-label="Current role and location">
      <li><i class="fa fa-building-o" aria-hidden="true"></i> University of Pennsylvania</li>
      <li><i class="fa fa-map-marker" aria-hidden="true"></i> Philadelphia, Pennsylvania</li>
    </ul>
  </div>

  <div class="home-hero__portrait">
    <div class="portrait-frame">
      <img src="{{ '/images/PORTRAIT.jpg' | relative_url }}" alt="Portrait of Sagnik Bhadury">
      <div class="portrait-card">
        <span class="status-dot" aria-hidden="true"></span>
        <p><strong>Current focus</strong><br>Bayesian trial design &amp; biomedical phenotyping</p>
      </div>
    </div>
  </div>
</section>

<section class="home-intro" aria-labelledby="intro-title">
  <div>
    <p class="section-kicker">What I do</p>
    <h2 id="intro-title">Statistical methods for questions that arise in clinical and biomedical studies.</h2>
  </div>
  <div class="home-intro__body">
    <p>I am a Research Associate in the <a href="https://dbei.med.upenn.edu/">Department of Biostatistics, Epidemiology and Informatics</a> at Penn Medicine and the University of Pennsylvania. I work with <a href="https://dbei.med.upenn.edu/staff/michael-harhay-phd-mph/">Michael Harhay, PhD</a>, and colleagues in the <a href="https://dbei.med.upenn.edu/center-of-excellence/center-for-clinical-trials-innovation-ccti/">Center for Clinical Trials Innovation</a> and the <a href="https://pair.upenn.edu/">Palliative and Advanced Illness Research (PAIR) Center</a>.</p>
    <p>My current work covers ARDS, pneumonia, and sepsis phenotyping, molecular cohort studies, and Bayesian early-phase trial design. These problems draw on my earlier work in Bayesian variable selection, graphical models, and spatial methods for high-dimensional biomedical data.</p>
    <p>Previously, I was a Postdoctoral Research Fellow at the University of Michigan, where I worked with <a href="https://sibl.lab.medicine.umich.edu/">Arvind Rao, PhD</a>. I earned my PhD in Biostatistics from the University of Louisville in 2022 under Jeremy Gaskins, PhD, and the late Riten Mitra, PhD.</p>
  </div>
</section>

<section class="home-section" aria-labelledby="themes-title">
  <div class="section-heading">
    <div>
      <p class="section-kicker">Research themes</p>
      <h2 id="themes-title">Eight connected research directions</h2>
    </div>
    <a class="text-link" href="{{ '/research/' | relative_url }}">See the full research program <span aria-hidden="true">→</span></a>
  </div>

  <div class="theme-grid">
    <a class="theme-card" href="{{ '/research/#1-bayesian-graphical-models--sparse-network-estimation' | relative_url }}">
      <span class="theme-card__number">01</span>
      <h3>Graphical models</h3>
      <p>Bayesian Gaussian graphical models estimate the conditional-dependence network among many variables. I work on scalable estimation under horseshoe and spike-and-slab priors, joint estimation of related networks, and regression on a network-valued predictor.</p>
      <span class="theme-card__arrow" aria-hidden="true">↗</span>
    </a>
    <a class="theme-card" href="{{ '/research/#2-spatial-statistics-for-multiplexed-tissue-imaging' | relative_url }}">
      <span class="theme-card__number">02</span>
      <h3>Spatial statistics</h3>
      <p>Spatially varying graphical models recover shared and region-specific cell–cell interaction networks from 2D and 3D multiplexed immunofluorescence images. An edge can change strength across tissue regions (ISPat, ISPat 3D, GP–GHS).</p>
      <span class="theme-card__arrow" aria-hidden="true">↗</span>
    </a>
    <a class="theme-card" href="{{ '/research/#3-gaussian-processes--spatial-point-patterns' | relative_url }}">
      <span class="theme-card__number">03</span>
      <h3>Gaussian processes</h3>
      <p>Multivariate Gaussian processes borrow strength across outcomes measured at misaligned locations, with shrinkage priors deciding how much to borrow. A parallel line models the cell locations themselves as spatial point patterns.</p>
      <span class="theme-card__arrow" aria-hidden="true">↗</span>
    </a>
    <a class="theme-card" href="{{ '/research/#4-spatial-transcriptomics--compositional-data' | relative_url }}">
      <span class="theme-card__number">04</span>
      <h3>Compositional data</h3>
      <p>Spot-level spatial transcriptomics yields cell-type proportions that sum to one, contain exact zeros, and are spatially dependent. I develop regression models for such compositions and image-basis models that link morphology to expression on the same section.</p>
      <span class="theme-card__arrow" aria-hidden="true">↗</span>
    </a>
    <a class="theme-card" href="{{ '/research/#5-multi-modal-integration--imaging-genomics' | relative_url }}">
      <span class="theme-card__number">05</span>
      <h3>Multi-modal integration</h3>
      <p>Histopathology, spatial transcriptomics, radiomics, and molecular features enter one predictive or inferential model. Current targets are graph-on-vector regression in lung adenocarcinoma and the molecular information carried by pathology foundation-model embeddings.</p>
      <span class="theme-card__arrow" aria-hidden="true">↗</span>
    </a>
    <a class="theme-card" href="{{ '/research/#6-causal-inference--functional-data-analysis' | relative_url }}">
      <span class="theme-card__number">06</span>
      <h3>Causal &amp; functional data</h3>
      <p>Causal mediation separates the part of a spatial co-occurrence explained by tissue composition from the part that reflects spatial organization. Functional-depth classifiers turn curve-valued histopathology features into interpretable biomarkers for tumor subtyping.</p>
      <span class="theme-card__arrow" aria-hidden="true">↗</span>
    </a>
    <a class="theme-card" href="{{ '/research/#7-bayesian-methods-for-ai--interpretability' | relative_url }}">
      <span class="theme-card__number">07</span>
      <h3>Bayesian methods for AI</h3>
      <p>Which learned features carry a behavior, and which components can be removed, are high-dimensional variable-selection questions. I apply global-local shrinkage and error-rate control to sparse-autoencoder features and to the pruning of language models.</p>
      <span class="theme-card__arrow" aria-hidden="true">↗</span>
    </a>
    <a class="theme-card" href="{{ '/research/#8-clinical-trials--longitudinal-biomedical-data' | relative_url }}">
      <span class="theme-card__number">08</span>
      <h3>Clinical trials &amp; longitudinal data</h3>
      <p>At Penn Medicine I work on Bayesian early-phase trial design and on longitudinal models for repeated biomarker and outcome data, including joint and competing-risks models. The same program integrates CyTOF, proteomic, transcriptomic, and cfDNA data for critical-care phenotyping.</p>
      <span class="theme-card__arrow" aria-hidden="true">↗</span>
    </a>
  </div>
</section>

<section class="home-section home-featured" aria-labelledby="featured-title">
  <div class="section-heading">
    <div>
      <p class="section-kicker">Selected work</p>
      <h2 id="featured-title">Current work, published methods, and manuscripts</h2>
    </div>
    <a class="text-link" href="{{ '/datasets/' | relative_url }}">Browse data &amp; projects <span aria-hidden="true">→</span></a>
  </div>

  <div class="featured-list featured-list--two featured-list--lead">
    <article>
      <p class="card-label">Current work · Penn Medicine</p>
      <h3>Critical-care phenotyping</h3>
      <p>I work on phenotyping of ARDS, pneumonia, and sepsis in molecular cohort studies. The analyses integrate CyTOF, proteomic, transcriptomic, and cfDNA methylomic data measured on the same patients.</p>
      <a class="text-link" href="{{ '/research/#8-clinical-trials--longitudinal-biomedical-data' | relative_url }}">Read the research theme <span aria-hidden="true">→</span></a>
    </article>
    <article>
      <p class="card-label">Current work · Penn Medicine</p>
      <h3>Bayesian trial design</h3>
      <p>With Michael Harhay, PhD, and the Center for Clinical Trials Innovation, I work on Bayesian early-phase trial design. The longitudinal models include joint models that link biomarker trajectories to time-to-event outcomes and competing-risks models for missingness due to death or dropout.</p>
      <a class="text-link" href="{{ '/research/#8-clinical-trials--longitudinal-biomedical-data' | relative_url }}">Read the research theme <span aria-hidden="true">→</span></a>
      <a class="text-link" href="https://dbei.med.upenn.edu/center-of-excellence/center-for-clinical-trials-innovation-ccti/">Center for Clinical Trials Innovation <span aria-hidden="true">↗</span></a>
    </article>
  </div>

  <div class="featured-grid">
    <article class="featured-card featured-card--visual">
      <div class="featured-card__image">
        <img src="{{ '/images/research/ispat-schematic.svg' | relative_url }}" alt="Diagram of the ISPat spatial graphical model">
      </div>
      <div class="featured-card__body">
        <p class="card-label">Published · Scientific Reports</p>
        <h3>ISPat</h3>
        <p>ISPat (Informed Spatially Aware Patterns) is a Bayesian spatial graphical model for multiplexed immunofluorescence images. It recovers the cell-cell interaction network shared across tumor-density areas and the part specific to each area, and it admits prior biological knowledge about which interactions to expect. In pancreatic tissue the model separates PDAC from IPMN by interactions that differ only in the intermediate-density areas. The 2D fit runs through the CRAN package ISPAT3D.</p>
        <div class="card-links">
          <a href="https://www.nature.com/articles/s41598-026-35341-8">Read paper ↗</a>
          <a href="https://github.com/sagnikbhadury/ISPAT">View code ↗</a>
          <a href="https://cran.r-project.org/web/packages/ISPAT3D/">ISPAT3D on CRAN ↗</a>
        </div>
      </div>
    </article>

    <div class="featured-list">
      <article>
        <p class="card-label">Published · Scientific Reports · R package on CRAN</p>
        <h3>ISPat 3D</h3>
        <p>ISPat 3D extends ISPat to registered three-dimensional tissue volumes. It estimates how conditional cell population associations change along the tumor density trajectory, with volumetric neighborhoods in place of single-plane ones. The method is implemented in the R package ISPAT3D (v0.3.1 on CRAN).</p>
        <a class="text-link" href="https://www.nature.com/articles/s41598-026-73151-0">Read article <span aria-hidden="true">↗</span></a>
        <a class="text-link" href="https://cran.r-project.org/web/packages/ISPAT3D/">ISPAT3D on CRAN <span aria-hidden="true">↗</span></a>
        <a class="text-link" href="https://github.com/sagnikbhadury/ISPAT-3D">View code <span aria-hidden="true">↗</span></a>
      </article>
      <article>
        <p class="card-label">Accepted · npj Artificial Intelligence</p>
        <h3>Graph-on-vector regression</h3>
        <p>Graph-on-vector regression relates pathway, kinase and transcription-factor activities to participant-specific histomorphological phenotype graphs in TCGA lung adenocarcinoma, with node-level Bayesian variable selection.</p>
        <a class="text-link" href="{{ '/publications/' | relative_url }}">See publications <span aria-hidden="true">→</span></a>
      </article>
    </div>
  </div>

  <div class="featured-list featured-list--three">
    <article>
      <p class="card-label">Manuscript · Multiplexed imaging</p>
      <h3>TERRAIN</h3>
      <p>TERRAIN is a two-stage Bayesian model that separates how a cell population responds to tumor density from how steeply the tumor density varies within a tissue core, and compares the response between groups of patients.</p>
      <a class="text-link" href="{{ '/publications/' | relative_url }}">See publications <span aria-hidden="true">→</span></a>
    </article>
    <article>
      <p class="card-label">Manuscript · Multiplexed imaging</p>
      <h3>ABODE</h3>
      <p>ABODE is a Bayesian decomposition that splits the difference between two patient groups in the spatial arrangement of two cell types into an organization difference, at equal cell abundance, and an abundance-related difference.</p>
      <a class="text-link" href="{{ '/publications/' | relative_url }}">See publications <span aria-hidden="true">→</span></a>
      <a class="text-link" href="https://github.com/sagnikbhadury/abode">View code <span aria-hidden="true">↗</span></a>
    </article>
    <article>
      <p class="card-label">Manuscript · Spatial transcriptomics</p>
      <h3>ReCoDe</h3>
      <p>ReCoDe treats deconvolutions against different single-cell reference atlases as replicate measurements of one latent composition, so the disagreement between atlases is carried into every estimate.</p>
      <a class="text-link" href="{{ '/publications/' | relative_url }}">See publications <span aria-hidden="true">→</span></a>
    </article>
  </div>
</section>

<section class="home-section home-featured" aria-labelledby="software-title">
  <div class="section-heading">
    <div>
      <p class="section-kicker">Software</p>
      <h2 id="software-title">Open-source implementations</h2>
    </div>
    <a class="text-link" href="https://github.com/sagnikbhadury">Explore GitHub <span aria-hidden="true">↗</span></a>
  </div>

  <div class="featured-list featured-list--two">
    <article>
      <p class="card-label">Open-source methods · R, C++ and Python</p>
      <h3>Ten research repositories</h3>
      <p>Each published method has a public implementation. The repositories cover spatial interaction networks in 2D and 3D tissue images (ISPAT, ISPAT-3D, GP-GHS), adaptive borrowing across misaligned outcomes in meshed Gaussian process models (meshedghs), patient-level analysis of multiplex imaging (spatialMIFtools), graph-on-vector regression of molecular activity on histology graphs (GOV), causal mediation, functional depth, and tumor shape analysis.</p>
      <a class="text-link" href="https://github.com/sagnikbhadury">Explore GitHub <span aria-hidden="true">↗</span></a>
    </article>
    <article>
      <p class="card-label">Research software · v0.4.0 · DOI archived</p>
      <h3>Spatial Methods Workbench</h3>
      <p>The Workbench collects the spatial methods from this research program in one guided analysis platform with twelve executable paths. The ISPat 2D, ISPat 3D, and GP–GHS paths run through the CRAN package ISPAT3D 0.3.1 and GPGHS 1.0.1.</p>
      <a class="text-link" href="{{ '/spatial-methods-workbench/' | relative_url }}">Learn more <span aria-hidden="true">→</span></a>
      <a class="text-link" href="https://sagnikbhadury.shinyapps.io/spatial-methods-workbench/">Launch application <span aria-hidden="true">↗</span></a>
    </article>
  </div>
</section>

<section class="modality-band" aria-labelledby="modalities-title">
  <div>
    <p class="section-kicker">Data modalities</p>
    <h2 id="modalities-title">One set of statistical tools, applied across biomedical data types.</h2>
  </div>
  <ul>
    <li>Critical-care phenotyping</li>
    <li>Early-phase clinical trials</li>
    <li>Molecular cohorts &amp; spatial omics</li>
    <li>Tissue imaging &amp; radiomics</li>
  </ul>
  <a class="modality-band__link" href="{{ '/research-domains/' | relative_url }}">Read the research domain guide <span aria-hidden="true">→</span></a>
</section>

<section class="contact-band">
  <div>
    <p class="section-kicker">Contact</p>
    <h2>Interested in a statistical or biomedical collaboration?</h2>
  </div>
  <div class="contact-band__actions">
    <a class="button button--light" href="{{ '/work-with-me/' | relative_url }}">Ways to work together <span aria-hidden="true">→</span></a>
    <a class="contact-email" href="mailto:bhadury@upenn.edu">bhadury@upenn.edu</a>
    <div class="contact-social">
      <a href="https://github.com/sagnikbhadury" aria-label="GitHub"><i class="fa fa-github" aria-hidden="true"></i></a>
      <a href="https://www.linkedin.com/in/sagnik-k-bhadury" aria-label="LinkedIn"><i class="fa fa-linkedin" aria-hidden="true"></i></a>
      <a href="https://www.researchgate.net/profile/Sagnik-Bhadury" aria-label="ResearchGate"><i class="ai ai-researchgate" aria-hidden="true"></i></a>
    </div>
  </div>
</section>
