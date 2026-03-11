##   Goal
Perform perform thresholded and non-thresholded pathway analysis from the ranked data from Assignment 1. 

##  Thresholded over-representation analysis
Thresholded over-representation analysis looks at a thresholded list of genes with a p-value less than a given threshold (p<0.05).
###  Which method did you choose and why?
I chose to use g:Profiler as I am the most familiar with it and it uses several comprehensive pathway databases ([Gene Ontology](http://geneontology.org/), [Reactome](https://reactome.org/), [WikiPathways](https://www.wikipathways.org/)).
It performs a gene-set enrichment analysis using a hypergeometric test (Fisher’s exact test), and tests whether a given gene list is statistically over-represented in known biological pathways/gene sets (from the databases). 

Input is a list of genes. Example code to filter and create the list:    
```
# Up-regulated gene list
up_reg_genes <- results %>%
  filter(adj.P.Val < 0.05 & logFC > 0) %>%
  pull(`HGNC symbol`)

write.table(up_reg_genes, file = "A2_data/up_reg_genes.txt", row.names = FALSE, col.names = FALSE, quote = FALSE)
```

* The web version of g:Profiler does not include minimum intersection, but I find it is much simpler to use. 
* Followed bioinformatics.ca tutorial 
* When term/gene set size is not restricted the terms with the smallest p value (most significance) tend to be very broad (most/a lot of genes will overlap) 
* Over/under expressed gene lists on their own result in more hits as the positive and negative signals involved in the same pathways do not cancel out. 
* It is important to record the version number of g:Profiler 
* Did not use electronic GO annotations as they can be less accurate (not checked by humans) 
* Noticed that different minimum set sizes were suggested for the different gene lists...
* Terms can be hard to interpret (link to disease (if any) is not always clear; ex. cellular respiration... is related to everything) 

## Non-thresholded over-representation analysis
Takes a ranked gene list and looks at genes that are ranked surprisingly high or low.    
Required files: 
1. rank file (.rnk)
2. pathway definition file (.gmt).
The rank file is generated with the following formula: `(-log10(pvalue) * sign(logFC))` where sign represents whether fold change is positive (gene is more highly expressed in diseased tissue) or negative (gene is more highly expressed in normal tissue).         
The .gmt file is downloaded from the Bader Lab website using a regex to retrieve it. 

Downloaded the GSEA app for Mac. 
* Followed bioinformatics.ca tutorial 
* GSEA is one of the most popular gene enrichment analysis methods; uses modified Kolmogorov-Smirnov statistic
* Had some difficulties retrieving the gmt file due to the regex 
* Had to de-duplicate pathways that appeared twice (case issue (upper and lowercase of the same terms were included))

Processing thankfully only took a few minutes.     
Had an issue with not being able to retrieve previous results. Ended up finding them in browser history (file:///Users/katherineleung/Desktop/Bioinformatics/BCB420/Katie_Leung/Assignment%202/GSEA_Output/Diseased_vs_Norman_IPF.GseaPreranked.1773109289912/index.html)

## Visualization with EnrichmentMap
Necessary files: 
* Enrichments Pos: gsea_report_for_na_pos_**********.tsv
* Enrichments Neg: gsea_report_for_na_neg_**********.tsv
* The GMT file from the GSEA input
* Rank file from GSEA
* Expression (file containing the RNAseq data for all samples and all genes) is the norm_cpm matrix created in assignment 1 (optional)

It was difficult to tell how much I should be strict/lenient with thresholds. The final values I went with (q-value of 0, edges < 0.5) were based on visual noise.      
Two nodes were not included in clusters; ciliopathies and EMT - both important/relevant to IPF, so I kept them. 

## Miscellaneous
* Only put `{r, message=FALSE}` to prevent any messages being shown after knitting (including echo (or warning?) = FALSE) gets rid of option to hide/show code)
* Had to go into settings to allow AutoAnnnotate to be downloaded
* Also had to install app from file rather than use the App Store