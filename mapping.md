Next, tags from each file will be mapped to the mouse genome using Tophat as follows:
```
~/<path to tools directory>/runTophat.sh
~/<path to directory containing files to be mapped>/
~/<path to directory where mapped files will be housed>/Tophat
~/<path to annotations>/Bowtie2Index/genome
"-G ~/code/annotations/Genes/genes.gtf"
~/<path to filenames document>/filenames.txt
~/<path to tools directory>/
```
need serghei's help here to specify 4th argument