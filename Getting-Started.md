This tutorial will get you started with Vizier by creating a simple demonstration notebook.  It assumes that you have [installed Vizier Desktop already](Desktop-Install).

### First Steps

Launch Vizier from the command line
```
$> vizier
```
Vizier usually takes a few seconds to start up.  Also, the first time you launch Vizier, it will take a minute or two to download supplemental files that it needs to run.  This will only happen the very first time you run it (and possibly after upgrades).  Eventually you should see something like the following printed out:
```
Vizier is up and running:
    - Access the Vizier ui in your browser at:

    http://localhost:5000/vizier-db/api/v1/web-ui/vizier-db
```
Open the URL you see in your favorite web browser (Vizier gets tested on Chrome and Firefox, if you have problems with any other browser, [report it](https://github.com/VizierDB/web-ui/issues) so we can fix it).  If everything worked, you should see the following.

![](https://vizierdb.info/assets/screenshots/FreshProjectList.png)

**Click the (+)** to create a new project and **name it "Deer Ticks"**.  You should see a screen like the one below.

![](https://vizierdb.info/assets/screenshots/BlankProject.png)

Let's get acquainted with the Vizier interface.  In the *top bar* are several menus:
* **Projects** will let you rename the current project, switch to a different project, or export a project out of your copy of Vizier so someone else can import it into theirs.
* **Branches** lets you control Vizier's versioning system, going back to older versions of the notebook or creating parallel branches.  If you've used GIT, you should feel right at home.  If not, don't worry, we'll get back to this menu later in the tutorial.
* **Notebook** gets you back to the notebook view from anywhere.
* **Settings** lets you customize the notebook view.

There are also two menus that will appear later in the tutorial.  In the upper right you should see a message telling you that you're working on the Default branch.  The clock icon and link icon are shortcuts to branching functions in Vizier.  We'll get back to those in a bit.

### Cells

Notebooks are made of cells, each representing one step in a larger analytics workflow.  If you've used other notebooks like Jupyter, these should be familiar.  One major difference in Vizier is that there are many different types of cells or "modules", for you to choose from. Once you have finished this tutorial we recommend you to read the [Vizier overview](Vizier-Overview) which goes a bit more into detail about the GUI elements that allow you to manipulate cells.

### Loading a Dataset

Go ahead and **click the (+) symbol** to create a new cell and **pick Load Dataset module**.  You should see a screen like this.

![](https://vizierdb.info/assets/screenshots/LoadDataset.png)

While there's nothing stopping you from using Python or Scala to get data into Vizier, Load Dataset cells make things easier.  Let's start with the interface.  At the top, you give the dataset a name that you'll use to refer to it later in notebook.  You can drag a file onto the cell to upload it, or provide a URL to load data from.  For more details, consult the [`LOAD DATASET` cell documentation](Cell-LoadDataset).

For now, we're going to load a dataset from the NYS Open Data Portal.  For this example, we'll be using the 2019 [Deer Tick Surveilance Dataset](https://health.data.ny.gov/Health/Deer-Tick-Surveillance-Nymphs-May-to-Sept-excludin/kibp-u2ip/data). The NYS open data portal provides a convenient CSV download link:

```
https://health.data.ny.gov/api/views/kibp-u2ip/rows.csv?accessType=DOWNLOAD
```

Copy this link, **paste it into the URL field**, and **click the "save" button to the right of the field**.  Then **Name the dataset "ticks"** and **click the green submit button** at the bottom of the cell.  You can leave all of the other options as-is.  Vizier will think a little and the interface will change.

![](https://vizierdb.info/assets/screenshots/GettingStarted/LoadDatasetLoaded.png)

Three things just happened:
1. Vizier downloaded the file directly from the URL.
2. Vizier analyzed the CSV file and figured out the column names (from the header row) and the column types (integer, real, string) from the data.
3. Vizier made the file available as a dataset named `ticks`

The point-and-click Load Dataset interface collapses and is replaced by the cell results, in this case the schema of the table that was just loaded.  You can always get back to the point and click interface by clicking on the cell.  You can click the red "Dismiss" button to hide the interface again.

Let's have a look at the data itself.  **Click on the little "console-output" computer icon next to the cell output** to bring up the result tab menu.

![](https://vizierdb.info/assets/screenshots/GettingStarted/ResultTabsPopUpMenu.png)

### Spreadsheet View

In addition to the raw console output, this menu allows you to bring up a view of any dataset in Vizier.  For example, we can **open up the `ticks` dataset** that we just loaded.

![](https://vizierdb.info/assets/screenshots/GettingStarted/DatasetTab.png)

As we add cells, the dataset view is a great way see what a dataset looks like before and after a cell runs.  For a more interactive view, **click on the 'ticks' dataset entry in the top bar of the notebook**.

![](https://vizierdb.info/assets/screenshots/Spreadsheet.png)

This is Vizier's spreadsheet view.  In addition to viewing the data here, you can also edit it.  We're going to be working with the B_BURGDORFERI column, and you might note that this column is missing some values.  That's because these values are given as a percentage of the `TOTAL_TESTED` column, and on those rows there's a 0 in `TOTAL_TESTED`.  That makes sense for the dataset, but we want to treat those values as being 0s.  Go ahead and **replace all of the missing B_BURGDORFERI values with 0s**.

Now go back to the top bar and **click on Notebook** to get back to the notebook view.  You should see a bunch of "Update Cell" entries.

![](https://vizierdb.info/assets/screenshots/GettingStarted/UpdateCell.png)

Every time you make a change in the spreadsheet, it gets added to the notebook as part of a Vizier "Vizual Script" Cell.   This lets you keep track of everything you've done.  If you make a mistake, you can always delete any edit you make in the spreadsheet.  By default, Vizual collapses Vizual script cells together to make your notebook easier to read.  You can reveal the cells by clicking on them, or by going into the *Settings* menu.

### SQL Cells

Another way you can interact with data is through SQL.  If you aren't familiar with SQL, there's a great tutorial [here](https://www.w3schools.com/sql/default.asp).  It's great for bulk data transformations.  For example, we can filter the dataset down to just data for Albany with a SQL cell.  **Click the + button to create a new _SQL Query_ cell** then **add the following SQL**

```
SELECT * FROM ticks WHERE COUNTY = 'Albany'
```

**name the output dataset `albany`** and **hit the green submit button**.

![](https://vizierdb.info/assets/screenshots/GettingStarted/SQLCell.png)

Vizier will think for a bit and you'll have a new dataset called `albany`.  You can take a look at that through the result tab.  You can find out more in the [SQL Cell Documentation](Cell-SQL).

### Plot Cells

Let's see how `B_BURGDORFERI` rates have changed over time.  **Click the + button and create a new _Plot_ cell**.

![](https://vizierdb.info/assets/screenshots/GettingStarted/Plot.png)

**Name the chart `albany`, pick `B_BURGDORFERI` as the data series column, pick `YEAR` as the X-axis, and pick __Line Chart__**.  Then **hit the green submit button**.  As a shortcut, you can always click control-enter while edtiting any cell to run it instead.

![](https://vizierdb.info/assets/screenshots/GettingStarted/PlotResult.png)

You can find out more in the [Plot Cell Documentation](Cell-Plot)

### Python Cells

Sometimes you need more than just a simple line plot or histogram.  For this, we can use [Python](https://www.python.org/) cells.  Vizier Desktop uses your system's Python version, so any libraries you've already installed (e.g., using [Pip](https://pypi.org/project/pip/)) will be available.  For creating plots, Vizier integrates the [Bokeh visualization library](https://bokeh.org/).  **Click the + button and create a new _Python Script_ cell**

![](https://vizierdb.info/assets/screenshots/GettingStarted/EmptyPythonCell.png)

Vizier pre-loads the `vizierdb` module, which lets you interact with Vizier datasets.  **Click the _Show Code Examples_ button** and a list of examples of how you can use the `vizierdb` module will appear.  Click any example to append the appropriate code snippet to your cell.

![](https://vizierdb.info/assets/screenshots/GettingStarted/PythonCodeExamples.png)

Let's start by re-creating the Albany B. Burgdorferi plot.  Click **Get Dataset** and then **Output Plot (Bokeh)**.  In the resulting code template, replace...
* ...`unique-ds-name` on line 2 with `albany`
* ...`MyFigure` on line 9 with `Albany B Bergdorferi`
* ...`X-COLUMN-NAME` on line 11 with `YEAR`
* ...`Y-COLUMN-NAME` on line 12 with `B_BURGDORFERI`
Click the *green submit button* and you'll see the same plot you saw before but visualized through Bokeh.  Bokeh plots are interactive.  You can pan and zoom, or save the current view using the toolbar to the right of the plot.  Let's take a quick look at the anatomy of this script.
* On line 2, `ds = vizierdb.get_dataset('albany')` gets us a copy of the dataset.
* On line 9, `figure` is a Bokeh command that [creates a figure](https://docs.bokeh.org/en/latest/docs/reference/plotting.html#bokeh-plotting).  This function can takes a number of parameters including the plot's title, x/y axis labels, and other general configuration options.
* On line 13, `ds.to_bokeh` is a function on Vizier datasets that transforms the dataset into a Bokeh-friendly format.  The entire dataset is converted, although be aware that for Bokeh, column names are _case-sensitive_.
* On line 10, the `plot.line` function [draws the line](https://docs.bokeh.org/en/latest/docs/reference/plotting.html#bokeh.plotting.figure.Figure.line).
* Finally, on line 15, the `show` function actually displays the plot.  Bokeh is pre-configured by Vizier to output directly into the notebook.

Next, let's plot lines for all counties.  We'll start by getting a list of counties.  **Click the + button to create a new _Python Script_ cell.** and then **add the following code**:
```
ds = vizierdb.get_dataset('ticks')

counties = set()
for row in ds.rows:
    counties.add(row.get_value('COUNTY'))

for county in counties:
    print(county)
```
A list of counties will pop up!  Let's draw a line for each county.

![](https://vizierdb.info/assets/screenshots/GettingStarted/PythonResults.png)


Now **modify this cell, replacing it with the following**
```
ds = vizierdb.get_dataset('ticks')

counties = set()
for row in ds.rows:
    counties.add(row.get_value('COUNTY'))

from bokeh.io import show
from bokeh.plotting import figure
from bokeh.models import CDSView, GroupFilter
from bokeh.palettes import Category20

source = ds.to_bokeh()
plot = figure(title = "B Bergdorferi By County")

for county, idx in zip(counties, range(0, len(counties))):
    view = CDSView(
      source = source,
      filters = [ GroupFilter(column_name = 'COUNTY', group = county) ]
    )
    plot.line(
      x = 'YEAR',
      y = 'B_BURGDORFERI',
      source = ds.to_bokeh(),
      view = view,
      legend = county,
      color = Category20[20][idx % 20]
    )
show(plot)
```
Again, **click the green Submit button** or **hit ctrl-return** and the plot will appear.  This version of the script iterates over each county and plots the corresponding set of rows from the data using Bokeh's [GroupFilter](https://bokeh.pydata.org/en/latest/docs/user_guide/data.html#filtering-data).

To find out more about plotting in python cells you can consult [The Bokeh Documentation](https://docs.bokeh.org/en/latest/docs/user_guide.html).  To find out more about using Python cells, consult the [Python Cell Documentation](Cell-Python).

### Conclusion

Hopefully you've gotten a taste of Vizier's capabilities.  To learn more, have a look at the [Vizier documentation](Home).
