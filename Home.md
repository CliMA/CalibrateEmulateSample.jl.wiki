# Calibrate-Emulate-Sample 

## Purpose
Construct a registered (?) package for black-box uncertainty quantification of parameters in noisy, expensive and non-differentiable models.

### Short term
- Refactor the code with better data structures as detailed below
- Separate out `Calibrate` into `EnsembleKalmanProcesses.jl` and have `CalibrateEmulateSample.jl` depend upon this
- Explore an end-to-end example

### Longer term
- Working with user model instability. (We could also do nothing here, I'm not a fan of modifying priors, but perhaps it needs to be done)
- Public Availability? 
- Explore examples from CliMA users to aid development, 
- Build example use-case library from CliMA applications?)
- Documentation goals (i recall this good [talk](https://www.youtube.com/watch?v=t4vKPhjcMZg) in particular that Simon referenced a while back on Slack. We could get some flavour from here perhaps to break down the task - or learn from CliMA experience people have )

### Current Points of action (Assignee), 23 Nov
1. Refactor: ParameterDistributions (Ollie/Melanie)
2. Refactor: DataStorage (Jake)
3. Refactor: Priors to include joint distributions (Ollie/Melanie)
4. Working Example: Investigate a simple CliMA-based example (Ignacio/Mike) 
5. Refactor: Move Calibration to EnsembleKalmanProcesses.jl (-)
6. Refactor:Interface with EnsembleKalmanProcesses.jl (-)

## 5 Latest features / Developments ([writing a good PR](https://medium.com/@hugooodias/the-anatomy-of-a-perfect-pull-request-567382bb6067))
1. (PR #83) EKS bugfix, now runs with runtests.
2. 
3.
4.
5.

## To do's

# Functionality

## Overall Code structure
[Mind-map](https://miro.com/welcomeonboard/j4n8NPSihwQ3X7wjEH7kkitUi6I9deUa5veFV15dCndrTNRZkczGGyIviVjnuAhZ) form of project.

## Data Structures

Here we include the data structures we use in the project
### ParameterDistribution
    ParameterDistribution(...)

Module contains the additional functions

    set_distribution()
    get_distribution()
    sample_distribution()
    transform_real_to_dist()
    transform_dist_to_real()
    apply_units_to_real()

### ProcessedData Storage
    ProcessedData(...)
    
Module contains the additional functions

    set_data()
    get_data()
    set_parameters()
    get_parameters()
    data_mean()
    data_cov()

## Calibrate: Interface    

Here we include the interface with the `EnsembleKalmanProcesses.jl` [module](https://github.com/CliMA/EnsembleKalmanProcesses.jl).

    EnsembleKalmanProcessRuns(...)

The object contains `ProcessedData` objects (one for each iteration of EKP performed). 

### Workflow 1

    ModelInterface(...)

### Workflow 2

    ModelInterface(...)




## Emulate

    GPEmulator(...)

## Sample

    MCMC(...)

## Visualization:

This will be performed through the `vizCES.jl` [module](https://github.com/CliMA/VizCLIMA.jl)
## Docs(?)
