
## Overview
The `WrapperResults` class shows the outcome of a specific wrapper/optimizer. It also provides methods to explore these results further.

<br>

## Attributes
The `WrapperResults` class contains the following attributes:

```python
name: str
best_params: dict[str, float]
best_score: float
score_history: list[float]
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

### `plot(self, show, save_dir)`
This method will plot a graph to visualize the wrapper history.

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