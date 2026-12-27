<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">Policy-based IPsec with IKEv1</h1>

[Video](https://youtu.be/XTnlDhsIsxg) · [Technical report (PDF)](docs/technical-report.en.pdf) · [Device configurations](scripts/)

In GNS3, R1 and R2 use ACL `110` to select packets between `192.168.45.0/24` and `192.168.84.0/24`. The crypto map on each WAN interface applies IPsec to those packets. The ISP forwards traffic between peers.

## GNS3 topology

```text
PC-A --- SW1 --- R1 --- ISP --- R2 --- SW2 --- PC-B
```

![General topology](images/01_Topologia_GNS3.png)

## Concepts used

### VPN

A VPN, or virtual private network, allows creating a secure communication over a network that is not necessarily secure, such as the Internet. Its main function is to protect traffic through encryption, authentication, and integrity.

### Site-to-Site VPN

A Site-to-Site VPN connects two complete networks together. In this lab, an individual client is not connected, but two complete LANs:

- LAN A behind R1.
- LAN B behind R2.

This simulates the case of two branches that need to communicate securely.

### IPSec

IPSec is the set of protocols responsible for protecting IP traffic. In this lab, IPSec encrypts the traffic traveling between PC-A and PC-B.

IPSec allows:

- Traffic encryption.
- Integrity verification.
- Peer authentication.
- Communication protection between networks.

### IKEv1

IKEv1 is the protocol responsible for negotiating security parameters before IPSec protects real traffic.

R1 and R2 negotiate these parameters.

- AES 256 encryption.
- SHA hash.
- Pre-shared key authentication.
- Diffie-Hellman Group 14.
- Negotiation lifetime.

When the VPN is correctly established, the status appears as:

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

The function of these VLANs is to keep each LAN organized in its own layer 2 segment.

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

### Basic Configuration of R1 and R2

On both routers, the device name was configured and automatic DNS lookup was disabled:

```cisco
hostname R1-IKEv1-Policy-Based
no ip domain-lookup
```

The command `hostname` identifies the device within the lab.
The command `no ip domain-lookup` prevents the router from attempting to resolve any incorrectly written command as a domain.

### Configuration of WAN and LAN Interfaces

On R1, the WAN interface towards the ISP was configured:

```cisco
interface GigabitEthernet0/0
 description WAN-TO-ISP-G0/0
 ip address 20.25.8.46 255.255.255.252
 no shutdown
```

The LAN interface was also configured as the gateway of PC-A:

```cisco
interface GigabitEthernet0/1
 description LAN-A-TO-SW1-G0/0
 ip address 192.168.45.1 255.255.255.0
 no shutdown
```

The same process was performed on R2, but with the addressing on the right side:

```cisco
interface GigabitEthernet0/0
 description WAN-TO-ISP-G0/1
 ip address 20.25.8.50 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 description LAN-B-TO-SW2-G0/0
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

These routes allow R1 and R2 to communicate through the ISP router. Without these routes, the peers would not be able to reach the remote WAN IP.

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

Policy `10` selects AES-256, SHA, pre-shared authentication, group `14` and a lifetime of `86400` seconds. These are the parameters of the recorded setup.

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
 description VPN-IKEV1-POLICY-TO-R2
 set peer 20.25.8.50
 set transform-set TS-IKEV1
 match address 110
```

On R2 the crypto map was configured towards R1:

```cisco
crypto map MAP-IKEV1 10 ipsec-isakmp
 description VPN-IKEV1-POLICY-TO-R1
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

This part is mandatory. If the crypto map is not applied to the WAN interface, the VPN does not activate even if the crypto configuration exists.

#### Bind ACL 110 to MAP-IKEV1

On R1, `match address 110` selects LAN A to LAN B. The map refers to `TS-IKEV1` and peer `20.25.8.50`. Apply `crypto map MAP-IKEV1` to the WAN interface.

![Bind ACL 110 to MAP-IKEV1](images/steps/bind-acl-110-to-map-ikev1.png)

### Configuration of the ISP

The ISP only has addressing on its interfaces. It has no VPN configuration:

```cisco
interface GigabitEthernet0/0
 description TO-R1-G0/0
 ip address 20.25.8.45 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 description TO-R2-G0/0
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

The general operation of the VPN is as follows:

1. PC-A attempts to communicate with PC-B.
2. The traffic arrives at R1.
3. R1 checks if the traffic matches the ACL 110.
4. As the traffic goes from LAN A to LAN B, it matches the policy.
5. The crypto map activates the IKEv1 negotiation with R2.
6. R1 and R2 negotiate the security parameters.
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

It is confirmed that R1 has the WAN interface `20.25.8.46/30` and the LAN interface `192.168.45.1/24` active.

### R2 Interfaces

![R2 show ip interface brief](images/03_R2_show_ip_interface_brief.png)

It is confirmed that R2 has the WAN interface `20.25.8.50/30` and the LAN interface `192.168.84.1/24` active.

### ISP Interfaces

![ISP show ip interface brief](images/04_ISP_show_ip_interface_brief.png)

It is confirmed that the ISP has connectivity towards R1 and towards R2.

### VLAN on SW2

![SW2 show vlan brief](images/05_SW2_show_vlan_brief.png)

The VLAN 20 is observed, used for LAN B.

### VLAN on SW1

![SW1 show vlan brief](images/06_SW1_show_vlan_brief.png)

The VLAN 10 is observed, used for LAN A.

### Crypto Configuration on R1

![R1 running config crypto](images/r1-crypto-policy.png)

The IKEv1 policy, the pre-shared key, the transform-set, and the crypto map of R1 are observed.

### Crypto Configuration on R2

![R2 running config crypto](images/r2-crypto-policy.png)

The equivalent configuration of R2 is observed, pointing towards R1 as the remote peer.

### IKEv1 Status on R1

![R1 show crypto isakmp sa](images/09_R1_show_crypto_isakmp_sa.png)

The status `QM_IDLE ACTIVE` confirms that the IKEv1 negotiation was completed successfully.

### IKEv1 Status on R2

![R2 show crypto isakmp sa](images/10_R2_show_crypto_isakmp_sa.png)

R2 also shows `QM_IDLE ACTIVE`, confirming that both peers have the VPN up.

#### Recover from an unrecognized input on R2

IOS tries to resolve `enm` and later `ACTIVE` as hostnames. Use `en` to reach the privileged prompt. In `show crypto isakmp sa`, `ACTIVE` is the status column and `QM_IDLE` is the current state.

![Recover from an unrecognized input on R2](images/steps/recover-from-an-unrecognized-input-on-r2.png)

### IPSec on R1

![R1 show crypto ipsec sa](images/11_R1_show_crypto_ipsec_sa.png)

The IPSec counters show encapsulated, encrypted, decapsulated, and decrypted packets.

### IPSec on R2

![R2 show crypto ipsec sa](images/12_R2_show_crypto_ipsec_sa.png)

R2 also shows traffic protected by IPSec.

#### Compare packet counters in both directions

R2 reports `23` encapsulations and `23` decapsulations under `show crypto ipsec sa`. The local selector is `192.168.84.0` and the remote selector is `192.168.45.0`.

![Compare packet counters in both directions](images/steps/compare-packet-counters-in-both-directions.png)

#### Separate a prompt error from the tunnel state

The stray `A` after the paged output produces `Bad IP address or host name`. IOS returns to the R2 prompt. The preceding IPsec counters are still the result of the successful query.

![Separate a prompt error from the tunnel state](images/steps/separate-a-prompt-error-from-the-tunnel-state.png)

### ACL on R2

![R2 show access lists](images/15_R2_show_access_lists.png)

ACL 110 on R2 defines the interesting traffic from LAN B to LAN A.

### ACL on R1

![R1 show access lists](images/16_R1_show_access_lists.png)

ACL 110 on R1 defines the interesting traffic from LAN A to LAN B.

The first R1 screenshot shows `9 matches`. The next query shows the same selector after more traffic.

#### Check selector hits on R1

`show access-lists` displays `27 matches` on ACL `110` for traffic from LAN A to LAN B. This count is taken later than the IPsec counters on R2.

![Check selector hits on R1](images/steps/check-selector-hits-on-r1.png)

### Ping from PC-A to PC-B

![Ping PC-A to PC-B](images/17_PCA_ping_PCB.png)

This test demonstrates connectivity from LAN A to LAN B.

### Ping from PC-B to PC-A

![Ping PC-B to PC-A](images/18_PCB_ping_PCA.png)

This test confirms connectivity in the opposite direction.

## Verification commands

On routers:

```cisco
show clock
show ip interface brief
show running-config | section crypto
show crypto isakmp sa
show crypto ipsec sa
show access-lists
```

On PCs:

```bash
show ip
ping 192.168.84.10
ping 192.168.45.10
```

## Result

R1 and R2 reached `QM_IDLE` with status `ACTIVE`. Both IPsec peers counted encrypted and decrypted packets, and PC-A and PC-B returned replies in both directions.

---

Michael Robles · [MIT License](LICENSE)
