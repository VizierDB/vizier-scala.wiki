## Release Artifacts

#### Maven
The standard JAR artifact distribution mechanic.  We maintain a maven repository at https://maven.mimirdb.info to which everything is published.  Specifically, jars need to be published for:

1. UBOdin/mimir-caveats
2. UBOdin/mimir-api
3. VizierDB/vizier-scala

Maven jars are versioned based on the version numbers in the `build.sbt` files of the respective repositories.  During normal development, these should be at a `-SNAPSHOT` version (unless no changes have been made since the last Vizier release).  The release procedure for each individual repository is:

1. Run `python scripts/fix_copyrights.py` (VizierDB/vizier-scala only)
2. Remove the -SNAPSHOT marker and commit the version branch
3. Approve the pull request to merge the version branch into master
4. Locally pull the new master branch
5. `sbt test` (already done automatically, but let's be extra safe)
6. Push master to GitLab
7. Await the "Success" email
8. Add a version tag
9. If a new version branch does not exist, create one and add the -SNAPSHOT marker for the next version.

(Several of these steps can/should be automated)

In general, make sure to release the repositories above **in-order**.  e.g., the Vizier release will fail if the corresponding Mimir-API release has not been published yet.

#### Bootstrap Launcher
[Coursier](https://get-coursier.io/docs/cli-bootstrap) provides a bootstrap script, a small file containing the Coursier resolver that will fetch Vizier and its dependencies and run them.  The bootstrap file needs to be re-generated for each Vizier release.  GitLab takes care of this automatically during the release process for vizier-scala.

#### Coursier Manifest
[Coursier](https://get-coursier.io/docs/cli-bootstrap) provides a way to install files based on a small manifest file located at https://vizierdb.info/coursier.json  This file needs to be re-generated for each Vizier release.  GitLab takes care of this automatically during the release process for vizier-scala.

#### Docker

```
sbt checkout
bash 'cd upstream/docker;git pull'
python3 script/build_docker.py # may require a sudo; `usermod -aG docker` if so
```

## Version Management Guidelines

#### Version Numbering Conventions
Version numbering conventions are as follows:
* Bump by 0.0.1: **bugfix version** (Bugfixes for a stable release; No new features)
* Bump by 0.1.0: **minor version** (New features; No API breaks)
* Bump by 1.0.0: **major version** (Something that could break an API/is not backwards compatible.  Avoid if possible, and always provide a migration path for old data)

#### Milestone Categories

Version milestones on the bug tracker should fall into one of the following categories:

* **Stable**: This version has been tested extensively and is ready for production use.  New tickets **must** be flagged *Bug*.  
* **Testing**: Development on this version has been completed, but it may not be ready for production use.  New tickets **must** be flagged *Bug*. At most one version should be in this state at a time.
* **Development**: This version is currently being developed.  No new tickets unless flagged *Bug* or accompanied by a pull request.  At most one version should be in this state at a time.
* **Next**: Development on this version has not yet started.

#### Other Notes
1. At most **one** significant internal change/rewrite/rengineering effort per minor version.  Try to balance significant internal changes with low-hanging fruit features and bugfixes.
