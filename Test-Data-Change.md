The best way to perform changes to the test data (located in `test/data` directory) is to import it into your local MongoDB database and carry out the changes there.

Alternatively you can make changes directly to the test data files, if you do this you can skip these steps.

## Import Test Data to Local MongoDB

```bash
$ ./utils/import_test_data.sh
```

## Export Test Data to Test Data Directory

```bash
$ ./utils/export_test_data.sh
```