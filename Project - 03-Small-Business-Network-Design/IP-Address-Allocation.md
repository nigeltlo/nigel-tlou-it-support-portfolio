# Small Business IP Address Allocation Plan

**Project:** Project 03 – Small Business Network Design  
**Author:** Nigel A. Tlou

## 1. Objective

To create an organised IP address allocation plan for the proposed small business network.

## 2. Proposed Network Configuration

| Setting | Allocation |
|---|---|
| Network address | 192.168.10.0 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.10.1 |
| Broadcast address | 192.168.10.255 |
| DHCP range | 192.168.10.100–192.168.10.199 |

## 3. Device IP Address Allocation

| Device | IP Address | Allocation |
|---|---|---|
| Router | 192.168.10.1 | Static |
| Network switch | 192.168.10.2 | Static |
| Wireless access point | 192.168.10.3 | Static |
| Network printer | 192.168.10.10 | Static |
| Employee computers | DHCP range | Automatic |
| Mobile devices | DHCP range | Automatic |

## 4. Explanation

- Static IP addresses are assigned to important network infrastructure.
- DHCP automatically assigns addresses to employee computers and mobile devices.
- The default gateway allows devices to communicate outside the local network.
- The subnet mask identifies the network portion of an IP address.

## 5. Important Note

These addresses are a proposed example for the business network design. They have not been configured on a physical business network.

## 6. Conclusion

A structured IP address allocation plan makes network administration easier, reduces address conflicts and supports efficient troubleshooting.
