# Basic Network Sniffer – CodeAlpha Task 1

## Description
A Python program using Scapy to capture live network packets and display:
- Source & destination IP addresses
- Protocol (TCP/UDP/ICMP)
- Source & destination ports (for TCP/UDP)
- First 60 bytes of payload

## Requirements
- Python 3
- Scapy (`pip install scapy`)
- Administrator/root privileges to capture packets

## How to Run
```bash
sudo python3 sniffer.py   # Linux/macOS
# or run as Administrator on Windows