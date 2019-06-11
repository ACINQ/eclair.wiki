Starting with version 0.3, the `.exe` Windows installer has been removed. Windows users must now run the eclair `jar` file manually. 

If you still want the "executable" eclair goodie, follow the instructions below:

* [Download and install Java 11](https://adoptopenjdk.net/?variant=openjdk11&jvmVariant=hotspot) with OpenJDK
* Get the `eclair-node-gui-<version>.jar` file from our [release page](https://github.com/ACINQ/eclair/releases) and put it somewhere on your disk
* Create a `run-eclair.bat` file somewhere on your disk, with the following content:

```bat
start /B javaw -Declair.datadir=C:\path\to\node\datadir -jar C:\path\to\eclair-node-gui-0.3-2a89cf7.jar
```

* Replace the `C:\path\to\...` sections with the correct values for your system.

  **Note** By default, the node datadir is `C:\Users\your_name\.eclair`.

* You can now run eclair by executing this `bat` file. 