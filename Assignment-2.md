##   Goal
Perform perform thresholded and non-thresholded pathway analysis from the ranked data from Assignment 1. 

##  Thresholded over-representation analysis
Thresholded over-representation analysis looks at a thresholded list of genes with a p-value less than a given threshold (p<0.05).
###  Which method did you choose and why?
I chose to use g:Profiler as I am the most familiar with it and it uses several comprehensive pathway databases ([Gene Ontology](http://geneontology.org/), [Reactome](https://reactome.org/), [WikiPathways](https://www.wikipathways.org/)).
It performs a gene-set enrichment analysis using a hypergeometric test (Fisher’s exact test), and tests whether a given gene list is statistically over-represented in known biological pathways/gene sets (from the databases). 

* The web version of g:Profiler does not include minimum intersection, but I find it is much simpler to use. 
* When term/gene set size is not restricted the terms with the smallest p value (most significance) tend to be very broad (most/a lot of genes will overlap) 

## Non-thresholded over-representation analysis
Takes a ranked gene list and looks at genes that are ranked surprisingly high or low.