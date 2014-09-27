# Automated tests
The dfvfs package comes with automated tests. These tests are stored in the ``` *_test.py ``` files.

To run the automated tests:
```
PYTHONPATH=. python run_tests.py
```

Or on Windows:
```
set PYTHONPATH=.
C:\Python27\python.exe run_tests.py
```

If you're running git on Windows make sure you have autocrlf turned off otherwise the tests using the test text files will fail.
```
git config --global core.autocrlf false
```

There is also:
```
./utils/run_tests.sh
```

Which is a script to run the tests individually and is intended for development purposes.