# Fusion Transcript Benchmarking Toolkit

The Fusion Transcript Benchmarking Toolkit provides a set of data and software resources for benchmarking the accuracy of fusion transcript prediction methods.  Both simulated and genuine cancer RNA-seq data are provided for evaluation.  In addition, the results from over 20 different fusion prediction methods are available for accuracy comparisons.

## Simulated Fusion Data Sets

Simulated chimeric transcripts were generated using custom scripts, developed and released as the Fusion Simulator Toolkit (https://FusionSimulatorToolkit.github.io).

### Simulated Fusion Targets

We generated 5 sets of 500 fusion transcripts each, available here <https://data.broadinstitute.org/Trinity/CTAT_FUSIONTRANS_BENCHMARKING/on_simulated_data/simulated_fusion_transcript_sequences/>. 

### Simulated Reads

Reads were simulated based on genuine RNA-seq data sets containing either 50 or 101 base length paired end data sets, as described below.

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

