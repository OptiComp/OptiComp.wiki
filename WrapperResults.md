
## Overview
The `WrapperResults` class shows the outcome of a specific wrapper/optimizer. It also provides methods to explore these results further.

<br>

## Attributes
The `WrapperResults` class contains the following attributes:

```python
name: str
objective: Callable[[dict[str, float]], float]
search_space: dict[str, tuple[float, float]]
best_params: dict[str, float]
best_score: float
score_history: list[float]
params_history: list[dict[str, float]]
elapsed_time: float
steps: int
cpu_history: list[float]
ram_history: list[float]
```

<br>

## Methods
The `WrapperResults` class contains the following methods:

### `summarize(self)`
This method summarized the results of the wrapper/optimizer and prints them.

<br>

### `plot_score(self, show, save_dir)`
This method will plot a graph to visualize the wrappers score history.

#### Parameters
You can configure this method using these parameters.
Both these parameters are optional.
- show: This shows the graph.
- save_dir: The graph will be saved to this location.

```python
show: bool = False
save_dir: str = None
```

Example graph\
![alt text](https://github.com/OptiComp/OptiComp/blob/main/docs/Img/example_single.png)

<br>

### `plot_objective_landscape(self, params, show_path, resolution, show, save_dir)`
This method will plot a 3d graph to visualize the relationship between 2 variables and the best_params of the optimizer.

**CAUTION!!**\
If your objective function runs slowly, it will take a long time to complete.
Using the default resolution of 50, the algorithm will need to gather 50*50=2500 samples.
This means the objective function will have to be calculated 2500 times.

#### Parameters
You can configure this method using these parameters.
Both these parameters are optional.
- params: The names of the params you want to map.
- show_path: Show the path of the optimizer through the landscape.
- resolution: The number of points to sample in each dimension (default is 50).
- show: This shows the graph.
- save_dir: The graph will be saved to this location.

```python
params: list[str, str]
show_path: bool = False
resolution: int = 50
show: bool = False
save_dir: str = None
```

Example graph\
![alt text](https://github.com/OptiComp/OptiComp/blob/main/docs/Img/landscape_DeapEA.png)