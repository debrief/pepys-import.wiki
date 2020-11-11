So far we have been running all our tests on Linux, so we haven't been taking into account some of the differences when running on Windows. Below is a list of common issues which cause tests to fail on Windows:

## Path separators
In various tests we do things like:

```
# Get output of command-line interaction
assert "Wrote output to ./blah.txt" in output
```

This will fail on Windows, as the path to the file will be represented as `.\blah.txt`.

To fix this, use a proper `os.path.join` command to get the path, and then check that, for example:

```
# Get output of command-line interaction
output_path = os.path.join('.', 'blah.txt')
assert f"Wrote output to {output_path}" in output
```

## Not closing SQLite connections
Windows is far more sensitive to files that are left open, and will refuse to delete them. If you have code like:

```
# Create SQLite file through Pepys
with sqlite3.connect('blah.db') as connection:
    connection.execute('SELECT * FROM Sensors;')

os.remove('blah.db')
```
Then it will fail on Windows, as using `sqlite3.connect` as a context manager does *not* close the connection when you exit the `with` block. Instead, you should switch to managing the connection manually - eg:

```
# Create SQLite file through Pepys
connection = sqlite3.connect('blah.db')
connection.execute('SELECT * FROM Sensors;')
connection.close()

os.remove('blah.db')
```

## Querying without using session_scope()
Similarly, because of the way that SQLAlchemy manages connections, if you access `data_store.session` without being inside a `with data_store.session_scope()` block then SQLAlchemy will keep the session open, and therefore keep the SQLite file open - and if you try to delete the file you will get an error.

Therefore, make sure you always use a `with data_store.session_scope()` block if you're accessing the data in a test.
