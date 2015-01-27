To support long synthetic reads, we recommend making these code changes to the Celera assembler:

Change in the maximum read length, as controled in AS_global.h, modifying the original:

    #define AS_READ_MAX_NORMAL_LEN_BITS       11

to the following

    #define AS_READ_MAX_NORMAL_LEN_BITS       15

Change the minimum number of fragments per consensus partition, to improve parallelism/latency on smaller runs; runCA changed from:

    $global{"cnsMinFrags"}                 = 75000;

to the following:

    $global{"cnsMinFrags"}                 = 500;

© 2015 Illumina, Inc. All rights reserved.