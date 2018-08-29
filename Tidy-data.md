The basis for each mapping process is a tidy dataset. This implies that:

1. Each variable forms a column
2. Each observation forms a row
3. Each type of observational unit forms a table

The provided checklist template in this recipe is a good example of a tidy dataset. For more information on tidy datasets, see Hadley Wickham's [paper on tidy data](https://doi.org/10.18637/jss.v059.i10). Starting with untidy data will make the mapping script a lot more complex, with many preparatory steps before you can even start mapping. Therefore, a good dosis of "data hygiene" is essential.

## Minor data cleaning

In a tidy dataset, you should be able to start the mapping immediately. However, some small preparatory cleaning steps could be required, such as removing empty rows. For this, you can use the function `remove_empty()` from the [`janitor`](https://sfirke.github.io/janitor/) package: 

```r
input_data %<>% remove_empty("rows")
```

More cleaning steps could be necessary depending on the specific checklist.

## Prefixing column names with `input_`

During mapping, you will add new Darwin Core terms as columns. To avoid name clashes between the names of the source columns and the added Darwin Core columns, you should prefix the source column names with `input_`:

```r
colnames(input_data) <- paste0("input_", colnames(input_data))
```

That way, a source column named `locality` becomes `input_locality` and can never be accidentally overwritten by the Darwin Core term column `locality`. Having a common prefix for all source columns makes it also easier to remove them all at once, once your mapping is done:

```r
taxon %<>% select(-starts_with("input_"))
```