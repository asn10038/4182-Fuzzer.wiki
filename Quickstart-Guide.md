# Quickstart Guide

### Prerequisites
* Python version 3.6 or higher. If your system Python version is 2, but you have Python 3 installed, use the commands `python3` and `pip3`.

### Install requirements:
* `pip install -r requirements.txt`

### Machine configurations
* Turn off IP Tables (need root privileges): `sudo iptables -A OUTPUT -p tcp --tcp-flags RST RST -j DROP`

### Quickstart Steps (Fuzzer)
1. Use `ifconfig` to figure out client’s IP address.
2. Set the client's IP address correctly, either in the configuration file or with the command line option `-s <client_ip_addr>`. The default configuration uses `localhost`, but this will NOT work, because `localhost` uses the loopback interface.
3. Run fuzzer (need root privileges): `sudo python Main.py ip/tcp/app <server_ip_addr> <server_port> [-s client_ip_addr] [-t client_port]`.
4. For more options, run `python Main.py --help`.

### Quickstart Steps (Server)
1. Use `ifconfig` to figure out server’s IP address.
2. Set the server's IP address correctly with the command line option `-s <server_ip_addr>`. The default configuration uses `localhost`, but this will NOT work, because `localhost` uses the loopback interface.
3. Run server: `python MainServer.py <pattern_file> [-s server_ip_addr] [-p server_port]`.
4. For more options, run `python MainServer.py --help`.
