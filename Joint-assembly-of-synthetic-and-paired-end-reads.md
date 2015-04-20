The key parameter is, as so often, the genome size:

For small genomes (<120Mb, depending on RAM available) you can use the SPAdes assembler to assemble the paired-end reads and add the synthetic long reads as trusted contigs (command line parameter "--trusted-contigs"). This can improve the NGA50 by a factor of 2x-3x.

For larger genomes (>100Mb), we recommend to assemble the paired-end reads using a short-read assembler such as SGA or ABySS first and then to co-assemble the resulting contigs and the synthetic long reads using an overlap assembler. We made good experiences using the Celera assembler. Please find some notes to modify it for synthetic long reads [here](https://github.com/sequencing/NxTrim/wiki/Using-the-celera-assembler-for-long-synthetic-reads).

An example for such a co-assembly pipeline is as follows:

    abyss-pe name=Neurospora k=64 in='Neurospora_S1_L001_R1_001.downsampled.fastq    Neurospora_S1_L001_R2_001.downsampled.fastq'


© 2015 Illumina, Inc. All rights reserved.