**All terminal commands used on DAY 01, with explanations. **

ifconfig: Displays network interfaces.

networksetup -listallhardwareports: Lists hardware ports.

ipconfig getifaddr en0: Displays the IPv4 address for en0.

route -n get default: Displays the default route.

ping -c 4 8.8.8.8: Tests ICMP connectivity.

nslookup google.com: Performs a DNS lookup.

dig google.com: Queries DNS.

netstat -an: Displays network connections and listening sockets.

lsof -nP -iTCP -sTCP:LISTEN: Lists TCP listening processes.

traceroute google.com: Attempts to show network hops.
