# Awesome AI for Biologics

[![Link check](https://github.com/tuigoku1212/awesome-ai-for-biologics/actions/workflows/links.yml/badge.svg)](https://github.com/tuigoku1212/awesome-ai-for-biologics/actions/workflows/links.yml)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg)](LICENSE)

> A curated list of published literature, datasets, models and open-source tools for machine learning on antibodies, proteins and other biologics.

Machine learning is changing how antibodies and other protein therapeutics are discovered, engineered and developed. This list collects the papers, models, datasets and tools that matter for that work, from protein language models and structure predictors to developability, immunogenicity and formulation. Quality over quantity: every entry was checked against its primary record (Crossref, arXiv, bioRxiv or the GitHub API) before it was added, and the verification trail is kept in [`data/entries.yml`](data/entries.yml).

## Legend

📄 paper · 💻 code · 🗃️ dataset/database · 🧰 tool · ⚠️ licence restricts commercial use or carries notable conditions (read from the repository or vendor page when the entry was checked; always confirm before commercial use)

Each entry reads: icon, linked title or tool name, one factual sentence, then *(year · venue · code link)*. "Year" is the year of the cited record (first preprint version for preprints).

## Contents

- [Reviews & surveys](#reviews--surveys) (6)
- [Protein language models](#protein-language-models) (9)
- [Antibody language & generative models](#antibody-language--generative-models) (7)
- [Structure prediction](#structure-prediction) (10)
- [Protein & antibody design](#protein--antibody-design) (11)
- [Developability, stability & solubility](#developability-stability--solubility) (8)
- [Immunogenicity & humanness](#immunogenicity--humanness) (6)
- [Formulation & manufacturability](#formulation--manufacturability) (6)
- [Datasets & databases](#datasets--databases) (11)
- [Benchmarks](#benchmarks) (7)
- [Tools & libraries](#tools--libraries) (9)
- [Maintenance](#maintenance)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)
- [License](#license)

## Reviews & surveys

_Start here: overviews of machine learning for protein engineering and antibody development._

- 📄 [Machine-learning-guided directed evolution for protein engineering](https://doi.org/10.1038/s41592-019-0496-6) — Overview of how machine-learning models trained on sequence–function data can steer directed evolution of proteins. *(2019 · Nature Methods)*
- 📄 [Machine learning for functional protein design](https://doi.org/10.1038/s41587-024-02127-0) — Review of how machine learning is used for functional protein design, covering fitness prediction and generative approaches. *(2024 · Nature Biotechnology)*
- 📄 [Designing proteins with language models](https://doi.org/10.1038/s41587-024-02123-4) — Review of how protein language models are used to design proteins, from sequence generation to fitness prediction. *(2024 · Nature Biotechnology)*
- 📄 [Computational and artificial intelligence-based methods for antibody development](https://doi.org/10.1016/j.tips.2022.12.005) — Review of computational and AI-based methods across the antibody development pipeline. *(2023 · Trends in Pharmacological Sciences)*
- 📄 [Antibody design using deep learning: from sequence and structure design to affinity maturation](https://doi.org/10.1093/bib/bbae307) — Survey of deep-learning methods for antibody sequence design, structure design and affinity maturation. *(2024 · Briefings in Bioinformatics)*
- 📄 [Advances in computational structure-based antibody design](https://doi.org/10.1016/j.sbi.2022.102379) — Review of computational, structure-based approaches to antibody design. *(2022 · Current Opinion in Structural Biology)*

## Protein language models

_General-purpose sequence models whose embeddings, zero-shot scores and generations are used throughout biologics work._

- 📄 [Biological structure and function emerge from scaling unsupervised learning to 250 million protein sequences](https://doi.org/10.1073/pnas.2016239118) — Shows that a transformer language model trained on 250 million protein sequences learns representations encoding structural and functional information (the ESM-1b model). *(2021 · PNAS · [code (archived)](https://github.com/Biohub/esm-archive))*
- 📄 [Evolutionary-scale prediction of atomic-level protein structure with a language model](https://doi.org/10.1126/science.ade2574) — Scales protein language models to 15 billion parameters and introduces ESMFold, which predicts atomic-level structure directly from a single sequence. *(2023 · Science · [code (archived)](https://github.com/Biohub/esm-archive))*
- 📄 [Language models enable zero-shot prediction of the effects of mutations on protein function](https://doi.org/10.1101/2021.07.09.450648) — Shows that protein language models can score the effect of mutations on function zero-shot, without fitting a model to a family of related sequences (ESM-1v). *(2021 · bioRxiv / NeurIPS 2021 · [code (archived)](https://github.com/Biohub/esm-archive))*
- 📄 [Simulating 500 million years of evolution with a language model](https://doi.org/10.1126/science.ads0018) — Multimodal generative language model that reasons over protein sequence, structure and function and can generate functional proteins far from known ones (ESM3). *(2025 · Science · [code](https://github.com/Biohub/esm))*
- 📄 [ProtTrans: Toward Understanding the Language of Life Through Self-Supervised Learning](https://doi.org/10.1109/TPAMI.2021.3095381) — Family of self-supervised protein language models (including ProtBERT and ProtT5) trained on very large sequence databases, whose embeddings feed downstream prediction tasks. *(2022 · IEEE Transactions on Pattern Analysis and Machine Intelligence · [code](https://github.com/agemagician/ProtTrans))*
- 📄 [Large language models generate functional protein sequences across diverse families](https://doi.org/10.1038/s41587-022-01618-2) — ProGen: conditional protein language model whose generated sequences were experimentally validated as functional. *(2023 · Nature Biotechnology · [code](https://github.com/salesforce/progen))*
- 📄 [ProGen2: Exploring the Boundaries of Protein Language Models](https://arxiv.org/abs/2206.13517) — Suite of autoregressive protein language models scaled up to 6.4 billion parameters, evaluated on sequence generation and zero-shot fitness prediction. *(2022 · arXiv · [code](https://github.com/salesforce/progen))*
- 📄 [SaProt: Protein Language Modeling with Structure-aware Vocabulary](https://doi.org/10.1101/2023.10.01.560349) — Protein language model with a structure-aware vocabulary that pairs residue tokens with Foldseek-derived structure tokens, trained on about 40 million sequences and structures. *(2023 · bioRxiv / ICLR 2024 · [code](https://github.com/westlake-repl/SaProt))*
- 📄 [Tranception: protein fitness prediction with autoregressive transformers and inference-time retrieval](https://arxiv.org/abs/2205.13760) — Autoregressive protein fitness predictor that retrieves homologous sequences at inference time; also introduced the first ProteinGym benchmark. *(2022 · arXiv / ICML 2022 · [code](https://github.com/OATML-Markslab/Tranception))*

## Antibody language & generative models

_Models trained on antibody repertoires, and language-model-guided antibody engineering._

- 📄 [AbLang: an antibody language model for completing antibody sequences](https://doi.org/10.1093/bioadv/vbac046) — Antibody-specific language model (AbLang) trained on Observed Antibody Space sequences to restore residues missing from antibody sequences. *(2022 · Bioinformatics Advances · [code](https://github.com/oxpig/AbLang))*
- 📄 [Addressing the antibody germline bias and its effect on language models for improved antibody design](https://doi.org/10.1093/bioinformatics/btae618) — Antibody language model (AbLang-2) that counteracts germline bias in training data so it can better predict non-germline mutations. *(2024 · Bioinformatics · [code](https://github.com/oxpig/AbLang2))*
- 📄 [Deciphering antibody affinity maturation with language models and weakly supervised learning](https://arxiv.org/abs/2112.07782) — Antibody-specific masked language model (AntiBERTy) applied to the analysis of antibody affinity maturation. *(2021 · arXiv / NeurIPS 2021 MLSB workshop · [code](https://github.com/jeffreyruffolo/AntiBERTy))*
- 📄 [IgLM: Infilling language modeling for antibody sequence design](https://doi.org/10.1016/j.cels.2023.10.001) — Generative antibody language model (IgLM) that designs sequences by infilling selected spans such as CDR loops. *(2023 · Cell Systems · [code](https://github.com/Graylab/IgLM) · ⚠️ JHU academic licence: non-commercial, non-profit use only)*
- 📄 [Large scale paired antibody language models](https://doi.org/10.1371/journal.pcbi.1012646) — Presents IgBert and IgT5, antibody language models trained on more than 2 billion unpaired and 2 million paired sequences that handle paired or unpaired variable regions. *(2024 · PLOS Computational Biology)*
- 📄 [Efficient evolution of human antibodies from general protein language models](https://doi.org/10.1038/s41587-023-01763-2) — Shows that general protein language models can propose evolutionarily plausible mutations that improved binding of seven antibodies in two rounds of screening 20 or fewer variants each. *(2023 · Nature Biotechnology · [code](https://github.com/brianhie/efficient-evolution))*
- 📄 [Unsupervised evolution of protein and antibody complexes with a structure-informed language model](https://doi.org/10.1126/science.adk8946) — Augments a protein language model with backbone coordinates to guide evolution of protein and antibody complexes. *(2024 · Science)*

## Structure prediction

_Folding and complex-prediction models, followed by antibody-specific predictors._

### General

- 📄 [Highly accurate protein structure prediction with AlphaFold](https://doi.org/10.1038/s41586-021-03819-2) — AlphaFold 2: neural network that predicts protein 3D structure at near-experimental accuracy and underlies the AlphaFold Protein Structure Database. *(2021 · Nature · [code](https://github.com/google-deepmind/alphafold))*
- 📄 [Protein complex prediction with AlphaFold-Multimer](https://doi.org/10.1101/2021.10.04.463034) — AlphaFold-Multimer: an AlphaFold model trained specifically for multi-chain inputs of known stoichiometry to predict protein complexes. *(2021 · bioRxiv)*
- 📄 [Accurate structure prediction of biomolecular interactions with AlphaFold 3](https://doi.org/10.1038/s41586-024-07487-w) — AlphaFold 3: diffusion-based model that predicts joint structures of complexes of proteins, nucleic acids, small molecules, ions and modified residues. *(2024 · Nature · [code](https://github.com/google-deepmind/alphafold3) · ⚠️ code Apache-2.0; weights only under Google's terms of use, limited to non-commercial use)*
- 📄 [Accurate prediction of protein structures and interactions using a three-track neural network](https://doi.org/10.1126/science.abj8754) — RoseTTAFold: three-track network that jointly reasons over sequence, distances and 3D coordinates to predict protein structures and interactions. *(2021 · Science · [code](https://github.com/RosettaCommons/RoseTTAFold))*
- 📄 [OpenFold: retraining AlphaFold2 yields new insights into its learning mechanisms and capacity for generalization](https://doi.org/10.1038/s41592-024-02272-z) — OpenFold: trainable, open-source (Apache-2.0) reproduction of AlphaFold 2, used to study what the model learns and how it generalises. *(2024 · Nature Methods · [code](https://github.com/aqlaboratory/openfold))*
- 📄 [ColabFold: making protein folding accessible to all](https://doi.org/10.1038/s41592-022-01488-1) — Combines MMseqs2 homology search with AlphaFold 2 or RoseTTAFold for much faster prediction, accessible through Google Colab. *(2022 · Nature Methods · [code](https://github.com/sokrypton/ColabFold))*
- 📄 [Boltz-2: Towards Accurate and Efficient Binding Affinity Prediction](https://doi.org/10.1101/2025.06.14.659707) — Open biomolecular foundation model for structure and small-molecule binding-affinity prediction, released under the MIT licence. *(2025 · bioRxiv · [code](https://github.com/jwohlwend/boltz))*
- 📄 [Chai-1: Decoding the molecular interactions of life](https://doi.org/10.1101/2024.10.10.615955) — Multimodal foundation model for molecular structure prediction that can be prompted with experimental restraints; code and weights are Apache-2.0. *(2024 · bioRxiv · [code](https://github.com/chaidiscovery/chai-lab))*

### Antibody-specific

- 📄 [Fast, accurate antibody structure prediction from deep learning on massive set of natural antibodies](https://doi.org/10.1038/s41467-023-38063-x) — IgFold: pairs a language model pre-trained on 558 million natural antibody sequences with graph networks to predict antibody structures in under 25 seconds. *(2023 · Nature Communications · [code](https://github.com/Graylab/IgFold) · ⚠️ JHU academic licence: non-commercial, non-profit use only)*
- 📄 [ImmuneBuilder: Deep-Learning models for predicting the structures of immune proteins](https://doi.org/10.1038/s42003-023-04927-7) — Set of deep-learning models for immune-protein structure: ABodyBuilder2 (antibodies), NanoBodyBuilder2 (nanobodies) and TCRBuilder2 (T-cell receptors). *(2023 · Communications Biology · [code](https://github.com/oxpig/ImmuneBuilder))*

## Protein & antibody design

_Backbone generation, inverse folding, binder design and de novo antibody design._

- 📄 [De novo design of protein structure and function with RFdiffusion](https://doi.org/10.1038/s41586-023-06415-8) — RFdiffusion: diffusion model built on RoseTTAFold for de novo design of protein structure and function, including binders and symmetric assemblies. *(2023 · Nature · [code](https://github.com/RosettaCommons/RFdiffusion))*
- 📄 [Robust deep learning–based protein sequence design using ProteinMPNN](https://doi.org/10.1126/science.add2187) — ProteinMPNN: message-passing neural network that designs sequences for a given backbone, with strong in silico and experimental performance. *(2022 · Science · [code](https://github.com/dauparas/ProteinMPNN))*
- 📄 [Learning inverse folding from millions of predicted structures](https://doi.org/10.1101/2022.04.10.487779) — ESM-IF1: inverse-folding model trained with about 12 million AlphaFold 2-predicted structures that predicts sequences from backbone coordinates. *(2022 · bioRxiv · [code (archived)](https://github.com/Biohub/esm-archive))*
- 📄 [One-shot design of functional protein binders with BindCraft](https://doi.org/10.1038/s41586-025-09429-6) — BindCraft: automated pipeline for one-shot design of protein binders using AlphaFold 2 backpropagation, ProteinMPNN and PyRosetta. *(2025 · Nature · [code](https://github.com/martinpacesa/BindCraft) · ⚠️ needs PyRosetta (licence required for commercial use))*
- 📄 [BoltzGen: Toward Universal Binder Design](https://doi.org/10.1101/2025.11.20.689494) — BoltzGen: all-atom generative model that unifies structure prediction and design to create proteins and peptides binding diverse targets. *(2025 · bioRxiv · [code](https://github.com/HannesStark/boltzgen))*
- 📄 [Atomically accurate de novo design of antibodies with RFdiffusion](https://doi.org/10.1038/s41586-025-09721-5) — RFantibody: fine-tuned RFdiffusion plus yeast-display screening for de novo design of epitope-specific VHHs, scFvs and full antibodies. *(2025 · Nature · [code](https://github.com/RosettaCommons/RFantibody))*
- 📄 [Efficient generation of epitope-targeted antibodies with Germinal](https://doi.org/10.1038/s41587-026-03187-0) — Germinal: pipeline that couples a structure predictor with an antibody-specific language model to design CDRs onto a user-chosen framework. *(2026 · Nature Biotechnology · [code](https://github.com/SantiagoMille/germinal) · ⚠️ needs PyRosetta (academic licence))*
- 📄 [Zero-shot antibody design in a 24-well plate](https://doi.org/10.1101/2025.07.05.663018) — Technical report on Chai-2, a multimodal generative model with a self-reported 16% wet-lab hit rate for fully de novo antibody design from 20 or fewer designs per target. *(2025 · bioRxiv)*
- 📄 [Antigen-Specific Antibody Design and Optimization with Diffusion-Based Generative Models for Protein Structures](https://doi.org/10.1101/2022.07.10.499510) — DiffAb: diffusion model that jointly generates CDR sequence and structure conditioned on antigen and framework. *(2022 · bioRxiv / NeurIPS 2022 · [code (archived)](https://github.com/luost26/diffab))*
- 📄 [End-to-End Full-Atom Antibody Design](https://arxiv.org/abs/2302.00203) — dyMEAN: end-to-end, full-atom antibody design model that works from the epitope and an incomplete antibody sequence. *(2023 · arXiv / ICML 2023 · [code](https://github.com/THUNLP-MT/dyMEAN))*
- 📄 [Optimization of therapeutic antibodies by predicting antigen specificity from antibody sequence via deep learning](https://doi.org/10.1038/s41551-021-00699-9) — Trains deep-learning models on antibody-library screening data to predict antigen binding from sequence and optimise therapeutic antibody variants. *(2021 · Nature Biomedical Engineering)*

## Developability, stability & solubility

_Predicting whether a candidate will behave: biophysical profiles, thermodynamic stability and solubility._

- 📄 [Five computational developability guidelines for therapeutic antibody profiling](https://doi.org/10.1073/pnas.1810576116) — Therapeutic Antibody Profiler (TAP): five computational developability guidelines for flagging risky antibody sequences and structures. *(2019 · PNAS · [web server](https://opig.stats.ox.ac.uk/webapps/sabdab-sabpred/sabpred/tap))*
- 📄 [Biophysical properties of the clinical-stage antibody landscape](https://doi.org/10.1073/pnas.1616408114) — Biophysical measurements for essentially all antibodies in phase 2/3 trials or approved, a widely used reference dataset of developability risk. *(2017 · PNAS)*
- 📄 [PROPERMAB: an integrative framework for in silico prediction of antibody developability using machine learning](https://doi.org/10.1101/2024.10.10.616558) — Machine-learning framework for in silico prediction of antibody developability, demonstrated on HIC retention time and high-concentration viscosity. *(2024 · bioRxiv)*
- 📄 [Optimization of therapeutic antibodies for reduced self-association and non-specific binding via interpretable machine learning](https://doi.org/10.1038/s41551-023-01074-6) — Uses interpretable machine learning to guide antibody mutations that reduce self-association and non-specific binding. *(2023 · Nature Biomedical Engineering)*
- 📄 [Mega-scale experimental analysis of protein folding stability in biology and design](https://doi.org/10.1038/s41586-023-06328-6) — cDNA display proteolysis yields about 776,000 folding-stability measurements for 331 natural and 148 de novo domains, a key training set for stability predictors. *(2023 · Nature)*
- 📄 [Transfer learning to leverage larger datasets for improved prediction of protein stability changes](https://doi.org/10.1073/pnas.2314853121) — ThermoMPNN: graph neural network that uses transfer learning to predict stability changes from protein point mutations. *(2024 · PNAS · [code](https://github.com/Kuhlman-Lab/ThermoMPNN))*
- 📄 [NetSolP: predicting protein solubility in Escherichia coli using language models](https://doi.org/10.1093/bioinformatics/btab801) — NetSolP: language-model-based predictors of protein solubility and usability for purification in E. coli. *(2021 · Bioinformatics · [code](https://github.com/teevee112/NetSolP-1.0))*
- 📄 [The CamSol Method of Rational Design of Protein Mutants with Enhanced Solubility](https://doi.org/10.1016/j.jmb.2014.09.026) — CamSol: method for predicting protein solubility and designing mutants with enhanced solubility. *(2015 · Journal of Molecular Biology)*

## Immunogenicity & humanness

_Humanisation, nativeness scoring and T-cell-epitope tools for anti-drug-antibody risk._

- 📄 [BioPhi: A platform for antibody design, humanization, and humanness evaluation based on natural antibody repertoires and deep learning](https://doi.org/10.1080/19420862.2021.2020203) — BioPhi: open-source antibody design platform with automated humanisation (Sapiens) and humanness evaluation (OASis) learned from natural repertoires. *(2022 · mAbs · [code](https://github.com/Merck/BioPhi))*
- 📄 [Humanization of antibodies using a machine learning approach on large-scale repertoire data](https://doi.org/10.1093/bioinformatics/btab434) — Hu-mAb: machine-learning classifiers that separate human from non-human antibody sequences and suggest humanising mutations to lower immunogenicity. *(2021 · Bioinformatics)*
- 📄 [Humatch - fast, gene-specific joint humanisation of antibody heavy and light chains](https://doi.org/10.1080/19420862.2024.2434121) — Humatch: fast humanisation tool that jointly humanises antibody heavy and light chains using gene-specific models. *(2024 · mAbs · [code](https://github.com/oxpig/Humatch))*
- 📄 [Assessing antibody and nanobody nativeness for hit selection and humanization with AbNatiV](https://doi.org/10.1038/s42256-023-00778-3) — AbNatiV: VQ-VAE-based nativeness score for antibodies and nanobodies, used for hit selection, humanisation and engineering. *(2024 · Nature Machine Intelligence · [code (PyPI)](https://pypi.org/project/abnativ/) · ⚠️ PyPI package listed as CC BY-NC-SA 4.0 (non-commercial))*
- 📄 [Monoclonal antibody humanness score and its applications](https://doi.org/10.1186/1472-6750-13-55) — Defines the T20 humanness score for quantifying how human an antibody variable-domain sequence is, with applications in humanisation. *(2013 · BMC Biotechnology)*
- 📄 [NetMHCpan-4.1 and NetMHCIIpan-4.0: improved predictions of MHC antigen presentation by concurrent motif deconvolution and integration of MS MHC eluted ligand data](https://doi.org/10.1093/nar/gkaa379) — NetMHCpan-4.1 and NetMHCIIpan-4.0 predict peptide presentation by MHC class I and II, a common building block for in silico T-cell-epitope screening. *(2020 · Nucleic Acids Research · [web server](https://services.healthtech.dtu.dk/services/NetMHCIIpan-4.0/) · ⚠️ standalone download for academic users; others must contact DTU)*

## Formulation & manufacturability

_Public literature only: machine learning for viscosity, aggregation and purification behaviour of antibody therapeutics._

- 📄 [Machine learning prediction of antibody aggregation and viscosity for high concentration formulation development of protein therapeutics](https://doi.org/10.1080/19420862.2022.2026208) — Machine-learning models that predict antibody aggregation and viscosity to support high-concentration formulation development. *(2022 · mAbs)*
- 📄 [In-silico prediction of concentration-dependent viscosity curves for monoclonal antibody solutions](https://doi.org/10.1080/19420862.2017.1285479) — In silico approach for predicting how the viscosity of monoclonal-antibody solutions changes with concentration. *(2017 · mAbs)*
- 📄 [Predictive modeling of concentration-dependent viscosity behavior of monoclonal antibody solutions using artificial neural networks](https://doi.org/10.1080/19420862.2023.2169440) — Uses artificial neural networks to model the concentration-dependent viscosity of monoclonal-antibody solutions. *(2023 · mAbs)*
- 📄 [Monoclonal antibody developability from early assay panels: machine learning for formulation and pharmacokinetic risk](https://doi.org/10.1088/3049-477x/aeafbf) — Machine learning on early-stage assay panels to flag formulation and pharmacokinetic risk for monoclonal antibodies. *(2026 · Machine Learning: Health · [preprint](https://doi.org/10.1101/2025.10.31.685722))*
- 📄 [Prediction of delayed retention of antibodies in hydrophobic interaction chromatography from sequence using machine learning](https://doi.org/10.1093/bioinformatics/btx519) — Machine-learning prediction of antibody HIC retention from sequence, a proxy for hydrophobicity-driven downstream risk. *(2017 · Bioinformatics)*
- 📄 [Design of therapeutic proteins with enhanced stability](https://doi.org/10.1073/pnas.0904191106) — Introduces spatial aggregation propensity (SAP) to find aggregation-prone surface patches and design more stable therapeutic proteins. *(2009 · PNAS)*

## Datasets & databases

_Structures, sequences, binding measurements and epitopes. Each entry links the database; the citable paper is in the brackets._

- 🗃️ [SAbDab: the Structural Antibody Database](https://sabdab.opig.stats.ox.ac.uk/) — Curated database of antibody structures from the PDB, annotated and updated weekly. *(2013 · Nucleic Acids Research · [paper](https://doi.org/10.1093/nar/gkt1043))*
- 🗃️ [Thera-SAbDab](https://opig.stats.ox.ac.uk/webapps/sabdab-sabpred/therasabdab) — Tracks antibody- and nanobody-related therapeutics recognised by the WHO and maps them to structures in SAbDab. *(2019 · Nucleic Acids Research · [paper](https://doi.org/10.1093/nar/gkz827))*
- 🗃️ [OAS: Observed Antibody Space](https://opig.stats.ox.ac.uk/webapps/oas/) — Cleaned, annotated, translated unpaired and paired antibody repertoire sequences; data released under CC BY 4.0. *(2021 · Protein Science · [paper](https://doi.org/10.1002/pro.4205))*
- 🗃️ [PLAbDab: Patent and Literature Antibody Database](https://opig.stats.ox.ac.uk/webapps/plabdab/) — Self-updating repository of over 150,000 paired antibody sequences and structural models from patents and literature. *(2023 · Nucleic Acids Research · [paper](https://doi.org/10.1093/nar/gkad1056) · [code](https://github.com/oxpig/PLAbDab))*
- 🗃️ [AB-Bind database](https://github.com/sarahsirin/AB-Bind-Database) — Antibody binding mutational database for training and testing affinity-prediction methods. *(2015 · Protein Science · [paper](https://doi.org/10.1002/pro.2829))*
- 🗃️ [SKEMPI 2.0](https://life.bsc.es/pid/skempi2) — Database of binding-energy, kinetic and thermodynamic changes upon mutation for protein–protein interactions. *(2018 · Bioinformatics · [paper](https://doi.org/10.1093/bioinformatics/bty635))*
- 🗃️ [Protein Data Bank (RCSB PDB)](https://www.rcsb.org/) — Single global archive of experimentally determined macromolecular 3D structures, curated by the wwPDB. *(2018 · Nucleic Acids Research · [paper](https://doi.org/10.1093/nar/gky949))*
- 🗃️ [UniProt](https://www.uniprot.org/) — Comprehensive, freely accessible knowledgebase of protein sequences annotated with functional information. *(2024 · Nucleic Acids Research · [paper](https://doi.org/10.1093/nar/gkae1010))*
- 🗃️ [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/) — Over 214 million AlphaFold-predicted protein structures, openly browsable and downloadable. *(2023 · Nucleic Acids Research · [paper](https://doi.org/10.1093/nar/gkad1011))*
- 🗃️ [IEDB: Immune Epitope Database](https://www.iedb.org/) — Freely searchable catalogue of published immune epitopes with experimental context, manually curated from the literature. *(2024 · Nucleic Acids Research · [paper](https://doi.org/10.1093/nar/gkae1092))*
- 📄 [Unconstrained generation of synthetic antibody–antigen structures to guide machine learning methodology for antibody specificity prediction](https://doi.org/10.1038/s43588-022-00372-4) — Absolut: lattice-based generator of synthetic antibody–antigen structures for benchmarking machine learning on antibody specificity prediction. *(2022 · Nature Computational Science · [code](https://github.com/csi-greifflab/Absolut))*

## Benchmarks

_Community benchmarks and evaluations for protein and antibody models._

- 📄 [ProteinGym: Large-Scale Benchmarks for Protein Fitness Prediction and Design](https://proceedings.neurips.cc/paper_files/paper/2023/hash/cac723e5ff29f65e3fcbb0739ae91bee-Abstract-Datasets_and_Benchmarks.html) — Large-scale benchmark for comparing models on mutation-effect (fitness) prediction and design, built from experimental assays. *(2023 · NeurIPS 2023 Datasets & Benchmarks · [preprint](https://doi.org/10.1101/2023.12.07.570727) · [code](https://github.com/OATML-Markslab/ProteinGym) · [web](https://proteingym.org/))*
- 📄 [FLIP: Benchmark tasks in fitness landscape inference for proteins](https://doi.org/10.1101/2021.11.09.467890) — Benchmark tasks for protein fitness-landscape inference with data splits designed to test generalisation. *(2021 · bioRxiv / NeurIPS 2021 Datasets & Benchmarks · [code](https://github.com/J-SNACKKB/FLIP))*
- 📄 [Evaluating Protein Transfer Learning with TAPE](https://arxiv.org/abs/1906.08230) — TAPE: five biologically relevant semi-supervised tasks for evaluating protein sequence representations. *(2019 · arXiv / NeurIPS 2019 · [code](https://github.com/songlab-cal/tape))*
- 📄 [PEER: A Comprehensive and Multi-Task Benchmark for Protein Sequence Understanding](https://arxiv.org/abs/2206.02096) — PEER: multi-task benchmark for protein sequence understanding spanning function, localisation, structure and interaction prediction. *(2022 · arXiv / NeurIPS 2022 Datasets & Benchmarks · [code](https://github.com/DeepGraphLearning/PEER_Benchmark))*
- 📄 [Critical assessment of methods of protein structure prediction (CASP)—Round XV](https://doi.org/10.1002/prot.26617) — Overview of CASP15, the community-wide experiment that assesses protein structure prediction methods. *(2023 · Proteins: Structure, Function, and Bioinformatics · [web](https://predictioncenter.org/))*
- 📄 [Therapeutics Data Commons: Machine Learning Datasets and Tasks for Drug Discovery and Development](https://arxiv.org/abs/2102.09548) — Therapeutics Data Commons: unifying platform with 66 AI-ready datasets, 22 learning tasks and leaderboards across therapeutic discovery and development. *(2021 · arXiv / NeurIPS 2021 Datasets & Benchmarks · [code](https://github.com/mims-harvard/TDC))*
- 📄 [Evaluation of AlphaFold antibody–antigen modeling with implications for improving predictive accuracy](https://doi.org/10.1002/pro.4865) — Benchmarks AlphaFold-based antibody–antigen complex modelling and discusses how to improve its predictive accuracy. *(2023 · Protein Science)*

## Tools & libraries

_Software you will likely want next to the models above._

- 🧰 [Biopython](https://biopython.org/) — Python libraries for sequence file formats, alignments, 3D macromolecular structures and other bioinformatics tasks. *(2009 · Bioinformatics · [paper](https://doi.org/10.1093/bioinformatics/btp163) · [code](https://github.com/biopython/biopython))*
- 🧰 [PyRosetta](https://www.pyrosetta.org/) — Python interface to the Rosetta molecular modelling suite for custom structure-prediction and design protocols. *(2010 · Bioinformatics · [paper](https://doi.org/10.1093/bioinformatics/btq007) · ⚠️ free for academic and non-profit use; commercial licence is paid)*
- 🧰 [FoldX](https://foldxsuite.crg.eu/) — Empirical force field for estimating the effects of mutations on protein stability and interactions. *(2005 · Nucleic Acids Research · [paper](https://doi.org/10.1093/nar/gki387) · ⚠️ academic licence; commercial licence is separate)*
- 🧰 [ANARCI](https://github.com/oxpig/ANARCI) — Numbers antibody and T-cell-receptor sequences with standard schemes (IMGT, Kabat, Chothia and others) and classifies receptors. *(2015 · Bioinformatics · [paper](https://doi.org/10.1093/bioinformatics/btv552))*
- 💻 [AbNumber](https://github.com/prihoda/AbNumber) — Convenience Python API for antibody numbering built on ANARCI. *(2020 · GitHub)*
- 🧰 [IgBLAST](https://ncbi.github.io/igblast/) — Immunoglobulin variable-domain sequence analysis tool from NCBI for germline assignment and annotation. *(2013 · Nucleic Acids Research · [paper](https://doi.org/10.1093/nar/gkt382) · [code](https://github.com/ncbi/igblast))*
- 🧰 [Foldseek](https://github.com/steineggerlab/foldseek) — Fast protein structure search that encodes tertiary interactions as a structural alphabet, making searches over AlphaFold-scale databases practical. *(2023 · Nature Biotechnology · [paper](https://doi.org/10.1038/s41587-023-01773-0))*
- 🧰 [MMseqs2](https://github.com/soedinglab/MMseqs2) — Fast and sensitive sequence search and clustering suite; provides the homology search behind ColabFold. *(2017 · Nature Biotechnology · [paper](https://doi.org/10.1038/nbt.3988))*
- 🧰 [SAbPred](https://opig.stats.ox.ac.uk/webapps/sabdab-sabpred/sabpred) — Web server from the Oxford Protein Informatics Group bundling structure-based antibody prediction tools. *(2016 · Nucleic Acids Research · [paper](https://doi.org/10.1093/nar/gkw361))*

## Maintenance

This list is maintained by hand and by pull request. Before an entry is added, its title, year and venue are copied from Crossref, the arXiv API or the bioRxiv API, code repositories are confirmed through the GitHub API, and every URL must resolve. The per-entry verification record is in [`data/entries.yml`](data/entries.yml). Links are re-checked weekly and on every pull request by a [lychee](https://github.com/lycheeverse/lychee) workflow. Last full verification: 2026-12-03.

Publisher sites often refuse automated requests, so DOI links that return HTTP 403 to the link checker are confirmed through the Crossref API instead.

## Contributing

Additions and corrections are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for inclusion criteria and the pull-request checklist.

## Disclaimer

This is an independent, personal reading list. It is not affiliated with any organisation listed here, and inclusion is not an endorsement: performance claims belong to the cited authors and have not been independently reproduced.

## License

To the extent possible under law, the author has waived all copyright and related rights to this list. See [LICENSE](LICENSE).
