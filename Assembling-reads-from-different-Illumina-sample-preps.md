There is a lot of literature dealing with the problem of assembling whole genomes from Illumina's paired-end reads. They provide a cost-effective means to assemble draft genomes and many well-tested software tools are available.

To achieve higher coverage or contiguity, researchers often combine paired-end reads with other Illumina read types such as [Nextera mate pairs](http://www.illumina.com/products/nextera-mate-pair-sample-prep-kit.html) or [synthetic long reads](http://www.illumina.com/products/truseq-synthetic-long-read-kit.html).

In this knowledge base, we collect some recommendations and strategies to combine data from different Illumina sample preps.

### Synthetic long reads and paired-end reads
Synthetic long reads 

### Nextera mate pairs and paired-end reads
We recommend to always remove adapters from Nextera mate pairs using [NxTrim](http://biorxiv.org/content/early/2014/08/06/007666).

The [AllPathsLG](http://www.broadinstitute.org/software/allpaths-lg/blog/?page_id=12) has native support for Illumina's mate pairs. Its disadvantage is that it also requires overlapping paired-end reads and primarily aims at mammalian genomes.

Assemblers such as [SPAdes](http://bioinf.spbau.ru/spades) or [velvet](https://www.ebi.ac.uk/~zerbino/velvet/) can assemble small genomes, up to a genome size of approx. 100Mb.

For bacteria, we have [shown](http://biorxiv.org/content/early/2014/08/06/007666) that a single Nextera sample prep provides is often sufficient to achieve highly contiguous assemblies and no additional paired-end sequencing is required.

### Only paired-end reads
For completeness, we mention this scenario as well. There are several open source assemblers and we would like to mention, in no particular order:
* [ABySS](http://www.bcgsc.ca/platform/bioinfo/software/abyss)
* [AllPathsLG](http://www.broadinstitute.org/software/allpaths-lg/blog/?page_id=12)
* [SGA](https://github.com/jts/sga)
* [SOAPdenovo](http://soap.genomics.org.cn/soapdenovo.html)

These assemblers aim at large genomes (>100Mb and up to mammalian genomes). For smaller genomes, we recommand tools such as [velvet](https://www.ebi.ac.uk/~zerbino/velvet/) or [SPAdes](http://bioinf.spbau.ru/spades).

The papers on the assemblathon [1](http://genome.cshlp.org/content/early/2011/09/16/gr.126599.111.abstract), [2](http://www.ncbi.nlm.nih.gov/pubmed/23870653) and the [GAGE-B](http://bioinformatics.oxfordjournals.org/content/29/14/1718.full) competition provide further recommendations.
