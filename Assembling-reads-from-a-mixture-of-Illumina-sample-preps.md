Illumina's paired-end reads provide a cost-effective means to assemble draft genomes and many well-tested software tools are available for this purpose.

To achieve higher coverage or contiguity, researchers often combine paired-end reads with other Illumina read types such as [Nextera mate pairs](http://www.illumina.com/products/nextera-mate-pair-sample-prep-kit.html) or [synthetic long reads](http://www.illumina.com/products/truseq-synthetic-long-read-kit.html).

In this knowledge base, we collect some recommendations and strategies to combine data from different Illumina sample preps.

### Synthetic long reads and paired-end reads
The TruSeq synthetic long reads protocol generates highly accurate long-reads which can be used to improve a draft genome assembly. There are three possible scenarios:

* [Joint assembly of long and paired-end reads](https://github.com/sequencing/NxTrim/wiki/Joint-assembly-of-synthetic-and-paired-end-reads)
* [Using long reads to QC an existing assembly](https://github.com/sequencing/NxTrim/wiki/Using-synthetic-long-reads-to-QC-a-de-novo-assembly)
* [Scaffolding existing contigs with long reads](https://github.com/sequencing/NxTrim/wiki/Scaffolding-existing-contigs-with-long-reads)

### Nextera mate pairs and paired-end reads
We recommend to always remove adapters from Nextera mate pairs using [NxTrim](http://bioinformatics.oxfordjournals.org/content/early/2015/02/05/bioinformatics.btv057.abstract). This page contains an explanation of the [process](https://github.com/sequencing/NxTrim/wiki/Nextera-adapter-trimming).

The [AllPathsLG](http://www.broadinstitute.org/software/allpaths-lg/blog/?page_id=12) assembler has native support for Illumina's mate pairs. It also requires overlapping paired-end reads and primarily aims at mammalian genomes.

Assemblers such as [SPAdes](http://bioinf.spbau.ru/spades) or [velvet](https://www.ebi.ac.uk/~zerbino/velvet/) can assemble small genomes, up to a genome size of approx. 100Mb.

For bacteria, we have [shown](http://bioinformatics.oxfordjournals.org/content/early/2015/02/05/bioinformatics.btv057.abstract) that a single Nextera sample prep is sufficient to achieve highly contiguous assemblies and no additional paired-end sequencing is required.

### Only paired-end reads
There are several open source assemblers to build draft assemblies only from paired-end reads (in no particular order):
* [ABySS](http://www.bcgsc.ca/platform/bioinfo/software/abyss)
* [SGA](https://github.com/jts/sga)
* [SOAPdenovo](http://soap.genomics.org.cn/soapdenovo.html)

These assemblers aim at large genomes (>100Mb and up to and including mammalian genomes). For smaller genomes, we recommend tools such as [velvet](https://www.ebi.ac.uk/~zerbino/velvet/) or [SPAdes](http://bioinf.spbau.ru/spades).

The literature on the assemblathon [1](http://genome.cshlp.org/content/early/2011/09/16/gr.126599.111.abstract), [2](http://www.ncbi.nlm.nih.gov/pubmed/23870653) and the [GAGE-B](http://bioinformatics.oxfordjournals.org/content/29/14/1718.full) competition provide further recommendations.

© 2015 Illumina, Inc. All rights reserved.
