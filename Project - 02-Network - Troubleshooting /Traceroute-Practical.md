# Network Troubleshooting – Traceroute Practical

**Author:** Nigel A. Tlou  
**Date:** 21 December 2026  
**Tool:** Network Analyzer Lite (Android)  
**Destination:** google.com  
**Connection:** Telkom mobile network

## 1. Objective

To use the Route (Traceroute) utility to examine the network path towards a remote destination and identify responding network hops.

## 2. Test Results

| Measurement | Result |
|---|---|
| Destination | google.com |
| Hops displayed | 1–13 |
| Hop 1 IP address | 172.17.39.1 |
| Hop 1 response time | 39.0 ms |
| Hops with visible responses | 1 |
| Hops without visible responses | 2–13 |

## 3. Findings and Analysis

The traceroute test displayed 13 hop entries.

The first hop responded with the private IPv4 address 172.17.39.1 and a response time of 39.0 milliseconds.

Hops 2 to 13 did not display responses during the test.

Some network devices or mobile network providers may filter or restrict traceroute responses. Therefore, the missing responses do not necessarily indicate a network failure.

## 4. Technical Skills Demonstrated

- Using a traceroute utility.
- Understanding network hops.
- Identifying private IPv4 addresses.
- Reading network response times.
- Investigating network paths.
- Recognising possible network filtering.
- Recording and analysing troubleshooting results.

## 5. Conclusion

The practical demonstrated how traceroute can be used to investigate the path towards a remote destination.

The first hop responded successfully, while subsequent hops did not display responses. Further testing using another network or traceroute method could help determine why later hops were not visible.
