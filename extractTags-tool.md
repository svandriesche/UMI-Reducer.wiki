The tool extractTag.py does several things. First, it splits pooled reads according to barcode into separate samples. In this step, the barcode and unique molecular identifier (UMI) sequence replaces the original content of the first line of the  fastq format as follows:
```
>UMI_barcode
tag sequence
-
quality score
```
Second, this tool removes the L32 linker sequence on the 3' end of the read. Reads that do not contain the full L32 sequence are discarded. Reads in which the L32 sequence is of poor quality are discarded. Reads that contain full length L32 sequence of intermediate quality are kept if all 20nt are a perfect match to the L32 sequence. Reads that contain full length L32 sequence of high quality are kept and we allow a one-base mismatch to the L32 sequence. The purpose of requiring full length L32 sequence is to filter out background reads that did not derive from a linker ligated product. In tests, at least 80% of raw reads pass these filters.

this tool is run as:
```
python ~/<path to tool directory>/extractTag.py
~/<path to sequencing file>/sequencing_file.fastq.gz
~/<path to directory where output will be housed>/splitFastq/
```
where ```<path to...>``` indicates the user's directory paths (for new users, note that ```~/``` indicates one's home directory) and ```splitFastq``` is a directory that will be created by the tool to house the output files. After running this tool, the directory splitFastq will contain multiple files named as ```sequencing_file_barcode.fastq``` where ```sequencing_file``` is the name given to the original sequencing file and ```barcode``` is the 4 letter barcode associated with the reads in a given file. Note that this tool outputs all possible barcode combinations, whether or not they were actually used in the experiment. This allows the user to estimate the rate of conversion of an expected barcode (one used in the experiment) to an unexpected barcode (one not used in the experiment) due to error in reverse transcription, PCR, and/or sequencing. This rate should be quite low.

Next, separate the split fastq files that correspond to barcodes actually used in the experiment (ie the ones we want to keep) into a separate directory. First, sort the fastq files according to size using ```ls -lS```. This should bring the desired files to the top. Next, create a directory to house these files (ideally, outside of the splitFastq directory). Finally, from within the splitFastq directory, move the files as follows:
```
mv *ATCG.fastq *GATC.fastq ~/<path to new directory>/keepers/
```
(note this is an example for two files named sequencing_file_ATCG.fastq and sequencing_file_GATC.fastq. For new users, also note that we did not have to specify the filepaths for the fastq files because we executed the mv (move) command from within the directory containing the files). After executing this command, all desired files should end up in the new directory called "keepers".

