* [Uploading Files](#uploading-files)
* [Linking to URLS](#linking-to-urls)
* [Python Ingest](#python-ingest)
* [Manual Data Entry](#manual-data-entry)

## Uploading Files

This process works for small (<100 MB) files of the following formats:
* CSV files
* Excel spreadsheets (XLSX; with one sheet)
* JSON files (with one JSON record per line)
* Text files (with one record per line)

1. Create a [Load Dataset](Cell-LoadDataset) cell
2. Select the *From Local Machine* tab
3. Drag the file into the upload area
4. Enter a name for the dataset
5. Select the file format
6. Optionally: Click *Show Advanced Options* and check *Guess Types* and/or *File Has Headers*
7. Click *Submit* 
8. Optionally: Select the load dataset cell and edit the column names and types

## Linking to URLS

This process works for the following formats:
* CSV files
* Excel spreadsheets (XLSX; with one sheet)
* JSON files (with one JSON record per line)
* Text files (with one record per line)
* JDBC databases (postgresql, sqlite)

1. Create a [Load Dataset](Cell-LoadDataset) cell
2. Select the *From the Internet* tab
3. Enter the URL or connection string of the dataset
4. Enter a name for the dataset
5. Select the file format
6. Optionally: Click *Show Advanced Options* and check *Guess Types* and/or *File Has Headers*
7. Click *Submit* 
8. Optionally: Select the load dataset cell and edit the column names and types

## Python Ingest

This process works for any format that can be read into python.

Create a [Python](Cell-Python) cell and use the following python code template:
```python
ds = vizierdb.new_dataset()

ds.insert_column('column1')
ds.insert_column('column2')
# and so forth...

# With the variable 'source' containing a list of rows...
# ... where each row is an array in the order of the columns above.
for row in source:
    ds.insert_row(row)

ds.save('my_dataset')
```

For example, the following script will create a table called 'urls' with one row for each link that appears in the source page and the accompanying text.  It requires both Requests (`requests`) and Beautiful Soup 4 (`bs4`)
```python
my_url = # put a URL here

ds = vizierdb.new_dataset()
ds.insert_column('url')
ds.insert_column('text')

import requests
from bs4 import BeautifulSoup

page = requests.get(my_url)
soup = BeautifulSoup(page.text, 'html.parser')

for url in soup.find_all('a'):
    ds.insert_row([
        url['href'],
        url.text
    ])

ds.save('urls')
```

## Manual Data Entry

This process works in settings where data needs to be entered manually. 

1. Create and run an **Empty Dataset** cell, naming the dataset as desired.
2. Select the dataset from the Dataset menu and open it in the [Spreadsheet](Vizier-Spreadsheet) editor.
3. Rename the default column by clicking in the column header.
4. Add and name more columns as desired by clicking on the triangle in the column header.
5. Click in a spreadsheet cell to edit.  Tab to move one cell right, Enter/Return to move one cell down.

This process can be combined with any of the other data loading methods.  Just skip the first and third steps and select the dataset you loaded instead in step 2.
