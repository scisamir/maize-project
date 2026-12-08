# Maize Flowering Time Across Two Environments

## Research Question

Do maize hybrids that flower early in one environment also tend to flower early in another?

## Method

19 maize hybrids were compared in two different environments, DEH1_2015 and GAH1_2015. I compared the BLUE_DTA (estimated days to male flowering) values of the hybrids.

I used Pandas, Matplotlib, and Pearson's correlation.

## Result

Using Pearson's correlation coefficient, I got a value of 0.497777 which suggests a moderate positive correlation between flowering times in DEH1_2015 and GAH1_2015.

## Scatter Plot

![Scatter plot of maize flowering time across two environments](images/scatter_plot.png)

## Limitation

This analysis is limited to the 19 maize hybrids from the two environments.

## Data Source

The dataset was downloaded from [Dryad](https://datadryad.org/dataset/doi:10.5061/dryad.x95x69pth).

## How to Run

1. Install Python, pandas, matplotlib and Jupyter.
2. Open `maize_flowering.ipynb` in VS Code.
3. Ensure `File_S1.txt` is in the project folder.
4. Select a Python kernel and run all cells.
