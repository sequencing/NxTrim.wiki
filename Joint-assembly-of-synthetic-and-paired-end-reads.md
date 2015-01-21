Have: synthetic and paired-end reads.
For small genomes (<100Mb, depending on available RAM): use SPAdes for a joint assembly. Add long reads as trusted contigs.
For large genomes: assemble paired-end reads using a short-read assembler such as SGA or ABySS. Feed paired-end contigs with long reads into Celera assembler.