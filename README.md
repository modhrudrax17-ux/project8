# NumPy Analyzer - Data Analytics Project

A Python console application that creates, analyzes, and transforms NumPy arrays. It supports 1D, 2D, and 3D arrays, mathematical operations, indexing, slicing, searching, sorting, filtering, combining, splitting, and statistical analysis.

## Project Overview

This project uses a class called `DataAnalytics` to manage a NumPy array. It demonstrates object-oriented programming, class methods, static methods, getter and setter methods, exception handling, and NumPy array operations.

## Features

- Create 1D, 2D, and 3D NumPy arrays
- Perform element-wise mathematical operations
- Calculate dot product and matrix multiplication
- Combine arrays vertically or horizontally
- Split arrays into multiple parts
- Search values using indexes
- Slice arrays
- Sort arrays
- Filter values using conditions
- Calculate statistical values
- Calculate percentiles and correlation
- Exit the program

## Requirements

Install NumPy before running the program:

```bash
pip install numpy
```

## How to Run

1. Save the Python code in a file, for example:

   ```bash
   numpy_analyzer.py
   ```

2. Open a terminal or command prompt.

3. Run the program using:

   ```bash
   python numpy_analyzer.py
   ```

   On some systems, you may need to use:

   ```bash
   python3 numpy_analyzer.py
   ```

## Main Menu

| Option | Description |
|---|---|
| `1` | Create a NumPy array |
| `2` | Perform mathematical operations |
| `3` | Combine or split arrays |
| `4` | Search, sort, or filter arrays |
| `5` | Compute aggregates and statistics |
| `6` | Exit the program |
| Any other value | Shows an invalid-choice message |

## Class Structure

The main class is:

```python
class DataAnalytics:
```

| Method | Purpose |
|---|---|
| `__init__()` | Initializes the object and sets the array to `None` |
| `set_array()` | Stores a NumPy array |
| `get_array()` | Returns the current NumPy array |
| `is_array_loaded()` | Checks whether an array has been created |
| `from_list()` | Class method that creates an object from a list |
| `parse_input_to_array()` | Static method that converts user input into a NumPy array |
| `create_1d_array()` | Creates a 1D array |
| `create_2d_array()` | Creates a 2D array |
| `create_3d_array()` | Creates a 3D array |
| `perform_elementwise_operation()` | Performs addition, subtraction, multiplication, or division |
| `compute_aggregate()` | Calculates statistical values |
| `filter_values()` | Filters array values using a condition |

NumPy’s main object is the homogeneous multidimensional array, and arrays can be created from Python lists using `np.array()`. [62][64][67]

## Creating Arrays

### 1D Array

Enter elements separated by spaces.

Example:

```text
Enter elements separated by spaces: 10 20 30 40
```

Output:

```text
[10 20 30 40]
```

### 2D Array

Enter the number of rows and columns, then enter the required number of elements.

Example:

```text
Enter number of rows: 2
Enter number of columns: 2
Enter 4 elements separated by spaces: 1 2 3 4
```

Output:

```text
[[1 2]
 [3 4]]
```

### 3D Array

Enter three dimensions and the total number of elements.

Example:

```text
Enter dimension 1: 2
Enter dimension 2: 2
Enter dimension 3: 2
Enter 8 elements separated by spaces: 1 2 3 4 5 6 7 8
```

## Indexing and Slicing

Indexing is used to access a single element or a specific position in an array. Slicing is used to access a range of elements.

Example for a 2D array:

```text
Enter comma-separated indexes (example: 0,1): 0,1
```

This accesses the element at row `0` and column `1`.

For slicing, enter ranges such as:

```text
Enter row range (start:end): 0:2
Enter column range (start:end): 0:2
```

NumPy arrays support indexing and slicing similar to Python lists, and slicing an array returns a view of the original array. [61][62][67]

## Mathematical Operations

The program supports element-wise operations:

| Operation | NumPy Function |
|---|---|
| Addition | `np.add()` |
| Subtraction | `np.subtract()` |
| Multiplication | `np.multiply()` |
| Division | `np.divide()` |

Both arrays must have the same shape for these operations.

Example:

```text
Original Array:
[[1 2]
 [3 4]]

Second Array:
[[5 6]
 [7 8]]

Result:
[[ 6  8]
 [10 12]]
```

The program also supports:

- `np.dot()` for dot product
- `np.matmul()` for matrix multiplication

NumPy universal functions, or `ufuncs`, operate element-wise on arrays and produce an array as output. [62][64]

## Combine and Split Arrays

### Combine Arrays

The program uses:

- `np.vstack()` to combine arrays vertically
- `np.hstack()` to combine arrays horizontally

Example:

```text
Original Array:
[1 2 3]

Second Array:
[4 5 6]

Combined Array:
[[1 2 3]
 [4 5 6]]
```

### Split Array

The user enters the number of parts. The program uses:

```python
np.array_split()
```

Example:

```text
Enter number of splits: 2
```

## Search, Sort, and Filter

### Search

The program uses:

```python
np.where()
```

It returns the index positions where the searched value is found.

### Sort

The program uses:

```python
np.sort()
```

Sorting is applied row-wise by default.

### Filter

The user can enter conditions such as:

```text
> 20
< 20
>= 20
<= 20
== 20
!= 20
```

Example:

```text
Enter condition (example: > 30): > 30
```

The program returns only values that satisfy the condition.

## Statistics

The program can calculate:

| Operation | NumPy Function |
|---|---|
| Sum | `np.sum()` |
| Mean | `np.mean()` |
| Median | `np.median()` |
| Standard Deviation | `np.std()` |
| Variance | `np.var()` |
| Minimum | `np.min()` |
| Maximum | `np.max()` |
| Percentile | `np.percentile()` |
| Correlation | `np.corrcoef()` |

By default, NumPy aggregation functions calculate results for the entire array. The `axis` parameter can be used to calculate results across rows or columns. [61][63][67]

## Important Notes

- The program expects space-separated numeric values.
- For a 2D or 3D array, the number of entered elements must exactly match the total required elements.
- The second array must have the same shape as the original array for element-wise operations.
- Division by zero may produce a warning or an invalid value in NumPy.
- The slicing option is currently designed for 2D arrays.
- The program uses `np.fromstring()`, which is deprecated in newer NumPy versions; `np.fromstring(user_input, sep=" ")` may need to be replaced with `np.fromstring()` alternatives such as `np.array(user_input.split(), dtype=int)`.

## Future Improvements

- Add support for slicing 1D and 3D arrays
- Allow users to choose sorting direction
- Add matrix transpose and inverse operations
- Save and load arrays from files
- Add data visualization using Matplotlib
- Improve error handling for invalid shapes and division by zero

## License

This project is for educational purposes.
