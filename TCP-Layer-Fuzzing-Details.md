# TCP Layer Fuzzing Details
---

### Fuzzing Overview and Design Decisions
The TCP Layer fuzzing works by creating a TCP connection and then sending TCP layer fuzzed packets. The IP layer fields are always valid. If you close and reopen the connection you may need to use a different port number.

The packets also deliver the bytes listed in payload.txt. You may edit this file to change the payload.

### Fields to Fuzz
The TCP Layer fuzz's the following fields:
* `seq` -- sequence number
* `ack` -- acknowledgment number (if ACK is set)
* `dataofs` -- data offset
* `reserved`
* `flags` -- NS|CWR|ECE|URG|ACK|PSH|RST|SYN|FIN
* `window` -- window size
* `urgptr` -- urgent pointer (if URG is set)

### Default Tests
The default tests fuzz each of the fields listed above individually. The fuzzed field is tested with all possible values and the other fields are valid.

Some fields have many bits. The user is able to specify the maximum number of values (`max_tests_default`) to try for each field. If the number of possible values for a field exceeds `max_tests_default`, `max_tests_default` random values are tried instead. By default, `max_tests_default` is set to 32.

Example configuration file for running default tests on all fields: [config_tcp_all.yml](https://github.com/asn10038/4182-Fuzzer/blob/master/Code/config_tcp_all.yml).

The user can also fuzz a subset of fields to fuzz by commenting out some of the fields in the configuration file.

Example configuration file for running default tests on the seq and ack fields: [config_tcp_subset.yml](https://github.com/asn10038/4182-Fuzzer/blob/master/Code/config_tcp_subset.yml).

### Custom Tests
The custom tests read the values of fields from a file. Multiple fields can be fuzzed at the same time, but only TCP layer fields will be fuzzed. Custom tests can be specified in a file with name-value pairs as shown in the sample tcp_layer.txt file [here](https://github.com/asn10038/4182-Fuzzer/tree/master/SampleFiles).

Each line in the file represents a single fuzzed packet that will be sent.

You can only specify up to 1024 tests in a single file. The rest of the tests will be ignored.

Example configuration file for running custom tests: [config_tcp_custom.yml](https://github.com/asn10038/4182-Fuzzer/blob/master/Code/config_tcp_custom.yml)

### Configuration options
You can specify which fields to fuzz in the configuration file. See the `tcp_fields` section of the sample config file [here](https://github.com/asn10038/4182-Fuzzer/blob/master/Code/config.yml)

### Command line invocation
* `sudo python Main.py tcp <server_ip_addr> <server_port> [-c config_file] [-s client_ip_addr] [-t client_port]`