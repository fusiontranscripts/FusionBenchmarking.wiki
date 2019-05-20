# Fusion Transcript Benchmarking Toolkit

The Fusion Transcript Benchmarking Toolkit provides a set of data and software resources for benchmarking the accuracy of fusion transcript prediction methods.  Both simulated and genuine cancer RNA-seq data are provided for evaluation.  In addition, the results from over 20 different fusion prediction methods are available for accuracy comparisons.

## Simulated Fusion Data Sets

Simulated chimeric transcripts were generated using custom scripts, developed and released as the Fusion Simulator Toolkit (https://FusionSimulatorToolkit.github.io).

### Simulated Fusion Targets

We generated 5 sets of 500 fusion transcripts each, available here <https://data.broadinstitute.org/Trinity/CTAT_FUSIONTRANS_BENCHMARKING/on_simulated_data/simulated_fusion_transcript_sequences/>. 

### Simulated Reads

Reads were simulated based on genuine RNA-seq data sets containing either 50 or 101 base length 30M total paired end data sets, as described below.

#### Simulated 50 base paired-end reads.

Five sets of paired-end RNA-seq data were simulated based on the following data sets from the [Illumina Human Body Map project](https://www.ebi.ac.uk/arrayexpress/experiments/E-MTAB-513/):

|sim data name | genuine data |
|:-------------|:-------------|
|sim_adipose   |ArrayExpress E-MTAB-513:ERR030880|
|sim_brain     |ArrayExpress E-MTAB-513:ERR030882|
|sim_colon     |ArrayExpress E-MTAB-513:ERR030884|
|sim_heart     |ArrayExpress E-MTAB-513:ERR030886|
|sim_testis    |ArrayExpress E-MTAB-513:ERR030873|


The simulated 50 base paired-end reads are available at:
<https://data.broadinstitute.org/Trinity/CTAT_FUSIONTRANS_BENCHMARKING/on_simulated_data/sim_50/reads/>

Fusion prediction output files from running various fusion predictors on these data are available at
<https://data.broadinstitute.org/Trinity/CTAT_FUSIONTRANS_BENCHMARKING/on_simulated_data/sim_50/samples/>

#### Simulated 101 base paired-end reads

Five sets of paired-end RNA-seq data were simulated based on the following data sets derived from [Cancer Cell Line Encyclopedia project](https://portals.broadinstitute.org/ccle)

|sim data name | genuine data |
|:-------------|:-------------|
|sim1_reads    |G27488.SNU-620.2|
|sim2_reads     |G28535.OVTOKO|
|sim3_reads     |G25214.MKN7|
|sim4_reads     |G30608.SW_780|
|sim5_reads     |G27376.COLO_792.1|

>each uses the same set of target fusion transcripts as used above with the simulated PE 50 data set.

The simulated 101 base paired-end reads are available at:
<https://data.broadinstitute.org/Trinity/CTAT_FUSIONTRANS_BENCHMARKING/on_simulated_data/sim_101/reads/>

Fusion prediction output files from running various fusion predictors on these data are available at
<https://data.broadinstitute.org/Trinity/CTAT_FUSIONTRANS_BENCHMARKING/on_simulated_data/sim_101/samples/>

## Cancer Cell Line RNA-seq Evaluation Data

[Sixty cancer cell lines](sixty-cancer-cell-lines) were targeted for benchmarking accuracy of fusion predictors.

From each cell line, 20M PE reads were extracted to define the target data sets.

The reads leveraged for evaluation are provided at:
<https://data.broadinstitute.org/Trinity/CTAT_FUSIONTRANS_BENCHMARKING/on_cancer_cell_lines/reads/>

For the publicly available cell line RNA-seq data derived from SRA, the actual fastq files targeted for fusion detection are provided. For those reads derived from the CCLE project, the read names for the subset of reads comprising the target data sets are provided.  The CCLE data use agreement doesn't allow us to provide the raw read sequences themselves.  After you obtain the raw data from CCLE, you can extract the corresponding reads to construct the target data sets used here.

Fusion prediction output files from running various fusion predictors on these data are available at:
<https://data.broadinstitute.org/Trinity/CTAT_FUSIONTRANS_BENCHMARKING/on_cancer_cell_lines/samples/>


## Benchmarking Methods and Utilities

The following series of operations were taken to collect the list of fusion predictions from the sets of raw result files, score the predictions as true positives (TP), false positives (FP) or false negatives (FN), compute accuracy measures according to minimum evidence thresholds (generate ROC curves), compute precision recall (PR) curves and compute the area under the PR curve (AUC).

#### 1. Organizing fusion prediction files

We identify the result files containing the fusion predictions for each method of interest like so:

    find ./samples -type f | ${FUSION_BENCHMARK}/util/make_file_listing_input_table.pl  > fusion_result_file_listing.dat

which generates a tab-delimited file listing the sample, program name, and path to the prediction output file.    For example:

```
sim_brain	PRADA	./samples/sim_brain/PRADA/prada_fusions/prada.fus.summary.txt
sim_colon	TrinityFusion-D	./samples/sim_colon/TRINITY_FUSION_D_hg19/TrinityFusion-D.fusion_predictions.tsv
sim_adipose	ChimPipe	./samples/sim_adipose/CHIMPIPE/chimericJunctions_chimpipe.txt
sim_heart	JAFFA-Assembly	./samples/sim_heart/JAFFA_ASSEMBLY/jaffa_results.csv
sim_brain	TopHat-Fusion	./samples/sim_brain/TOPHAT_FUSION/tophatfusion_out/result.txt
sim_colon	ChimeraScan	./samples/sim_colon/CHIMERASCAN/chimeras.bedpe
sim_adipose	JAFFA-Assembly	./samples/sim_adipose/JAFFA_ASSEMBLY/jaffa_results.csv
sim_brain	STARCHIP_csm10_pGm2_May012019	./samples/sim_brain/STARCHIP_csm10_pGm2_May012019/starchip.summary
sim_brain	InFusion	./samples/sim_brain/INFUSION_CF3/infusion_output/fusions.txt
sim_testis	TrinityFusion-D	./samples/sim_testis/TRINITY_FUSION_D_hg19/TrinityFusion-D.fusion_predictions.tsv
sim_heart	STAR_FUSION_v1.5	./samples/sim_heart/STAR_FUSION_v1.5_hg19_Apr042019/star-fusion.fusion_predictions.abridg
```

#### 2.  Collecting the fusion prediction results into a consistent format:

    ${FUSION_BENCHMARK}/benchmarking/collect_preds.pl fusion_result_file_listing.dat > preds.collected

with formatting like so:

```
sample  prog    fusion  J       S
sim_colon	JAFFA-Assembly	DOCK9--PKN2	42	167
sim_adipose	PIZZLY	PRAMEF15--NAPG	48	749
sim_colon	STARSEQR	RMDN3--KRT79	17	66
sim_testis	PRADA	FRG1--SLIRP	617	737
sim_colon	deFuse	MORC1--CYP11B1	786	13
sim_testis	nFuse	AGPS--PPP5C	2	5
sim_colon	PIZZLY	THOC1--CCDC120	1	5
sim_brain	ChimPipe	IL25--USP31	216	626
sim_colon	MapSplice	CCDC90B--SCAF11	213	814
sim_heart	MapSplice	C1orf170--NUAK2	1037	1896
sim_adipose	PRADA	ANO5--BMP6	32	61
sim_brain	PIZZLY	CT47A12--TLDC2	41	198
sim_brain	ChimeraScan	PDXP--CCNH	95	296
sim_adipose	deFuse	PPT1--PHF5A	6542	59
```

Here, J = number of junction (split) reads, and S = number of spanning fragments.


#### 3.  Mapping gene partners to Gencode v19 genes.

Many of the fusion prediction tools come with their own bundle of genome and annotation resources, which may contain gene symbols or coordinates that do not match up directly to the genome resources being used by the benchmarking analysis suite (Hg19 and Gencode v19).  In addition, it is sometimes the case that certain genes may overlap each other on the same genomic coordinates, and different programs may report different fusion partners based on similar if not identical fusion events.  To allow for more amenable comparisons among tools, we map gene fusion partners based on recognizable gene identifiers or based on Hg19 coordinate mappings to all overlapping genes in the Gencode v19 annotation set.  Any such overlapping gene is then allowed as an acceptable proxy for the 'true' fusion partner and scored as a TP.

Gene coordinates were extracted from the genome resource bundles provided with the different fusion predictors and provided along with the reference Gencode v19 coordinates as shown below. For those genome bundles leveraging Hg38, coordinates were transformed to the Hg19 coordinate system using the UCSC LiftOver <https://genome-store.ucsc.edu/> utility.

In addition, Ensembl (ENSG-style) gene identifiers were converted to the more recognizable gene symbols (as shown below).

Fusion prediction gene mappings were performed like so:

    ${FUSION_SIMULATOR}/benchmarking/map_gene_symbols_to_gencode.pl \
       preds.collected \
       ${FUSION_BENCHMARK}/resources/genes.coords.gz \
       ${FUSION_BENCHMARK}/resources/genes.aliases \
       > preds.collected.gencode_mapped

