In order to build LAC, Java (1.8+) has been used and it also makes use of Maven to install all the dependencies. Thus, the first step to build LAC is to install Java JDK (1.8+).

-   GNU-Linux. In this operating system Java could be installed using openjdk package. For Debian based systems, it could be installed using its package manager as follows.

    ``` {.bash language="bash" numbers="none"}
     # apt update && apt install openjdk-8-jdk
    ```

    Likewise, for Fedora based systems, it could be installed running the following command.

    ``` {.bash language="bash" numbers="none"}
     # yum install java-1.8.0-openjdk
    ```

-   MAC OS X. Java could be easily installed using Homebrew. As Java is not open source, _cask_ has to be installed to be used together with Homebrew.

    ``` {.bash language="bash" numbers="none"}
     # brew tap caskroom/cask
    ```

    Once _cask_ has been successfully installed, Java could be installed using _brew cask_ running the following command.

    ``` {.bash language="bash" numbers="none"}
     # brew cask install caskroom/versions/java8
    ```


-   Windows. Installer for Java are available at the oracle website
    (<https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html>).
    In this website all the versions could be found. For more detailled instructions on how to download, and figures of the whole steps see [Manual (Section 2.2)](https://github.com/kdis-lab/lac/blob/main/doc/manual.pdf).
    After that, an environment variable has to be created, where the _JAVA\_HOME_ environment variable has to be created with the path of the installation.


Installation could be checked running the following command, it should be noted that at least version 1.8 should be returned.

``` {.bash language="bash" numbers="none"}
 $ java -version
 openjdk version "1.8.0_212"
 OpenJDK Runtime Environment (build 1.8.0_212-8u212-b03-2~deb9u1-b03)
 OpenJDK 64-Bit Server VM (build 25.212-b03, mixed mode)
```

Once Java has been successfully installed, Maven need to be installed to manage all the dependencies of LAC.

-   GNU-Linux. It could be installed using the package manager of your
    distribution. For debian based system it could be installed running.

    ``` {.bash language="bash" numbers="none"}
     # apt update && apt install maven
    ```

    Likewise, it could be installed on Fedora based systems using yum.

    ``` {.bash language="bash" numbers="none"}
     # yum install maven
    ```

-   MAC OS X. Maven could be easily installed using Homebrew running the following command.

    ``` {.bash language="bash" numbers="none"}
     # brew install maven
    ```

-   Windows. It could be downloaded from the official website of Maven at <https://maven.apache.org/download.cgi>. Once Maven is downloaded, ZIP archive has to be extracted on the
    directory of installation. For instance, in this tutorial it is installed on _C:\\apache-maven_, drive letter may change in your system. After extracting, an environment variable has to be created.
    Environment variable could be created as it was previously described for _JAVA_HOME_. For this particular case, the _M2_HOME_ environment variable has to be created with the path of the installation. To end this step, _PATH_ variable has to be edited to add the directory of binaries of maven, that is, _;C:\\apache-maven\\bin_. It should be noted that a _;_ character has been added at the beginning to separate among values in this _PATH_ variable. [Manual (Section 2.2)](https://github.com/kdis-lab/lac/blob/main/doc/manual.pdf) shows a more detailed and graphic of these steps. 

Once, both Java and Maven are successfully installed LAC could be built. In this sense, being in the path of the previously downloaded code, maven has to be run to download all the dependencies of LAC as follows.

``` {.bash language="bash" numbers="none"}
 $ mvn install
```

When all the dependencies have been downloaded, JAR could be built. Maven is already configured to include all the dependencies on the JAR, in that way LAC is totally self-contained. In order to build the JAR of LAC, the following command has to be run. It will create a JAR file at
_target/lac-0.2.0.jar_

``` {.bash language="bash" numbers="none"}
 $ mvn package
```

No additional installation is required, as the JAR is totally self-contained. JAR could also be moved between computers without any compatibility issue.
