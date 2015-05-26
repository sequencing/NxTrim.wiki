In some situations you might want to stream your trimmed reads directly to an aligner.  For example, you might have generated a mate pair library for a human sample and wish to align them with bwa to the reference for structural variant detection.  

Here is how:

`
nxtrim -1 ERR262996_1.fastq.gz -2 ERR262996_2.fastq.gz --stdout --justmp --ignorePF --minoverlap 16 | bwa mem -p -t 16 hs37d5.fa -  | samtools view - -b -@ 16 -o ERR262996.bam
`

Here we are using `--justmp` since we are only interested in mate pairs in this case.  We also apply `--stdout` to pipe it directly to bwa.  I added `--ignorePF` to handle the ENA read labels which differ from those coming directly off an Illumina instrument. I set `--minoverlap 16` to increase the minimum required substring match to an adapter since this is a much larger genome than bacteria.

Some example human Nextera mate-pair data is available here:

[http://www.ebi.ac.uk/ena/data/view/ERP002490](http://www.ebi.ac.uk/ena/data/view/ERP002490)
