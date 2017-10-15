## Example

```python
def callback(data):
    print(data)
```

This is a callback funtion could accept the return of a SELECT query.

## Usage

Legal arugument:

- data: The return of a SQL statement.
- lst_rowid: The id of the last operation line.
- rowcount: cursor.rowcount.

For unknown arugument, "None" will be passed.