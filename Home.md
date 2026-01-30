## ⭐️ Welcome to AULE!

Welcome to the future of open-source ctDNA analysis! 🧬✨

AULE is a comprehensive ctDNA analysis pipeline that transforms raw sequencing data into clinically-relevant minimal residual disease (MRD) statistics. Built on the proven LCR-modules framework, AULE provides users with:

- **Ultra-sensitive detection** of tumour variants 
- **Patient-specific tracking** using phased variants approach
- **End-to-end workflow** from raw FASTQs to MRD reports
- **Open-source transparency** 
- **Modular design** for flexible integration with existing workflows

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

### ⛓️ **Dependencies**

Dependencies are installed automatically with conda for each module
- **Python**: 3.7+ with Snakemake 7.24.0
- **Oncopipe**: 1.0.11+ (bundled)
- **Bioinformatics Tools**: BWA, GATK, Picard, fgbio, samtools
- **Reference Data**: hg38 genome, gnomAD, dbSNP

### 🤖 **Demo Workflow**
- Complete test dataset included
- ~15 minute runtime on typical workstation
- Validates installation and basic functionality
- Example configuration files and sample sheets

## 📞 Support & Resources

### **Getting Help**
- **Issues**: [GitHub Issues](https://github.com/Hodson-Bioinformatics/Aule/issues)
- **Documentation**: [AULE Wiki](https://github.com/Hodson-Bioinformatics/Aule/wiki)

*AULE v1.0.0 represents years of development, testing, and clinical validation. We're excited to share this powerful tool with the research community and look forward to seeing how it advances ctDNA research worldwide.*



