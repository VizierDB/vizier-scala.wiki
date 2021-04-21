## Setup

These instructions were tested on Linux Mint 19, Debian Bullseye, and Ubuntu 20.04 LTS, and should be viable for any ubuntu/debian based distribution of Linux.

<!-- #### Install Java -->

<!-- You need to make sure that you have a compatible Java version-->

<!-- ```sh -->
<!-- ``` -->


#### Install pyenv and python3

See instructions [here](https://github.com/pyenv/pyenv), plus installing libraries for bd2, sqlite3, and readline.
```sh
sudo apt install libbz2-dev libsqlite3-dev libreadline-dev
git clone https://github.com/pyenv/pyenv.git ~/.pyenv
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.bashrc
source ~/.bashrc
pyenv install 3.7.4
```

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


#### Install yarn

Follow the instructions here: https://classic.yarnpkg.com/en/docs/install

## Install Vizier Stack

Run these commands in the working directory where you plan to edit Vizier.

#### Install and run Mimir v2

See instructions [here](https://github.com/UBOdin/mimir).  Make sure SBT is installed and on your path.
```sh
git clone https://github.com/UBOdin/mimir-caveats.git
cd mimir-caveats
sbt publishLocal
cd ..
git clone https://github.com/UBOdin/mimir-api.git
cd mimir-api
sbt compile
```

Run Mimir-Vizier with
```sh
sbt run
```

You can test that the Mimir server is running with:
```sh
curl http://localhost:8089
```

##### Other Useful Hints for Scala Development
* SBT can be painfully slow.  Just type `sbt` to get into interactive mode... it's a bit faster.
* If that's not fast enough, try [bloop](https://scalacenter.github.io/bloop/).  It requires a little more setup, but makes compiling a lot smoother.
* [Scala Metals](https://scalameta.org/metals/) integrates nicely with most popular Code Editors and IDEs.


#### Install, Configure, and Build Vizier-UI

See instructions [here](https://test-vizier-db.readthedocs.io/en/latest/install.html#install-manually).
```sh
cd web-api-async
git clone https://github.com/VizierDB/web-ui
cd web-ui
yarn install
```

Most UI configuration is in the file `public/env.js`.  The key thing to edit is the API URL, which should point at wherever the API server is being hosted.  The configuration listed above would place it here:
```sh
  API_URL: 'http://localhost:5000/vizier-db/api/v1/'
```

Build the UI:
```sh
yarn build
```

#### Install and run Vizier-API

See instructions [here](https://test-vizier-db.readthedocs.io/en/latest/install.html#install-manually) and [here](https://github.com/VizierDB/web-api-async).
```sh
git clone https://github.com/VizierDB/web-api-async.git --branch mimir-api-integration
cd web-api-async
pyenv local 3.7.4
pip install wheel
pip install git+https://github.com/VizierDB/Vistrails.git
pip install -r requirements.txt
pip install -e .
```

To start vizier in development mode, make sure that `mimir-api`, `web-ui`, and `web-api-async` are all in the same directory, and run the following from the `web-api-async` directory.
```
$> ./tools/vizier devmimir devui
```

```sh
curl http://localhost:5000
```

You should now be able to connect to the Vizier UI at http://localhost:5000/vizier-db/api/v1/web-ui/vizier-db
