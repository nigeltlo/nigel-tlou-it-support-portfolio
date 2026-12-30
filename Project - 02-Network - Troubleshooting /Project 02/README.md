# Project 02: Networking Fundamentals & Troubleshooting Lab

## Project Overview

This project demonstrates practical networking and troubleshooting skills using Android and Termux.

## Practical Exercises

### Exercise 01: IPv6 DNS Resolution

Command:
`nslookup -type=AAAA google.com`

Result: SUCCESS

IPv6 address resolved:
`2c0f:fb50:4002:805::200e`

### Exercise 02: IPv4 DNS Resolution

Command:
`nslookup -type=A google.com`

Result: SUCCESS

IPv4 address resolved:
`142.251.47.206`

### Exercise 03: Network Connectivity Testing

Command:
`ping -c 4 google.com`

Results:
- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Average latency: 98.103 ms

Result: SUCCESS

### Exercise 04: HTTPS Connectivity Testing

Command:
`curl -I https://google.com`

HTTP response:
`HTTP/2 301`

Result: SUCCESS

The server redirected the request to https://www.google.com/.

## Skills Demonstrated

- DNS troubleshooting
- IPv4 and IPv6 fundamentals
- Network connectivity testing
- ICMP and ping diagnostics
- HTTPS connectivity
- HTTP response-header analysis
- Linux command-line operations

## Evidence

The following practical evidence is available:

- GitHub HTTPS Connectivity Test (PDF)
- DNS resolution test results
- IPv4 and IPv6 address resolution
- Network connectivity and ping diagnostics

Evidence files are stored in this project's repository.


## Environment

- Device: Android smartphone
- Terminal: Termux
- DNS server: Google Public DNS (8.8.8.8)

---

**Author:** Nigel Tlou  
**Project:** IT Support & Networking Portfolio  
**Year:** 2026–2027
