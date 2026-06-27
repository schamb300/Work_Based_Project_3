# Work_Based_Project_3
Colab Notebook for Work Based Project 3 DiD analysis of A&E Attendance data

# Overview
This repository contains the Google Colab notebook developed for Work Based Project 3.  The aim is to evaluate the Working for Wallacetown intervention is associated with a change in A&E attendances.
A synthetic dataset was used in this version for development.  The model is designed so that it can be used on the real NHS data in a secure environment. 

# What the Notebook Does
- The notebook carries out the following steps
- Imports and prepares A&E data
- Assigns treatment and control groups
- Creates post-intervention and DiD variables
- Produces exploratory plots to view trends
- Tests the Parallel Trends Assumption
- Runs DiD regression
- Carries out a Placebo test
- Generates regression summaries and charts

# Method summary
The model uses a standard Difference in Differences specification:
Attendance = β₀ + β₁(Treatment) + β₂(Post) + β₃(Treatment × Post) + ε
The interaction term (Treatment × Post) estimates the impact of the intervention.
Additional validation includes:

- Parallel trends testing
- Event study analysis
- Placebo Difference in Differences

# Data
The dataset used in this notebook is synthetic and has been designed to reflect realistic seasonal patterns in A&E attendance.
No real patient or operational data is included.

# How to run the notebook
Open the notebook in Jupyter or Google Colab
Run all cells from top to bottom
Outputs (plots and regression results) will be generated automatically
No additional setup is required beyond standard Python libraries (pandas, numpy, matplotlib, statsmodels).

# Key outputs
The notebook produces:
- Time series plots of treatment vs control
- Parallel trends validation
- Regression outputs (DiD model)
- Placebo test results
- Event study visualisation

# Limitations
The data is synthetic, so the relationships are simplified compared to a real-world setting
The model does not control for wider system pressures such as seasonal illness or service changes
The analysis assumes that trends between treatment and control are comparable

# Future development
When real data becomes available, the model can be extended to:
- Include additional variables where appropriate
- Refine the control group selection
- Apply the model to other service areas
- Improve robustness for operational use
