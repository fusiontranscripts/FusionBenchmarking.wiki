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

    ${FUSION_BENCHMARK}/benchmarking/map_gene_symbols_to_gencode.pl \
       preds.collected \
       ${FUSION_BENCHMARK}/resources/genes.coords.gz \
       ${FUSION_BENCHMARK}/resources/genes.aliases \
       > preds.collected.gencode_mapped

This adds the lists of Gencode genes that map to each of the predicted fusion partners A--B, provided as separate columns, one for gene A and another for gene B:

```
sample  prog    fusion  J       S       mapped_gencode_A_gene_list      mapped_gencode_B_gene_list
sim_adipose     TopHat-Fusion   FRMPD3--SP8     3       9       FRMPD3,FRMPD3-AS1       SP8
sim_testis      STARCHIP_csm10_pGm2_May012019   CYB5R2--FMR1    19      40      CYB5R2  FMR1,FMR1-IT1
sim_brain       TrinityFusion-D PPP1R3A--ASB15  127     362     PPP1R3A ASB15,RP11-390E23.3
sim_heart       PRADA   NCDN--ATP12A    18      20      KIAA0319L,NCDN  ATP12A,RNY1P7,RPL26P34
sim_colon       STARSEQR        DHX30--ENPP4    1       3       DHX30,MIR1226   ENPP4
sim_heart       nFuse   KIR3DL2--FARS2  5941    9       KIR3DL1,KIR3DL2 FARS2,HNRNPA1P37,RP1-232P20.1,RP1-256G22.2,RP3-520B18.1
sim_heart       TrinityFusion-D MTIF2--TBX21    3       5       MTIF2   TBX21
sim_adipose     STARSEQR        XRCC1--MORC2    1034    5233    L34079.2,L34079.3,L34079.4,PINLYP,XRCC1 MORC2,MORC2-AS1
sim_adipose     InFusion        GALT,RP11-195F19.29--GAGE12E    3       4       GALT,IL11RA     GAGE12E,GAGE12H
sim_heart       MapSplice       PADI1--PKN2     1579    2852    PADI1   PKN2,RNU6-125P,RP11-76N22.2,TCEB1P19
sim_heart       STARSEQR        FAM71B--ZNF382  21      54      FAM71B,ITK      CTD-3234P18.2,ZNF382,ZNF529
```

Below, we refer to the set of Gencode genes mapped to any gene X as gencode_mapped(X).

#### 4.  Adding annotation to fusion partners:

Our [FusionAnnotator module](https://github.com/FusionAnnotator/FusionAnnotator/wiki) (which comes with a complete STAR-Fusion installation) was used to add basic meta data to the fusion predictions, primarily to identify genes of mitochondrial origin and to flag those predictions involving sequence-similar sequences and genes on the same chromosome and within 100kb are flagged as 'neighbors'.

    ${FUSION_ANNOTATOR}/FusionAnnotator --annotate preds.collected.gencode_mapped  -C 2 > preds.collected.gencode_mapped.wAnnot

>annotations are added as a column to the tab-delimited file.

#### 5.  Consistent filtering of all fusion predictions

All predictions regardless of prediction method were filtered consistently to remove any fusion pairs identified as sequence-similar, neighbors, involving genes of mitochondrial origin, or involving HLA genes (which often contain discordantly mapped reads due to the naturally high sequence diversity in those genomic regions).

    ${FUSION_BENCHMARK}/benchmarking/filter_collected_preds.pl preds.collected.gencode_mapped.wAnnot > preds.collected.gencode_mapped.wAnnot.filt

#### 6.  Scoring of fusion predictions

The fusion predictions for each method and sample were scored accordingly:

*  TP:  fusion prediction A--B was scored as TP if fusion A--B is a member of the truth set, or gene A' is a member of gencode_mapped(A) and gene B' is included among gencode_mapped(B) and fusion prediction A'--B' is a member of the truth set.

*  FP: prediction is not recognized as a member of the truth set according to the above definition.

*  FN: a 'truth set' fusion prediction that was not identified as a TP.

We refer to the above mode of scoring as 'strict'.  In addition, we have alternative lenient scoring methods

*  Allow paralogs:  Gene prediction A--B is additionally considered a TP if the truth set includes A'--B' where A' is identified as a putative paralog of A, and likewise for B and B'.


>The lists of paralogous gene clusters were computed using Markov clustering (<http://micans.org/mcl/>) as described (${FUSION_BENCHMARK}/resources/notes), and with data provided as: (${FUSION_BENCHMARK}/resources/paralog_clusters.dat}).


##### Truth sets:

In the case of the simulated data set, the 'truth set' fusions are well defined, as they are constructed de novo and used as the substrates used for simulating corresponding RNA-Seq data.

For scoring the cancer cell line fusion data set, there is no absolute truth set. Instead, we operationally define the truth set as those fusions that are predicted as such by at least N methods.   For those fusions that are predicted by at least 1 method but less than (N-1) methods, it isn't clear whether they should be treated as FP; we include the option to simply ignore those fusions and not score them as TP or FP.


The fusion prediction scoring routine is implemented in the benchmarking suite as follows:

    ${FUSION_BENCHMARK}/benchmarking/fusion_preds_to_TP_FP_FN.pl

with usage:
 
    #################################################################################################
    #
    # Required:
    #
    #  --truth_fusions <string>   file containing a list of the true fusions.
    #
    #  --fusion_preds <string>    fusion predictions ranked accordingly.
    #
    #
    # Optional:
    #
    #  --unsure_fusions <string>   fusions where we're not sure if it's a TP or FP
    #
    #  --allow_reverse_fusion     if true fusion is A--B, allow for it to be reported as B--A
    #
    #  --allow_paralogs <string>  file containing tab-delimited list of paralog clusters
    #                             so if TP_A--TP_B  is a true fusion,
    #                               paraA1--paraB2  would be considered an ok proxy and scored as a TP.
    #
    ##################################################################################################



An example execution of the scoring script would be:

    ${FUSION_BENCHMARK}/benchmarking/fusion_preds_to_TP_FP_FN.pl \
        --truth_fusions sim_50.truth_set.dat \
        --fusion_preds preds.collected.gencode_mapped.wAnnot.filt \
        --allow_reverse_fusion \
        --allow_paralogs ${FUSION_BENCHMARK}/resources/paralog_clusters.dat \
        > preds.collected.gencode_mapped.wAnnot.filt.scored

The .scored output file is formatted like so:

```
TP      sim_adipose     deFuse  LOXHD1--MSH6    1904    3341    LOXHD1  AC006509.4,AC006509.7,FBXO11,MSH6,RNU6-688P,RPL36AP15   first encounter of TP deFuse,sim_adipose|LOXHD1--MSH6   sim_adipose|LOXHD1--MSH6
TP      sim_adipose     SOAP-fuse       DTHD1--ZC3H12A  53      92      DTHD1,RP11-431M7.2      ZC3H12A first encounter of TP SOAP-fuse,sim_adipose|DTHD1--ZC3H12A      sim_adipose|DTHD1--ZC3H12A
TP      sim_adipose     PRADA   SAMD1--POLR1A   24      45      SAMD1   POLR1A  first encounter of TP PRADA,sim_adipose|SAMD1--POLR1A   sim_adipose|SAMD1--POLR1A
TP      sim_adipose     ChimeraScan     ZSCAN5D--FRMPD1 45      202     ZSCAN5A,ZSCAN5D FRMPD1,RN7SKP171,RP11-613M10.9  first encounter of TP ChimeraScan,sim_adipose|ZSCAN5D--FRMPD1   sim_adipose|ZSCAN5D--FRMPD1
FP      sim_adipose     nFuse   RAB1B--PPP1R12A 125     11      RAB1B,RP11-867G23.3,RP11-867G23.4       AC073569.1,PPP1R12A,RNA5SP363,RP11-530C5.1,RP11-530C5.2,RP11-84G21.1    first encounter of FP fusion nFuse,sim_adipose|RAB1B--PPP1R12A  .
NA-TP   sim_adipose     PIZZLY  GALT--GAGE12G   19      58      GALT,IL11RA     GAGE12B,GAGE12C,GAGE12D,GAGE12E,GAGE12F,GAGE12G,GAGE12I,GAGE12J,GAGE13,GAGE2B,GAGE2C,GAGE2D,GAGE2E      already scored PIZZLY,sim_adipose|GALT--GAGE12H as TP (para of sim_adipose|GALT--GAGE12G)       .
TP      sim_adipose     MapSplice       STYX--C1ORF162  198     942     STYX    C1ORF162        first encounter of TP MapSplice,sim_adipose|STYX--C1ORF162      sim_adipose|STYX--C1ORF162
FN      sim_adipose     deFuse  SYCN--AL354898.1        0       0       .       .       prediction_lacking      .
FN      sim_adipose     TrinityFusion-D ARL5C--PXDNL    0       0       .       .       prediction_lacking      .
TP      sim_adipose     ARRIBA_hc       DKK1--C1ORF220  601     300     DKK1    C1ORF220,C1ORF220,TEX35 first encounter of TP ARRIBA_hc,sim_adipose|DKK1--C1ORF220      sim_adipose|DKK1--C1ORF220
```

If the same fusion prediction shows up multiple times (actually or 'effectively' - given allow-reverse or paralog equivalence options), it will only be scored as TP or FP once.   The other instances will show up as NA-TP or NA-FP and not contribute towards the accuracy assessment.

You'll also see two additional columns: 'explanation' and 'selected_fusion'. Explanation provides a short description of why the classification was assigned as observed, and 'selected_fusion' identifies the 'truth set' fusion that is being assigned here, which is particularly useful when the predicted fusion is being treated as a proxy for the truth set fusion.


#### 7.  ROC curves are computed based on TP, FP, FN, and minimum evidence thresholds.

ROC curves are computed like so:

    ${FUSION_BENCHMARK}/benchmarking/all_TP_FP_FN_to_ROC.pl \
       preds.collected.gencode_mapped.wAnnot.filt.scored \
       > preds.collected.gencode_mapped.wAnnot.filt.scored.ROC

and are formatted as follows:

    prog    min_sum_frags   TP      FP      FN      TPR     PPV     F1
    STAR-Fusion     2       1976    2       524     0.79    1       0.883
    STAR-Fusion     3       1939    2       561     0.78    1       0.876
    STAR-Fusion     4       1897    2       603     0.76    1       0.864 
    STAR-Fusion     5       1870    2       630     0.75    1       0.857
    STAR-Fusion     6       1841    2       659     0.74    1       0.851
    STAR-Fusion     7       1813    2       687     0.73    1       0.844
    STAR-Fusion     8       1784    2       716     0.71    1       0.830
    STAR-Fusion     9       1756    2       744     0.70    1       0.824
    STAR-Fusion     10      1726    2       774     0.69    1       0.817
    STAR-Fusion     11      1708    2       792     0.68    1       0.810
    STAR-Fusion     12      1690    2       810     0.68    1       0.810
    STAR-Fusion     13      1672    2       828     0.67    1       0.802
    STAR-Fusion     14      1656    2       844     0.66    1       0.795
    STAR-Fusion     15      1642    2       858     0.66    1       0.795
    STAR-Fusion     16      1625    2       875     0.65    1       0.788
    STAR-Fusion     17      1614    2       886     0.65    1       0.788
    STAR-Fusion     18      1595    1       905     0.64    1       0.780
    STAR-Fusion     19      1576    1       924     0.63    1       0.773
    STAR-Fusion     20      1558    1       942     0.62    1       0.765
    STAR-Fusion     21      1539    1       961     0.62    1       0.765
    STAR-Fusion     22      1523    1       977     0.61    1       0.758
    ...




##### 8.  Precision-Recall (PR) curves and PR-AUC

Precision-Recall (PR) curves and PR-AUC are computed from the ROC file like so:

     ${FUSION_BENCHMARK}/calc_PR.py \
         --in_ROC preds.collected.gencode_mapped.wAnnot.filt.scored.ROC \
         --out_PR preds.collected.gencode_mapped.wAnnot.filt.scored.PR \
            | sort -k2,2gr | tee preds.collected.gencode_mapped.wAnnot.filt.scored.PR.AUC

