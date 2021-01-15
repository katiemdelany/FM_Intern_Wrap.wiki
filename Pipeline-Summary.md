## Pipeline option outline

### Option 1: Target Enrichment Data
```
 python3 main_wrap.py -target_enrichment_data ~/path/to/dataset 
```
#### Steps:
1. Clones hybpiper into pipeline directory
2. Stores the path to the target sequence (AA or DNA) as variables (lines 40-45) – this can be changed to input a different target sequence file, just replace the target files in the github repo and change the file names within these lines to match the new target file.
3. Stores input dataset path as variable
4. Gets namelist.txt - This is dependent on how sequence fasta files are named. It has worked so far with the tests, but I could see it breaking if the samples were named differently, so we might need to adjust the python program that produces the namelist [getNameList.py](https://github.com/katiemdelany/FM_Intern_Wrap/blob/master/getNameList.py)
5. Creates output directory (hybpiper_denovo/)
6. Runs hybpiper scripts - readsfirst.py and retrieve seqs. This is in the script [run_hybpiper.sh](https://github.com/katiemdelany/FM_Intern_Wrap/blob/master/run_hybpiper.sh). This script is where I would recommend editing if you want more of the hybpiper scripts added.
7. Runs MSA - This can be done using muscle or Mafft. I wrote the code for both and tested both. The script for this is [runmuscle.sh](https://github.com/katiemdelany/FM_Intern_Wrap/blob/master/runmuscle.sh). I believe the Mafft version is commented out right now, but it does work. 
8.  Converts the aligned.fas files to phylip format files. [runConverter.sh](https://github.com/katiemdelany/FM_Intern_Wrap/blob/master/runConverter.sh) 
* Currently: debugging FASconCAT-G – error with ‘blanks in taxon name’ but I think this is due to me only using a really small test dataset. FASconCAT-G and the raxml steps will be in the same script.
-----
### Option 2: Whole genome sequences
```
python3 main_wrap.py -whole_genome_data ~/path/to/dataset
```
#### Steps are currently the same as the target enrichment steps. 
-----
### Option 3: Assembly data
#### Steps:
1. Clones hybpiper into pipeline directory
2. Stores the path to the target sequence (AA or DNA) as variables (lines 40-45) – this can be changed to input a different target sequence file, just replace the target files in the github repo and change the file names within these lines to match the new target file.
3. Stores input dataset path as variable
4. Creates output directory for exonerate
5. Determines whether assemblies are from SPAdes or not from SPAdes
6A. SPAdes: runs Hybpiper’s exonerate_hits.py script
6B. Non-SPAdes: run’s alternate exonerate hits script. 
