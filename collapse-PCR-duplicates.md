Every sequencing library contains duplicate reads. While many duplicates arise during PCR, some of these duplicates derive from multiple identical fragments of mRNA present in the original lysate (termed "biological duplicates"). Because PCR duplication is biased, the best estimate of mRNA abundance in the original lysate is obtained by collapsing PCR duplicates while keeping biological duplicates. In order differentiate PCR duplicates from biological duplicates, primers contain 7mer degenerate sequences called Unique Molecular Identifiers (UMIs), such that each primer is in fact 16,384 uniquely identifiable primers. (Note that the UMI is not the same as the barcode, which is a fixed 4 letter sequence adjacent to the UMI that identifies the parent primer.) Thus, any two mRNA fragments present in the original lysate are highly likely to be associated with unique UMIs. 

Before collapsing duplicates, create a file specifying the filenames of the samples to be collapsed (write the sample names without extensions). The tool ```runCollapsePCRduplicates.sh``` requires the following arguments:
```
[1] - File with sample names
[2] - Directory with bam files to be collapsed
[3] - Result directory. Bam files with collapsed PCR duplicates are saved here
```
Here is an example of running this tool:
```

~/<path to tools directory>/runCollapsePCRduplicates.sh
~/<path to file with sample names>/bam_filenames.txt
~/<path to directory containing files to be collapsed>/merged_mapped/
~/<path directory where results will be housed>/collapsed/
```
Again, when using this tool the directory "collapsed" is not created ahead of time, just specified in the arguments.