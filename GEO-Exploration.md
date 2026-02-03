# Using bookdown

1. Install bookdown: 
`install.packages("bookdown")`
2. Go into using_geometadb directory, then build book: 
`bookdown::render_book(".")` or knit index.Rmd
3. html in docs/index.html -> View in Web Browser

# GEO data types

* **GSE**: experiment information
* **GSM**: sample information 
* **GPM**: platform information (multiple GSMs can be linked to one GPM)
* **GDM**: dataset information; samples processed in the same way on the same platform

# GEOmetadb

"`GEOmetadb` provides a SQLite mirror of GEO metadata that you can query from R.
It mirrors GEO as-is (no curation). Download the current SQLite file once and reuse it."  
Translation: We can use GEOmetadb as a "catalogue" of data from the Gene Expression Omnibus. It is an exact copy and we only need to download it once (and then reuse it). 

# Exploring platforms 
Platforms are different ways of measuring gene activity (ex. Illumina sequencing machines, different types of microarrays)
* There exist 25880 platforms in the database (If we're talking about cameras, each model of camera is a different platform) 
* There are 18 categories of unique technologies 

# Finding datasets of interest

Looking for: RNA-seq data, from humans, recent (last ~3 years), sufficient samples

`sql <- paste(
  "SELECT DISTINCT gse.title, gse.gse, gpl.title",
  "FROM gse JOIN gse_gpl ON gse_gpl.gse = gse.gse",
  "JOIN gpl ON gse_gpl.gpl = gpl.gpl",
  "WHERE gpl.technology = 'high-throughput sequencing'"
) `

`rs <- dbGetQuery(con, sql).`

`dim(rs)`

* **sql <-** builds a query
* **"SELECT DISTINCT gse.title, gse.gse, gpl.title"** retrieves unique experiment names, experiment IDs and platform names
* **"FROM gse JOIN gse_gpl ON gse_gpl.gse = gse.gse"** JOIN connects table containing experiment information (gse) to table linking experiment to platform (gse_gpl), ON matches rows with the same experiment ID 
* **"JOIN gpl ON gse_gpl.gpl = gpl.gpl"** connect linking table to platform table 
* type of technology is high-throughput sequencing 
* dim(rs)
> dim(): Returns the dimensions of the result set rs
> Output format: [1] number_of_rows number_of_columns
* Can add organism/recency filters: 
> "WHERE gse.submission_date > '2022-01-01' AND",
  "gse.title LIKE '%ovarian%' AND",
  "gpl.organism LIKE '%Homo sapiens%' AND",

## Challenges
* Somehow deleted GEOmetadb.sqlite file while trying to push to Github, had to re-download
* Understanding the commands (R is running a SQL query; not familiar with syntax)

# Conclusions: 
* Understanding sql syntax is important
* Using GEOmetadb is helpful for complex searches

Expected time: 1-2hrs   
Actual time: ~3hrs (spent a lot of time understanding the examples)
