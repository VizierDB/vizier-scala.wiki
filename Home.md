## VizierDB

Vizier is a reproducibility-oriented notebook environment.  Like Jupyter or Zeppelin, it lets you assemble complex, interactive data transformation workflows.  Unlike those, Vizier provides a powerful set of tools to keep your notebook fresh and up to date, to help you debug and explore your data, and to keep track of everything you've done.  

A few distinguishing features: 
* Vizier is a **polyglot**: You can mix scala, python, sql, and more.  Use whatever is the right tool for the job.
* Vizier has a spreadsheet mode: Open any dataframe as if it were a spreadsheet.  Edit it, and even use formulas!  All of your edits will show up back in the notebook.
* Vizier has templated commands: Streamline common tasks like data loading, data imputation, and data visualization and more down to just pointing and clicking.
* Vizier keeps cells fresh: Vizier automatically figures out inter-cell dependencies and re-runs cells when they need to be re-run.  Or, freeze a cell to keep the results there while you make edits.
* Vizier has a history: Every edit you make is recorded in Vizier's history.  Go back to an earlier version to see what you had there, or create a branch to make changes.
* Vizier's dataset stabilizer: Vizier's [Dataset Stabilizer lens](Cell-Lenses#dataset-stabilizer-lens) can record statistics about a dataset and warn you if they change.

## VizierDB Documentation

1. [Install Vizier Desktop](Desktop-Install)
2. [Getting Started](Getting-Started)
3. [Basic Concepts](Vizier-Concepts)
   * [Vizier Overview](Vizier-Overview)
   * [... if you're coming from Jupyter](Migrating-from-Jupyter)
4. [The Vizier Spreadsheet](Vizier-Spreadsheet)
5. Using Vizier Cells
   * Using the [Load Dataset Cell](Cell-LoadDataset)
   * Using the [Python Cell](Cell-Python)
   * Using the [SQL Cell](Cell-SQL)
   * Using the [Plot Cell](Cell-Plot)
   * Using [Lens Cells](Cell-Lenses)
   * Using [Sampling Cells](Cell-Sampling)
6. Hack on Vizier with a [Development Environment](Setting-up-a-Development-Environment)
   * [Vizier's Architecture](Vizier-Architecture)
   * [Create new Cell Types](DevGuide-Cells)
   * [Development "Gotchas"](DevGuide-Gotchas)
   * [Developer Overview](DevGuide-Overview)
   * [The Cell State Model](DevGuide-CellStates)
   * [The Export Format](DevGuide-ExportFormat)
7. Internal Documentation
   * [Release Procedure](OpsGuide-Releases)