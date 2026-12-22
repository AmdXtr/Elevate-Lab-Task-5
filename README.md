# Task 5: Network Traffic Capture and Analysis using Wireshark

## Objective
Capture live network packets and identify basic protocols and traffic types.

## Tools and Environment
- Wireshark
- Kali Linux on Oracle VirtualBox
- Interface: `eth0`

## What I Did
1. Started a live packet capture on `eth0`.
2. Generated traffic from the terminal:
   ```bash
   sudo ip neigh flush all
   ping -c 4 google.com
   nslookup example.com
   curl http://example.com
   curl https://www.google.com
   ```
3. Stopped the capture and examined the packets by protocol.
4. Saved the capture in `.pcap` format.
5. Wrote a short report of the findings.

## Protocols Identified
| Protocol | Purpose | Observation |
|---|---|---|
| ARP | IP to MAC address mapping | Gateway MAC address resolved |
| DNS | Domain name resolution | Queries for google.com, example.com and www.google.com |
| ICMP | Connectivity test | 4 ping requests and 4 replies |
| ICMPv6 | IPv6 network discovery | Neighbor Solicitation and Advertisement |
| NTP | Time synchronisation | Client and server messages |
| TCP | Reliable data delivery | Three-way handshake and connection close |
| HTTP | Unencrypted web traffic | `GET /` request and `200 OK` response |
| TLS | Encrypted web traffic | Encrypted application data on port 443 |

## Key Findings
- 177 packets were captured with none dropped.
- DNS resolution happened before the web connections.
- HTTP data is readable in plain text, while TLS data is encrypted.
- IPv6 connection attempts on port 80 were reset, and the connection then succeeded over IPv4.

## Files
- `task5_capture.pcap`: packet capture
- `README.md`: project description

## Note
The traffic was captured on my own virtual machine for learning purposes.
