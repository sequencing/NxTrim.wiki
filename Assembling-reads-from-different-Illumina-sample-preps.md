There is a lot of literature dealing with the problem of assembling whole genomes from Illumina's paired-end reads. They provide a cost-effective means to assemble draft genomes and many well-tested software tools are available.

To achieve higher coverage or contiguity, researchers often combine paired-end reads with other Illumina read types such as [Nextera mate pairs](http://www.illumina.com/products/nextera-mate-pair-sample-prep-kit.html) or [synthetic long reads](http://www.illumina.com/products/truseq-synthetic-long-read-kit.html).

In this knowledge base, we collect some recommendations and strategies to combine data from different Illumina sample preps.

## Only paired-end reads
Depending on the genome size, we recommend either [ABySS](http://www.bcgsc.ca/platform/bioinfo/software/abyss) or [SOAPdenovo](http://soap.genomics.org.cn/soapdenovo.html) for large genomes (>100Mb genome size) or [SPAdes](http://bioinf.spbau.ru/spades) (< 100Mb genome size).

The papers on the assemblathon round [1](http://genome.cshlp.org/content/early/2011/09/16/gr.126599.111.abstract) and [2](http://www.ncbi.nlm.nih.gov/pubmed/23870653) provide further recommendations.
##