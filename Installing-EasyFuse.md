# Installing EasyFuse

Here we describe the steps that you need to do to install EasyFuse and all of its dependencies.
> Note: If you have docker installed you can simply follow these instructions for easier use: [[Docker Image Installation]]

## Software pre-requisites

### Fusion Tools

- star-fusion (1.5.0) (https://github.com/STAR-Fusion/STAR-Fusion)
- fusioncatcher (1.00) (https://github.com/ndaniel/fusioncatcher)
- mapsplice2 (2.2.1) (https://github.com/davidroberson/MapSplice2)
- infusion (0.8) (https://bitbucket.org/kokonech/infusion/src/master/)
- SOAPfuse (1.2.7) (https://sourceforge.net/projects/soapfuse/)
- bowtie2 (2.3.4.3) (http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
- skewer (0.2.2) (https://github.com/relipmoc/skewer)

### Dependencies

- gzip (>=1.6) (if mapsplice shall be used)
- samtools (1.9)
- star (2.6.1d)
- Python (2.7.15)
- Python modules:
   - pandas (0.24.0)
   - matplotlib (2.2.3)
   - seaborn (0.9.0)
   - pysam (0.15.2)
   - crossmap (0.2.7) (optional if liftover shall be included)
   - biopython (1.73)
   - xlrd (1.0.0)
   - openpyxl (2.5.0a2)
   - bx-python (0.8.2)

## Automatic reference installation

### Execute pre-configured Python script
```bash
python misc/generate_references.py --organism homo_sapiens --release 90 --http_prefix http://ftp.ensembl.org/pub --output references/
```

## Manual reference installation

### 1. Download and extract from Ensembl:
```bash
wget "https://ftp.ensembl.org/pub/release-90/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz" -P references/
wget "https://ftp.ensembl.org/pub/release-90/gtf/homo_sapiens/Homo_sapiens.GRCh38.90.gtf.gz" -P references/
wget ftp://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/Pfam-A.hmm.gz
gunzip references/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz
gunzip references/Homo_sapiens.GRCh38.90.gtf.gz
gunzip references/Pfam-A.hmm.gz
```

### 2. Generating bowtie/bowtie2/STAR indices
```bash
mkdir references/STAR_idx
mkdir references/bowtie_index
mkdir references/bowtie2_index
STAR --runMode genomeGenerate --runThreadN 12 --genomeDir references/STAR_idx --genomeFastaFiles references/Homo_sapiens.GRCh38.dna.primary_assembly.fa --sjdbGTFFile references/Homo_sapiens.GRCh38.90.gtf
bowtie-build references/Homo_sapiens.GRCh38.dna.primary_assembly.fa references/bowtie_index/index
bowtie2-build references/Homo_sapiens.GRCh38.dna.primary_assembly.fa references/bowtie2_index/index
```

## Fusion Detection Tool Index Generation

### STAR-Fusion
```bash
../FusionFilter/prep_genome_lib.pl --genome_fa references/Homo_sapiens.GRCh38.dna.primary_assembly.fa --gtf references/Homo_sapiens.GRCh38.90.gtf --pfam_db references/Pfam-A.hmm --CPU 10 --output_dir references/starfusion_index/
```

### FusionCatcher
```bash
fusioncatcher-build --ftp-ensembl-path=/pub/release-90 -g homo_sapiens -o references/fusioncatcher_index/
```

### MapSplice2
```bash
mapsplice/bin/bowtie-build references/fasta/*.fa | tr ' ' ',' references/mapsplice_index/index
```

### InFusion
```bash
configure infusion config file to load bowtie2 index
```

### SOAPfuse
```bash
SOAPfuse/1.27/source/SOAPfuse-S00-Generate_SOAPfuse_database.pl -wg references/Homo_sapiens.GRCh38.dna.primary_assembly.fa -gtf references/Homo_sapiens.GRCh38.90.gtf -cbd /code/SOAPfuse/1.27/database/cytoBand.txt -gf /code/SOAPfuse/1.27/database/gene_family/gene_family.brief.txt -rft references/soapfuse_index/chr_map -sd /code/SOAPfuse/1.27 -dd references/soapfuse_index/
```