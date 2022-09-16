## Install Prerequisites

### Ubuntu

```bash
sudo apt install python3 python3-pip openjdk-8-jre xdg-utils
pip3 install setuptools wheel
```

* If `openjdk-8-jre` is not available, you can use `openjdk-11-jre`
* If `xdg-utils` is not available in your distribution, you may get an error when launching vizier and will need to manually open the provided URL in a browser, but it is not critical.

### macOS

For best results install [Java JDK-8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).  If you have a later JDK installed, you'll get an IllegalAccessException warning on startup, and Apache Arrow support will not work.

##### With Homebrew
```bash
brew install python 
pip3 install setuptools wheel
```

##### With MacPorts
```bash
sudo port install py37-pip
pip3 install setuptools wheel
```

### Windows 10
[Enable Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

[Install bash](https://www.microsoft.com/en-us/p/ubuntu/9nblggh4msv6?activetab=pivot:overviewtab)
```bash
sudo apt install python3 openjdk-8-jre-headless
ln -s /usr/bin/python3 /usr/local/bin/python
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py
```
-----

## Install Vizier

#### Using [coursier](https://get-coursier.io/)
```bash
coursier install vizier --channel https://vizierdb.info/coursier.json
```
You may need to add your user bin directory (typically `~/.local/bin`) to your `PATH` environment variable

#### Or using Bootstrap
```bash
wget https://maven.mimirdb.info/info/vizierdb/vizier
chmod +x vizier
if [ -d /usr/local/bin ] ; then sudo cp vizier /usr/local/bin/vizier; else sudo cp vizier /usr/bin/vizier; fi
```
(The last line installs vizier into `/usr/local/bin` if it exists and `/usr/bin` otherwise.  Adjust the last line as needed if you prefer your binaries elsewhere)

## Run
```bash
vizier
```

-----

## FAQ

#### How do I uninstall Vizier?
```bash
coursier uninstall vizier
rm -r ~/.cache/coursier
```

#### Why don't you fully support Java 11?

Spark, which we use for most data processing, [has only limited support for Java JRE 9 or later](https://issues.apache.org/jira/browse/SPARK-24417).  Vizier is generally usable on Java9+, with a few exceptions (Tested on Java 11):
- Apache Arrow support in Python (i.e., Pandas/Vizier integration via `vizierdb.get_dataframe`) does not work in Java 9+
- Running on a v9+ JVM, Vizier dumps out an `IllegalArgumentException`.  This is just a warning, you can continue to use Vizier normally.

If necessary, you can download Java JRE 8 from [here](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).  Note that Java does allow you to have multiple JREs installed at the same time by setting the `JAVA_HOME` environment variable.

#### ~Why don't you support Python 3?~

~We're [working on it](https://github.com/VizierDB/web-api-async/issues/5).~

#### I get a bunch of goop saying "java.lang.IllegalArgumentException"

Spark [has limited support for Java JRE 9 or later](https://issues.apache.org/jira/browse/SPARK-24417).  This message is only a warning and can usually be ignored, however see above as to why we do not support Java 11.

#### I can't connect to Vizier when running under WSL 2

[WSL2 runs a separate TCP stack](https://github.com/microsoft/WSL/issues/4150) that is NAT-bridged to the main windows environment. See [here](https://github.com/microsoft/WSL/issues/4150#issuecomment-504209723) for a possible workaround (make sure to include port `5000` in the list in the script).
