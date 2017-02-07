The `/postman` directory contains files required to run integration tests on 
the API interfacing with the database backend. The directory contains three
suites of tests:

* `/postman/skilldirectory-200.json` - Suite for testing successful handling 
of valid requests to all API endpoints besides '/skillicons`.
* `/postman/skilldirectory-400.json` - Suite for testing sucessful handling of 
invalid requests to all API endpoints.
* `/postman/skilldirectory-file.json` - Suite for testing successful handling 
of valid requests to endpoints that require file uploads (including `/skillicons`).

## Running the Tests
These tests can be run directly using the [newman](https://www.npmjs.com/package/newman) 
command line tool. They can also be imported into Postman. However, the recommended
method of running them is with the `/postman/test` bash script.

To run the script, first be sure you are in the `/postman` directory:
```bash
cd $GOPATH/src/skilldirectory/postman
```
**Note:** Your working directory must actually be `/postman`. You cannot run the
script outside of that directory (e.g. `./postman/test`), or it will not be
successful.

You can now execute the test script:
```bash
./test
```
However, you'll notice it does not produce any output. This is because you must
specify options for it to do anything. You can run `./test --help` to view the
set of valid options:
```bash
$ ./test --help
Valid options are:
  -v, --verbose  (turns on verbose output)
  --200          (runs 200 suite of tests)
  --400          (runs 400 suite of tests)
  --file         (runs FILE suite of tests)
  -e, --export   (saves JSON file of environment after completion of specified suites)
  -u, --api-url= (sets the URL to hit when running tests)
  -a, --all      (runs all suites of tests; 200, 400, and FILE)
  -h, --help     (displays list of valid options)
```

So, if we want to run the 200 suite of tests, we would execute:
```bash
./test --200
```
or the 200 suite and the FILE suite
```bash
./test --200 --file
```
or all three suites
```bash
./test --all
```

We could also run the 200 suite, with verbose output, set the API URL (default is 
`http://localhost:8080`), and export the environment JSON:
```bash
./test --200 --export --api-url=http://e22-52-602-71-203.compute-1.amazonaws.com:8080
```
After completion of the script, a `/postman/env.json` file will exist. It will
look something like:
```json
{
  "_": {
    "postman_variable_scope": "environment",
    "postman_exported_at": "2017-02-06T21:24:49.770Z",
    "postman_exported_using": "Postman/4.9.3"
  },
  "id": "1755f6eb-48f1-704c-2b1f-b8e138b548d2",
  "name": "Dev",
  "values": [
    {
      "type": "any",
      "value": "http://e22-52-602-71-203.compute-1.amazonaws.com:8080",
      "key": "url"
    },
    {
      "type": "any",
      "value": "{\"id\":\"596f3ec6-ece1-11e6-a1ae-6c4008bcfa84\",\"name\":\"Joe Smith\",\"title\":\"Developer\"}",
      "key": "teamMember"
    },
...
```
The `env.json` file can be used to inspect the final values of all the environment
variables used during execution of the test suite(s).

A successful run will look something like this:
```bash
$ ./test --400
<<<<< Running 400 Suite... >>>>>
┌─────────────────────────┬──────────┬──────────┐
│                         │ executed │   failed │
├─────────────────────────┼──────────┼──────────┤
│              iterations │        1 │        0 │
├─────────────────────────┼──────────┼──────────┤
│                requests │       25 │        0 │
├─────────────────────────┼──────────┼──────────┤
│            test-scripts │       25 │        0 │
├─────────────────────────┼──────────┼──────────┤
│      prerequest-scripts │        0 │        0 │
├─────────────────────────┼──────────┼──────────┤
│              assertions │       50 │        0 │
├─────────────────────────┴──────────┴──────────┤
│ total run duration: 389ms                     │
├───────────────────────────────────────────────┤
│ total data received: 1.62KB (approx)          │
├───────────────────────────────────────────────┤
│ average response time: 2ms                    │
└───────────────────────────────────────────────┘
<<<<< Done with 400 Suite. >>>>>
```

A failed run will contain additional output to diagnose the failure (this example
does not use it, but the `--verbose` flag is immensely helpful to diagnose a 
test failure.):
```bash
$ ./test --200
<<<<< Running 200 Suite... >>>>>
┌─────────────────────────┬──────────┬──────────┐
│                         │ executed │   failed │
├─────────────────────────┼──────────┼──────────┤
│              iterations │        1 │        0 │
├─────────────────────────┼──────────┼──────────┤
│                requests │       22 │        0 │
├─────────────────────────┼──────────┼──────────┤
│            test-scripts │       22 │        0 │
├─────────────────────────┼──────────┼──────────┤
│      prerequest-scripts │        1 │        0 │
├─────────────────────────┼──────────┼──────────┤
│              assertions │       70 │        4 │
├─────────────────────────┴──────────┴──────────┤
│ total run duration: 533ms                     │
├───────────────────────────────────────────────┤
│ total data received: 26.24KB (approx)         │
├───────────────────────────────────────────────┤
│ average response time: 11ms                   │
└───────────────────────────────────────────────┘

  #  failure         detail

 1.  AssertionFail…  Body contains previously POSTed skill review
                     at assertion:3 in test-script
                     inside "All Skill Reviews" of "3 - GET"

 2.  AssertionFail…  Body contains previously POSTed skill review
                     at assertion:2 in test-script
                     inside "A Skill Review" of "3 - GET"

 3.  AssertionFail…  Status code is 200
                     at assertion:1 in test-script
                     inside " SkillReview" of "4 - DELETE"

 4.  AssertionFail…  Body is empty
                     at assertion:2 in test-script
                     inside " SkillReview" of "4 - DELETE"
<<<<< Done with 200 Suite. >>>>>
```

Anytime a test fails, even if multiple suites have been run and passed, the
script will return with an exit code of 1. If all tests from all executed
suites pass, then it will return with an exit code of 0.
