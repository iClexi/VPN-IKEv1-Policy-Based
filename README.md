<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">Policy-based site-to-site IPsec VPN with IKEv1</h1>

[Video](https://youtu.be/XTnlDhsIsxg) · [Technical report (PDF)](docs/technical-report.en.pdf) · [Device configurations](scripts/)

> The screenshots come from the original lab. Identifying details have been masked in this edition. The configuration files use placeholders for private fields. Use them as references.

In GNS3, R1 and R2 use ACL `110` to select packets between `192.168.45.0/24` and `192.168.84.0/24`. The crypto map on each WAN interface applies IPsec to those packets. The ISP forwards traffic between peers.

## Contents

1. [Overview](#overview)
2. [Lab objective](#lab-objective)
3. [GNS3 topology](#gns3-topology)
4. [Repository structure](#repository-structure)
5. [Concepts used](#concepts-used)
6. [IP addressing](#ip-addressing)
7. [VLANs](#vlans)
8. [VPN Parameters](#vpn-parameters)
9. [Configuration](#configuration)
10. [Device configuration files](#device-configuration-files)
11. [Packet flow](#packet-flow)
12. [Connectivity tests](#connectivity-tests)
13. [Verification commands](#verification-commands)
14. [Expected result](#expected-result)
15. [Result](#result)

## Overview

This repository contains the scripts, evidence, documentation and demonstration video for a **policy-based IKEv1 site-to-site IPsec VPN**.

The goal is to connect two LANs. LAN A sits behind R1 and LAN B behind R2.

```text
LAN A: 192.168.45.0/24
LAN B: 192.168.84.0/24
```

## Lab objective

The aim of this lab is to configure and demonstrate a policy-based IKEv1 site-to-site IPsec VPN.

- A topology with two VPN peers.
- An ISP router providing transit.
- One LAN at each site.
- IPsec configured with IKEv1.
- A traffic selection ACL.
- A crypto map applied to the WAN interface.
- Connectivity tests between PC-A and PC-B.
- IKEv1 and IPsec verification using show commands.

## GNS3 topology

```text
PC-A --- SW1 --- R1 --- ISP --- R2 --- SW2 --- PC-B
```

![General topology](images/01_Topologia_GNS3.png)

Follow each access segment from the bottom up. SW1 and SW2 connect each PC to its gateway. When comparing ACL `110` with the map, look for the LAN subnets in the ACL and the opposite router’s WAN address in `set peer`.

## Repository structure

| Folder | Lab material |
| --- | --- |
| [`scripts/`](scripts/) | Site, LAN and ISP configurations. R1 and R2 contain the traffic selection rules. |
| [`images/`](images/) | Topology and lab evidence. The guide includes 28 images alongside the steps they illustrate. |
| `docs/` | Technical report linked at the top of the guide and a Spanish translation of the license. |

### Files by device

- **ISP** · [`ISP.cfg`](scripts/ISP.cfg)
- **PC-A** · [`PC-A.cfg`](scripts/PC-A.cfg)
- **PC-B** · [`PC-B.cfg`](scripts/PC-B.cfg)
- **R1** · [`R1-IKEv1-Policy-Based.cfg`](scripts/R1-IKEv1-Policy-Based.cfg)
- **R2** · [`R2-IKEv1-Policy-Based.cfg`](scripts/R2-IKEv1-Policy-Based.cfg)
- **SW1** · [`SW1.cfg`](scripts/SW1.cfg)
- **SW2** · [`SW2.cfg`](scripts/SW2.cfg)

## Concepts used

### VPN

A virtual private network (VPN) connects sites across a transit network. In this lab the two routers protect traffic as it crosses the ISP.

### Site-to-Site VPN

The site-to-site VPN links two local networks.

- LAN A behind R1.
- LAN B behind R2.

This simulates the case of two branches that need to communicate securely.

### IPSec

R1 and R2 are the IPsec endpoints. Each host sends packets to its local LAN gateway.

IPSec allows:

- Traffic encryption.
- Integrity verification.
- Peer authentication.
- Communication protection between networks.

### IKEv1

IKEv1 negotiates security parameters between the two routers before IPsec protects LAN packets.

R1 and R2 negotiate these parameters.

- AES 256 encryption.
- SHA hash.
- Pre-shared key authentication.
- Diffie-Hellman Group 14.
- Negotiation lifetime.

In the `show crypto isakmp sa` captures, the `state` and `status` columns describe the IKEv1 association. User traffic needs a separate check.

```text
QM_IDLE ACTIVE
```

### Policy-based VPN

This VPN is policy-based because the traffic that will be encrypted is defined through an ACL.

In R1, the interesting traffic is:

```text
192.168.45.0/24 to 192.168.84.0/24
```

In R2, the interesting traffic is:

```text
192.168.84.0/24 to 192.168.45.0/24
```

If the traffic matches that policy, it is encrypted by IPSec. If it does not match, it does not enter the VPN tunnel.

## IP addressing

| Device | Interface | IP address | Function |
|---|---|---|---|
| PC-A | e0 | 192.168.45.10/24 | LAN A Host |
| R1 | Gi0/1 | 192.168.45.1/24 | LAN A Gateway |
| R1 | Gi0/0 | 20.25.8.46/30 | WAN / VPN Peer |
| ISP | Gi0/0 | 20.25.8.45/30 | Link towards R1 |
| ISP | Gi0/1 | 20.25.8.49/30 | Link towards R2 |
| R2 | Gi0/0 | 20.25.8.50/30 | WAN / VPN Peer |
| R2 | Gi0/1 | 192.168.84.1/24 | LAN B Gateway |
| PC-B | e0 | 192.168.84.10/24 | LAN B Host |

## VLANs

Although the VPN is configured on the routers, the switches organize each local network through VLANs.

| Switch | VLAN | Name | Uso |
|---|---:|---|---|
| SW1 | 10 | LAN_A | Segment of PC-A and R1 |
| SW2 | 20 | LAN_B | Segment of PC-B and R2 |

Check VLAN membership on each site’s switch. The ISP connects the routers’ WAN interfaces.

## VPN Parameters

| Parameter | Value |
|---|---|
| Type of VPN | IPSec Site-to-Site |
| IKE Version | IKEv1 |
| Design | Policy-Based |
| Authentication | Pre-Shared Key |
| Pre-shared key | `<LAB_KEY>` |
| IKE Encryption | AES 256 |
| Hash | SHA |
| Diffie-Hellman | Group 14 |
| Lifetime | 86400 seconds |
| Transform Set | TS-IKEV1 |
| IPSec Protection | ESP-AES 256 + ESP-SHA-HMAC |
| IPSec Mode | Tunnel |
| Crypto Map | MAP-IKEV1 |
| Interesting Traffic ACL | 110 |

## Configuration

The blocks and editor screenshots show the intended configuration. Console output in the tests shows what became active. `<LAB_KEY>` stands in for the key in the examples. Keep actual values out of shared screenshots and logs.

### Basic Configuration of R1 and R2

The R1 file uses the hostname shown at its prompt. Both configuration files include `no ip domain-lookup`.

```cisco
hostname R1-IKEV1-POLICY
no ip domain-lookup
```

The command `hostname` identifies the device within the lab.
`no ip domain-lookup` disables automatic DNS lookups. The R2 error capture still shows lookup attempts. The configuration file and this capture document different stages of the work.

### Configuration of WAN and LAN Interfaces

On R1, the WAN interface towards the ISP was configured:

```cisco
interface GigabitEthernet0/0
 description WAN-HACIA-ISP-G0/0
 ip address 20.25.8.46 255.255.255.252
 no shutdown
```

The LAN interface was also configured as the gateway of PC-A:

```cisco
interface GigabitEthernet0/1
 description LAN-A-HACIA-SW1-G0/0
 ip address 192.168.45.1 255.255.255.0
 no shutdown
```

The same process was performed on R2, but with the addressing on the right side:

```cisco
interface GigabitEthernet0/0
 description WAN-HACIA-ISP-G0/1
 ip address 20.25.8.50 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 description LAN-B-HACIA-SW2-G0/0
 ip address 192.168.84.1 255.255.255.0
 no shutdown
```

The command `no shutdown` activates the interface. Without this command, the interface may remain administratively disabled.

### Default Route Configuration

On R1, a default route towards the ISP was configured:

```cisco
ip route 0.0.0.0 0.0.0.0 20.25.8.45
```

On R2, a default route towards the ISP was configured:

```cisco
ip route 0.0.0.0 0.0.0.0 20.25.8.49
```

The default routes point each WAN toward the ISP. On the way out, the map selects LAN packets that match the ACL.

#### Set the WAN, LAN and default route on R1

Assign `20.25.8.46/30` to `GigabitEthernet0/0` and `192.168.45.1/24` to `GigabitEthernet0/1`. Bring both interfaces up with `no shutdown` and use `20.25.8.45` as the next hop.

![Set the WAN, LAN and default route on R1](images/steps/set-the-wan-lan-and-default-route-on-r1.png)

### IKEv1 Configuration

IKEv1 policy was configured on both routers:

```cisco
crypto isakmp policy 10
 encr aes 256
 hash sha
 authentication pre-share
 group 14
 lifetime 86400
```

This block defines the initial negotiation parameters of the VPN:

- `encr aes 256`: uses AES 256-bit for encryption.
- `hash sha`: uses SHA for integrity.
- `authentication pre-share`: uses pre-shared key.
- `group 14`: uses Diffie-Hellman group 14.
- `lifetime 86400`: defines the lifetime of the security association.

#### Match the IKE policy on both routers

The policy `10` block specifies AES-256, SHA, pre-shared authentication, group `14` and a lifetime of `86400` seconds. Compare these values in both files. This figure shows the template. The negotiation state appears in the test output.

![Match the IKE policy on both routers](images/steps/match-the-ike-policy-on-both-routers.png)

### Pre-shared key configuration

On R1 the pre-shared key was configured pointing to R2's WAN:

```cisco
crypto isakmp key <LAB_KEY> address 20.25.8.50
```

On R2 the same key was configured pointing to R1's WAN:

```cisco
crypto isakmp key <LAB_KEY> address 20.25.8.46
```

Both routers must use the same key to authenticate correctly.

### IPSec transform-set configuration

The transform-set was configured on both routers:

```cisco
crypto ipsec transform-set TS-IKEV1 esp-aes 256 esp-sha-hmac
 mode tunnel
```

This block defines how IPSec will protect the actual traffic:

- `esp-aes 256`: encrypts the traffic using AES 256.
- `esp-sha-hmac`: validates integrity with SHA-HMAC.
- `mode tunnel`: encapsulates the entire IP packet, ideal for Site-to-Site VPN.

### Interesting traffic ACL configuration

On R1 ACL 110 was configured to protect traffic from LAN A to LAN B:

```cisco
access-list 110 permit ip 192.168.45.0 0.0.0.255 192.168.84.0 0.0.0.255
```

On R2 the ACL was configured in the opposite direction:

```cisco
access-list 110 permit ip 192.168.84.0 0.0.0.255 192.168.45.0 0.0.0.255
```

This ACL is the part that makes the VPN policy-based. The traffic that matches this rule will be encrypted by IPSec.

### Crypto map configuration

On R1 the crypto map was configured towards R2:

```cisco
crypto map MAP-IKEV1 10 ipsec-isakmp
 description VPN-IKEV1-POLICY-HACIA-R2
 set peer 20.25.8.50
 set transform-set TS-IKEV1
 match address 110
```

On R2 the crypto map was configured towards R1:

```cisco
crypto map MAP-IKEV1 10 ipsec-isakmp
 description VPN-IKEV1-POLICY-HACIA-R1
 set peer 20.25.8.46
 set transform-set TS-IKEV1
 match address 110
```

The crypto map links three important elements:

- The remote peer.
- The IPSec transform-set.
- The ACL for interesting traffic.

### Application of the crypto map on the WAN interface

On both routers, the crypto map was applied on the WAN interface:

```cisco
interface GigabitEthernet0/0
 crypto map MAP-IKEV1
```

The `interface GigabitEthernet0/0` section binds the map to the WAN. To check the binding, compare the map and interface names in `show crypto ipsec sa`.

#### Bind ACL 110 to MAP-IKEV1

On R1, `match address 110` selects LAN A to LAN B. The map refers to `TS-IKEV1` and peer `20.25.8.50`. Apply `crypto map MAP-IKEV1` to the WAN interface.

![Bind ACL 110 to MAP-IKEV1](images/steps/bind-acl-110-to-map-ikev1.png)

### Configuration of the ISP

The ISP only has addressing on its interfaces. It has no VPN configuration:

```cisco
interface GigabitEthernet0/0
 description HACIA-R1-G0/0
 ip address 20.25.8.45 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 description HACIA-R2-G0/0
 ip address 20.25.8.49 255.255.255.252
 no shutdown
```

The ISP only allows connectivity between R1 and R2.

#### Connect both WAN segments on the ISP

The two ISP interfaces use `20.25.8.45` and `20.25.8.49` with mask `255.255.255.252`. Save with `write memory`.

![Connect both WAN segments on the ISP](images/steps/connect-both-wan-segments-on-the-isp.png)

### Switch configuration

VLAN 10 was configured on SW1 for LAN A:

```cisco
vlan 10
 name LAN_A
```

The ports towards R1 and PC-A were set to access mode within VLAN 10.

VLAN 20 was configured on SW2 for LAN B:

```cisco
vlan 20
 name LAN_B
```

The ports towards R2 and PC-B were set to access mode within VLAN 20.

#### Put SW1 access ports in VLAN 10

Create `LAN_A` on SW1. The port facing R1 and the port facing PC-A both use `switchport access vlan 10`. The PC port also uses PortFast.

![Put SW1 access ports in VLAN 10](images/steps/put-sw1-access-ports-in-vlan-10.png)

#### Put SW2 access ports in VLAN 20

Create `LAN_B` on SW2 and select VLAN `20` for the connections to R2 and PC-B. Save the switch configuration.

![Put SW2 access ports in VLAN 20](images/steps/put-sw2-access-ports-in-vlan-20.png)

### PC Configuration

PC-A was configured with:

```text
ip 192.168.45.10 255.255.255.0 192.168.45.1
```

PC-B was configured with:

```text
ip 192.168.84.10 255.255.255.0 192.168.84.1
```

Each PC uses the LAN interface of its respective router as the gateway.

#### Configure the two VPCS hosts

PC-A uses `192.168.45.10` with gateway `192.168.45.1`. PC-B uses `192.168.84.10` with gateway `192.168.84.1`. Run `save` on each host.

![Configure the two VPCS hosts](images/steps/configure-the-two-vpcs-hosts.png)

## Device configuration files

### R1-IKEv1-Policy-Based.cfg

The R1 script configures the left-side router as the VPN peer.

On R1, the following is configured:

- The WAN interface towards the ISP with the IP `20.25.8.46/30`.
- The LAN interface with the IP `192.168.45.1/24`.
- A default route towards the ISP.
- The IKEv1 policy.
- The pre-shared key towards R2.
- The IPSec transform-set.
- The ACL 110 to define the interesting traffic.
- The crypto map applied on the WAN interface.

R1 protects the traffic from LAN A to LAN B.

### R2-IKEv1-Policy-Based.cfg

The R2 script configures the router on the right side as the second VPN peer.

On R2 it is configured:

- The WAN interface towards the ISP with the IP `20.25.8.50/30`.
- The LAN interface with the IP `192.168.84.1/24`.
- A default route towards the ISP.
- The same IKEv1 policy used by R1.
- The pre-shared key towards R1.
- The IPSec transform-set.
- The ACL 110 in the opposite direction.
- The crypto map applied on the WAN interface.

R2 protects the traffic from LAN B to LAN A.

### ISP.cfg

The ISP router only connects R1 to R2.

The ISP does not have any VPN configuration, does not use crypto map, does not use ISAKMP and does not encrypt traffic. Its function is to simulate the intermediate network.

### SW1.cfg and SW2.cfg

SW1 contains VLAN 10 for LAN A.
SW2 contains VLAN 20 for LAN B.

Both switches work as access switches.

### PC-A.cfg and PC-B.cfg

PC-A is configured with:

```text
IP: 192.168.45.10/24
Gateway: 192.168.45.1
```

PC-B is configured with:

```text
IP: 192.168.84.10/24
Gateway: 192.168.84.1
```

These PCs are used to validate the communication between both LANs.

## Packet flow

This is the expected path for a session initiated by PC-A. The captures below let you check traffic selection, IPsec processing and delivery separately.

1. PC-A attempts to communicate with PC-B.
2. The traffic arrives at R1.
3. R1 checks if the traffic matches the ACL 110.
4. As the traffic goes from LAN A to LAN B, it matches the policy.
5. If security associations are needed, R1 initiates IKEv1 negotiation with R2.
6. The routers use the negotiated associations to protect the selected traffic.
7. IPSec encrypts the traffic.
8. Traffic travels encrypted through the ISP.
9. R2 receives the traffic, decrypts it, and delivers it to PC-B.
10. The response from PC-B returns protected in the opposite direction.

## Connectivity tests

### Read the first ping before retrying

From PC-A, `ping 192.168.84.10` times out on `icmp_seq=1`. Echo requests 2 through 5 receive replies with `ttl=62`. The output alone does not establish why the first packet timed out.

![Read the first ping before retrying](images/steps/read-the-first-ping-before-retrying.png)

### R1 Interfaces

![R1 show ip interface brief](images/02_R1_show_ip_interface_brief.png)

On R1, `Gi0/0` shows `20.25.8.46` and `Gi0/1` shows `192.168.45.1`. Both rows read `up/up`. The masks appear in the configuration.

### R2 Interfaces

![R2 show ip interface brief](images/03_R2_show_ip_interface_brief.png)

On R2, WAN address `20.25.8.50` and PC-B’s gateway `192.168.84.1` both show `up/up`. Use the WAN address to check R1’s peer setting.

### ISP Interfaces

![ISP show ip interface brief](images/04_ISP_show_ip_interface_brief.png)

The ISP shows `20.25.8.45` and `20.25.8.49` as `up/up`. These are the next hops configured on R1 and R2. The output only shows local interface state.

### VLAN on SW2

![SW2 show vlan brief](images/05_SW2_show_vlan_brief.png)

On SW2, `LAN_B` is active in VLAN `20` on `Gi0/0` and `Gi0/1`, the R2 and PC-B ports.

### VLAN on SW1

![SW1 show vlan brief](images/06_SW1_show_vlan_brief.png)

On SW1, `Gi0/0` and `Gi0/1` belong to `LAN_A`, VLAN `10`. If a host cannot reach its gateway, first check that both ports belong to the same local VLAN.

### Crypto Configuration on R1

![R1 running config crypto](images/r1-crypto-policy.png)

R1’s output ties `MAP-IKEV1` to `set peer 20.25.8.50`, `TS-IKEV1` and `match address 110`. The key is replaced by `<LAB_KEY>`.

### Crypto Configuration on R2

![R2 running config crypto](images/r2-crypto-policy.png)

R2 uses the same transform set and ACL number with peer `20.25.8.46`. The filtered output shows the map. The IPsec query identifies its interface.

### IKEv1 Status on R1

![R1 show crypto isakmp sa](images/09_R1_show_crypto_isakmp_sa.png)

R1’s IPv4 row shows `QM_IDLE` under `state` and `ACTIVE` under `status` for the two WAN addresses.

### IKEv1 Status on R2

![R2 show crypto isakmp sa](images/10_R2_show_crypto_isakmp_sa.png)

R2 shows the same address pair and `QM_IDLE` / `ACTIVE`. To check that LAN traffic passed, compare the IPsec selectors and counters below.

#### Recover from an unrecognized input on R2

IOS tries to resolve `enm` and later `ACTIVE` as hostnames. Use `en` to reach the privileged prompt. In `show crypto isakmp sa`, `ACTIVE` is the status column and `QM_IDLE` is the current state.

![Recover from an unrecognized input on R2](images/steps/recover-from-an-unrecognized-input-on-r2.png)

### IPSec on R1

![R1 show crypto ipsec sa](images/11_R1_show_crypto_ipsec_sa.png)

On `GigabitEthernet0/0`, `local ident` is LAN A and `remote ident` is LAN B. R1 shows `7` packets in each of the encapsulation, encryption, decapsulation and decryption counters. Send and receive errors are zero.

### IPSec on R2

![R2 show crypto ipsec sa](images/12_R2_show_crypto_ipsec_sa.png)

R2 reverses the two networks and shows `7` in each of the same four counters. In this pair of captures, each router’s outbound SPI matches the other router’s inbound SPI. This pairs the two directions without adding the routers’ counts together.

#### Compare packet counters in both directions

A separate query on R2 shows `23` encapsulations and `23` decapsulations for the same networks. The outbound SPI differs from the previous view. The two readings cannot establish an increase on a single association.

![Compare packet counters in both directions](images/steps/compare-packet-counters-in-both-directions.png)

#### Separate a prompt error from the tunnel state

Entering `A` at the R2 prompt produces `Bad IP address or host name`. IOS returns to the prompt. The counters in the previous figure belong to the IPsec query.

![Separate a prompt error from the tunnel state](images/steps/separate-a-prompt-error-from-the-tunnel-state.png)

Figures 14 and 15 in the original report show `QM_IDLE` again on R1 and R2. These are additional IKE readings and provide no new IPsec packet count.

### ACL on R2

![R2 show access lists](images/15_R2_show_access_lists.png)

R2’s ACL `110` selects LAN B to LAN A and shows `7 matches`. A match records traffic selection. Check the IPsec counters for evidence of encryption.

### ACL on R1

![R1 show access lists](images/16_R1_show_access_lists.png)

On R1, `permit ip` reverses the network order and selects LAN A to LAN B.

The first R1 capture shows `9 matches`. Compare the same entry in the next query.

#### Check selector hits on R1

`show access-lists` shows `27 matches` on ACL `110`. This reading and R2’s IPsec counters come from separate queries. ACL matches do not count the replies to a particular ping.

![Check selector hits on R1](images/steps/check-selector-hits-on-r1.png)

### Ping from PC-A to PC-B

![Ping PC-A to PC-B](images/17_PCA_ping_PCB.png)

In this run, PC-A receives all five replies from PC-B with `ttl=62`, including `icmp_seq=1`, which timed out in the [first test](#read-the-first-ping-before-retrying).

### Ping from PC-B to PC-A

![Ping PC-B to PC-A](images/18_PCB_ping_PCA.png)

PC-B initiates its own test toward PC-A. Sequences 1 through 5 receive replies with `ttl=62`, showing that the other host could also initiate communication.

## Verification commands

Use these commands as a reference for repeating the checks. The screenshots document the available output. Redact keys before sharing any configuration.

On routers:

```cisco
show clock
show ip interface brief
show running-config | section crypto
show crypto isakmp sa
show crypto ipsec sa
show access-lists
```

On PC-A use the LAN B destination. On PC-B use the LAN A destination.

```bash
show ip
ping 192.168.84.10
ping 192.168.45.10
```

## Expected result

To check IKEv1 negotiation, inspect the association state.

```cisco
show crypto isakmp sa
```

```text
QM_IDLE ACTIVE
```

With traffic flowing between the LANs, check the counters for the IPsec association as well.

```cisco
show crypto ipsec sa
```

```text
#pkts encaps
#pkts encrypt
#pkts decaps
#pkts decrypt
```

Compare the counters at both ends before and after the same test. When PC-A sends a request and PC-B replies, the peer counters should show packets encrypted and decrypted.

## Result

R1 and R2 reached `QM_IDLE` with status `ACTIVE`. Both IPsec peers counted encrypted and decrypted packets, and PC-A and PC-B returned replies in both directions.

### If IKE is active but ping fails

1. Compare [R1’s ACL](#acl-on-r1) with R2’s before and after a test between the two LANs. If the source records no new matches, check the source subnet and the binding of `MAP-IKEV1` to the WAN.
2. If the ACL records traffic, compare the increase in `#pkts encaps` at the [sender](#ipsec-on-r1) with `#pkts decaps` at the [receiver](#ipsec-on-r2) for the same association and interval. Reverse the roles for the return path.
3. If the receiver decapsulates packets but no reply comes back, check its access VLAN and the destination’s gateway.

---

iClexi · [MIT License](LICENSE)
