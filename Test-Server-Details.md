# Test Server Details
---
### Server Overview and Design Decisions
Server is built using the python socket server module standard in python 3 but requires **3.6** and higher. 

The server only handles one connection at a time.
The server responds with a single byte of 0x00 if the incoming data begins with the pattern specified in the *pattern file* and 0xFF if not. 


### Pattern File
The pattern file is the first command line argument required by the server and  reads the data in as hex. The size of the pattern file is limited to 500 bytes. The pattern file should be a hex string without spaces. Some spaces may be tolerated but this behavior isn't guaranteed. 
See the example pattern file here for an example with tolerated spaces: [here](https://github.com/asn10038/4182-Fuzzer/blob/master/SampleFiles/pattern.txt)


### Configuration Options
All configuration options are passed in via the command line. 
The command line options are as follows:
* `-o` The output file to print the number of valid and invalid packets received
* `-p` The port that the server listens on
* `-s` The host the server binds to
* `-v` Run the server with debugging messages
* `-h` Display the help message  

Keep in mind binding to localhost makes the server non accessible to the public.

### Default Configuration
By default the server binds to localhost on port 8000

### Run Commands
Run the server with default configuration with the following command
To run the server run: `MainServer.py` [here](https://github.com/asn10038/4182-Fuzzer/blob/master/Code/MainServer.py)
* `python MainServer.py [path/to/pattern_file]`