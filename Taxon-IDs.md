taxonID is a required field in both the taxon core and the distribution extension. TaxonID is defined as an _identifier for the set of taxon information (data associated with the Taxon class)_. We strongly advise to use a global unique identifier or an identifier specific to the data set. SUch a unique identifier can be generated in R by applying a hash function (using the digest() function provided by the digest package). Essentially, this function generates a randomized code of fixed size, linked to the scientific name. When the scientific names remains the same, the taxonID will remain unchanged as well. 


To uniquely identify a taxon in the taxon core and reference taxa in the extensions, we need a `taxonID`. TaxonID is defined as an _identifier for the set of taxon information (data associated with the Taxon class)_. We strongly advise to use a global unique identifier or an identifier specific to the data set. SUch a unique identifier can be generated in R by applying a hash function (using the digest() function provided by the digest package). Essentially, this function generates a randomized code of fixed size, linked to the scientific name. In practice, it is a combination of  `dataset-shortname:taxon:` and a hash based on the `scientific_name`. As long as the scientific name doesn’t change, the ID will be stable:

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