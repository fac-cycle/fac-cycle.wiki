# Testing


## Folder structure

There are two basic types of tests: frontend tests and backend tests. The test files should be located as follows:

1. Frontend Tests - `/test_src/`; and
2. Backend Tests - `/test_server`

The file and folder structure should, where possible, mirror the file and folder structure of the `src` and `server` directories respectively.

## File naming

Test files should have the file extension: `.tests.js[x]`. Any helper files for the tests can be written inside the `/test_[src|server]/` directories, but without the `.test` part of the suffix.

The reason for this naming convention, is that AVA will throw an error if it tries to run a file that does not contain a test, so will error if you have any helper files included which don't have any tests in them. In order to get round this restriction, we need to be able to distinguish between a test file and a helper file by file name. We can therefore adopt the standard approach to suffix all test files with `.test.js[x]`, and then have the glob pattern just match files with that suffix.
