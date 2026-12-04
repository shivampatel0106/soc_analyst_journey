Day 1 — SOC Analyst Networking Notes
1. Networking
A computer network connects devices so they can communicate and share resources.

2. Network Types
LAN: Local Area Network.
WAN: Wide Area Network.

3. Network Devices
Router: Connects different networks.
Switch: Connects devices within a LAN.
Firewall: Controls network traffic based on rules.
Access Point: Provides wireless network connectivity.
Server: Provides services or resources.
Client: Requests services from a server.

4. Addressing
IP address: Logical network address.
MAC address: Network interface hardware address.
Port: Identifies a service endpoint on a device.
Default gateway: Next hop for traffic going outside the local network.

5. Network Protocols
TCP: Reliable, connection-oriented transport.
UDP: Connectionless transport.
DNS: Resolves domain names to IP addresses.
DHCP: Assigns network configuration automatically.
HTTP: Web communication.
HTTPS: Encrypted web communication.

6. Important Ports
22: SSH
53: DNS
80: HTTP
443: HTTPS
3389: RDP
    
7. Mac Terminal Commands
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

8. SOC Relevance
A SOC analyst uses network information to investigate:
Suspicious IP addresses.
Unusual outbound connections.
Suspicious DNS requests.
Unexpected open ports.
Repeated connection attempts.
Possible communication with malicious infrastructure.

9. Important
A single unusual connection or open port does not prove an attack. Investigate the process, context, evidence and expected behaviour before making a conclusion.



