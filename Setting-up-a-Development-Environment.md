## Setup

These instructions were tested on Linux Mint 19, Debian Bullseye, and Ubuntu 20.04 LTS, and should be viable for any ubuntu/debian based distribution of Linux.

<!-- #### Install Java -->

<!-- You need to make sure that you have a compatible Java version-->

<!-- ```sh -->
<!-- ``` -->


#### Install pyenv and python3

See instructions [here](https://github.com/pyenv/pyenv), plus installing libraries for bz2, sqlite3, and readline.
```sh
sudo apt install libbz2-dev libsqlite3-dev libreadline-dev
git clone https://github.com/pyenv/pyenv.git ~/.pyenv
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bashrc
source ~/.bashrc
pyenv install 3.7.4
```

PyEnv maintains a [common build problems](https://github.com/pyenv/pyenv/wiki/Common-build-problems) page with guidance on how to resolve issues during this step.

#### Install sbt

See instructions [here](https://www.scala-sbt.org/download.html).  The following commands install SBT in `/opt/sbt`.
```sh
apt install scala
if [ ! -d /opt ] ; then sudo mkdir /opt; fi
curl -OL https://piccolo.link/sbt-1.3.13.tgz
sudo tar -C /opt -zxvf sbt-1.3.13.tgz
echo 'export PATH="$PATH:/opt/sbt/bin"' >> ~/.bashrc
export PATH="$PATH:/opt/sbt/bin"
```


#### Clone Vizier

The following commands checkout vizier and its python dependencies

```sh
git clone https://github.com/VizierDB/vizier-scala.git -b v1.2
cd vizier-scala
pip3 install -r src/main/resources/requirements.txt
```

#### Upstream Dependencies

If you plan to do any development work with upstream packages (Mimir, Caveats, and/or the UI), check these out now as well. **Note that this only works if you have ssh access to your github account and will fail silently otherwise. If checkout fails to checkout git repositories into `./upstream`, then make sure that you register an ssh key with your github account.**

```sh
cd vizier-scala # adjust path as needed
sbt checkout
```

#### Other Useful Hints for Scala Development
* SBT can be painfully slow.  Just type `sbt` to get into interactive mode... it's a bit faster.
* If that's not fast enough, try [bloop](https://scalacenter.github.io/bloop/).  It requires a little more setup, but makes compiling a lot smoother.
* [Scala Metals](https://scalameta.org/metals/) integrates nicely with most popular Code Editors and IDEs.

## Run Vizier
Run Vizier with
```sh
sbt run
```
You should now be able to connect to the Vizier UI at http://localhost:5000

## Developing the Vizier-UI

Vizier has a prebuilt/optimized copy of the React app internally.  To make changes without going through repeated build cycles, you'll want to use React's development server.  Start by installing yarn following the instructions here: https://classic.yarnpkg.com/en/docs/install

Next, make sure the UI repository is checked out and download yarn dependencies.

```sh
cd vizier-scala # adjust path as needed
sbt checkout
cd upstream/ui
yarn install
```
(you only need to do this once)

CORS restrictions default to only allowing Javascript connections back to the same host that provided the javascript.  To use React's development server along with Vizier, you'll need to start Vizier without these restrictions enabled.  In one shell (terminal window) run:
```sh
cd vizier-scala # adjust path as needed
sbt run -- --connect-from-any-host
```
(If you're using `sbt` in interactive mode, you won't need the `--`s.  Just use `run --connect-from-any-host)

Then start the React development server in another shell:
```sh
cd vizier-scala/upstream/ui # adjust path as needed
yarn start
```
The UI will automatically open in your browser.

###### Deploying the new UI

To rebuild the UI and deploy it into the Vizier source tree, run the following script:
```sh
cd vizier-scala # adjust path as needed
python3 scripts/build_ui.py
```
