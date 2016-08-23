Every sequencing library contains duplicate reads. While many duplicates arise during PCR, some of these duplicates derive from multiple identical fragments of mRNA present in the original lysate (termed "biological duplicates"). Because PCR duplication is biased, the best estimate of mRNA abundance in the original lysate is obtained by collapsing PCR duplicates while keeping biological duplicates. In order differentiate PCR duplicates from biological duplicates, primers contain 7mer degenerate sequences called Unique Molecular Identifiers (UMIs), such that each primer is in fact 16,384 uniquely identifiable primers. (Note that the UMI is not the same as the barcode, which is a fixed 4 letter sequence adjacent to the UMI that identifies the parent primer.) Thus, any two mRNA fragments present in the original lysate are highly likely to be associated with unique UMIs. 

Before collapsing duplicates, create a file specifying the filenames of the samples to be collapsed (write the sample names without extensions). The tool ```runCollapsePCRduplicates.sh``` requires the following arguments:
```
[1] - File with sample names
[2] - Directory with bam files to be collapsed
[3] - Result directory. Bam files with collapsed PCR duplicates are saved here
```
Here is an example of running this tool:
```
~/code/SarahSeq/runCollapsePCRduplicates.sh 
/u/home/s/svandrie/SJV040/bam_filenames.txt
/u/home/s/svandrie/SJV040/Merged_mapped/
/u/home/s/svandrie/SJV040/Collapsed/
```
Again, when using this tool the directory "collapsed" is not created ahead of time, just specified in the arguments. The output from this tool will look something like this:
```
drwxr-xr-x 2 svandrie kmartin 4096 Aug  3 10:42 mapped_SJV040_ATCG
drwxr-xr-x 2 svandrie kmartin 4096 Aug  3 10:42 mapped_SJV040_CGAT
drwxr-xr-x 2 svandrie kmartin 4096 Aug  3 10:42 mapped_SJV040_CTAG
drwxr-xr-x 2 svandrie kmartin 4096 Aug  3 10:42 mapped_SJV040_GATC
drwxr-xr-x 2 svandrie kmartin 4096 Aug  3 10:42 mapped_SJV040_GCTA
drwxr-xr-x 2 svandrie kmartin 4096 Aug  3 10:42 mapped_SJV040_TAGC
-rwxr-xr-x 1 svandrie kmartin   78 Jun 30 14:53 myFuncFastWrapper.sh
-rwxr-xr-x 1 svandrie kmartin  540 Jun 30 14:53 myFunc.sh
-rw-r--r-- 1 svandrie kmartin    0 Jun 30 14:54 sarahSeq.e136854.1
-rw-r--r-- 1 svandrie kmartin    0 Jun 30 14:54 sarahSeq.e136854.2
-rw-r--r-- 1 svandrie kmartin    0 Jun 30 14:54 sarahSeq.e136854.3
-rw-r--r-- 1 svandrie kmartin    0 Jun 30 14:54 sarahSeq.e136854.4
```
where ```mapped_SJV040_ATCG``` etc are directories for each sample (if the sample contains more than 1M reads, the name would just be SJV040_ATCG). Within a sample directory, you will see the following files:
```
-rw-r--r-- 1 svandrie kmartin  300346 Aug  2 12:52 mapped_SJV040_ATCG_PCRDuplicatesCollapsed.bam
-rw-r--r-- 1 svandrie kmartin     285 Aug  2 12:52 mapped_SJV040_ATCG_PCRDuplicatesCollapsed.number_of_reads_stat
-rw-r--r-- 1 svandrie kmartin   22487 Aug  2 12:52 mapped_SJV040_ATCG_PCRDuplicatesCollapsed.readLengthMultiMappedReadsRemoved.png
-rw-r--r-- 1 svandrie kmartin   22828 Aug  2 12:52 mapped_SJV040_ATCG_PCRDuplicatesCollapsed.readLengthPCRDuplicatesCollapsed.png
-rw-r--r-- 1 svandrie kmartin 1345792 Aug  2 12:52 mapped_SJV040_ATCG_PCRDuplicatesCollapsed_sort.bam.bai
-rwxr-xr-x 1 svandrie kmartin     884 Jun 30 14:53 run_mapped_SJV040_ATCG.sh
```
The files with extension .png are histograms showing length distribution of mapped reads before and after collapsing duplicates. These should be exported for viewing. For ribosome profiling, we expect read length to be about 30-40nt. The file with the extension .number_of_reads_stat is a text file that tallies the number of reads surviving each filtering point of the pipeline. This should always be examined to make sure there are no problems. The file with the extension .bam (and its companion .bam.bai) are the result files that can be exported to the IGV browser for viewing mapped reads on the genome (use mm9 version of mouse genome and download both the .bam and the .bam.bai files). 