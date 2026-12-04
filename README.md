# Pandas – Pivot, Melt, Any and All

This program demonstrates four useful Pandas functions:

1. `pivot()` – Converts long-format data into wide-format data.
2. `melt()` – Converts wide-format data into long-format data.
3. `any()` – Checks whether at least one value satisfies a condition.
4. `all()` – Checks whether all values satisfy a condition.

## 1. pivot()

The `pivot()` function is used to convert data from **long format to wide format**.

It rearranges rows into columns based on the specified index and column values.

### Syntax

```python
DataFrame.pivot(index, columns, values)
```

**Parameters:**
- `index`: Column whose unique values become row labels.
- `columns`: Column whose unique values become new columns.
- `values`: Column containing the actual data.

### Example

```python
import pandas as pd

name = ["A", "A", "B", "B", "C", "C"]
sub = ["Python", "SQL", "Python", "SQL", "Python", "SQL"]
marks = [70, 80, 90, 75, 100, 45]

data = {"Sname": name, "SUB": sub, "MARKS": marks}

x = pd.DataFrame(data)
print(x)

res = x.pivot(index="Sname", columns="SUB", values="MARKS")
print(res)
```

### Output

**Original DataFrame:**

| Sname | SUB | MARKS |
|---|---|---:|
| A | Python | 70 |
| A | SQL | 80 |
| B | Python | 90 |
| B | SQL | 75 |
| C | Python | 100 |
| C | SQL | 45 |

**After pivot():**

| Sname | Python | SQL |
|---|---:|---:|
| A | 70 | 80 |
| B | 90 | 75 |
| C | 100 | 45 |

### Important Points
- `pivot()` converts long-format data into wide-format data.
- Unique values from the selected column become new columns.
- Duplicate combinations of index and column values cause a `ValueError`.
- `pivot()` does not perform aggregation.

---

## 2. melt()

The `melt()` function is used to convert data from **wide format to long format**.

It converts multiple columns into two columns:
- One column contains the original column names.
- Another column contains their corresponding values.

### Syntax

```python
DataFrame.melt(
    id_vars=None,
    value_vars=None,
    var_name=None,
    value_name="value"
)
```

**Parameters:**
- `id_vars`: Columns that should remain unchanged.
- `value_vars`: Columns that should be converted into rows.
- `var_name`: Name for the column containing original column names.
- `value_name`: Name for the column containing values.

### Example

```python
area = ["Pune", "Wakad", "Deccan"]
laptop = [1000, 2000, 3000]
mobile = [3500, 8000, 9000]

data = {
    "AREA": area,
    "Laptop": laptop,
    "Mobile": mobile
}

x = pd.DataFrame(data)
print(x)

res = x.melt(
    id_vars="AREA",
    value_vars=["Laptop", "Mobile"]
)

print(res)
```

### Output

**Original DataFrame:**

| AREA | Laptop | Mobile |
|---|---:|---:|
| Pune | 1000 | 3500 |
| Wakad | 2000 | 8000 |
| Deccan | 3000 | 9000 |

**After melt():**

| AREA | variable | value |
|---|---|---:|
| Pune | Laptop | 1000 |
| Wakad | Laptop | 2000 |
| Deccan | Laptop | 3000 |
| Pune | Mobile | 3500 |
| Wakad | Mobile | 8000 |
| Deccan | Mobile | 9000 |

### Custom Column Names

We can also rename the generated columns using `var_name` and `value_name`.

```python
res = x.melt(
    id_vars="AREA",
    value_vars=["Laptop", "Mobile"],
    var_name="PRODUCT",
    value_name="TOTAL_AMOUNT"
)

print(res)
```

### Important Points
- `melt()` converts wide-format data into long-format data.
- `id_vars` keeps the selected columns unchanged.
- `value_vars` specifies which columns should be converted into rows.
- It is useful when preparing data for analysis and visualization.

---

## 3. any()

The `any()` function checks whether **at least one value is True or non-zero**.

It returns:
- `True` – If at least one value is True or non-zero.
- `False` – If all values are False or zero.

### Syntax

```python
Series.any()
```

### Example

```python
s = pd.Series([1, 1, 1, 1, 0])

print(s.any())
```

### Output

```text
True
```

**Explanation:**

The Series contains four non-zero values and one zero.

Since at least one value is non-zero, `any()` returns `True`.

### Another Example

```python
s = pd.Series([0, 0, 0, 0])

print(s.any())
```

Output:

```text
False
```

---

## 4. all()

The `all()` function checks whether **all values are True or non-zero**.

It returns:
- `True` – If every value is True or non-zero.
- `False` – If at least one value is False or zero.

### Syntax

```python
Series.all()
```

### Example

```python
s = pd.Series([1, 1, 1, 1, 0])

print(s.all())
```

### Output

```text
False
```

**Explanation:**

The Series contains one zero.

Since all values are not non-zero, `all()` returns `False`.

### Another Example

```python
s = pd.Series([1, 1, 1, 1])

print(s.all())
```

Output:

```text
True
```

---

## 5. Difference Between any() and all()

| any() | all() |
|---|---|
| Checks whether at least one value is True. | Checks whether every value is True. |
| Returns True if one or more values are True. | Returns True only if all values are True. |
| Returns False when all values are False. | Returns False when even one value is False. |

### Example

```python
s = pd.Series([1, 1, 1, 1, 0])

print(s.any())  # True
print(s.all())  # False
```

## 6. Real-World Applications

| Function | Application |
|---|---|
| `pivot()` | Converting student marks into subject-wise columns. |
| `melt()` | Converting monthly sales columns into rows. |
| `any()` | Checking whether at least one employee has an attendance record. |
| `all()` | Checking whether all employees have completed their training. |

## 7. Quick Revision

| Function | Purpose | Data Transformation |
|---|---|---|
| `pivot()` | Reshapes data | Long to Wide |
| `melt()` | Reshapes data | Wide to Long |
| `any()` | Checks at least one True value | Boolean Operation |
| `all()` | Checks whether all values are True | Boolean Operation |

**Conclusion:**

These four Pandas functions are useful for data manipulation and analysis.
`pivot()` and `melt()` help reshape DataFrames, while `any()` and `all()` help perform Boolean checks on Series and DataFrames.
