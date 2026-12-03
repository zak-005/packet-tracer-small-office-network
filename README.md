# packet-tracer-small-office-network

Small office network in Cisco Packet Tracer with DHCP, DNS, HTTP, inter-network routing, and troubleshooting notes

## Topology

- 1 router (2911) connecting two networks
- 2 switches (2960)
- 3 PCs (DHCP clients) and an Office Server on the Office LAN
- 1 Remote Server on a separate network

## IP addressing

| Device | IP address | Gateway | Method |
|---|---|---|---|
| Router G0/0 | 192.168.10.1/24 | n/a | Static |
| Router G0/1 | 192.168.20.1/24 | n/a | Static |
| Office Server | 192.168.10.10/24 | 192.168.10.1 | Static |
| PC1 to PC3 | 192.168.10.100 onward | 192.168.10.1 | DHCP |
| Remote Server | 192.168.20.10/24 | 192.168.20.1 | Static |

## Services

- **DHCP** (Office Server): hands out IP, gateway, and DNS to the PCs
- **DNS** (Office Server): `office.local` and `remote.local` records
- **HTTP**: a web page on each server

## Router configuration

```
hostname OFFICE-R1
interface g0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
```

## Tests and results

| Test | Result |
|---|---|
| `ipconfig` on PC shows IP, gateway, and DNS | Pass |
| `ping 192.168.20.10` across the router (0% loss) | Pass |
| `ping remote.local` (DNS resolution) | Pass |
| `http://office.local` and `http://remote.local` in browser | Pass |
| `tracert 192.168.20.10` shows router hop | Pass |

## Troubleshooting notes

**1. PCs received a default gateway of 0.0.0.0**
- Symptom: PCs got an IP from DHCP but the gateway showed 0.0.0.0.
- Diagnosis: `ipconfig` showed the missing gateway. The server's default `serverPool` was answering with no gateway, while my custom pool was not being used.
- Fix: edited `serverPool` with gateway 192.168.10.1 and DNS 192.168.10.10, saved it, and renewed DHCP on the PC.

**2. First ping timed out, the rest succeeded**
- Symptom: 1 of 4 packets lost on the first ping to the remote server.
- Diagnosis: the first packet is used for ARP resolution. A second ping showed 0% loss.
- Fix: none needed. This is normal behavior.

## Skills practiced

IP addressing, subnetting basics, DHCP, DNS, HTTP, default gateways, Cisco IOS CLI, `ipconfig`, `ping`, `tracert`, and troubleshooting.

## Files

- `Office_Network.pkt`: the Packet Tracer project file
- `Office_Topology/`: test results and topology
