In principle, AULE installation follows similar path as the original [LCR pipeline](https://lcr-modules.readthedocs.io/en/latest/for_users.html). However, we have introduced several modifications to keep environment stable and have expanded the setup documentation to address key considerations before initiating your first AULE run.

### 🧨 Quick start

1. Install `conda` with [Miniconda](https://www.anaconda.com/docs/getting-started/miniconda/main)(recommended). Conda is an open-source package and environment management system that simplifies installing, updating, and managing software packages and their dependencies across platforms like Windows, macOS, and Linux. 

```bash
# Test conda installation
conda --help 
```

2. Clone AULE repository to a local folder 

```bash
git clone https://github.com/Hodson-Bioinformatics/Aule
cd Aule
```

3. Create `conda` environment for running Aule. The environment template file `setup/envs/aule_py3.7.yaml` specifies the environment name, channels, and dependencies. It ensures reproducible environments by installing the exact packages and versions listed in the file.

This will install basic dependencies together the `snakemake` workflow manager system (tested with Snakemake 7.24.0).

```bash
conda env create -f setup/envs/aule_py3.7.yaml
conda activate aule_py3.7
```

4. Install `oncopipe` 

```bash
cd lcr-modules/
pip install -e oncopipe 
```

5. Run a demo workflow

The demo runs the AULE preprocessing module over a toy dataset.

```bash
cd ../demo
./run_demo.sh
```

This will:

- Build required reference assets via the ``reference_files`` subworkflow
- Execute ``aule_preprocessing`` and generate final BAM in the module ``99-outputs`` folder
