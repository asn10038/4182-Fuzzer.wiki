# IP Layer Fuzzing Details
---

### Fuzzing Overview and Design Decisions
The IP Layer fuzzing works by creating a TCP connection and then sending IP layer fuzzed packets. If you close and reopen the connection you may need to use a different port number.
The packets also deliver the bytes listed in payload.txt 

### Fields to Fuzz
The IP Layer fuzz's the following fields:
* `version`
* `ihl` -- internet header length
* `tos` -- type of service
* `len` -- total length
* `id` -- packet id
* `frag` -- fragment offset
* `ttl` -- time to live
* `proto` -- protocol

### Default Tests
The default tests fuzz all of the fields listed above with all random values.

### Custom Tests
Custom tests can be specified in a file with name value pairs as show in the sample ip_layer.txt file [here](https://github.com/asn10038/4182-Fuzzer/tree/master/SampleFiles)

Each line in the file represents a single fuzzed packet that will be sent.

You can only specify up to 1024 tests in a single file.

### Configuration options
You can specify which fields to fuzz in the configuration file. See the `ip_fields` section of the sample config file [here] (https://github.com/asn10038/4182-Fuzzer/blob/master/Code/config.yml)