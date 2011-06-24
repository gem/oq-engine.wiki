## New features

1. Implement the hazard **uniform hazard spectrum** calculator i.e. a calculator that computes spectral acceleration/velocity/displacement values for a number of periods with a specified probability of exceedance in a given time period.

## Introduction

The uniform hazard spectrum (UHS) is a critical output from probabilistic seismic hazard analysis, and is needed for most engineering applications and many seismic risk analyses. The UHS corresponds to the levels of ground motion with an equal probability of being exceeded in a time period T for a set of user defined spectral acceleration values. The output may resemble that shown in below. To generate a UHS, the hazard calculation must be repeated for each spectral period, i.e. the probability of exceeding the level of spectral acceleration at one period is conditionally independent on the probability of exceeding ground motion at every other period.


## Assumptions

* The spectral periods can be found either directly, or via interpolation, from the selected GMPE(s).
* For each event in the earthquake rupture forecast, the vector of ground motion values corresponding to the selected spectral periods can be retrieved from the calculation

## Design

The UHS can be implemented in two possible ways:

1. The full PSHA calculation is performed independently for each spectral period defined by the user. The results are then aggregated into the UHS at the end of the calculation

2. For each event in the earthquake rupture forecast, the corresponding ground motion for all of the user defined spectral periods is calculated, and the probability calculations performed at each stage.

The latter of the two methods is preferred in this instance. It is anticipated that this approach is the more efficient. In addition, for risk calculation methodologies such as the capacity spectrum method or displacement-based earthquake loss estimation, it is necessary to define the response spectrum corresponding to each event in turn. This also ensures consistency in the calculation and implementation of spectral accelerations between the classical PSHA and the stochastic event-based hazard calculator.

Each GMPE implemented within the hazard engine defines the model coefficients for a fixed set of spectral periods. However, the selected spectral periods are not consistent for all the GMPEs, nor will they necessarily correspond to the spectral periods defined by the user. Consequently, interpolation will be needed to allow for calculation of the UHS for the user-defined spectral periods. 

## User Stories

*  Update the configuration file input to allow the user to define a vector of intensity measures
*  Interpolate IML from GMPE periods to user-specified periods
*  Develop UI interface to view UHS plot (similar to Figure) for site
*  Parse spectrum from each event into risk calculator



Back to [[Blueprints|BluePrints]]