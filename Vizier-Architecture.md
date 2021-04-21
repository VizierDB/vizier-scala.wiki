# Vizier Architecture

The Vizier system consists of the components shown in the architecture diagram shown below.

<img src="https://vizierdb.info/assets/graphics/architecture/arch-overview.svg">

- *API*: Vizier uses an API layer to manages notebook state and mediates between the components.  The API may be accessed directly (e.g., by scripts), or via Vizier's UI.
- *UI*: Vizier relies on a HTML/JS-based frontend for most user interactions.
- *Scheduler*: A scheduler is responsible for evaluating dependencies between notebook cells and re-executing cells that are out-of-date (whether because the cell was updated or one of its inputs changed in a new notebook version).
- *Datastore*: Structured data (dataframes) and simple unstructured data (blobs) are stored in the Datastore layer.  In addition to keeping track of this state, the datastore layer is responsible for managing fine-grained provenance relationships between data elements, and profiling dataset state.
- *Filestore*: Vizier uses a file storage layer to manage large unstructured data.

There are two versions of Vizier under development: Scala and Python.  Their architectures are related but different:

## Vizier-Scala

[Vizier-Scala](https://github.com/VizierDB/vizier-scala) is a pure scala implementation of the Vizier API.  

- *UI*: Vizier-Scala uses [Web-UI](https://github.com/VizierDB/web-ui), a React application, as its UI layer. It relies on an underlying REST/HATEOAS API.
- *API Layer*: The API layer is implemented directly in [Vizier-Scala](https://github.com/VizierDB/vizier-scala) itself.  Notable elements include:
   - The [Vizier API](https://github.com/VizierDB/vizier-scala/blob/master/src/main/scala/info/vizierdb/VizierAPI.scala) object manages the API layer, including spinning up a Jetty server to host it
   - The [api](https://github.com/VizierDB/vizier-scala/tree/master/src/main/scala/info/vizierdb/api) package contains handlers for every API call
   - The [routes file](https://github.com/VizierDB/vizier-scala/blob/master/src/main/resources/vizier-routes.txt) specifies all API routes
   - The [api.servlet](https://github.com/VizierDB/vizier-scala/tree/master/src/main/scala/info/vizierdb/api/servlet) package contains the servlets implementing the API.
   - The [catalog](https://github.com/VizierDB/vizier-scala/tree/master/src/main/scala/info/vizierdb/catalog) package implements the API's state model.
- *Scheduler*: The Scheduler is implemented directly in [Vizier-Scala](https://github.com/VizierDB/vizier-scala) itself, and in particular in the [viztrails](https://github.com/VizierDB/vizier-scala/tree/master/src/main/scala/info/vizierdb/viztrails) package.  Notable elements include:
   - The [Scheduler](https://github.com/VizierDB/vizier-scala/blob/master/src/main/scala/info/vizierdb/viztrails/Scheduler.scala) object manages workflow state, and the workflow execution lifecycle.
   - The [Provenance](https://github.com/VizierDB/vizier-scala/blob/master/src/main/scala/info/vizierdb/viztrails/Provenance.scala) object contains methods for determining inter-cell dependencies and managing cell states.
- *Datastore*: The Datastore is implemented by [Mimir](https://github.com/UBOdin/mimir-api) as a layer over [Apache Spark](https://github.com/apache/spark/) supplemented with [Mimir's Caveats](https://github.com/UBOdin/mimir-caveats) package, Notable elements of the datastore include:
   - The [Catalog](https://github.com/UBOdin/mimir-api/blob/master/src/main/scala/org/mimirdb/data/Catalog.scala) maintains a record of all existing dataframes and persists a record of how to reconstruct them.
   - The [api.request](https://github.com/UBOdin/mimir-api/tree/master/src/main/scala/org/mimirdb/api/request) package provides a fixed API to access Datastore functionality.
- *Filestore*: The Filestore is implemented directly in [Vizier-Scala](https://github.com/VizierDB/vizier-scala) itself in the [Filestore](https://github.com/VizierDB/vizier-scala/blob/master/src/main/scala/info/vizierdb/filestore/Filestore.scala) object.  
   - The [Mimir API](https://github.com/UBOdin/mimir-api) maintains its own filestore

At present, Vizier-Scala's filestore is limited to the local filesystem.  Our goal is to eventually merge the Mimir API into Vizier itself, which will allow the filestore to work over HDFS and S3 as well.

#### Mimir
[Mimir](https://github.com/UBOdin/mimir-caveats) is a system for tracking caveats and provenance of SQL queries. Any request for declarative access to a dataaset from the workflow layer goes through Mimir which uses Spark for storage and execution of data flows. Mimir also implements lenses, the data curation operations build into Vizier.

## Vizier-Python

[Web API-Async](https://github.com/VizierDB/web-api-async) is a pure python implementation of the Vizier API.  

- *UI*: Web API-Async uses [Web-UI](https://github.com/VizierDB/web-ui), a React application, as its UI layer. It relies on an underlying REST/HATEOAS API.
- *API Layer*: The API layer is implemented directly in [Web API-Async](https://github.com/VizierDB/web-api-async) itself.  Notable elements include:
    - The [api.webservice.server](https://github.com/VizierDB/web-api-async/blob/master/vizier/api/webservice/server.py) module implements the API itself.
    - The [api.webservice](https://github.com/VizierDB/web-api-async/tree/master/vizier/api/webservice) module contains packages that implement accessors for the various state.
    - The [viztrail](https://github.com/VizierDB/web-api-async/tree/master/vizier/viztrail) module implements the API's state model 
- *Scheduler*: The Scheduler is implemented directly in [Web API-Async](https://github.com/VizierDB/web-api-async) itself.  Notable elements include:
    - The [engine](https://github.com/VizierDB/web-api-async/tree/master/vizier/engine) module contains the scheduler's execution logic.
    - The [viztrail.module.provenance](https://github.com/VizierDB/web-api-async/blob/master/vizier/viztrail/module/provenance.py) module contains logic for determining inter-cell dependencies and figuring out which cells to run when.
- *Datastore*: Web API-Async has a modular data store implementation defined in the [datastore](https://github.com/VizierDB/web-api-async/tree/master/vizier/datastore) package.  Three implementations exist:
    - [fs](https://github.com/VizierDB/web-api-async/tree/master/vizier/datastore/fs): A simple filesystem-based datastore that uses CSV files for tables.  Used mostly for debugging.
    - [histore](https://github.com/VizierDB/web-api-async/tree/master/vizier/datastore/histore): A datastore based on the [histore](https://pypi.org/project/histore/) versioned dataset toolkit.
    - [mimir](https://github.com/VizierDB/web-api-async/tree/master/vizier/datastore/mimir): The Mimir datastore used in Vizier-Scala.
- *Filestore*: Web API-Async has a modular file store implementation defined in the [filestore](https://github.com/VizierDB/web-api-async/tree/master/vizier/filestore) package.  One implementation exists:
    - [fs](https://github.com/VizierDB/web-api-async/tree/master/vizier/filestore/fs): A simple filesystem-based file store.
