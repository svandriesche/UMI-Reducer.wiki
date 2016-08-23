The genome profiler tool annotates each read to genomic region (eg coding sequence, 5'UTR, 3'UTR, intron, intergenic, etc) and outputs this information on two levels: the number of reads annotated to each region across the entire sample, and the number of reads annotated to each region for each gene. (Note that a single representative metatranscript is used for each gene, consisting of all annotated exons.) Finally, this tool also outputs annotation for each individual read in the sample (it does not report mapping coordinates for each read, but this information is present in the .bam file). The arguments for the tool ```runGprofile.sh``` are as follows:
```
[1] directory with .bam files to be annotated
[2] output directory
```
An example of running this tool is as follows:
```
~/code/SarahSeq/SarahSeq-master/runGprofile.sh
/u/home/s/svandrie/SJV040/collapsedBam/
/u/home/s/svandrie/SJV040/Gprofile/
```

Again, the output directory needs to be specified but not created ahead of time. The output from this tool should look like this:
```
-rw-r--r-- 1 svandrie kmartin    196 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.csv
-rw-r--r-- 1 svandrie kmartin 132588 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort__multiMappedReads.reads
drwxr-xr-x 3 svandrie kmartin   4096 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort_perCategory
```
The .csv file gives the number of reads in each annotated region across the whole sample. The directory ```SJV040_AGCT_PCRDuplicatesCollapsed_sort_perCategory``` contains the following:

```
drwxr-xr-x 2 svandrie kmartin    4096 Aug 22 14:34 perGeneSummary
-rw-r--r-- 1 svandrie kmartin  113850 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.10.genomicFeature
-rw-r--r-- 1 svandrie kmartin  209381 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.11.genomicFeature
-rw-r--r-- 1 svandrie kmartin   94440 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.12.genomicFeature
-rw-r--r-- 1 svandrie kmartin   80961 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.13.genomicFeature
-rw-r--r-- 1 svandrie kmartin   75107 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.14.genomicFeature
-rw-r--r-- 1 svandrie kmartin   89204 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.15.genomicFeature
-rw-r--r-- 1 svandrie kmartin   81586 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.16.genomicFeature
```
The files (eg ```SJV040_AGCT_PCRDuplicatesCollapsed_sort.10.genomicFeature```) contain the annotations for each individual read (with a separate file for each chromosome). The subdirectory ```perGeneSummary``` contains the following:

```
-rw-r--r-- 1 svandrie kmartin  4565 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.10.perGeneSummary
-rw-r--r-- 1 svandrie kmartin 11005 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.11.perGeneSummary
-rw-r--r-- 1 svandrie kmartin  4186 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.12.perGeneSummary
-rw-r--r-- 1 svandrie kmartin  4436 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.13.perGeneSummary
-rw-r--r-- 1 svandrie kmartin  4299 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.14.perGeneSummary
-rw-r--r-- 1 svandrie kmartin  4906 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.15.perGeneSummary
-rw-r--r-- 1 svandrie kmartin  4137 Aug 22 14:34 SJV040_AGCT_PCRDuplicatesCollapsed_sort.16.perGeneSummary
```
These files contain the number of reads annotated to each region for each gene.

To concatenate the files for all the chromosomes _from within a directory_, use:
```
cat * | grep -v "geneName" >summary.csv
```
this will generate a .csv file containing the information for all chromosomes.
