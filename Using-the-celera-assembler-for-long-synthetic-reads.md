As of version 8.3rc1, the Celera assembler contains native support for TruSeq synthetic reads. We recommend to use fastqToCA as follows:

fastqToCA -libraryname synthetic-reads -technology moleculo -type sanger -reads reads.fastq > long-reads.frg

The maximum supported read length is set to 37.7Kb. This is enough if you're assembling only synthetic long reads. But if you are performing a hybrid assembly of synthetic reads and draft contigs from a paired-end assembly, we recommend increasing this even further:

Change in the maximum read length, as controled in AS_global.h, modifying the original:

    #define AS_READ_MAX_NORMAL_LEN_BITS       15

to the following

    #define AS_READ_MAX_NORMAL_LEN_BITS       20

This allows for a maximum read length of 2^20=1,048,576bp and is considered the safe maximum by the Celera developers (see comments in the code). If your reads or contigs in case of a hybrid assembly are longer than this, we recommend splitting them into smaller chunks.

Change the minimum number of fragments per consensus partition, to improve parallelism/latency on smaller runs; runCA changed from:

    $global{"cnsMinFrags"}                 = 75000;

to the following:

    $global{"cnsMinFrags"}                 = 500;

© 2015 Illumina, Inc. All rights reserved.