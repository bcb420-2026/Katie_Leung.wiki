# What is identifier mapping?
Way of translating between types of identifiers (e.g. Ensembl gene IDs -> HGNC)

# Steps: 
1. Get data from GEO
2. library(biomaRt) - first select a mart (e.g., Ensembl Genes), then a dataset (e.g., H. sapiens genes) within the mart
3. Save id_conversion.rds as a cache file (see below)
4. Run query with getBM()
5. Merge retrieved IDs with existing dataset

```
cache_file <- "id_conversion.rds"

if (file.exists(cache_file)) {
  map <- readRDS(cache_file)
} else {
  map <- getBM(
    attributes = c("ensembl_gene_id", "hgnc_symbol"),
    filters = "ensembl_gene_id",
    values = ids_clean,
    mart = ensembl
  )
  saveRDS(map, cache_file)
}
```