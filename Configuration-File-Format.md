# Configuration File Format
--- 
### Overview
* The configuration is of yml format and requires the PyYML library to parse
* In YML format sections are denoted by tabs
* lists are denoted by `-` characters
* name value pairs are denoted by `name`:`value`
* In the config file there are 2 major sections `advanced` and `basics`. Within advanced there are many subsections outlined below.

### Basic Configuration Section
The basic section section consists of the following options: 
* `host` -- the client address
* `port` -- the port the client connects from
* `mode` -- whether the TCP/IP fuzzers read the default values or look for a custom test file
* `payload_file` -- The payload that the IP/TCP fuzzers deliver to the server
* `test_file` -- the file containing the tests to be run. Only read in custom mode
* `max_tests_default` -- max number of values to try for a field in default mode
* `max_tests_custom` -- max number of tests to run from a file in custom mode

### Default Values
All default values are the same as appear in the sample config file [here](https://github.com/asn10038/4182-Fuzzer/blob/master/Code/config.yml) except for max_tests_custom which defaults to 1024

### Advanced Configuration
The advanced configuration determines settings for each kind of fuzzer. The sections below must be subsections in the yml file of advanced.

#### ip_fields
The ip_fields section determines what sections will be fuzzed of the IP Header. Options are the following
* `version`
* `ihl` # internet header length
* `tos` # type of service
* `len` # total length
* `id` # identification
* `flags` # 0|DF|MF
* `frag` # fragment offset
* `ttl` # time to live
* `proto` # protocol
If the field is listed it will be fuzzed. If not it won't be fuzzed

#### tcp_fields
The tcp_fields section determines what sections will be fuzzed of the TCP header. Available options are the following
 * `seq` -- sequence number
 * `ack` -- acknowledgment number (if ACK is set)
 * `dataofs` -- data offset
 * `reserved` -- set reserved flag
 * `flags` -- NS|CWR|ECE|URG|ACK|PSH|RST|SYN|FIN
 * `window` -- window size
 * `urgptr` -- urgent pointer (if URG is set)
If the field is listed it will be fuzzed. If not it won't be fuzzed

#### app_layer
* `numTests` -- the number of tests to run
* `minPayloadSize` -- The minimum payload size to send
* `maxPayloadSize` -- The maximum payload size to send
* `payloadFilePath` -- File to read with custom payloads

#### sniffer_timeout
* sets how long the fuzzer will listen without receiving a response from the server