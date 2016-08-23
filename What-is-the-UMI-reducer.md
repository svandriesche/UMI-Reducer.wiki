Every sequencing library contains duplicate reads. While many duplicates arise during PCR, some of these duplicates derive from multiple identical fragments of mRNA present in the original lysate (termed "biological duplicates"). Because PCR duplication is biased, the best estimate of mRNA abundance in the original lysate is obtained by collapsing PCR duplicates while keeping biological duplicates. This strategy is of particular use for libraries made from low amounts of starting material, which typically require additional cycles of PCR.

UMI reducer is a pipeline that starts with raw sequencing data and outputs mapped, collapsed reads. The pipeline then annotates reads to genomic regions (eg coding sequence, 5'UTR, 3'UTR, intron, intergenic, etc) and counts the number of reads in each genomic region for each gene. For example, in a ribosome profiling library, a user can obtain the total number of coding sequence reads for each gene. The pipeline also outputs statistics about the number of reads passing each filtering step, as well as histograms of the read length distributions.

The UMI reducer pipeline was designed for use with primer schemes originating from Robert Darnell's lab at the Rockefeller University. It assumes a read structure as follows:
```
NNNNNNNXXXXDDD-tag-linker
```
where the "tag" refers to the RNA fragment, eg ribosome footprint, that was ligated to linker seuqences. 11nt preceed the tag, consisting of a 7nt UMI ```NNNNNNN```, followed by a 4nt barcode ```XXXX``` that identifies individual samples in a pool, followed by three degenerate bases ```DDD``` designed to reduce ligation bias. The pipeline assumes a 3' linker sequence of:
```
 5'-GTGTCAGTCACTTCCAGCGG-3'
```
