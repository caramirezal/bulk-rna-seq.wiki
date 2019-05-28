## Intro

This page contains the documentation for the Bulk RNA-Seq pipeline. We are currently testing the Tuxedo Toolkit in order ot quantify transcripts from Illumina pair-ends reads. 

***

## Next Generation Sequence software

* [STAR](https://github.com/alexdobin/STAR). Repository of STAR aligner. Found the description of the protocol [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4631051/).

* [NIH seq pipelines](https://docs.gdc.cancer.gov/Data/Introduction/). A detailed set of pipelines used by NIH.

* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/). Very powerful tool Generates reports for sequences quality.  

* [MultiQC](https://multiqc.info/docs/). Give summary plots and visualizations of quality measures for sequences coming from quality reports.

* [Reference genomes](http://www.ensembl.org/info/data/ftp/index.html). Ensembl list of genome references.

* [Salmon](https://salmon.readthedocs.io/en/latest/salmon.html#quantifying-in-alignment-based-mode). A tool for alignment and quantification of RNA sequence reads. [Here](https://combine-lab.github.io/salmon/getting_started/), you can find a very good introduction to the salmon implementation.

* [Stringtie](http://ccb.jhu.edu/software/stringtie/index.shtml?t=manual). Tool for transcript merging and quantification. Needs to be used in combination with HISAT.

 * [Samtools](http://www.htslib.org/doc/samtools.html). Samtools is a software to manipulate and transform bam/sam files. It can be downloaded from sourceforgenet in [this](https://sourceforge.net/projects/samtools/files/samtools/1.9/) link.

 * [RSeQC](http://rseqc.sourceforge.net/#download-rseqc). A library package that implements many quality checks for sequencing data.

* [Bed files source](https://sourceforge.net/projects/rseqc/files/BED/Human_Homo_sapiens/). Bed reference files for quality check and visualization of sequence alignments. 

## Lectures about NGS technologies

* [In Situ RNA Seq](https://www.sciencemag.org/features/2019/02/shotgunning-messenger-single-cell-rna-sequencing?_ga=2.22760955.1989941976.1551112591-1123260487.1551112591). A review of new single cell RNA NGS technologies like  In Situ Veritas sequencing.

* [Read Trimming](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0085024). Paper on the effects of reads trimming in NGS analysis.

* [HISAT protocol](https://www.nature.com/articles/nprot.2016.095). Description of HISAT aligner successor of tophat2 method.

* [Gene annotation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4339237/). This paper discuss the differences in the results of RNAseq quantification by changing the selection of annotation gene models from UCSC, RefSeq, and Ensembl.

* [Ballgown tutorial](https://digibio.blogspot.com/2017/10/rnaseq-ballgown-analysis.html). Very good tutorial on how to use Ballgown functions by Suresh DIGIBIO. 

