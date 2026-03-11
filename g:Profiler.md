## What is it?
g:Profiler performs a gene-set enrichment analysis using a hypergeometric test (Fisher’s exact test).

* Input: list of genes 
* Set significance threshold to Benjamini-Hochberg FDR
* Set threshold to 0.05
* In data sources unselect all, then select GO biological process, no electronic GO annotations, Reactome and WikiPathways
* Run query
* For ambiguous genes, select EnsemblID with more annotations

## Results: 
* Look at overview and detailed results tabs
* Adjust term size to include gene sets of size 3-250 (too small and paths aren't well characterized, too large, and the gene set is too broad to have meaningful overlap) 

## Exercises: 
1. What is the top term returned in each data source?
* GO:BP: mesenchyme development
* Reactome: PI3K/AKT Signaling in Cancer
* WikiPathways: Head and neck squamous cell carcinoma
2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)
* GO:BP: 242
* Reactome: 91
* WikiPathways: 74
3. How many genes from our query are found in the above genesets?
* GO: 20
* Reac: 13
* WP: 24
4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
* Above results are with 3-250 threshold; yes, the results change considerably for GO and Reactome especially (top WikiPathways term stayed the same) 
5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
* Epithelial - appears multiple times in GO terms 

## Important
_Write down the verion of g:Profiler being used as it is constantly updated_ (previous versions are archived)
* Found at the bottom of the overview tab or under the _Query Info_ tab
* Can save GMT file under "data sources" 