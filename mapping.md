Next, tags from each file will be mapped to the mouse genome using Tophat as follows below. Note that reads that map to more than one locus are discarded. In some cases, reads may be underrepresented on paralogous genes that share significant sequence. The user should keep this in mind and adjust the parameters of the tool as needed.
```
~/<path to tools directory>/runTophat.sh
~/<path to directory containing files to be mapped>/
~/<path to directory where mapped files will be housed>/Tophat/
~/<path to annotations>/Bowtie2Index/genome
"-G ~/code/annotations/Genes/genes.gtf"
~/<path to filenames document>/filenames.txt
~/<path to tools directory>/
```
need serghei's help here to specify 4th argument

The reads from each sample file are split into batches of 1 million reads prior to mapping, in order to facilitate the jobs. When mapping is complete, the batches of 1M reads for each sample must be merged back together. If you look in the Tophat directory after successful mapping, you will see a subdirectory for each sample, and within these you will see .bam files for each group of 1M mapped reads. For example:
```
[svandrie@login4 SJV040_AGCT]$ ls
0_mapped.bam    2_mapped.bam    m.txt                  tophat_out_0
0.sh            2.sh            nr.txt                 tophat_out_1
0_unmapped.bam  2_unmapped.bam  SJV040_AGCT_1_0.fastq  tophat_out_2
1_mapped.bam    3_mapped.bam    SJV040_AGCT_1_1.fastq  tophat_out_3
1.sh            3.sh            SJV040_AGCT_1_2.fastq
1_unmapped.bam  3_unmapped.bam  SJV040_AGCT_1_3.fastq 
```
This is what the contents of a sample directory should look like after mapping, where there are 4 groups of 1M reads that were mapped: ```0_mapped.bam, 1_mapped.bam, 2_mapped.bam, and 3_mapped.bam``` and which now must be merged.
To merge the mapped reads for all samples simultaneously use the mergeBam.sh tool as follows:
```
~/<path to tools directory>/mergeBam.sh
~/<path to Tophat directory>/
```
Note that you MUST BE IN THE TOPHAT DIRECTORY to run this tool. After running this tool, you will see new directories called "mapped" and "unmapped" within each sample directory, like this:
```
0.sh  mapped                SJV040_AGCT_1_0.fastq  tophat_out_0  unmapped
1.sh  merge_SJV040_AGCT.sh  SJV040_AGCT_1_1.fastq  tophat_out_1
2.sh  m.txt                 SJV040_AGCT_1_2.fastq  tophat_out_2
3.sh  nr.txt                SJV040_AGCT_1_3.fastq  tophat_out_3
```
Finally, the mapped reads for each sample must be moved into a new directory outside of the Tophat directory. First, create the new directory, then return to the Tophat directory and run the following command from within the Tophat directory:
```
mv */mapped/*bam <path to new directory>/new_directory
```
where ```new_directory``` is the name of the directory you have just created. Merged files will have a name like filename_barcode.bam. In the case where there were fewer than 1M reads in a sample (ie there was nothing merged), the name will be mapped_filename_barcode.bam. Example:
```
mapped_SJV040_ATCG.bam  mapped_SJV040_GATC.bam  SJV040_AGCT.bam
mapped_SJV040_CGAT.bam  mapped_SJV040_GCTA.bam  SJV040_TCGA.bam
mapped_SJV040_CTAG.bam  mapped_SJV040_TAGC.bam
```
