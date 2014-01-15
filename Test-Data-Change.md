The best way to perform changes to the test data (located in `test/data` directory) is to import the test data into your local MongoDB database and carry out the changes there.

`NB` Alternatively you can make changes directly to the test data files, if you do this you can skip these steps, but be extremely careful that you don't corrupt the test data.

## Import Test Data to Local MongoDB

```bash
$ ./utils/import_test_data.sh
```

## Export Test Data to Test Data Directory

```bash
$ ./utils/export_test_data.sh
```