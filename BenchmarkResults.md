
## Overview
The `BenchmarkResults` class organizes multiple `WrapperResults` instances. Each instance represents the results from different wrappers/optimizers tested. It includes methods that make it simple to compare and analyze all the results together.

<br>

## Attributes
The `BenchmarkResults` class contains the following attributes:

```python
results_all: dict[str, list[WrapperResults]] = {}
```

<br>

## Methods
The `BenchmarkResults` class contains the following methods:

### `set_measure(self, measure)`
Set the measure to select what run to analyze.
All summary and visualization tools that only show ONE run, choose that run using this measure.

#### Parameters
The following parameters must be provided when calling this method.
- measure: The measure to use ("median", "max", "min"). Default is "median".

```python
measure: str = "median"
```

### `summarize(self, wrapper_name)`
This method summarizes the results of a specific wrapper/optimizer and prints them. You have to provide the name of the wrapper you want to summarize. This name has to be a string of the wrapper class name.

#### Parameters
The following parameters must be provided when calling this method.

```python
wrapper_name: str
```

<br>

### `summarize_all(self)`
This method summarizes the results of all wrappers/optimizers and prints them. This way, you can easily compare them.\
Use 'set_measure()' to change which optimizer run to summarize.

<br>

### `fetch_wrapper_result(self, wrapper_name)`
This method fetches a `WrapperResults` class from the `BenchmarkResults` results list. This can make it easier to get the information from a specific wrapper/optimizer. You have to provide the name of the wrapper. This name has to be a string of the wrapper class name.\
Use 'set_measure()' to change which optimizer run to fetch.

#### Parameters
The following parameters must be provided when calling this method.

```python
wrapper_name: str
```

#### Returns
The `fetch_wrapper_result()` method returns an instance of WrapperResults.

```python
WrapperResult
```

<br>

### `plot_score(self, wrapper_names, show, save_dir)`
Plot one graph to visualize all the optimizer score histories.\
Use 'set_measure()' to change which optimizer run to plot.

#### Parameters
You can configure this method using these parameters.
All these parameters are optional.
- wrapper_names: Provide the names of the wrappers you want to include in the graph. All wrappers will be included if you leave this empty.
- show: This shows the graph.
- save_dir: The graph will be saved to this location.

```python
wrapper_names: list[str] = None
show: bool = False
save_dir: str = None
```

Example graph\
![alt text](https://github.com/OptiComp/OptiComp/blob/main/docs/Img/example_summary.png)

<br>

### `plot_runs(self, wrapper_name, show, save_dir)`
Plot the best_score for every run of one wrapper/optimizer.

#### Parameters
You can configure this method using these parameters.
- wrapper_name: Provide the name of the wrapper you want to plot all runs of.
- show: This shows the graph.
- save_dir: The graph will be saved to this location.

```python
wrapper_name: str
show: bool = False
save_dir: str = None
```

Example graph\
![alt text](https://github.com/OptiComp/OptiComp/blob/main/docs/Img/plot_runs_OptunaTPE.png)

<br>

### `plot_boxplot(self, wrapper_names, show, save_dir)`
This graph shows the best score achieved by each optimizer in each run. 
It helps you visualize and compare the scores and consistency of every wrapper/optimizer.

#### Parameters
You can configure this method using these parameters.
All these parameters are optional.
- wrapper_names: Provide the names of the wrappers you want to include in the graph. All wrappers will be included if you leave this empty.
- show: This shows the graph.
- save_dir: The graph will be saved to this location.

```python
wrapper_names: list[str] = None
show: bool = False
save_dir: str = None
```

Example graph\
![alt text](https://github.com/OptiComp/OptiComp/blob/main/docs/Img/boxplot.png)


