# System Requirements and Overview
---
## System Requirements / Depedencies
* Python 3.6 and later
* Scapy v2.x
* PyYAML v5.1 and later

## System Overview & repository contents
The system consists of 4 parts outlined below with relevant design decisions and implementation details. Subsequent pages of documentation contain specifics for each part

Please note that for each layer of fuzzing they are done independently and the system does not support fuzzing different layers at the same time

Also note that the system only reads one configuration file and different portions of the configuration file are outlined in different sections. A sample configuration file is included in the repository. 

### Executable Scripts
There are two files that are the executable scripts:
* [Main.py](https://github.com/asn10038/4182-Fuzzer/tree/master/Code/Main.py) -- Runs the fuzzer
* [MainServer.py](https://github.com/asn10038/4182-Fuzzer/tree/master/Code/MainServer.py) -- Runs the test server 

### IP Layer Fuzzing
See detailed documentation [here](https://github.com/asn10038/4182-Fuzzer/wiki/IP-Layer-Fuzzing-Details)

### TCP Layer Fuzzing
See detailed documentation [here](https://github.com/asn10038/4182-Fuzzer/wiki/TCP-Layer-Fuzzing-Details)

### App Layer Fuzzing
See detailed documentation [here](https://github.com/asn10038/4182-Fuzzer/wiki/App-Layer-Fuzzing-Details)

### Test Server
The test server is run using the python socketserver module that comes standard in python 3. It is important to note that due to implementation details this server only works with **python 3.6** and later. It is a very simple server and has many limitations outlined here: [link to other documentation] however it will accommodate what is needed to test the fuzzer. The server requires an available port, a pattern file, and a host to connect with. Sample pattern file included.

### Sample Files
For reference the repository contains sample files required to run everything. There are some slight modifications that need to be made to run the fuzzer/server on a different machine and those changes are outlined in the quickstart guide here: [link to quickstart guide] and in the more detailed wiki pages

**Included Files**

*  `application_layer.txt` -- Payloads read by the application layer fuzzer
*  `pattern.txt` -- pattern file read by the test server that specifies what is an invalid and valid payload
*  `payload.txt` -- a small sample payload used by the ip and tcp layer fuzzers
*  `test.txt` -- a collection of tcp layer custom tests
*  `config.yml` -- a sample configuration file for all testing layers 

Sample Files can be found [here](https://github.com/asn10038/4182-Fuzzer/tree/master/SampleFiles)