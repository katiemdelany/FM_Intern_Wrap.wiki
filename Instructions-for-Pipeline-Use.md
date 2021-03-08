# **Instructions**

## Dependencies
* Python3 
  * [Biopython](https://biopython.org/wiki/Download) 
  * shutil, re, os, sys, argparse, shlex, multiprocessing, itertools, subprocess, logging
* [Blast](https://pypi.org/project/blast/) or [If using anaconda](https://anaconda.org/bioconda/blast) (used in HybPiper) 
* [Exonerate](https://www.ebi.ac.uk/about/vertebrate-genomics/software/exonerate) (used in HybPiper)
* [SPAdes](http://cab.spbu.ru/files/release3.12.0/manual.html) (used in HybPiper)
* [GNU Parallel](https://www.gnu.org/software/parallel/) (used in HybPiper)
* [BWA](https://github.com/lh3/bwa) (used in HybPiper)
* [Samtools 1.2 or later](https://github.com/samtools/samtools) (Used in HybPiper)
* [Trimmomatic Installation](https://github.com/timflutre/trimmomatic)
* [Muscle](https://pypi.org/project/muscle/)
* [FASconCAT-G](https://github.com/PatrickKueck/FASconCAT-G.git)
* [Mafft](https://mafft.cbrc.jp/alignment/software/linux.html) or [Conda link](https://anaconda.org/bioconda/mafft)


## Running Pipeline

#### Cloning github repository FM_Intern_Wrap. Clone into home directory.
```
git clone https://github.com/katiemdelany/FM_Intern_Wrap.git
```
### Three input options for this pipeline: Target enriched data, whole genome data, assembly data. Flag must be followed by the path to the directory containing sequencing reads or assemblies. 
#### To run with target enriched data:
```
python3 main_wrap.py -target_enrichment_data ~/Path/To/Dataset/
```
#### To run with whole genome sequencing data:
```
python3 main_wrap.py -whole_genome_data ~/Path/To/Dataset/
```
#### To run with assembly data:
```
python3 main_wrap.py -assemblies ~/Path/To/Assemblies/
```