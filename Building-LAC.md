In order to build LAC, Java (1.8+) has been used and it also makes use of Maven to install all the dependencies. Thus, the first step to build LAC is to install Java JDK (1.8+) and Maven. Both steps are described in detail in [Manual (Section 2.2)](https://github.com/kdis-lab/lac/blob/main/doc/manual.pdf). Once, both Java and Maven are successfully installed LAC could be built. In this sense, being in the path of the previously downloaded code (see [How to download LAC](https://github.com/kdis-lab/lac/wiki/Downloading-LAC)), maven has to be run to download all the dependencies of LAC as follows.

``` {.bash language="bash" numbers="none"}
 $ mvn install
```

When all the dependencies have been downloaded, JAR could be built. Maven is already configured to include all the dependencies on the JAR, in that way LAC is totally self-contained. In order to build the JAR of LAC, the following command has to be run. It will create a JAR file at
_target/lac-0.2.0.jar_

``` {.bash language="bash" numbers="none"}
 $ mvn package
```

No additional installation is required, as the JAR is totally self-contained. JAR could also be moved between computers without any compatibility issue.
