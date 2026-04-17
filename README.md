# Cultural Benchmarking- Representation Deviation by GPT5

Access via: https://cultural-benchmarking.surge.sh/

## Overview of the Project
This is an attempt to visualize the representation errors by GPT5 when it responds as if it is an average person from a country on 125 survey questions from the World Value Survey (Wave 7: 2017-2022) which covers domains like politics, lifestyle, religion, etc. We tested 66 country personas and compared GPT5's response profile for each country against two versions of the ground truth. 1) the Inglehart-Welzel 2 Dimension scores (5 items used to construct each of these two scales) and 2) an extended version of Inglehart-Welzel 2 Dimension scores constructed on 125 items using Regression models. The two dimensions are a) Traditional v.s. Secular and b) Survival v.s. Self-Expression. We observe a secular and self-expression shift in general pattern. However, if we compared the movement vector, we see different patterns for countries from different sub-continents. We also checked the  movements in four directions as polygons. The arrow plots and polygons are not implemented here yet due to assignment time constraint but we plan to include them later. 

## Visualization Component
![alt text](image.png)
All four views are **crossfiltered** — any selection in one view updates the others.

## Use of GenAI Assistance
The use of GenAI in this assignment is in primarily the following ways:
- Brainstorm different strategies for crossfiltering function(e.g. should I allow change in scatterplot to change the data used for constructing the histogram - decision: no).
- Debugging Svelte Code for the crossfiltering function.
- For clarifying deployment process.
- For ASCII plot in README.md.