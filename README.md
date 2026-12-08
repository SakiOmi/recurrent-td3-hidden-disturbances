# Rover simulation results supporting Table 3

Each row reports one trained policy's mean episodic return over 20 evaluation episodes. There are five training seeds (0-4) for each method and condition. To reproduce Table 3, group by method, training condition, and evaluation condition. Compute the mean and sample standard deviation across the five seed-level returns and round to two decimal places.

The first three columns of Table 3 use nominal AR(1) wheel slip at evaluation. The robustness columns use policies trained under the abstract disturbance. Nominal uses rho=0.95 and sigma=0.05, High variance uses rho=0.95 and sigma=0.10, Fast slip uses rho=0.90 and sigma=0.05, and Slow slip uses rho=0.98 and sigma=0.05. Condition names in the CSV match the manuscript.

This dataset covers Table 3 of the rover case study.

## Data license

`table3_rover_returns.csv` is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
