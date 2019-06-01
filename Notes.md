## Sequences quality assessment

### FastQC

Set up FastQC directory and run the process by typing commands similar to the following (changing some paths to your locals).

`export PATH=$PATH:sc/FastQC/`

`fastqc data/*.fq.gz --threads 10 -o data`

The parameters --threads and -o instructs the program the number of core threads to be used and the name of the directory where the output files are going to be stored, respectively.

### MultiQC 

Inside the python environment where MultiQC is installed type the following command:

`multiqc reports/FastQC/ -o reports/`

Where reports/FastQC/ represents the path where the FastQC reports are stored.

**NOTE:** During MultiQC installation using pip: `pip install multiqc` the following message raises "Could not install packages due to an EnvironmentError: [Errno 13] Permission denied:". To solve it, you must set a python environment as described [here](https://github.com/googlesamples/assistant-sdk-python/issues/236).

`source ./env/bin/activate`

`python -m pip install multiqc`

In this [thread](http://seqanswers.com/forums/showthread.php?t=24040), normal levels of percentage duplications in RNA Seq runs are discussed. 

***

## Quality control

### Trim_galore

In order to run trim_galore you must first to set cutadapt in the current environment using the following command:

`export PATH=$PATH:~/.local/bin/cutadapt`

The next command is an example of how to run trim_galore to trim illumina universal sequences with a quality score equal or below to 26 in phred scale.
 
`trim_galore "A10A_S16_L004_R1_001.fastq.gz" "A10A_L004-ds.f29a13388bd448af8535b30f9ea0d928/A10A_S16_L004_R2_001.fastq.gz" --illumina --quality 26  --paired --output_dir data/ --path_to_cutadapt ~/.local/bin/cutadapt`

This process may take one hour so check out [this](https://www.biostars.org/p/216905/) forum thread to see how to parallelize the process.

***

## Alignment

### HISAT2

Installation issues can arise by using the installation given by HISAT manual in MAC. Bioconda installation can solve this problem. [Here](https://anaconda.org/bioconda/hisat2), instructions for HISAT2 installation with conda are available.

The reference genome downloaded from Ensembl ("Homo_sapiens.GRCh38.cdna.all.fa.gz") needs to be needs to be decompressed to be used in combination with HISAT2.

## Alignment QC

When performing gene_coverage.py module from RSeQC package of aligned and sorted bam an error arise telling no signal can be extracted from bam files. This is caused by no matching between alignments and bed files and can be fixed removing the first chromosome annotation field as follows:

`sed "s/^chr//" data/bed/hg38.HouseKeepingGenes.bed > data/bed/hg38.HouseKeepingGenes.nc.bed`

In addition R can present an issue with LC_ALL encoding. Check the encoding using the command `locale`. Then, you can fix this issue by using:

`export LANG=en_US.UTF-8`

`export LANG=en_US.UTF-8` 

`export LC_ALL=en_US.UTF-8`

## Assesing ribosomal sequences

* [Prealignment](https://plastid.readthedocs.io/en/latest/examples/a2_sample_processing.html#prealignment-against-rrna). A simple method to asses multiple types of contamination using simple alignment. 

* [Ribosomal unit](https://www.ncbi.nlm.nih.gov/nuccore/U13369.1?report=fasta&log$=seqview&format=text). Link to download ribosomal unit sequences.

* [Mitochondria genome](https://www.ncbi.nlm.nih.gov/nuccore/NC_012920.1?report=fasta&log$=seqview&format=text). Link to mitochondrial genome sequences.

* [Non coding RNA](https://www.ensembl.org/info/genome/genebuild/ncrna.html). Information about non-coding RNA sequences in Ensembl data base.


