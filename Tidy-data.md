The basis for each mapping process is a tidy dataset. This implies that:

1. Each variable forms a column.
2. Each observation forms a row.
3. Each type of observational unit forms a table.

The provided checklist template in this recipe is a good example of a tidy dataset. For more information on tidy datasets, click [here](http://vita.had.co.nz/papers/tidy-data.html). Starting with untidy data will make the mapping script a lot more complex, with many preparatory steps before you can even start mapping. Therefore, a good dosis of "dataset hygiëne" is essential.

In a tidy dataset, you should be able to start the mapping immediately. However, some small preparatory cleaning steps could be required, such as removing empty rows. For this, we use the function `remove_empty()` from the library `janitor`: 

```r
input_data %<>% remove_empty("rows")
```

More cleaning steps could be necessary depending on the specific checklist.

During the mapping, we will sequentially add new Darwin Core terms. To avoid name clashes between the original columns from the input data and the added Darwin Core columns, we add the prefix `input_` to the column names of `input_data`:

```r
colnames(input_data) <- paste0("input_", colnames(input_data))
```