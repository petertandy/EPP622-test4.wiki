# EPP622 Test 4
## Fall 2022
### Peter Tandy

***

## Option 2
### Comparison of RNA-seq data analyzed with STAR (gene-level) and Salmon (transcript-level) quantification.
The aim of this project is to compare the results of RNA-seq data processed using both [STAR](https://github.com/alexdobin/STAR) ([Dobin et al. 2012](https://pubmed.ncbi.nlm.nih.gov/23104886/) and [Salmon](https://combine-lab.github.io/salmon/) ([Patro et al. 2017](https://www.nature.com/articles/nmeth.4197)) using two R packages, [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) ([Love et al. 2014](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-014-0550-8)) and [edgeR](https://bioconductor.org/packages/release/bioc/html/edgeR.html) ([Robinson et al. 2010](https://doi.org/10.1093/bioinformatics/btp616)).

The experimental design behind this data is as follows:
* 2 Apricot Cultivars (Badami & Bergeron)
* 2 Time Points (400 cold hours & 800 cold hours)
* 3 Biological Replicates (referred to as "clones")
