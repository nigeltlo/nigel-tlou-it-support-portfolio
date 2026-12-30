# Network Connectivity Troubleshooting – Ping Test

**Author:** Nigel A. Tlou  
**Date:** 21 December 2026  
**Tool:** Network Analyzer Lite (Android)  
**Test destination:** 8.8.8.8 (Google Public DNS)

## 1. Objective

To test network connectivity between an Android device and a remote IP address using the Ping utility.

## 2. Test Results

| Measurement | Result |
|---|---:|
| Packets sent | 61 |
| Packets received | 61 |
| Packets lost | 0 |
| Packet loss | 0% |
| Minimum response time | 32.5 ms |
| Maximum response time | 208.7 ms |
| Average response time | 45.0 ms |

## 3. Findings

The device successfully received replies to all 61 ping requests sent to 8.8.8.8.

There was no packet loss during the test. The average response time was 45.0 milliseconds.

The response times varied between 32.5 ms and 208.7 ms, showing that network latency was not constant throughout the test.

## 4. Technical Skills Demonstrated

- Using the Ping utility to test network connectivity.
- Testing connectivity to a remote IP address.
- Understanding packet transmission and packet loss.
- Reading and interpreting response times.
- Understanding basic network latency.
- Recording and documenting troubleshooting results.
- General 
- ### 5. Technical Analysis

The ping test successfully established communication between the Android device and Google's public DNS server at 8.8.8.8.

- **100% successful replies:** All 61 packets received a response, indicating successful connectivity during the test.
- **0% packet loss:** No packets were lost, suggesting a stable connection during this test period.
- **Average latency of 45.0 ms:** The average round-trip response time was relatively low.
- **Latency variation:** Response times ranged from 32.5 ms to 208.7 ms, indicating occasional fluctuations in network response time.

**Troubleshooting interpretation:** The results suggest that basic IP connectivity was working successfully. However, a single successful ping test does not guarantee that every network service or application is functioning correctly.

## 6. Conclusion

The ping test confirmed successful connectivity to 8.8.8.8 during the test period, with 0% packet loss.

This practical demonstrates basic network connectivity testing and the ability to interpret ping results during an initial network troubleshooting process.
