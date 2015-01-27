Illumina's synthetic long reads are of very high quality and can be used to detect errors in an existing draft assembly. First general alignment stats such as % synthetic reads matching the assembly and or the number of mismatches are useful stats.

First, please be aware that the synthetic long reads represent a single, haploid allele whereas the genome assembly is potentially a consensus across several alleles. For haploid samples such as bacteria, any disagreement between long reads and assembly is indicative of a misassembly. For organisms with several alleles, care must be taken to distinguish true genetic variation from misassemblies. 

To obtain an estimate of the location of errors in the assembly, we recommend using the [MUMmer software](http://mummer.sourceforge.net/). MUMmer can detect and display large re-arrangements in the alignments of long sequences such as synthetic long reads and contigs of a draft assembly.

In addition, MUMmer's SNP detection [workflow](http://mummer.sourceforge.net/manual/#snpdetection) workflow can detect SNPs and small indels in the alignment of long reads against a reference. 

© 2015 Illumina, Inc. All rights reserved.



