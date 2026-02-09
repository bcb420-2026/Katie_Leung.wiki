# Finding a dataset

I chose the dataset [GSE213001](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE213001). 


The following criteria, suggested in lecture, was used to select my dataset: 
* Recent (ideally last 3 years) 
* Sufficient samples of control and diseased individuals
* RNA seq data
* Human reads

One line of code I modified to search the GEOmetadb was: `gse.title LIKE '%tissue%'` to look at different tissues (I didn't have a specific disease in mind). <br>
Another dataset I considered was [GSE204663](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE204663).