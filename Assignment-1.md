# Finding a dataset

I chose the dataset [GSE213001](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE213001). 
Title: Bulk tissue RNA sequencing from human donors with and without lung fibrosis.

The following criteria, suggested in lecture, was used to select my dataset: 
* Recent (ideally last 3 years) - 2022
* Sufficient samples of control and diseased individuals - 20 disease and 14 control
* RNA seq data - Yes
* Human reads - Yes
* Contains at least 2 classes/conditions to enable differential expression calculation - Yes: diseased vs healthy
* Mapped to unique human gene identifiers - Yes   

I read the paper and appreciated its brevity and straightforwardness. The topic interests me, though I hadn't heard of Idiopathic pulmonary fibrosis (IPF) before.

### Sql query: 
```
sql <- paste(
  "SELECT DISTINCT gse.title, gse.gse, gpl.title, gse.submission_date, gse.supplementary_file",
  "FROM gse JOIN gse_gpl ON gse_gpl.gse = gse.gse",
  "JOIN gpl ON gse_gpl.gpl = gpl.gpl",
  "WHERE gse.submission_date > '2022-01-01' AND",
  "gse.title LIKE '%lung%' AND",
  "gpl.organism LIKE '%Homo sapiens%' AND",
  "gpl.technology LIKE '%high-throughput sequencing%'",
  "ORDER BY gse.submission_date DESC"
)
```

I notably played around with the line: `gse.title LIKE '%tissue%'` to look at different tissues (I didn't have a specific disease in mind). <br>
Another dataset I considered was [GSE204663](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE204663), but it was unclear if there was a control group.

# Reading in the data
Used 
Had an issue with the format of the output (all sample IDs and expression values were concatenated: "X.ALF001.ALF004C.ALF004D.ALF007A...", dim = 15065 0), so had to change separator: 
```{r}
# Read with different separator
expr_data <- read.delim(files[1], sep = ",", header = TRUE)
```
Was reading it in incorrectly:   
`expr_data <- read.csv(files[2], header = TRUE, row.names = 1)`
# Assessing the data
The supplementary data includes the expression metrics.
Can't make a box plot because of NAs: 
```
na_count <- sum(is.na(expr_matrix))
cat("Number of NAs:", na_count, "\n")
Number of NAs: 15065 
```
Turns out I read in the file incorrectly, changed it to as.numeric (see above).

* files[2] contains raw counts (what we want), while files[1] contains raw counts (RPKM) 
* The expression set (eset) has to be loaded separately and contains information about the conditions (e.g. diseased vs healthy donors)
* Decided to make a graph of library size, not sure what other metrics to include other than number of genes/samples

# Mapping Ensembl IDs to HGNC symbols 
Why map? Better for readability and downstream research/tools. 

* Found that 39 samples had HGNC symbols that were empty strings with `sum(id_conversion$hgnc_symbol == "")`
* Found that 14 genes were missing gene symbols (HGNC = NA) 
* Replaced both cases with the Ensembl ID, kept all as they could still be biologically relevant 
* Set HUGO gene names as row names 

Checked for duplicates after resolving^ issue: None found
```
# Check for duplicates (before it was showing 38 for the 39 empty string "" HGNC symbols)
dup_symbols <- duplicated(expr_annot$hgnc_symbol)
cat("Duplicate gene symbols:", sum(dup_symbols))
```

# Normalization
Made a boxplot and a density plot to visualize data distribution before normalizing. 
* used edgeR to calculate CPM
`pivot_longer(-gene, names_to = "sample", values_to = "value")` changes the data format so that each sample is its own row (instead of the outer column/row being legend and values being in the middle, it goes gene : sample : value in one row) 

`design <- model.matrix(~ 0 + group)`
* ~ means "modelled by"
* 0 establishes the baseline (without, a random sample would be the baseline to which the others are compared) 
* group is a predetermined factor (can take 1 of 2 values): `group <- factor(pheno$characteristics_ch1.7)`

### Plots to create
* boxplot and density plots before/after counts per million, filtering out lowly expressed genes, using a design matrix and TMM normalization
* It is difficult to visualize all 139 samples at once, the labels often overlap (removed labels and ticks from the bottom of the boxplot) 

# Differential expression analysis
* Tried using edgeR since TMM was already performed
* Since multiple samples came from the same individuals, variance was overestimated 
* Used limma-voom to account for this

# Miscellaneous
* Using .bib files: edit in TextEdit, to change citation key (what is typed in Rmd) edit: `@article{**CITATION KEY**,`
* Linking to sections of the report example: `[Test conditions](#obtaining-and-assessing-the-data)` (all lowercase, - instead of spaces)
* For future analysis: should look into separating apical and base samples (based on article) 


