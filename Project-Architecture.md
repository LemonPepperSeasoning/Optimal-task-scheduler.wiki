The overall design of the project was dissected into multiple independent packages/modules for encapsulation. These modules work together to solve the scheduling problem, handling different responsibilities, yet working toward the same objective. Further analysis of these modules is given in their respective pages, found in the sidebar and below. There is also a short summary and UML diagram below.

# Packages

### [Algorithm](https://github.com/SoftEng306-2021/project-1-raspberry-spirits-15/wiki/Algorithm)
The algorithm module hosts all the algorithms used in this project: A star, Branch and Bound, Simplified Memory-Bounded A star. All algorithms have a schedule which all implement `Schedule`, which is a linked list implementation of the schedule, which is then passed to the `Solution`. Search space reduction is also implemented in this module, in classes such as `EquivalenceChecker`.

### [App (Frontend Visualization](https://github.com/SoftEng306-2021/project-1-raspberry-spirits-15/wiki/Frontend-Visualization)
The app module handles the frontend visualization, which was based on the model-view-controller model. `MainController` initializes the frontend components. `AlgoStats` receives the information from the backend algorithm classes and send the information to `Updater` which then sends it to `GanttChart` and `MainController` to be viewed.

### [CLI](https://github.com/SoftEng306-2021/project-1-raspberry-spirits-15/wiki/CLI-Implementation)
This module takes in the input dot file and commands from the interface line and execute them as required. There are several options which are parsed through `CLIParser` which also constructs a `CLIConfig` object that stores the information.

### Graph
The graph module is the interfaces and classes for the input `Graph`, `Node` and `Edge` which have to be processed and sorted for the algorithm module to process and find the optimal path.

### [IO (Input-Output)](https://github.com/SoftEng306-2021/project-1-raspberry-spirits-15/wiki/Input-Output)
The IO module has the responsibility of reading the input dot file graph using `GraphReader` as well as outputting the relevant output through `Writer`. The `Logger` records the statistics for the performance of different algorithms and outputs them to a csv file for documentation of the viability of different solutions.

### [Test (Testing)](https://github.com/SoftEng306-2021/project-1-raspberry-spirits-15/wiki/Testing)
The testing module handles all the unit tests and schedule checkers.

# UML Diagram

<a href="https://ibb.co/XkKw5zX"><img src="https://i.ibb.co/YT1rdt2/Class-Diagram.png" alt="Class-Diagram" border="0"></a>

