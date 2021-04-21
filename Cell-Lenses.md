# Lens

Lenses are small data manipulation widgets that automate common data transformations.

### Dataset Stabilizer Lens

Be warned when your dataset changes.

* **Dataset** [dataset]: The dataset to stabilize
* **Reset** [checkbox]: Recompute dataset statistics

The first time you run this cell, it will record some basic statistics about the input dataset (what we call 'facets'), including typical values, null frequencies, and more.  If these statistics change, the lens will apply caveats to the dataset.

### Comment Lens

Annotate cells or rows with comments.

![Comment Lens](https://vizierdb.info/assets/screenshots/CommentLens.png)

* **Dataset** [dataset]: The dataset to annotate
* **Comments** [list]:
    * **Column** [column, optional]: The column to annotate.  If unset, annotate the row.
    * **Comment** [string]: The text to annotate the cell(s) with.
    * **Row or Condition** [string]: 
        * If this is a number, it will be treated as a row identifier (this is what the spreadsheet generates)
        * If this field is empty, all rows in the column will be annotated
        * If this field starts with an `=`, it will be treated as a boolean-valued SparkSQL expression dictating which rows should be annotated (e.g., `=B=1` will annotate rows where the column `B` is `1`)

The easiest way to create a comment lens is to use the comment feature in the Spreadsheet view.  Select a cell and use the comments button to add a new comment.

![Comments Button](https://vizierdb.info/assets/screenshots/ShowComments.png)

### Geocoding Lens

Use an external geocoding service to translate street address information into latitude/longitude coordinates.  Currently, only US addresses are supported, and additional configuration is required.

![Geocoding Lens](https://vizierdb.info/assets/screenshots/Geocode.png)

* **Dataset** [dataset]: The dataset to geocode
* **House No** [column]: The column containing the house number field of the address
* **Street** [column]: The column containing the street name field of the address
* **City** [column]: The column containing the city field of the address
* **State** [column]: The column containing the state field of the address
* **Geocoder** [pop-up]: The geocoding service to use.

### Key Repair Lens

Eliminate duplicate rows based on a specified key column.  The key column will be unique in resulting table.  Values for the remaining columns are selected arbitrarily from among the non-null values of rows with matching values of the key column.  If more than one such value exists for a given column, the result will be caveatted.

![Key Repair Lens](https://vizierdb.info/assets/screenshots/KeyRepair.png)

* **Dataset** [dataset]: The dataset to repair
* **Key** [column]: The key column to merge rows on.

### Merge Columns Lens

Merge values from two or more specified columns.  The result column will contain the unique non-null value that appears in all input columns.  If there is more than one unique value, the column will be selected arbitrarily, and the result will be caveated.

![Merge Columns Lens](https://vizierdb.info/assets/screenshots/MergeColumns.png)

* **Dataset** [dataset]: The dataset to repair.
* **Columns** [list]: 
    * **Input** [column]: The column to merge.
* **Output** [string, optional]: The name of the merged column.  If blank, the name of the first input column will be used.

### Missing Key Lens

Given an integer column, assume that the column's values are supposed to contain sequential values and fill in any gaps.  The result table will contain all integers, starting from the lowest value in the input, up to the highest.

![Missing Key Lens](https://vizierdb.info/assets/screenshots/MissingKey.png)

* **Dataset** [dataset]: The dataset to repair
* **Column** [column]: The column to fill the gaps in for.

### Missing Value Lens

Impute missing values in one or more target columns.

![Missing Value Lens](https://vizierdb.info/assets/screenshots/MissingValue.png)

* **Dataset** [dataset]: The dataset to repair
* **Columns**
    * **Column** [column]: The column to impute
    * **Constraint** [string, optional]: A constraint on the column

### Pivot

Pivot the relation, translating rows into columns.  The resulting table 

![Pivot](https://vizierdb.info/assets/screenshots/Pivot.png)

* **Dataset** [dataset]: The dataset to repair
* **Pivot Column** [column]: The column to pivot on
* **Value Columns**
     * **Column** [column]: Columns that are split on all the distinct value columns
* **Key Columns**
     * **Column** [column]: Columns that are passed unchanged through the pivot
* **Output** [string, optional]: The name of the output column.  If empty, the input table will be overwritten.




Every value column is split into N copies, where N is the number of distinct values of the target column. For each distinct value of key, the lens will emit one row containing the corresponding value of the value column at the intersection of the target and and key values. If no such rows exist, the cell will be NULL. If multiple distinct values exist, the cell contents will be arbitrary.  In either case, if there is not exactly one value that can be placed into a single cell in the pivot table, the cell will be caveated.