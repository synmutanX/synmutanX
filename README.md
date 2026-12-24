# Sofyan Maulana

**Bioinformatics Engineer · Graduate Student Researcher · Biotechnologist**

Tokyo, Japan 🇯🇵 · From Indonesia 🇮🇩 · Protein representation learning, single-cell & microbiome, agent evaluation · Open to collaboration and part-time projects

---

I work at the intersection of **bioinformatics, software engineering, and applied biology**, building systems that turn biological data into decisions.

I'm a Master's student in the Integrated Doctoral Education Program (International Graduate Program A) at the **Institute of Science Tokyo** (formerly Tokyo Tech), in the Laboratory of Genome Informatics, funded by the **MEXT Scholarship**, where my current work explores protein representation learning for microbial enzyme function. Before that, I spent two years as a Bioinformatics Engineer at [Regene Genomics](https://regene.ai), and I graduated Cum Laude (GPA 3.86) in Biology from Universitas Gadjah Mada.

My focus areas:

- 🧪 **Protein language models for enzyme function**: whether frozen PLM embeddings carry functional signal beyond sequence homology, benchmarked on gut bacterial pangenomes
- 🤖 **Agent evaluation**: measuring whether an LLM agent's answers are supported by the evidence it actually retrieved, with scoring rules declared before they are implemented and validated against hand labels
- 🦠 **Computational microbiome & metagenomics**: cross-cohort biomarker validation, explainable machine learning, strain-level and functional analysis
- 🧬 **Precision genomics & nutrition**: polygenic risk score pipelines, GWAS analysis, genomic testing APIs
- 🏥 **Health information systems**: multi-tenant electronic medical record platforms with international medical coding standards (ICD-10, LOINC, KFA)
- 🌿 **Microalgae bioinformatics & sustainability**: strain characterisation, growth kinetics modelling, IoT-based monitoring systems

---

## 🔭 Current Research

**Do protein language model embeddings know what an enzyme does?** An exploratory project I'm running in the Laboratory of Genome Informatics asks whether frozen ESM-2 embeddings carry a functional prior — signal about enzyme function that survives once sequence homology is taken away. The design pairs accessory gene families from bacterial pangenomes, removes every homologous pair using profile and transitive searches, and asks what the embedding geometry still predicts about EC classification. Pre-registered, with family-level permutation nulls and bootstrap confidence intervals.

Institute of Science Tokyo. *Repository private pending supervisor review.*

---

## 🔬 Selected Work

### AI Agents & Evaluation
- **[target-evidence-audit](https://github.com/synmutanX/target-evidence-audit)**: claim-level evidence auditing for a drug-target agent over a pinned Open Targets snapshot. Reports correctness, claim coverage and evidence support together, against a no-tools control and an unhelpful-prompt control. On a sealed test split opened once, correctness was 72.67% against 70.00% on model-matched dev, holding across all five question categories. Getting there meant discovering twice that the measurement, not the agent, was failing: hand-labelled samples showed the scorer disagreeing with a human reader on 17 of 20 items, and then two further samples finding 0 of 20 genuine misattributions in the auditor. Every scoring and audit rule was declared before implementation and validated against hand labels frozen beforehand, and the full revision sequence is published rather than the final number alone. A separate finding: the same provider alias served two different model versions within six hours, worth 2.86 points of correctness and 8.10 points of evidence support, detectable only because the resolved model is recorded on every call. Ships an MCP server over the snapshot and a FastAPI service where each claim shows the records it cites and its audit status.
- **[algalife-pbr](https://github.com/synmutanX/algalife-pbr)**: photobioreactor modelling and control, built with an agentic coding workflow under a written specification and a 34-task checklist, with 593 tests.

### Single-cell Transcriptomics
- **[sc-shared-programs](https://github.com/synmutanX/sc-shared-programs)**: shared versus dataset-specific gene programs across pancreas datasets from CELLxGENE Census. The matching method was selected on simulated data with known ground truth, frozen, then run once on real data: cell-identity correspondence validated 18/18, program-level matching not validated and reported as such.

### Microbiome & Machine Learning
- **[microbiome-xai](https://github.com/synmutanX/microbiome-xai)**: a tested Python toolkit that checks whether a gut microbiome biomarker holds up across populations, with leakage-free cross-validation, cross-cohort transfer, out-of-fold SHAP explanations and confounder checks. Case studies show a type 2 diabetes signature that fails to transfer between Sweden and China (within-cohort AUROC 0.75 and 0.67 falling to 0.48 and 0.53 across cohorts, partly driven by metformin), and a liver cirrhosis signature (AUROC 0.92, 95% CI 0.86–0.97) that recovers the original study's oral-bacteria finding. **[Live demo →](https://microbiome-xai.streamlit.app/)**

### Precision Genomics
- **[nf-prs](https://github.com/synmutanX/nf-prs)**: a reproducible Nextflow pipeline for polygenic risk scores, running clumping-and-thresholding (PLINK) and PRS-CS side by side with held-out evaluation overall and per population, so portability loss across ancestries is visible rather than hidden in a pooled metric. One pinned Docker image with conda and Apptainer profiles, a deterministic simulated dataset that runs the whole pipeline in about a minute, CI executing the entire pipeline on every push, and a real-data demonstration scoring all 2,504 1000 Genomes samples.

### Original Research & Engineering
- **[microalgae_growth_kinetics_model](https://github.com/synmutanX/microalgae_growth_kinetics_model)**: Python implementation of kinetic models (Monod, Logistic, Gompertz) for microalgae growth. Used in my undergraduate thesis on *Euglena* sp. from wastewater treatment plants.
- **[kinetic_modeling_of_LIRA-toehold-switch_expression_system_EcN](https://github.com/synmutanX/kinetic_modeling_of_LIRA-toehold-switch_expression_system_EcN)**: in silico modelling of LIRA (Loop-Initiated RNA Activator) toehold-switch response to miRNA biomarkers, developed as part of iGEM 2023.

### Competition & Collaboration
- **[iGEM-UGM-2023-drylab](https://github.com/synmutanX/iGEM-UGM-2023-drylab)**: computational lab documentation for **ColDBlu**, a colorectal cancer screening biodevice. 🥇 Gold Medal, Top 5 Best Diagnostic Project, iGEM 2023 Paris.

---

## 🧰 Technical Stack

- **Languages** Python · Go (Gin / Fiber) · Bash · R
- **Bioinformatics** MMseqs2 · PLINK · PRSice-2 · LDpred-2 · Lassosum · Nextflow · Scanpy · CELLxGENE Census · NUPACK · Benchling · GATK · curatedMetagenomicData
- **Protein & sequence ML** ESM-2 · PyTorch · embedding analysis and probing
- **Agents & evaluation** Model Context Protocol (MCP) · FastAPI · Claude Code · Oh My Pi · pytest · ruff
- **Data & ML** Scikit-learn · SHAP · Statsmodels · Pandas · NumPy · TensorFlow · Streamlit
- **Infrastructure** Docker · Slurm / HPC · Drone CI · GitHub Actions · Docker Swarm · MongoDB · MySQL · Flask · REST API
- **Health Data Standards** ICD-10 · ICD-9-CM · LOINC · KFA (Satu Sehat / Kemenkes)
- **Lab** DNA isolation & electrophoresis · PCR · Microalgae cultivation and characterisation

---

## 🏆 Recognition

- 🎓 **MEXT Scholarship** (University Recommendation): Institute of Science Tokyo (2026)
- 🥇 **GOGEC 2024**: Gold Medal · Best Computational Project · Best Human-Centred Design
- 🥇 **iGEM 2023 Paris**: Gold Medal · Top 5 Best Diagnostic Project · Inclusivity Award
- 🥇 **BIOS 2022**: Gold Medal · Top 3 Best Elevator Pitch
- 📚 **Cargill Global Scholar**: one of 10 national awardees (2022–2024)
- 🎓 Bangkit Academy ML Path graduate (Google, Gojek, Tokopedia, Traveloka)

---

## 📖 Publications

- *Effect of Red and Blue Light on Lipid, Protein, Carbohydrate, and Pigment Contents of Navicula sp.*, **Makara Journal of Science** 29(3), Article 11 (2025). **First author.**
- *Characterization of Lipids, Pigments, and Growth Kinetics of Euglena sp. Isolated from Sewage and Rice Field*, **Malaysian Journal of Microbiology** (accepted December 2026, in press). Third author; led the data analysis.

---

## 🌱 Vision

I am working towards building **rigorous bioinformatics infrastructure for Indonesian biodiversity**: systems that can validate, characterise, and translate the country's megabiodiversity into health and environmental solutions. This spans microalgae as a sustainable bioplatform (food, fuel, carbon capture), precision health for underrepresented populations, and environmental monitoring through distributed sensor systems.

---

## 📫 Get in Touch

- ✉️ maulanasofyan0712@gmail.com
- 💼 [LinkedIn: Sofyan Maulana](https://www.linkedin.com/in/sofyan-maulana-b02b97215/)
- 🌐 Based in Tokyo · Open to research collaboration and part-time or contract bioinformatics work (remote or onsite)
