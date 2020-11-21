# Calibrate-Emulate-Sample 

## Goals

### Short term
 
### Longer term

## Latest 5 features / Developments
- (PR #83) EKS bugfix, now runs with runtests.
-
-
-
-

## To do's

# Functionality

## Overall Code structure
[Mind-map](https://miro.com/welcomeonboard/j4n8NPSihwQ3X7wjEH7kkitUi6I9deUa5veFV15dCndrTNRZkczGGyIviVjnuAhZ) form of project.

## Data Structures

Here we include the data structures we use in the project
### ParameterDistribution
    ParameterDistribution(...)

### ProcessedData Storage
    ProcessedData(...)

## Calibrate: Interface    

Here we include the interface with the `EnsembleKalmanProcesses.jl` [module](https://github.com/CliMA/EnsembleKalmanProcesses.jl).
### Workflow 1
    ModelInterface(...)

### Both Workflows
    EnsembleKalmanProcessRuns(...)

## Emulate: Objects
    GPEmulator(...)

## Sample:
    MCMC(...)

## Visualization:

This will be performed through the `vizCES.jl` [module](https://github.com/CliMA/VizCLIMA.jl)
## Docs(?)
