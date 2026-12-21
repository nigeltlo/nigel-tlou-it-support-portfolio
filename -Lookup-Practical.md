# Project 02: Network Troubleshooting – DNS Lookup Practical

**Author:** Nigel A. Tlou  
**Project Type:** Practical Networking Exercise  
**Tool Used:** Network Analyzer Lite (Android)  
**Date:** 21 December 2026

## 1. Project Objective

The objective of this practical was to understand how the Domain Name System (DNS) works by performing different DNS record lookups using Google’s domain, google.com.

## 2. Tools and Environment

- Android smartphone
- Network Analyzer Lite
- Mobile internet connection
- DNS lookup functionality

## 3. Practical Exercises and Results

### Exercise 1: A Record (IPv4)

- Domain: google.com
- Status: NOERROR
- IPv4 Address: 142.251.216.142
- Query Time: 34 ms
- TTL: 146 seconds

**Finding:** Successfully retrieved an IPv4 address through an A record lookup.

### Exercise 2: AAAA Record (IPv6)

- Domain: google.com
- Status: NOERROR
- IPv6 Address: 2c0f:fb50:4002:806::200e
- Query Time: 60 ms
- TTL: 120 seconds

**Finding:** Successfully retrieved an IPv6 address through an AAAA record lookup.

### Exercise 3: CNAME Record

- Domain: google.com
- Status: NOERROR
- Result: No CNAME result displayed
- Query Time: 65 ms

**Finding:** The query completed successfully, but no CNAME record was displayed.

### Exercise 4: MX Record

- Domain: google.com
- Status: NOERROR
- Mail Server Returned: smtp.google.com
- Query Time: 242 ms
- TTL: 300 seconds

**Finding:** Retrieved an MX-related DNS response.

### Exercise 5: NS Record

- Domain: google.com
- Status: NOERROR
- Nameservers:
  - ns1.google.com
  - ns2.google.com
  - ns3.google.com
  - ns4.google.com
- Query Time: 40 ms
- TTL: 88,179 seconds

**Finding:** Retrieved four nameserver records associated with the domain.

### Exercise 6: TXT Record

- Domain: google.com
- Status: NOERROR
- TXT Result: onetrust-domain-verification=6d685f1d41a94696ad7ef771f68993e0
- Query Time: 233 ms
- TTL: 300 seconds

**Finding:** Retrieved a TXT record containing a domain verification value.

### Exercise 7: PTR Record (Reverse DNS)

- IP Address: 142.251.216.142
- Status: NOERROR
- Hostname: lcjnbi-ag-in-f14.1e100.net
- Query Time: 262 ms
- TTL: 3,600 seconds

**Finding:** Successfully performed a reverse DNS lookup to retrieve a hostname associated with an IP address.

## 4. Skills Practised

- Understanding IPv4 and IPv6 addressing.
- Performing DNS record lookups.
- Identifying DNS record types.
- Understanding DNS query responses.
- Interpreting DNS query times.
- Understanding Time To Live (TTL).
- Performing reverse DNS lookups.
- Recording and documenting technical findings.

## 5. Conclusion

I successfully performed seven DNS lookup exercises using Network Analyzer Lite.

The practical improved my understanding of DNS resolution, IP addressing, mail server records, nameservers and reverse DNS.

These are foundational networking skills relevant to IT Support and Help Desk roles.

**Project Status:** Practical exercises completed.
