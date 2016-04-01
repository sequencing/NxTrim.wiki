In some situations you might want to stream your trimmed reads directly to an aligner.  For example, you might have generated a mate pair library for scaffolding purposes and wish to align it to some assembly contigs.

Here is how:

`
nxtrim -1 EcMG_R1.fastq.gz -2 EcMG_R2.fastq.gz --stdout --justmp | bwa mem -p EcMG.fa -  | samtools view - -b -o EcMG.mp.bam
`

Here we are using `--justmp` since we are only interested in mate pairs in this case.  We also apply `--stdout` to pipe it directly to bwa.  