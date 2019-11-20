LAC provides a complete suite of tests to guarantee that all the features are correctly working. jUnit and mockito have been used to create those tests.

In order to run the tests, LAC has to be [downloaded in your computer](https://github.com/kdis-lab/lac/wiki/Downloading-LAC), and both Maven and Java (v1.8+) has to be also installed](https://github.com/kdis-lab/lac/wiki/Building-LAC). The first step is to install all the dependencies required to run tests, running:

```bash
$ mvn install
```

This command will install all the dependencies and then the tests will be run. The next time that tests have to be run, the following command could be used:

```bash
$ mvn test
```