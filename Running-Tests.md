First, create a file that looks like `config.sample` (found in the `test_actions` folder) and name it `config`. You may then begin running tests as described below.

*Note: The paths are currently not generalized so you must be in the `tests/test_actions` directory to be able to run these tests.*

```
pip install -U pytest
```
Next, you may run all tests using the following command:
```
pytest
```
To test a specific class, run:
```
pytest <test_class_file>
```
For example,
```
pytest test_add.py
```
To run a specific test, run:
```
pytest <test_class_file>::<TestClass>::<test_name>
```
For example,
```
pytest test_add.py::TestAdd::test_add_db
```
For help on specifying and selecting tests, visit: [http://doc.pytest.org/en/latest/usage.html#specifying-tests-selecting-tests](http://doc.pytest.org/en/latest/usage.html#specifying-tests-selecting-tests)

For command line options and configuration, run:
```
pytest -h
```

<!---
----

Alternatively, tests can be run generically using python's unittest functionality, as follows...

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
 --->