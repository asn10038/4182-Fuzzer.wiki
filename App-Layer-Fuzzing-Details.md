Application Layer Fuzzing Details
---
### Fuzzing Overview and Design Decisions
The application layer uses the regular python sockets library to handle the TCP and IP communication layers. The payload is the only layer that gets fuzzed. Make sure that you have the ability to open sockets on the machine otherwise the fuzzer won't connect. 

### Fields to Fuzz and Configuration Options
As stated earlier the Application layer fuzzer only fuzzes the payload that gets delivered.
The configuration options are as follows: 
* `numTests` -- The number of tests that are run
* `minPayloadSize` -- The minimum payload size
* `maxPayloadSize` -- The maximum payload size
* `payloadFilePath` -- A file path containing the custom tests

### Design Decisions
* To send fixed sized payloads rather than varied sized payloads set the minimum and the maximum payload size to the same number
* There is a maximum payload size of 1000 bytes, but that is checked at run time and any payloads over the maximum length will just be ignored and a warning message is displayed
* If the payloadFilePath option is set the other options will be ignored

### Default Tests
The default settings for the app_layer configuration if no settings are specified are:
* `numTests` = 5 (runs 5 tests)
* `minPayloadSize` = 10 (minimum payload size)
* `maxPayloadSize` = 10 (maximum payload size)
Default is to send 5 tests with a payload size of 10 bytes.
The bytes are chosen at random.

### Custom Tests
Custom tests are read from the file specified by the payloadFilePath configuration option

As noted earlier if custom tests are specified it will ignore other configuration options

The file will read bytes in hex format line by line. It is recommended that the payloads are entered without spaces but can be either capital or lower case letters. 
Some spaces will be tolerated. Please see the sample config file [here](https://github.com/asn10038/4182-Fuzzer/blob/master/SampleFiles/application_layer.txt)

Only up to 1024 tests may be specified in a single file

### Command line invocation
* `sudo python3 Main.py app server_ip_addr server_port [-s client_ip_addr] [-t client_port]`


