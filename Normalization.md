Time estimated: 1hr   
Time taken: 1hr

# What is normalization, and why do we do it?
* Make samples comparable by removing variation from technical variation (from batch effects, length, GC and gene length bias) 

Before choosing a normalization method, we inspect the data distribution using a boxplot and a density plot. 

## Methods of normalizing: 
* Divide by total counts to account for sequencing depth (CPM, TPM, FPKM/RPKM all normalize based on library size)     
Trimmed Mean of M-values (TMM; edgeR): sample based, based off of the idea that most genes aren't differentially expressed    
Relative Log Expression (RLE; DESeq2): adjusts median to be similar in all samples
* Quantile normalization - useful for microarrays
* Common methods for RNA seq data: TMM (edgeR) and RLE / size factors (DESeq2)
* Using a design matrix: accounts for confounding variables when normalizing (ex. two different groups we are comparing) 

After look at 2D distribution of data with MDS plot.

### Conclusion
Key takeaways: 
* Visualize distributions before and after normalization
Use TMM for RNA-seq normalization (assignment 1)  
Using a design matrix is important for separating conditions