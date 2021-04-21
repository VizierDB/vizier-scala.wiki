## The Vizier Spreadsheet 
![](https://vizierdb.info/assets/features/2.1.Spreadsheets.png)

The Vizier Spreadsheet allows you to interact with data frames directly.  To enter spreadsheet mode, select a dataset from the top menu, or use the "download" pop-up to edit a specific version of the spreadsheet.  Once in spreadsheet mode, you can directly manipulate the spreadsheet.

![](https://vizierdb.info/assets/screenshots/Header-Bar-Dataset.png)
![](https://vizierdb.info/assets/screenshots/Download-Edit-As-Spreadsheet.png)



Things that you can do in spreadsheet mode:
- Edit cell contents.  Click on any cell to edit it.
    - **Formula Support**: Limited support for formulas is available.  A cell update that starts with the '`=`' character will be interpreted as a formula (after dropping the '`=`' character).  Formulas can refer to other columns *in the same row* by column name, or use [SparkSQL Functions](https://spark.apache.org/docs/2.3.0/api/sql/index.html).  Otherwise, formatting is similar to [SparkSQL](https://spark.apache.org/docs/latest/sql-ref.html).
    - Support for referencing other rows is in progress
- Annotate a cell with a caveat.  Click on a cell and then click the chat icon at the upper left.
- Rename columns: Click on the column name.
- Rearrange columns, Insert columns, Delete Columns, Sort: Click on the arrow in the column header.
- Rearrange rows, Insert rows, Delete Rows: Click on the arrow in the row header

#### Vizual

Every edit in the spreadsheet will be added to the notebook as a Vizual cell.  To undo or modify a previous action, you can always go back to the notebook and delete the corresponding cell.  