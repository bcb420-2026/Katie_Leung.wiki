# Using bookdown

1. Install bookdown: 
`install.packages("bookdown")`
2. Go into using_geometadb directory, then build book: 
`bookdown::render_book(".")`
3. html in docs/index.html -> View in Web Browser

# GEOmetadb

`GEOmetadb` provides a SQLite mirror of GEO metadata that you can query from R.
It mirrors GEO as-is (no curation). Download the current SQLite file once and reuse it.`
Translation: We can use GEOmetadb as a "catalogue" of data from the Gene Expression Omnibus. It is an exact copy and we only need to download it once (and then reuse it). 

# Exploring platforms 
Platforms are different ways of measuring gene activity (ex. Illumina sequencing machines, different types of microarrays)
* There exist 25880 platforms in the database (If we're talking about cameras, each model of camera is a different platform) 
* There are 18 categories of unique technologies 

# Finding datasets of interest


# Exercises: 
