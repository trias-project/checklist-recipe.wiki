To uniquely identify a taxon in the taxon core and reference taxa in the extensions, we need a `taxonID`. It is a combination of  `dataset-shortname:taxon:` and a hash based on the `scientific_name`. As long as the scientific name doesn’t change, the ID will be stable:

```r
# Vectorize the digest function (The digest() function isn't vectorized. So if you pass in a vector, you get one value for the whole vector rather than a digest for each element of the vector):
vdigest <- Vectorize(digest)

# Generate taxonID:
raw_data %<>% mutate(taxon_id = paste("dataset-shortname", "taxon", vdigest(scientific_name, algo="md5"), sep = ":"))
```

The dataframe `raw_data` will look like this:

scientific_name | taxon_id | ... 
--- | --- | ---
name_1 | 1 | ... 
name_2 | 2 | ... 
name_3 | 3 | ... 
... | ... | ...