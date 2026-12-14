# Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges two dictionaries and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
3. The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
4. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

```python
dict1 = {"a": 1, "b": 2, "c": 3}
dict2 = {"b": 20, "d": 4}


def merge():
    return {**dict1, **dict2}


merged_dict = merge()
print("Merged dictionary:", merged_dict)
```

## Output

```text
Merged dictionary: {'a': 1, 'b': 20, 'c': 3, 'd': 4}
```

## Result
Thus, the Python program to merge two dictionaries `dict1` and `dict2` using a `merge()` function with the `**` dictionary unpacking operator—with overlapping keys taking values from `dict2`—and print the resulting dictionary was written, executed, and verified successfully.
