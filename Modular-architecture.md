## About 

AULE is a modular, Snakemake-based framework for circulating tumour DNA (ctDNA) analysis. It is designed to be flexible with respect to both input stage and analysis scope, allowing users to construct bespoke workflows tailored to their research questions.
AULE workflows can be initiated from multiple data types, for example: raw sequencing data (FASTQ), aligned reads (BAM), or called variants (VCF).

### 🧩 Modular design
* Each module located in `lcr-modules/modules` encapsulates a single analytical task, typically corresponding to one tool, transformation, or well-defined output.
* Modules expose explicit input and output specifications, enabling them to be chained together as long as these interfaces are compatible.
* Workflows are assembled by piping modules together, rather than relying on a fixed, monolithic pipeline.
* The framework is extensible by design: new modules can be added with minimal effort, provided they follow the existing module conventions.
* This modular architecture supports reproducibility, reusability, and easy substitution of tools or methods.

### ⚙️ Configuration and customisation
* Full run-level customisation is provided via a run-specific configuration file, eg. `config.yaml`.
* Core processing steps (e.g. filtering thresholds, tool parameters, reference resources) can be adjusted without modifying pipeline code, eg. `config.yaml`.
* This separation of logic (workflow) and parameters (configuration) enables both rapid experimentation and robust production runs.


### 🚀 Workflow engine
The core functionality of AULE is implemented using Snakemake, a Python-based workflow management system widely used in computational biology.

Snakemake provides:
* rule-based dependency resolution,
* automatic parallelisation and resource management (eg. SLURM),
* transparent provenance tracking and reproducibility.

If you are new to Snakemake, we strongly recommend consulting the official documentation. As a quick introduction, the Snakemake tutorial [introductory video](https://www.youtube.com/watch?v=Gg0SsEs16Jc&list=PLWhvkMKn3k1zefj7ELcxlukO6AbuP8YCL) provides a clear overview of the underlying concepts.

> Note: This documentation focuses on AULE-specific functionality and design choices. It assumes prior familiarity with basic Snakemake syntax (rules, wildcards, inputs/outputs, and configuration files).

## 🚗 Example workflow

In the DIRECT study, AULE was used for end-to-end analysis of ctDNA and FFPE biopsy data by chaining together the inputs and outputs of the modules listed below. Although the full workflow may appear complex, users can execute only the subset of modules relevant to their specific research question.

![image](https://github.com/user-attachments/assets/1d1bb737-0af8-4fff-a6e1-5da5c59dc4f0)
