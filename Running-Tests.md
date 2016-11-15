There are two ways to run the tests. First, create a file that looks like `config.sample` and name it `config`. Then use one of the two methods.

*Note: The paths are currently not generalized so you must be in the `tests/test_actions` directory to be able to run these tests.*

```
pip install nosetests
```
Run nosetests and it'll run every test file

Run nose <test_name> to run a specific test

**OR**

Running a specific test case:
```
python -m unittest test_file.TestClass.test_name
```

Running an entire test class:
```
python -m unittest test_file.TestClass
```

Running the entire directory of tests:
```
python -m unittest discover
```
*Note: The discover functionality is only available in Python2.7+*