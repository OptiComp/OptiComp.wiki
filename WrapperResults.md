
## Overview
The `WrapperResults` class shows the outcome of a specific wrapper/optimizer. It also provides methods to explore these results further.

<br>

## Attributes
The `WrapperResults` class contains the following attributes:

```python
name: str
params: dict[str, float]
score: float
elapsed_time: float
steps: int
```

<br>

## Methods
The `WrapperResults` class contains the following methods:

### `summarize(self)`
This method summarized the results of the wrapper/optimizer and prints them.
