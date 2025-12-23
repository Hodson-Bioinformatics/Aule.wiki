## ⭐️ Welcome to AULE!

Welcome to the future of open-source ctDNA analysis! 🧬✨

AULE is a comprehensive ctDNA analysis pipeline that transforms raw sequencing data into clinically-relevant minimal residual disease (MRD) statistics. Built on the proven LCR-modules framework, AULE provides users with:

- **Ultra-sensitive detection** of tumour variants 
- **Patient-specific tracking** using phased variants approach
- **End-to-end workflow** from raw FASTQs to MRD reports
- **Open-source transparency** 
- **Modular design** for flexible integration with existing workflows

## 🚀 Key Features

### 🔬 Core Analysis Modules

#### **AULE Preprocessing** (`aule_preprocessing` v1.0)
- UMI-aware preprocessing pipeline following GATK Best Practices
- Integration of UMI sequences from separate FASTQ files
- BWA-MEM alignment with quality recalibration
- Duplicate marking using UMI information (RX tags)
- Analysis-ready BAM output for downstream processing

#### **AULE UMI Collapse** (`aule_umi_collapse` v1.0)  
- Consensus read generation from UMI families
- Error correction through molecular consensus calling
- Configurable family size and quality thresholds
- Significant reduction in sequencing artifacts

#### **AULE Phased Variants** (`aule_pv` v1.0)
- Patient-specific variant discovery for MRD monitoring
- Phased variant calling following Kurtz et al. 2021 methodology
- Panel of normals (PON) filtering for artifact removal
- Population database annotation (gnomAD integration)
- MRD quantification with confidence scoring

#### **AULE Plasma Scoring** (`aule_plasma` v1.0)
- Tumor-informed variant quantification in plasma samples
- Support for both raw and UMI-collapsed BAM analysis
- Population frequency filtering
- Comprehensive variant annotation pipeline

#### **AULE Output Tables** (`aule_out_tables` v1.0)
- Integrated reporting across all analysis modules
- Standardized output formats for clinical integration
- Quality control metrics and summary statistics

### 🛠️ Supporting Modules

- **AULE PON Generation** (`aule_pv_pon`, `aule_snv_pon`) - Panel of normals creation
- **AULE Error Handling** (`aule_error`) - Comprehensive error reporting
- **Quality Control** (`picard_qc`, `qc`) - Sequencing quality assessment

### 🧬 Integrated LCR Modules

AULE includes additional modules from the LCR-modules framework for comprehensive genomic analysis:

#### **Variant Calling Modules**
- **SLMS-3** (`slms_3`) - Consensus variant calling using 3+ callers (Strelka2, LoFreq, Mutect2, SAGE)
- **Mutect2** (`mutect2`) - GATK Mutect2 somatic variant caller
- **Strelka** (`strelka`) - Illumina Strelka2 small variant caller  
- **LoFreq** (`lofreq`) - Low-frequency variant caller for ctDNA
- **SAGE** (`sage`) - HMF Tools somatic variant caller with enhanced sensitivity

#### **Structural Variant Analysis**
- **GRIDSS** (`gridss`) - Genomic rearrangement detection using paired-end reads
- **Manta** (`manta`) - Illumina structural variant and indel caller
- **SV Merge** (`sv_merge`) - Structural variant consensus and merging

#### **Copy Number Analysis**  
- **IchorCNA** (`ichorcna`) - Copy number alteration analysis from plasma sequencing
- **IchorCNA PON** (`ichorcna_pon`) - Panel of normals for copy number analysis

#### **Annotation & Classification**
- **VCF2MAF** (`vcf2maf`) - VCF to MAF conversion for oncology analysis
- **LymphGen Subtyping** (`lymphgen_subtyping`) - DLBCL molecular subtype classification
- **IGCaller** (`igcaller`) - Immunoglobulin gene rearrangement detection

#### **Genomic Utilities**
- **Liftover** (`liftover`) - Genomic coordinate conversion between genome builds
- **Starfish** (`starfish`) - Fusion transcript detection and analysis

#### **Quality Control**
- **Picard QC** (`picard_qc`) - Comprehensive sequencing quality metrics
- **General QC** (`qc`) - Multi-tool quality control aggregation

### 📊 Analysis Capabilities

#### **Minimal Residual Disease (MRD) Monitoring**
- Phased variants approach for patient-specific tracking
- Longitudinal tracking across treatment timepoints
- Statistical confidence scoring for detection calls

#### **Plasma Variant Scoring**
- Tumour variant quantification
- Integration of raw and error-corrected evidence
- Population frequency filtering

#### **Comprehensive Quality Control**
- UMI efficiency metrics
- Coverage uniformity assessment

### **Dependencies**
- **Python**: 3.7+ with Snakemake 7.24.0
- **Oncopipe**: 1.0.11+ (bundled)
- **Bioinformatics Tools**: BWA, GATK, Picard, fgbio, samtools
- **Reference Data**: hg38 genome, gnomAD, dbSNP

### **Demo Workflow**
- Complete test dataset included
- ~15 minute runtime on typical workstation
- Validates installation and basic functionality
- Example configuration files and sample sheets

## 📞 Support & Resources

### **Getting Help**
- **Documentation**: [AULE Wiki](https://github.com/Hodson-Bioinformatics/Aule/wiki)
- **Issues**: [GitHub Issues](https://github.com/Hodson-Bioinformatics/Aule/issues)

*AULE v1.0.0 represents years of development, testing, and clinical validation. We're excited to share this powerful tool with the research community and look forward to seeing how it advances ctDNA research worldwide.*



