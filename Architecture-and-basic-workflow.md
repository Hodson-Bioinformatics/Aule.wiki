## Key considerations

- Each module in `lcr-modules/modules` is responsible for specific analysis/tool/output.
- Modules can be piped together as long as their input/outputs are compatible.
- New modules can be added, if needed.
- Full customisation is available for core steps within a run-specific config file.
- The core functionality of AULE relies on Snakemake, a Python-based workflow management system. If you’re not familiar with this framework, please explore the Snakemake documentation. For a quick start, you might want to watch the [Snakemake introductory video](https://www.youtube.com/watch?v=1K5vOwmiXbU) by Johannes Köster, the main Snakemake developer. Although this documentation explains key pipeline functionalities, it assumes that you are already familiar with basic Snakemake syntax.

## Example workflow

In the DIRECT study we used AULE for end-to-end analysis of ctDNA and FFPE biopsy data by linking inputs and outputs of the following modules:

![image](https://github.com/user-attachments/assets/1d1bb737-0af8-4fff-a6e1-5da5c59dc4f0)
