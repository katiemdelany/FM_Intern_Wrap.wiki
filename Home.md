Welcome to the FM_Intern_Wrap wiki!

## Overview

## Script Layout
#### main_wrap.py 

This is the wrapper script designed to take user input based on input data. Acceptable input datasets include target enriched FASTQ files, whole genome sequencing FASTQ files, and assembled files. Script will run all subsequent scripts. 

#### getNameList.py
getNameList.py writes a list of sample names to a text file namelist.txt. This text file is then used in the amino acid and nucleotide HybPiper scripts. 

#### run_hybpiper.sh
This script will run HybPiper with the blastx option if target enrichment data or de novo data are flagged as input. 


#### runmuscle.sh
This script will run the phylogenetic analysis steps that follow HybPiper. Contains code to run either Mafft or Muscle alignments, but Mafft is default.

#### runConverter.sh
This script converts aligned fasta format files to phylip format files

#### spades_exonerate.sh
Script to run Hybpiper version of exonerate.

#### alt_exonerate.sh
Script to run version of exonerate hits that will work for non-SPAdes assemblies 

#### assembly_exonerate.py 
Version of exonerate_hits.py from HybPiper, adapted to work for non-SPAdes assemblies 



## References
Johnson, M. G., Gardner, E. M., Liu, Y., Medina, R., Goffinet, B., Shaw, A. J., Zerega, N. J. C, and Wickett, N. J. (2016). HybPiper: Extracting Coding Sequence and Introns for Phylogenetics from High-Throughput Sequencing Reads Using Target Enrichment. Applications in Plant Sciences, 4(7), 1600016. doi:10.3732/apps.1600016