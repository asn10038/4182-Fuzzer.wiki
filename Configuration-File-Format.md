# Configuration File Format
--- 
### Overview
* The configuration is of yml format and requires the PyYML library to parse

### Basic Configuration Section
The basic section section consists of the following options: 
* `host` -- the client address
* `port` -- the port the client connects from
* `mode` -- whether the TCP/IP fuzzers read the default values or look for a custom test file
* `payload_file` -- The payload that the IP/TCP fuzzers deliver to the server
* `test_file` -- the file containing the tests to be run. Only read in custom mode
* `max_tests_default` -- max number of values to try for a field in default mode
* `max_tests_custom` -- max number of tests to run from a file in custom mode