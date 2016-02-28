[Nextera Mate-Pair Libraries](http://www.illumina.com/products/nextera-mate-pair-sample-prep-kit.html) are a popular assay for scaffolding genome assemblies. They can also be used as a standalone single assay (without the need for a separate paired-end library) to generate very nice assemblies.  

These are some assembly results for 9 common bacteria with 2 repeated libraries of each sample (so 18 libraries in total), all sequenced in a single multiplexed MiSeq run.  I tried assembling them with both [Velvet 1.2.10](https://www.ebi.ac.uk/~zerbino/velvet/) and [SPAdes 3.7.0](http://bioinf.spbau.ru/spades). Adapter trimming was performed with nxtrim v0.4.0. The data are available here https://basespace.illumina.com/s/TXv32Ve6wTl9 (free registration required). I evaluated the assembles with [QUAST 3.2](http://bioinf.spbau.ru/quast).

###Lower-coverage, high throughput example

Velvet commands were:
```
nxtrim  -1 EcMG1_R1.fastq.gz -2  EcMG1_R2.fastq.gz -O EcMG1
velveth output $kmer -short -fastq.gz EcMG1.se.fastq.gz -shortPaired2 -fastq.gz EcMG1.pe.fastq.gz -shortPaired3 -fastq.gz EcMG1.mp.fastq.gz -shortPaired4 -fastq.gz EcMG1.unknown.fastq.gz
velvetg output -exp_cov auto -cov_cutoff auto -shortMatePaired4 yes -very_clean yes
```
I assembled multiple k-mer sizes and selected the one with the largest Contig N50. At least in my experience, I have found velvet rarely makes assembly errors on contigs (this is not the case for its scaffolding). I have also found contig N50 strongly correlates with the number of genes recovered. So this seemed like a reasonable parameter selection routine.

SPAdes commands were:
```
nxtrim  -1 EcMG1_R1.fastq.gz -2  EcMG1_R2.fastq.gz -O EcMG1 --justmp
cat EcMG1.unknown.fastq.gz EcMG1.mp.fastq.gz > EcMG1.allmp.fastq.gz
spades.py -t 10 --hqmp1-12 EcMG1.allmp.fastq.gz -o EcMG1-spades
```
SPAdes cleverly assembles using multiple k-mer sizes, meaning parameter selection is not required.

The NGA50 metric for each library is in the below table. The assemblies are quite nice, having correct contigs in the 100s of kb (and sometimes over a megabase). Notably SPAdes produces far larger contigs than Velvet.

<table>
<tr> <th></th><th></th><th colspan="3">Velvet</th><th colspan="3">SPAdes</th>
<tr> <th>Sample</th> <th>Coverage</th> <th>k-mer</th> <th>Scaffold NGA50</th> <th>Contig NGA50</th> <th>k-mer</th> <th>Scaffold NGA50</th> <th>Contig NGA50</th> </tr>
<tr><td rowspan="2">Bacillus cereus ATCC 10987</td> <td>19.97</td> <td>53</td> <td>602</td> <td>80</td> <td>21,33,55,77</td> <td>1201</td> <td>578</td> </tr>
<tr> <td>22.69</td> <td>53</td> <td>1695</td> <td>106</td> <td>21,33,55,77</td> <td>1514</td> <td>582</td> </tr>
<tr><td rowspan="2">Escherichia coli K-12 DH10B</td> <td>40.58</td> <td>61</td> <td>1034</td> <td>210</td> <td>21,33,55,77</td> <td>700</td> <td>459</td> </tr>
<tr> <td>29.47</td> <td>63</td> <td>1430</td> <td>166</td> <td>21,33,55,77</td> <td>698</td> <td>425</td> </tr>
<tr><td rowspan="2">Escherichia coli K-12 MG1655</td> <td>28.63</td> <td>61</td> <td>2809</td> <td>203</td> <td>21,33,55,77</td> <td>651</td> <td>487</td> </tr>
<tr> <td>30.23</td> <td>57</td> <td>1718</td> <td>192</td> <td>21,33,55,77</td> <td>694</td> <td>530</td> </tr>
<tr><td rowspan="2">Listeria monocytogenes</td> <td>57.88</td> <td>97</td> <td>2195</td> <td>1578</td> <td>21,33,55,77</td> <td>1497</td> <td>1497</td> </tr>
<tr> <td>45.24</td> <td>81</td> <td>2927</td> <td>2424</td> <td>21,33,55,77</td> <td>1496</td> <td>1496</td> </tr>
<tr><td rowspan="2">Meiothermus ruber DSM 1279</td> <td>45.79</td> <td>79</td> <td>2117</td> <td>260</td> <td>21,33,55,77</td> <td>724</td> <td>724</td> </tr>
<tr> <td>40.81</td> <td>63</td> <td>1487</td> <td>203</td> <td>21,33,55,77</td> <td>1379</td> <td>1379</td> </tr>
<tr><td rowspan="2">Pedobacter heparinus DSM 2366</td> <td>30.34</td> <td>71</td> <td>3348</td> <td>334</td> <td>21,33,55,77</td> <td>1264</td> <td>959</td> </tr>
<tr> <td>22.89</td> <td>53</td> <td>2809</td> <td>291</td> <td>21,33,55,77</td> <td>957</td> <td>902</td> </tr>
<tr><td rowspan="2">Klebsiella pneumoniae  MGH 78578</td> <td>27.66</td> <td>61</td> <td>4107</td> <td>169</td> <td>21,33,55,77</td> <td>643</td> <td>377</td> </tr>
<tr> <td>24.97</td> <td>59</td> <td>1319</td> <td>176</td> <td>21,33,55,77</td> <td>579</td> <td>357</td> </tr>
<tr><td rowspan="2">Rhodobacter sphaeroides 2.4.1</td> <td>32.52</td> <td>53</td> <td>2737</td> <td>201</td> <td>21,33,55,77</td> <td>3182</td> <td>617</td> </tr>
<tr> <td>37.87</td> <td>63</td> <td>3185</td> <td>267</td> <td>21,33,55,77</td> <td>3183</td> <td>699</td> </tr>
<tr><td rowspan="2">Mycobacterium tuberculosis H37Ra</td> <td>39.14</td> <td>71</td> <td>239</td> <td>81</td> <td>21,33,55,77</td> <td>258</td> <td>143</td> </tr>
<tr> <td>32.57</td> <td>53</td> <td>171</td> <td>84</td> <td>21,33,55,77</td> <td>186</td> <td>145</td> </tr>
</table>

###Increasing coverage for better assemblies

Some of the libraries have quite low coverage, indeed, the purpose of this experiment was to see how many bugs we could cram onto one flowcell and still obtain respectable assemblies for.  We might be able to further improve assemblies by combining the libraries and hence doubling the coverage. I tried doing this with SPAdes in two different ways.

**A: Treating all read pairs as definite mate-pairs:** this is the same as before, we treat the uncertain read pairs the same as the known mate-pairs. The risk with this approach is that some of the unknowns may in fact be paired-end.
```
spades.py -t 10 -o EcMG-merged.v1 --hqmp1-12 EcMG1.allmp.fastq.gz --hqmp2-12 EcMG2.allmp.fastq.gz
```

**B: Ignoring pairing for uncertain pairs:** here we still use the unknown library, but feed it to SPAdes as a single-ended library, so pairing is ignored. The idea being we still leverage the coverage of these data, without the risk of PE contaminants perturbing our assembly.
```
spades.py -t 10 -o EcMG-merged.v2 --hqmp1-12 EcMG1.mp.fastq.gz --hqmp2-12 EcMG2.mp.fastq.gz --s1 EcMG1.unknown.fastq.gz --s2 EcMG2.unknown.fastq.gz
```

SPAdes configuration A performs better than configuration B on this data with 7/9 samples having higher contig NGA50. These libraries have very low rates of paired end contamination, so this result may vary. 

The higher coverage substantially improves the assemblies in all cases. Notably 3/9 of the samples have contig NGA50s greater than one megabase now (previously only listeria had this property) and all samples (except TB) have NGA50s greater than 500kb (again only listeria had this property in the lower coverage data). 

<table>
<tr> <th></th><th></th><th colspan="2">SPAdes A</th><th colspan="2">SPAdes B</th>
<tr> <th>Sample</th> <th>Coverage</th> <th>Scaffold NGA50</th> <th>Contig NGA50</th> <th>Scaffold NGA50</th> <th>Contig NGA50</th> </tr>
<tr><td>Bacillus cereus ATCC 10987</td> <td>42.66</td> <td>1660</td> <td>578</td> <td>1654</td> <td>354</td> </tr>
<tr><td>Escherichia coli K-12 DH10B</td> <td>70.05</td> <td>700</td> <td>459</td> <td>592</td> <td>374</td> </tr>
<tr><td>Escherichia coli K-12 MG1655</td> <td>58.86</td> <td>694</td> <td>530</td> <td>541</td> <td>197</td> </tr>
<tr><td>Listeria monocytogenes</td> <td>103.12</td> <td>1497</td> <td>1497</td> <td>1497</td> <td>1497</td> </tr>
<tr><td>Meiothermus ruber DSM 1279</td> <td>86.6</td> <td>1339</td> <td>1339</td> <td>1716</td> <td>1360</td> </tr>
<tr><td>Pedobacter heparinus DSM 2366</td> <td>53.23</td> <td>1264</td> <td>959</td> <td>1262</td> <td>902</td> </tr>
<tr><td>Klebsiella pneumoniae  MGH 78578</td> <td>52.63</td> <td>698</td> <td>393</td> <td>393</td> <td>235</td> </tr>
<tr><td>Rhodobacter sphaeroides 2.4.1</td> <td>70.39</td> <td>3183</td> <td>3183</td> <td>3180</td> <td>461</td> </tr>
<tr><td>Mycobacterium tuberculosis H37Ra</td> <td>71.71</td> <td>186</td> <td>161</td> <td>198</td> <td>185</td> </tr>
</table>

###References

SPAdes:

[Bankevich, Anton, et al. "SPAdes: a new genome assembly algorithm and its applications to single-cell sequencing." Journal of Computational Biology 19.5 (2012): 455-477.](http://online.liebertpub.com/doi/abs/10.1089/cmb.2012.0021)

SPAdes mate-pair assembly publication:

[Prjibelski, Andrey D., et al. "ExSPAnder: a universal repeat resolver for DNA fragment assembly." Bioinformatics 30.12 (2014): i293-i301.](http://bioinformatics.oxfordjournals.org/content/30/12/i293.full)

Velvet papers:

[Zerbino, Daniel R., and Ewan Birney. "Velvet: algorithms for de novo short read assembly using de Bruijn graphs." Genome research 18.5 (2008): 821-829.](http://genome.cshlp.org/content/18/5/821.full)

[Zerbino, Daniel R., et al. "Pebble and rock band: heuristic resolution of repeats and scaffolding in the velvet short-read de novo assembler." PloS one 4.12 (2009): e8407.](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0008407)

NxTrim:

[O’Connell, Jared, et al. "NxTrim: optimized trimming of Illumina mate pair reads." Bioinformatics 31.12 (2015): 2035-2037.](http://bioinformatics.oxfordjournals.org/content/31/12/2035.abstract)