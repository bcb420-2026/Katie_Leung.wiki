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