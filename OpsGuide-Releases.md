## Release Artifacts

#### Maven
The standard JAR artifact distribution mechanic.  We maintain a maven repository at https://maven.mimirdb.info to which everything is published.  Specifically, jars need to be published for:

1. UBOdin/mimir-caveats
2. UBOdin/mimir-api
3. VizierDB/vizier-scala

Maven jars are versioned based on the version numbers in the `build.sbt` files of the respective repositories.  During normal development, these should be at a `-SNAPSHOT` version (unless no changes have been made since the last Vizier release).  The release procedure for each individual repository is:

1. Remove the -SNAPSHOT marker and commit the version branch
2. Approve the pull request to merge the version branch into master
3. Locally pull the new master branch
4. `sbt test` (already done automatically, but let's be extra safe)
5. Push master to GitLab
6. Await the "Success" email
7. Add a version tag
8. If a new version branch does not exist, create one and add the -SNAPSHOT marker for the next version.

(Several of these steps can/should be automated)

In general, make sure to release the repositories above **in-order**.  e.g., the Vizier release will fail if the corresponding Mimir-API release has not been published yet.

#### Bootstrap Launcher
[Coursier](https://get-coursier.io/docs/cli-bootstrap) provides a bootstrap script, a small file containing the Coursier resolver that will fetch Vizier and its dependencies and run them.  The bootstrap file needs to be re-generated for each Vizier release.  GitLab takes care of this automatically during the release process for vizier-scala.

#### Coursier Manifest
[Coursier](https://get-coursier.io/docs/cli-bootstrap) provides a way to install files based on a small manifest file located at https://vizierdb.info/coursier.json  This file needs to be re-generated for each Vizier release.  GitLab takes care of this automatically during the release process for vizier-scala.

#### Docker

TBD