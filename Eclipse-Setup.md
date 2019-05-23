In order to develop the video library using the [Eclipse IDE](https://www.eclipse.org/ide/), you need to follow these steps:

### I - Setting up Processing

Since we only require [processing](https://github.com/processing/processing) as a dependency, perform a shallow clone of the processing repo and build it by running ant in the processing/build folder, as detailed in the [build instructions for Processing](https://github.com/processing/processing/wiki/Build-Instructions):

```git clone https://github.com/processing/processing.git --depth 1``` 

### II - Import processing-core project into Eclipse

1. Import the Processing repo into Eclipse:
_Import > Projects from Git > Existing local repository > Select Processing folder > Import existing eclipse project_
2. Select processing-core
