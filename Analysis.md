# cross_val.lua  
Loads networks from checkpoint and propagates simulated trajectories in order to analyze the performance of the networks.  
Goes through all ten folds of cross validation and outputs a csv file for each containing the propagated trajectories from each fold.

# error.py  
Script for computing RMSE, negative state value calculations, jerk sign inversion calculations, and KL divergence.  
* RMSE computed on speed and acceleration predictions  
* Negative state value frequency computed for speed and headway distance  
* Jerk sign inversion in simulated trajectories compared to true trajectories  
* KL divergence used to compare distributions of speed, acceleration, jerk, and inverse time-to-collision (TTCi) of simulated trajectories with those of true trajectories.