A Vizier **workflow** is a sequence of cells, each containing Code or Templated commands.  The cells are run in-order, one at a time.  Each cell produces output artifacts (code, datasets, graphics, or values), and consumes input artifacts produced by earlier cells.  Cells can also log console messages (text, html, images, datasets, and more).  Console messages are displayed below the cell.

Unlike other notebooks, Vizier proactively keeps the messages produced by a cell fresh.  If a cell changes, or one of its inputs is updated, Vizier will re-run the cell, updating both its outputs and its messages.

## The Spreadsheet
Vizier lets you open any dataset as a spreadsheet and edit it right then and there: Modifying cell values; adding, rearranging, or removing columns; and more.  Select a dataset from the datasets menu at the top to edit a dataset as of the end of the notebook, or use the dataset menu in any of the cell output areas (see below) to apply edits earlier in the notebook.

## Anatomy of a Cell

![](https://vizierdb.info/assets/screenshots/Overview-Cell.png)

1. The command area of the cell.  This is where you write your script and/or enter options into the templated commands.
2. The console area of the cell.  This is where messages produced by the cell will appear.
3. The cell menu.  Use this menu to manage the cell and/or insert new cells.
4. The display menu.  From here, you can select what will be displayed below the cell: 
    * Console output: Console messages produced by the cell
    * Timing: Runtime statistics about the cell
    * Datasets: All dataset artifacts *as they existed immediately after this cell was run*.
    * Charts: All chart artifacts *as they existed immediately after this cell was run*.
5. The dataset menu.  Use this menu to download the dataset, or edit it.
6. Console Links/Embed code. Use this button to link to the console output or get embed code that you can use to embed the cell output in an HTML document.
7. Profiler view selection.  From here you can see one of several dataset summaries (the first time you click one of these for a dataset, Vizier will need a few moments to generate the statistics).
    * Default view: Show the dataset as a simple table
    * Header Stats view: Show the dataset with simple statistics (e.g., histogram) in the header
    * Detail Stats view: Show a detailed overview of each column of the dataset

#### The Cell Menu
![](https://vizierdb.info/assets/screenshots/Overview-CellMenu.png)

* **Cell** 
    * Edit: Edit the cell
    * Copy: Create a copy of the cell
    * Delete: Delete the cell
* **Notebook** 
    * Insert Cell Above: Insert a cell above this one
    * Insert Cell Below: Insert a cell below this one
    * Freeze Cells From Here: Suspend this cell and all cells below it.  Vizier will mark these cells as frozen and stop updating them.
    * Thaw Cells Upto Here: Unsuspend this cell and all cells before it.  Vizier will immediately update these cells as needed and resume automatically updating their outputs.
* **Branch**
    * Create Branch: Create a new branch consisting of only this cell and all preceding cells.
* **Filter**
    * Hide ___: Create a new filter that hides (shows compactly) cells of this type in the workflow.

#### The Dataset Menu
![](https://vizierdb.info/assets/screenshots/Overview-DatasetMenu.png)

* Download File: Download this dataset as a CSV file
    * **Note**: If your dataset is really big, you'll need to use the "Unload Dataset" cell to export the dataset.
* Copy URL to clipboard: Copy a URL to your clipboard that you can use to download the CSV file
* Edit as Spreadsheet
    * **Note**: Any edits to the dataset will be applied **here** and not at the end of the notebook.

#### Header Stats View
![](https://vizierdb.info/assets/screenshots/HeaderStatsView.png)


#### Detail Stats View
![](https://vizierdb.info/assets/screenshots/DetailStatsView.png)

## Artifact Immutability/Versioning

Artifacts in Vizier (datasets, code, charts, etc...) are immutable once created.  When you load or save a dataset, export a python module, or create any other artifact, two things happen:
1. A new immutable artifact is created 
2. The immutable artifact is assigned a name
Vizier creates the illusion of mutability by allowing names to change, referring to new versions of the artifact.

Note that with datasets, Vizier does not generally store full copies of the dataset, but rather stores "diffs" that show how to compute the new dataset from the old one.

#### Notebook Execution Versioning
As the notebook runs, a dataset may be created and then updated multiple times by different cells.  Vizier keeps track of the full history of the dataset as it evolves this way.  Each version of the dataset is directly accessible from the notebook itself: You can use the output menu of any cell to see the version of a dataset as it existed as of that cell being run.  

#### Notebook Evolution Versioning
There is another dimension to Vizier's dataset versioning scheme.  As new cells are added to, updated, or removed from the notebook, datasets evolve as well.  A single cell may output multiple versions of a dataset as changes to preceding cells alter the cell's inputs.  You can view these older versions of the cell by using the "History" menu item to see earlier versions of the notebook.