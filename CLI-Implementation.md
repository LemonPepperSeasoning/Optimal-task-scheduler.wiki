# CLI implementation

## Main package: cli
## Description:
The role of this package, cli is to parse the command line input from the user and run the commands into the io package.


## Classes:
### CLIParser: 
This class reads in the arguments given to the command line and builds a CLIConfig object and throw the ParserException when an error occurs.

### CLIConfig:
This is the configuration builder - default or additional options included for number of cores and processor and names of files. 

### PhraserException:
This class handles the exceptions thrown by CLIParser.

### CLIRunner:
This class was used to test the inputs from the command line for CLIParser.


## Possible Libraries explored:

-Apache Common Library
-Picocli
