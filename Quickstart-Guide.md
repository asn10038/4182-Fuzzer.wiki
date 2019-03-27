# Quickstart Guide

### Install requirements:
* `pip install -r requirements.txt`

### Machine configurations
1. Turn off IP Tables (need sudo privileges): `sudo iptables -A OUTPUT -p tcp --tcp-flags RST RST -j DROP`
2. Use ifconfig to figure out client’s IP address
3. Make corresponding changes in `config.yml` or use command line parameters -s client_ip_addr (Command line parameters, when used, will overwrite config.yml)
4. Run `sudo python3 Main.py ip/tcp/app server_ip_addr server_port [-s client_ip_addr] [-t client_port]`

### Quickstart Steps
1. Use ifconfig to figure out server’s IP address
2. Run `python MainServer.py pattern_file -s server_ip_addr`
3. Use command line parameters`python Main.py -s [server_ip_addr]` (Note that localhost does not work)


