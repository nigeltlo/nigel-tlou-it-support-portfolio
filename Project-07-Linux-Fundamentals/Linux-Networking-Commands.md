# Linux Networking Commands

## Objective
Understand basic Linux networking commands used to inspect network connections, diagnose connectivity problems and identify network configuration details.

## 1. Display Network Interfaces

```bash
ip addr
```

Displays network interfaces and their assigned IP addresses.

## 2. Display Routing Information

```bash
ip route
```

Displays the system's routing table and default gateway information.

## 3. Test Network Connectivity

```bash
ping -c 4 8.8.8.8
```

Sends four test packets to an external IP address.

A successful response indicates that the destination is reachable, but does not prove that every network service is working.

## 4. Test DNS Resolution

```bash
nslookup google.com
```

Looks up DNS information for a domain.

An alternative is:

```bash
getent hosts google.com
```

## 5. Display Active Network Connections

```bash
ss -tuln
```

Displays listening TCP and UDP sockets.

## 6. Trace Network Routes

```bash
traceroute google.com
```

Shows the network path towards a destination, where the traceroute utility is installed.

Some networks block or restrict traceroute responses.

## 7. Display Hostname

```bash
hostname
hostname -I
```

- `hostname` displays the system's hostname.
- `hostname -I` displays assigned IP addresses where supported.

## 8. Basic Network Troubleshooting

If a Linux computer cannot access the internet:

1. Check network interfaces using `ip addr`.
2. Check the default route using `ip route`.
3. Test connectivity using `ping`.
4. Test DNS using `nslookup`.
5. Inspect active sockets using `ss`.
6. Record the results and investigate further.

## Practical Exercise
In a Linux learning environment:

1. Run `ip addr`.
2. Run `ip route`.
3. Test connectivity using `ping -c 4 8.8.8.8`.
4. Test DNS using `nslookup google.com`.
5. Run `ss -tuln`.
6. Record actual results and explain what they mean.

## Key Learning Points
- IP addresses identify network interfaces.
- Routing tables help determine where traffic is sent.
- Ping tests basic network reachability.
- DNS translates domain names into IP addresses.
- Socket information helps technicians inspect network services.

## Practical Status
These commands are documented as a learning reference. Actual test results must be recorded after running them in a Linux environment.e2
