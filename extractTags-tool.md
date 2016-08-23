The tool extractTag.py does several things. First, it splits pooled reads according to barcode into separate samples. In this step, the barcode and unique molecular identifier (UMI) sequence replaces the original content of the first line of the  fastq format as follows:
```
>UMI_barcode
tag sequence
-
quality score
```
Second, this tool removes the L32 linker sequence on the 3' end of the read. Reads that do not contain the full L32 sequence are discarded. Reads in which the L32 sequence is of poor quality are discarded. Reads that contain full length L32 sequence of intermediate quality are kept if all 20nt are a perfect match to the L32 sequence. Reads that contain full length L32 sequence of high quality are kept and we allow a one-base mismatch to the L32 sequence. The purpose of requiring full length L32 sequence is to filter out background reads that did not derive from a linker ligated product. In tests, at least 80% of raw reads pass these filters.
the usage for this tool is as follows:
```
usage: extractTag.py [-h] input outDir
```
where the first argument is the sequencing file and the second argument specifies a directory where the output will be housed (note that this directory does not have to be created prior to running the tool). An example of running this tool:
```
python ~/code/SarahSeq/extractTag.py 
/u/home/s/svandrie/SJV040/SJV040.fastq.gz
/u/home/s/svandrie/SJV040/splitFastq/
```
where "splitFastq" is a directory that will be created by the tool to house the output files. After running this tool, the directory splitFastq will contain multiple files that look like this:
```
-rw-r--r-- 1 svandrie kmartin   33250 Jun 20 15:54 SJV040_AAAA.fastq
-rw-r--r-- 1 svandrie kmartin   36226 Jun 20 15:54 SJV040_AAAC.fastq
-rw-r--r-- 1 svandrie kmartin   24617 Jun 20 15:54 SJV040_AAAG.fastq
-rw-r--r-- 1 svandrie kmartin   41168 Jun 20 15:54 SJV040_AAAT.fastq
-rw-r--r-- 1 svandrie kmartin   38212 Jun 20 15:54 SJV040_AACA.fastq
-rw-r--r-- 1 svandrie kmartin   48480 Jun 20 15:54 SJV040_AACC.fastq
-rw-r--r-- 1 svandrie kmartin   40787 Jun 20 15:54 SJV040_AACG.fastq
```
Note that this tool outputs all possible barcode combinations, whether or not they were actually used in the experiment. This allows the user to estimate the rate of conversion of an expected barcode (one used in the experiment) to an unexpected barcode (one not used in the experiment) due to error in reverse transcription, PCR, and/or sequencing. This rate should be quite low. The output directory will also contain a subdirectory called nReadsStat which contains a .csv file listing, for each barcode, the number of total reads, the number of "good" reads (ie that contain 3' linker) and the number of "bad" reads (ie that do not contain 3' linker).

Next, separate the split fastq files that correspond to barcodes actually used in the experiment (ie the ones we want to keep) into a separate directory. First, sort the fastq files according to size using ```ls -lS```. This should bring the desired files to the top. Next, create a directory to house these files (ideally, outside of the splitFastq directory). Finally, from within the splitFastq directory, move the files as follows:
```
mv *ATCG.fastq *GATC.fastq <path to new directory>
```
(note this is an example for two files named SJV040_ATCG.fastq and SJV040_GATC.fastq. For new users, also note that we did not have to specify the filepaths for the fastq files because we executed the mv (move) command from within the directory containing the files). After executing this command, all desired files should end up in the new directory.

