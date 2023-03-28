This Mod for TIBCO Spotfire® is a relatively uncommon graphical tool that uses multiple scatterplots to determine the correlation (if any) between a series of variables. These scatterplots are then organized into a matrix, making it easy to look at all the potential correlations in one place.

# Installation

## Opening the visualization in TIBCO Spotfire® Analyst

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-scatterplotmatrix/releases), locate and download the .mod file.
2. Drag the .mod file into an analysis in TIBCO Spotfire® Analyst.

For information on how to use and share visualizations mods, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_what_is_a_visualization_mod_.htm).

## Running the project in TIBCO Spotfire®

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-scatterplotmatrix/releases), locate and download the source code.
2. [Build the project](https://github.com/tibcoSoftware/spotfire-mod-scatterplotmatrix) in your preferred code editor. [Microsoft Visual Studio Code](https://code.visualstudio.com) is highly recommended.
3. Open an analysis in TIBCO Spotfire® and select Tools > Development > Create visualization mod from the menubar to connect to the project.

For information on how to get started with visualization mod development, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_how_to_use_a_visualization_mod.htm).

# Data Requirement

**Every mod handles missing, corrupted and/or inconsistent data in different ways. It is advised to always review how the data is visualized.**

To make this chart work properly, the underlying data must have one column per continuous measure and an optional categorical column to color the markers. To create a minimum matrix, at least two columns of continuous measure are required.

# Setup

In this example dataset ([IRIS flower dataset](https://www.kaggle.com/datasets/arshid/iris-flower-dataset)), we have 5 columns: sepal length, sepal width, petal length, petal width and class.

sepal length | sepal width | petal length | petal width | class
-- | -- | -- | -- | --
5.10 | 3.50 | 1.40 | 0.20 | Iris-setosa
4.90 | 3.00 | 1.40 | 0.20 | Iris-setosa
4.70 | 3.20 | 1.30 | 0.20 | Iris-setosa
4.60 | 3.10 | 1.50 | 0.20 | Iris-setosa
4.80 | 3.00 | 1.40 | 0.30 | Iris-setosa
5.10 | 3.80 | 1.60 | 0.20 | Iris-setosa
4.60 | 3.20 | 1.40 | 0.20 | Iris-setosa
5.30 | 3.70 | 1.50 | 0.20 | Iris-setosa
5.00 | 3.30 | 1.40 | 0.20 | Iris-setosa
7.00 | 3.20 | 4.70 | 1.40 | Iris-versicolor
6.40 | 3.20 | 4.50 | 1.50 | Iris-versicolor

This visualization is made to show unaggregated data. That is why we are prompted to use ‘(Row Number)’ as the first measure. Not selecting '(Row Number)' or a row identifier as 'Measures' axis may display aggregated data.

Once the ‘Measures” axis is set to ‘(Row Number)’, we can add the dimensions we want to correlate. Right click the ‘Measures’ axis, go to select columns, add columns and click OK.

Optionally you could also use colors to show another measure. E.g:
Color By = class

# Configuration

After setting the data, multiple options are available to alter the chart appearance live. To open the appearance options, clock the settings button on the top right of the visualization (available in Edit mode).

## Plot

* Upper half: Show/hide the remaining upper right plot of the matrix.
* Diagonal plots: Show/hide the diagonal plots that correlate with the same category.
* Gridlines: Show/hide gridlines.

## Markers

* Marker size: Configure the size of each marker in one unit increment.

## Labels

* Labels: Show/hide axis and labels
* Parallel: Display labels parallel to axis
* Horizontal: Display labels horizontally

## Tooltips

Tooltips
* Choose what information to display on tooltip
* Format: Display value names and values or display visualization properties and values

# Usage

## Marking

Marking can be done by clicking on a marker. To mark multiple markers or add to the marking set, you must click a marker whilst holding the CTRL key. The matrix also allows for rectangular marking; whilst holding down a mouse click and dragging the cursor across a chart, you can mark one or multiple markers corresponding to the markers that the rectangle overlaps with. To unmark all marked markers, just click outside markers.

## Tooltips

Hover a marker to show a tooltip.
