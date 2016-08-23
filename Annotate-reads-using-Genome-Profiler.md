The genome profiler tool annotates each read to genomic region (eg coding sequence, UTR, etc) and outputs this information on two levels: the number of reads annotated to each region across the entire sample, and the number of reads annotated to each region for each gene. (Note that a single representative metatranscript is used for each gene, consisting of all annotated exons.) Finally, this tool also outputs annotation for each individual read in the library (it does not report mapping coordinates for each read, but this information is present in the .bam file and can be cross-referenced by read name). The arguements for the tool ```runGprofile.sh``` are as follows:
```
[1] dir with bams
[2] outDir
```
An example of running this tool is as follows:
```
~/code/SarahSeq/SarahSeq-master/runGprofile.sh
/u/home/s/svandrie/nobackup-kmartin/testBam/
$PWD/testGprofile2/
```