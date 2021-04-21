# The Load Dataset Cell

![](https://vizierdb.info/assets/screenshots/LoadDataset.png)

The `LOAD DATASET` cell creates a new dataset from an uploaded file or a URL.

* **Dataset Name** The name of the dataset for Vizier to use.  This is a required field.
* **Source File** The file to create the dataset from.
  - **Upload file from local disk**: An area where you can drag a file to upload it.  Vizier's default cap is 50MB.
  - **Upload file from the Internet** Instead of uploading a file, you can provide a URL.  Note: You must click the "save" button to the right of the URL bar to register the URL.
* **Load Format**: Specify the format of the file/URL 
  - `csv`: A CSV file (e.g., exported by Excel)
  - `json`: A file with one JSON record per line
  - `com.databricks.spark.xml`: An XML file imported by the [Databricks XML Plugin](https://github.com/databricks/spark-xml)
  - `com.crealytics.spark.excel`: An Excel spreadsheet improted by the [Crealytics Excel Plugin](https://github.com/crealytics/spark-excel)
  - `jdbc`: A connection to a specific JDBC table.  For this format, uploading files doesn't make sense; you must provide a [JDBC URL](https://docs.azuredatabricks.net/spark/latest/data-sources/sql-databases.html).
  - `text`: A log file with one entry on each line.  
  - `parquet`: A parquet-formatted data directory
  - `orc`: An ORC database file.
- **Infer Types**: If checked, Vizier will attempt to guess and interpret datatypes like integers, floats, dates, and so forth.
- **Detect Headers**: If checked, Vizier will attempt to detect whether the first row of a CSV file is a header.
- **Error Annotations**: [Experimental] If checked, Vizier will attempt to safely load CSV files.  Instead of giving you an error if there is a glitch in the CSV file, Vizier will load what it can, and tag the remaining cells with a Caveat (see below).

If you are using a data format that requires additional options (e.g., JDBC) described in the format documentation, you can enter them as key/value pairs using the fields below.
