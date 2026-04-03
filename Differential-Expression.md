Estimated time: 30 mins    
Actual time: 30 mins

# Differential expression methods covered: 
* Limma (Linear Models of MicroArray)      
Can account for multiple samples from the same person -> best for assignment 2
* EdgeR
* Deseq2
All can be used with RNA seq data. 

Steps: 
* Data must first be filtered (see [Normalization](https://github.com/bcb420-2026/Katie_Leung/wiki/Normalization)). 
* Use edgeR to filter using: `edgeR::filterByExpr(dge, design)`
* MDS plot to get an overview of how data clusters
* voom mean variance plot interpretation: 
A good plot will have a downward trend toward the right (lower abundance genes should have higher variance)    
The curve should flatten as it gets to higher expression levels 
We do NOT want to see a "hook" shape at the start that would indicate lowly-expressed genes haven't been filtered 
* Interpreting Biological coefficient of variance plot:     
The blue line should trend downward as the abundance (x-axis) increases
Should see more variability on the left side of the plot
* edgeR volano plot should have area between and below thresholds grey -> everything coloured is significant 
* Heatmap shows how different genes are expressed differently between samples -> hope to see clear separation between conditions

DESeq vs edgeR DE analysis: 
* DESeq2 preferred for its conservative approach, built-in outlier detection
* edgeR is more flexible and faster, better for smaller samples/complex designs
