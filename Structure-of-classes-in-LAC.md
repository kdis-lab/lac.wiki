LAC is formed by a couple packages, where each one has its own
responsibility. Next figure shows the class diagram for LAC.

![Class diagram for LAC](https://i.ibb.co/7gZmCr2/lac.jpg)

-   [*lac.algorithms*](https://github.com/kdis-lab/lac/tree/main/src/main/java/lac/algorithms) includes the base classes for all the algorithms,
    and one package for each algorithm. Each algorithm is contained in
    one package with the same name as the algorithm. For example,
    considering the [CBA](https://github.com/kdis-lab/lac/tree/main/src/main/java/lac/algorithms/cba) algorithm, the name of the package must
    be _lac.algorithms.cba_. It also contains three important classes:
    _1)_ _Rule_ used to represent each obtained rule; _2)_ _Classifier_,
    is the parent class representing a classifier, it contains logic for
    both to save the set of rules and to predict unseen examples by
    means of the previous rules, and each algorithm should implement it;
    _3)_ _Algorithm_, is the parent class representing an algorithm,
    each algorithm should implement it and it contains the logic to
    transform from a training dataset to a set of rules.

-   [*lac.data*](https://github.com/kdis-lab/lac/tree/main/src/main/java/lac/data) includes several classes to represent the data, and one
    class for each format of input file. _ArrfDataset_ enables to run
    LAC on Arff format, _DatDataset_ contains the logic for the KEEL
    format, and in the same way _CsvDataset_ contains the logic for the
    CSV format. _Attribute_ contains some basic logic to work with the
    attributes contained into the dataset, for instance to determine the
    type or the possible values. Finally, _Dataset_ is the base class
    from which inherits each type of dataset.

-   [*lac.metrics*](https://github.com/kdis-lab/lac/tree/main/src/main/java/lac/metrics) includes all the metrics to quantify the quality of
    the solutions. The following measures are supported: *accuracy,
    cohen's kappa, recall, precision, f-measure*, number of rules and
    average number of attributes per rule. _ConfusionMatrix_ implements
    an efficient confusion matrix to calculate all the aforementioned
    measures.

-   [*lac.reports*](https://github.com/kdis-lab/lac/tree/main/src/main/java/lac/reports) provides reports to show different results of the
    algorithms. _MetricsReport_ calculates all the possible metric
    supported by LAC. _KlassReport_ shows both the predicted and real
    class in training and test phases. Finally, _ClassifierReport_
    enables to obtain all the rules forming the final classifier.

-   [*lac.runner*](https://github.com/kdis-lab/lac/tree/main/src/main/java/lac/runner) provides a framework to automate and parallelize the
    experimental studies. _YamlConfig_ contains the logic to read
    configuration files in YML format. _ConfigExecution_ is used to
    represent each configured execution. _Runner_ runs each
    _ConfigExecution_ in a parallel or sequential way.

-   [*lac.utils*](https://github.com/kdis-lab/lac/tree/main/src/main/java/lac/utils) includes some extra and useful methods to work with rule
    sets.
