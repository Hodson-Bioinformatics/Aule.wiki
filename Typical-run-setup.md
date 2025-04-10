A typical setup for running the pipeline consists of the following files:

- **Sample sheet:** A tab-delimited file containing sample metadata. Each sample can be annotated with extensive metadata, although certain columns are mandatory depending on the selected modules.
- **Snakefile.smk:** The main Snakemake file where the sample sheet is specified and the modules to run are defined.
- **Run-specific YAML config file:** For example, `config.yaml`, which lists the parameters to be used in the run, some config fields are mandatory (eg. specifying input files)

**Optional:**

- A bash script for quick execution of the workflow (e.g., `run_all.sh`), which contains the main Snakemake command.

---

### Sample sheet

All modules require the following columns: 

- `sample_id` - Each sample_id–seq_type combination must be unique. For instance, if a tumor sample is sequenced using multiple technologies (e.g., whole genome and capture), the same sample ID may be reused since each file has a distinct seq_type ("genome" vs. "capture"). We recommend using unique, human-friendly IDs (e.g., `P001_Plasma_B_v1`) that encode essential information.
- `patient_id` - identifies the individual from whom the samples originate.
- `seq_type` - specifies the sequencing type (e.g., genome, capture, mrna).
- `tissue_status` - either tumour/tumor or normal
- `genome_build` - denotes the genome build used for alignment (e.g., hg38).

For full specification see [LCR documentation](https://lcr-modules.readthedocs.io/en/latest/for_users.html#required-columns)

### Snakefile.smk customisation

Let’s dissect an example Snakefile in `demo/Snakefile_demo.smk`

1. Set the path to the sample sheet (line 12.)
    
<img src="https://github.com/user-attachments/assets/a4529e43-aba2-46e6-9378-43212aaf60b4" width="50%">
    
2. Set the path to the reference workflow (`snakefile` and `configfile`) relative to your current working directory. Use a separate directory to store all reference files (`workdir`). This directory can be shared between different projects and runs.

<img src="https://github.com/user-attachments/assets/f7c0f911-450e-4b18-9d43-0c033b391b40" width="50%">

3. For each module, specify the path to its default configuration file and its corresponding module (.smk) file. For example, the setup for the **aule_preprocessing** module might look like this:

<img src="https://github.com/user-attachments/assets/8b827d4a-15ad-4e51-8815-b89c5478c11b" width="50%">

1. Finally list the rules that will produce the final output from each module. Each module is designed with a final rule - usually the last rule in its `.smk` file - that aggregates all outputs and serves as the entry point for running that module. These rules typically have names ending with the suffix **"_all"**. For example, in the **aule_preprocessing** module, the final rule is named **`_aule_preprocessing_all`**. This rule collects the final outputs (such as BAM, BAI, and MD5 files) produced by all the preceding rules in the module. 

<img src="https://github.com/user-attachments/assets/e939e486-48d1-42ac-8da9-4d3a19b74470" width="50%">

### Config file

There are 2 different types of config files:

- **Default module settings**, typically stored in `default.yaml` located in the module directory. This file contains default parameters and resource settings.
- **Run settings**, such as `config.yaml`, located in the execution directory. This file contains run-specific settings that can override corresponding parameters defined in `default.yaml`.

The purpose of these module configuration files is to allow users to modify any field as needed. Certain fields must be updated by the user before running the module; these required fields are marked with the placeholder `__UPDATE__` in the default configuration file. 

For example, examining `lcr-modules/modules/slms_3/1.0/config/default.yaml` reveals that  SLMS3 module (variant calling) requires updating paths to `sample_bam` and `sample_bai`:

<img src="https://github.com/user-attachments/assets/ddaea9eb-564a-4245-912a-6193fb598b46" width="50%">

For more detailed and advanced module configuration, see [[LCR documantation](https://lcr-modules.readthedocs.io/en/latest/for_users.html#lcr-modules-configuration)](https://lcr-modules.readthedocs.io/en/latest/for_users.html#lcr-modules-configuration). 

### Wildcards

A user familiar with Snakemake workflows will notice that the AULE/LCR pipelines utilize [wildcards](https://snakemake.readthedocs.io/en/stable/snakefiles/rules.html#snakefiles-wildcards) to generalise rules, making them applicable to multiple datasets or similar cases. In this pipeline, wildcard values are directly extracted from the sample sheet provided in the `Snakefile.smk`. Typically, the specific wildcards parsed by the module can be identified by examining the module's *master rule*, which is loaded into the `Snakefile.smk`.

For instance, inspecting `lcr-modules/modules/aule_umi_collapse/2.0/aule_umi_collapse.smk` shows that the module utilises the `seq_type`, `genome_build`, and `sample_id` wildcards obtained from the sample sheet.

<img src="https://github.com/user-attachments/assets/93a4cf21-adf2-4c12-b21b-640ccc33a54e" width="50%">
