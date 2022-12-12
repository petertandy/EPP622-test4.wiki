# EPP622 Test 4
## Option 2
### Peter Tandy

***

## Comparison of RNA-seq data analyzed with STAR (gene-level) and Salmon (transcript-level) quantification.
The aim of this project is to compare the results of RNA-seq data processed using both [STAR](https://github.com/alexdobin/STAR) ([Dobin et al. 2012](https://pubmed.ncbi.nlm.nih.gov/23104886/) and [Salmon](https://combine-lab.github.io/salmon/) ([Patro et al. 2017](https://www.nature.com/articles/nmeth.4197)) using two R packages, [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) ([Love et al. 2014](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-014-0550-8)) and [edgeR](https://bioconductor.org/packages/release/bioc/html/edgeR.html) ([Robinson et al. 2010](https://doi.org/10.1093/bioinformatics/btp616)).

The experimental design behind this data is as follows:
* 2 Apricot Cultivars (Badami & Bergeron)
* 2 Time Points (400 cold hours & 800 cold hours)
* 3 Biological Replicates (referred to as "clones")

Please follow the links to individual scripts to see inline comments about the ins-and-outs of their operation. To follow along with this experiment and to generate the results yourself, clone this repository and follow the prompts ("_If you are following along..._") as they appear.

## Section 1
### DESeq2 applied to STAR data
From the [Bioconductor entry](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) for the library, DESeq2 "[e]stimates variance-mean dependence in count data from high-throughput sequencing assays and test for differential expression based on a model using the negative binomial distribution." We will run these tests in order to extract meaningful relationships between the gene counts and our experiment's variables.

_If you are following along_, first navigate to the 1_DESeq2_star/ folder and execute [0_star_count_reformat.sh](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/1_DESeq2_star/0_star_count_reformat.sh). This script reformats the output of the original STAR data to prepare it for analysis by DESeq2.

_If you are following along_, execute the R script [1_DESeq2_star.r](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/1_DESeq2_star/1_DESeq2_star.r). If you are using RStudio, make sure to set the working directory to the directory containing the script. The script will perform the first stage of analysis on the STAR data and produce files the downstream analysis needs. The results are already in this repository, so it is not strictly necessary to run this step to run the downstream steps.To see the results of your script, examine the file [DESeq2_star_summary.csv](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/1_DESeq2_star/DESeq2_star_summary.csv) now having been overwritten with your local results.

In this context, upregulation for the "Cold Hours" category is a gene upregulated in the 800 cold hours compared to the 400 cold hours samples. Upregulation in the "Cultivar" category is a gene upregulated in the Bergeron cultivar samples compared to the Badami cultivar samples.

<u>DESeq2 applied to STAR data</u>

Values are counts of genes in a given category.
| | Upregulated | Downregulated |
|:---:|:---:|:---:|
|**Cold Hours** (800 vs 400)|4224|3348|
|**Cultivar** (Bergeron vs Badami)|3601|2770|

## Section 2
### DESeq2 applied to Salmon data
In this section, we will apply the same kind of tests to the data derived from Salmon's transcript-level quantification estimates.

_If you are following along_, navigate to the 2_DESeq2_salmon/ folder and execute [0_collect_quant_data.sh](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/2_DESeq2_salmon/0_collect_quant_data.sh). Part of this script decompresses the GZipped GFF3 file in 0_raw_data/. To follow along with the rest of this section, make sure to run this script.

_If you are following along_, next execute the R script [1_DESeq2_salmon.r](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/2_DESeq2_salmon/1_DESeq2_salmon.r). If you are using RStudio, make sure to set the current working directory to the same directory as the file. To see the results of your script, examine the file [DESeq2_salmon_summary.csv](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/2_DESeq2_salmon/DESeq2_salmon_summary.csv) now having been overwritten with your local results.

<u>DESeq2 applied to Salmon data</u>

Values are counts of genes in a given category.
||Upregulated|Downregulated|
|:---:|:---:|:---:|
|**Cold Hours** (800 vs 400)|3986|3076|
|**Cultivar** (Bergeron vs Badami)|3318|2546|

## Section 3
### edgeR applied to STAR data

According to the [Bioconductor page](https://bioconductor.org/packages/release/bioc/html/edgeR.html) for the package, edgeR "[i]mplements a range of statistical methodology based on the negative binomial distributions, including empirical Bayes estimation, exact tests, generalized linear models and quasi-likelihood tests." We will make use of this package to perform quasi-likelihood tests to extract the same kind of information as the previous sections.

_If you are following along_, navigate to 3_edgeR_star/ and execute the bash script [0_star_count_reformat.sh](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/3_edgeR_star/0_star_count_reformat.sh). This script reformats the original STAR data for use by edgeR.

_If you are following along_, next execute the R script [1_edgeR_star.r](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/3_edgeR_star/1_edgeR_star.r) in the same directory. If you are using RStudio, make sure to set the working directory to the location of the source file.To see the results of your script, examine the file [edgeR_star_summary.csv](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/3_edgeR_star/edgeR_star_summary.csv) now having been overwritten with your local results.

<u>edgeR applied to STAR data</u>

Values are counts of genes in a given category.
||Upregulated|Downregulated|
|:---:|:---:|:---:|
|**Cold Hours** (800 vs 400)|3438|2616|
|**Cultivar** (Bergeron vs Badami)|2647|2117|

## Section 4
### Shared genes in similar datasets
In this section, we will compare DESeq2 STAR to DESeq2 Salmon, and DESeq2 STAR to edgeR STAR. The former sections produced data on which genes appeared to be up- or downregulated for our variables. In this section, those lists of genes are compared to each other to determine how much the different approaches agree as to which genes are up- or downregulated.

_If you are following along_, navigate to 4_shared_genes/ and execute the bash script [0_gather_gene_data.sh](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/4_shared_genes/0_gather_gene_data.sh). This script actually only copies the relevant results from previous sections.

_If you are following along_, now execute the R script [1_compare_results.r](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/4_shared_genes/1_compare_results.r). This script imports the results of the former tests and compares the genes identified to determine which genes are shared in the different analyses. For the results of your local analysis, view the contents of [shared_DESeq2_summary.csv](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/4_shared_genes/shared_DESeq2_summary.csv) and [shared_star_summary.csv](https://github.com/petertandy/EPP622-test4/blob/63d64ae49fa1da6f1a8e8650b433431f07737480/4_shared_genes/shared_star_summary.csv).

<u>Genes shared in DESeq2 analysis of STAR and Salmon data</u>

Values are counts of the number of shared genes in the category
||Upregulated|Downregulated|
|:---:|:---:|:---:|
|**Cold Hours** (800 vs 400)|3675|2854|
|**Cultivar** (Bergeron vs Badami)|2868|2241|

Here we can see that the two analyses have high similarity in their results:
* Cold Hours Upregulated: **3675/3986 (92.1%)** of genes from Salmon were found in the **4224** genes from STAR.
* Cold Hours Downregulated: **2854/3076 (92.7%)** of genes from Salmon were found in the **3348** genes from STAR.
* Cultivar Upregulated: **2868/3318 (86.4%)** of genes from Salmon were found in the **3601** genes from STAR.
* Cultivar Downregulated: **2241/2546 (88.0%)** of genes from Salmon were found in the **2770** genes from STAR.

Both approaches produced a similar count of genes, though analysis from STAR data reported higher (5.9-8.7%) numbers of genes for every category. It appears that the two approaches produce quite similar results.

<u>Genes shared in STAR data analyzed with DESeq2 and edgeR</u>

Values are counts of the number of genes in the category
||Upregulated|Downregulated|
|:---:|:---:|:---:|
|**Cold Hours** (800 vs 400)|3249|2605|
|**Cultivar** (Bergeron vs Badami)|2469|2095|

Here we see that the two analyses have a high degree of similarity in their results:
* Cold Hours Upregulated: **3249/3438 (94.5%)** of genes from edgeR were found in the **4224** genes from DESeq2.
* Cold Hours Downregulated: **2605/2616 (99.5%)** of genes from edgeR were found in the **3348** genes from DESeq2.
* Cultivar Upregulated: **2469/2647 (93.2%)** of genes from edgeR were found in the **3601** genes from DESeq2.
* Cultivar Downregulated: **2095/2117 (98.9%)** of genes from edgeR were found in the **2770** genes from DESeq2.

DESeq2 produced a much larger list of genes (22.8-30.8%) in each category. Depending on the goal of a project, this difference in volume may encourage a team to choose one approach over the other.
