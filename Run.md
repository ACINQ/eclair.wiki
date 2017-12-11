For the Windows autoinstall version, running your node is pretty straightforward. The following instructions will assume that you are using a **manual installation**, i.e you are using the JAR file.

## Basic usage

Go to the folder containing the Eclair JAR file and run the following command:

```shell
# Without a user interface
java -jar eclair-node-<version>.jar

# With a User Interface
java -jar eclair-node-gui-<version>.jar
```
This will start your node with the basic configuration, its data directory pointing to `~/.eclair`. This data directory or `datadir` is the folder where eclair stores all its data, such as its configuration, the output logs, the database file...

## Run with advanced options

For advanced use cases you can change the way the eclair node is started through Java environment variables. Most users won't need this and can skip this section. If you simply want to change your node's internal configuration, please see the [Configure](https://github.com/ACINQ/eclair/wiki/Configure) page.

For users with the autoinstall version, you can set Java parameter by right clicking on the Eclair shortcut and add the parameter at the end of the target input field.

#### Run Eclair GUI in headless mode

You can run a GUI version of eclair without the GUI by providing the `eclair.headless` parameter.

```shell
# Headless mode with the GUI JaR
java -jar eclair-node-gui-<version>.jar -Declair.headless
```

#### Change the data directory

The default data directory is `~/.eclair`. You can change this with the `eclair.datadir` parameter.

```shell
java -jar eclair-node-<version>.jar -Declair.datadir="/path/to/custom/eclair/data/folder"
```

#### Run several instances of Eclair on the same host

If you want to run several instance of eclair on the same machine, you'll have to use a separate `datadir` for each node. Use the `eclair.datadir` parameter as seen above.

You'll also have to use different ports for each running instance of Eclair. To do so, please take a look at the [Configure](https://github.com/ACINQ/eclair/wiki/Configure) page.

#### Print to stdout when running

If you wish to log in the console in addition to `eclair.log`, add the `eclair.printToConsole` parameter. In addition,
eclair logs are found in the `datadir` directory, in the `eclair.log` file.

## Docker

Up-to-date Dockerfile images are available on Docker Hub for a **dockerized eclair-node**.

Basic usage:

```bash
docker run -ti --rm acinq\eclair
```

You can use the JAVA_OPTS environment variable to set arguments to eclair-node:

```bash
$ docker run -ti --rm -e "JAVA_OPTS=-Xmx512m -Declair.api.binding-ip=0.0.0.0 -Declair.node-alias=node-pm -Declair.printToConsole" acinq\eclair
```

If you want to persist the data directory, you can share a volume on your host with the -v argument: 

```bash
$ docker run -ti --rm -v "/path_on_host:/data" -e "JAVA_OPTS=..." acinq\eclair
```