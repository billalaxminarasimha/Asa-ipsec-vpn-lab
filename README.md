# Asa-ipsec-vpn-lab
Secure IPsec VPN connectivity from Head Office and Branch Office to a Client network using three Cisco ASA firewalls over an ISP, with ACL-based access control. Built in Cisco Packet Tracer.

## Objective
Connect Head Office (HO) and Branch Office (BO) to a Client network over an ISP
using Cisco ASA 5506 firewalls, with controlled access for developers.
Built in Cisco Packet Tracer.

## IP Addressing

**Head Office**
- Server network: 10.0.0.0/8
- Developer network: 20.0.0.0/8
- Firewall outside IP: 100.0.0.2

**Branch Office**
- Server network: 30.0.0.0/8
- Developer network: 40.0.0.0/8
- Firewall outside IP: 110.0.0.2

**Client**
- Server network: 192.168.10.0/24
- Firewall outside IP: 120.0.0.2

## Access Rules
- HO developers can access the HO server and Client server.
- BO developers can access the BO server and Client server.
- Developers cannot access the other office's server.

## What I Configured
- Interfaces and security levels
- Default routes
- Extended named ACLs
- IKEv1 IPsec site-to-site VPN (AES, SHA, DH group 2)
- ICMP inspection

## Network Topology
![Network topology](Topology.png)

## Project Files
- [ASA Firewall VPN Project - Packet Tracer File](Asa-vpn-lab.pkt)
- [ASA Firewall VPN Project - Documentation](Documentation.pdf)

## How to Test

Open the file in Packet Tracer and wait for the links to turn green. Then open Command Prompt on a developer laptop and try these.

From the Head Office laptop:

    ping 10.0.0.2
    ping 192.168.10.2
    ping 30.0.0.2

The first two should work. The last one should fail, because Head Office developers are not allowed to access the Branch server.

From the Branch Office laptop:

    ping 30.0.0.2
    ping 192.168.10.2
    ping 10.0.0.2

Same here: the first two should work and the last one should fail.

Note: the first ping may time out, so just run it again.k

## Verification
- `ping` from the developer laptops
- `show crypto isakmp sa`
- `show crypto ipsec sa`

## Note
The pre-shared key used here is for lab practice only.

## Author
Billa Laxminarasimha – [www.linkedin.com/in/billa-laxminarasimha-b95297317]
