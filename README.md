# CCNA 200-301 — Study Notes

My own study notes for the CCNA 200-301 exam, written while working through
**Jeremy's IT Lab — Master Cisco CCNA 200-301: Comprehensive All-in-One Course**.

**Jump to:** [Index](#index) · [Command notation](#command-notation) · [Command list](#command-list) · [Subnetting cheat sheet](#subnetting-cheat-sheet)

## Index


| Day | Topic |
|---|---|
| 1 | [Network Devices](CCNA%20%E2%80%94%20Day%201%20-%20Network%20Devices/CCNA%20%E2%80%94%20Day%201%20-%20Network%20Devices.md) |
| 2 | [Interfaces and Cables](CCNA%20%E2%80%94%20Day%202%20-%20Interfaces%20and%20Cables/CCNA%20%E2%80%94%20Day%202%20-%20Interfaces%20and%20Cables.md) |
| 3 | [The TCP/IP Model](CCNA%20%E2%80%94%20Day%203%20-%20The%20TCP-IP%20Model/CCNA%20%E2%80%94%20Day%203%20-%20The%20TCP-IP%20Model.md) |
| 4 | [Intro to the CLI](CCNA%20%E2%80%94%20Day%204%20-%20Intro%20to%20the%20CLI/CCNA%20%E2%80%94%20Day%204%20-%20Intro%20to%20the%20CLI.md) |
| 5 | [Ethernet LAN Switching (Part 1)](CCNA%20%E2%80%94%20Day%205%20-%20Ethernet%20LAN%20Switching%20%28Part%201%29/CCNA%20%E2%80%94%20Day%205%20-%20Ethernet%20LAN%20Switching%20%28Part%201%29.md) |
| 6 | [Ethernet LAN Switching (Part 2)](CCNA%20%E2%80%94%20Day%206%20-%20Ethernet%20LAN%20Switching%20%28Part%202%29/CCNA%20%E2%80%94%20Day%206%20-%20Ethernet%20LAN%20Switching%20%28Part%202%29.md) |
| 7 | [IPv4 Addressing (Part 1)](CCNA%20%E2%80%94%20Day%207%20-%20IPv4%20Addressing%20%28Part%201%29/CCNA%20%E2%80%94%20Day%207%20-%20IPv4%20Addressing%20%28Part%201%29.md) |
| 8 | [IPv4 Addressing (Part 2)](CCNA%20%E2%80%94%20Day%208%20-%20IPv4%20Addressing%20%28Part%202%29/CCNA%20%E2%80%94%20Day%208%20-%20IPv4%20Addressing%20%28Part%202%29.md) |
| 9 | [Switch Interfaces](CCNA%20%E2%80%94%20Day%209%20-%20Switch%20Interfaces/CCNA%20%E2%80%94%20Day%209%20-%20Switch%20Interfaces.md) |
| 10 | [The IPv4 Header](CCNA%20%E2%80%94%20Day%2010%20-%20The%20IPv4%20Header/CCNA%20%E2%80%94%20Day%2010%20-%20The%20IPv4%20Header.md) |
| 11 | [Routing Fundamentals and Static Routing](CCNA%20%E2%80%94%20Day%2011%20-%20Routing%20Fundamentals%20and%20Static%20Routing/CCNA%20%E2%80%94%20Day%2011%20-%20Routing%20Fundamentals%20and%20Static%20Routing.md) |
| 12 | [The Life of a Packet](CCNA%20%E2%80%94%20Day%2012%20-%20The%20Life%20of%20a%20Packet/CCNA%20%E2%80%94%20Day%2012%20-%20The%20Life%20of%20a%20Packet.md) |
| 13 | [Subnetting (Part 1)](CCNA%20%E2%80%94%20Day%2013%20-%20Subnetting%20%28Part%201%29/CCNA%20%E2%80%94%20Day%2013%20-%20Subnetting%20%28Part%201%29.md) |
| 14 | [Subnetting (Part 2)](CCNA%20%E2%80%94%20Day%2014%20-%20Subnetting%20%28Part%202%29/CCNA%20%E2%80%94%20Day%2014%20-%20Subnetting%20%28Part%202%29.md) |
| 15 | [Subnetting (Part 3 — VLSM)](CCNA%20%E2%80%94%20Day%2015%20-%20Subnetting%20%28Part%203%20%E2%80%94%20VLSM%29/CCNA%20%E2%80%94%20Day%2015%20-%20Subnetting%20%28Part%203%20%E2%80%94%20VLSM%29.md) |
| 16 | [VLANs (Part 1)](CCNA%20%E2%80%94%20Day%2016%20-%20VLANs%20%28Part%201%29/CCNA%20%E2%80%94%20Day%2016%20-%20VLANs%20%28Part%201%29.md) |
| 17 | [VLANs (Part 2)](CCNA%20%E2%80%94%20Day%2017%20-%20VLANs%20%28Part%202%29/CCNA%20%E2%80%94%20Day%2017%20-%20VLANs%20%28Part%202%29.md) |
| 18 | [VLANs (Part 3)](CCNA%20%E2%80%94%20Day%2018%20-%20VLANs%20%28Part%203%29/CCNA%20%E2%80%94%20Day%2018%20-%20VLANs%20%28Part%203%29.md) |
| 19 | [DTP and VTP](CCNA%20%E2%80%94%20Day%2019%20-%20DTP%20and%20VTP/CCNA%20%E2%80%94%20Day%2019%20-%20DTP%20and%20VTP.md) |
| 20 | [Spanning Tree Protocol (Part 1)](CCNA%20%E2%80%94%20Day%2020%20-%20Spanning%20Tree%20Protocol%20%28Part%201%29/CCNA%20%E2%80%94%20Day%2020%20-%20Spanning%20Tree%20Protocol%20%28Part%201%29.md) |
| 21 | [Spanning Tree Protocol (Part 2)](CCNA%20%E2%80%94%20Day%2021%20-%20Spanning%20Tree%20Protocol%20%28Part%202%29/CCNA%20%E2%80%94%20Day%2021%20-%20Spanning%20Tree%20Protocol%20%28Part%202%29.md) |
| 22 | [Rapid Spanning Tree Protocol (RSTP)](CCNA%20%E2%80%94%20Day%2022%20-%20Rapid%20Spanning%20Tree%20Protocol%20%28RSTP%29/CCNA%20%E2%80%94%20Day%2022%20-%20Rapid%20Spanning%20Tree%20Protocol%20%28RSTP%29.md) |
| 23 | [EtherChannel](CCNA%20%E2%80%94%20Day%2023%20-%20EtherChannel/CCNA%20%E2%80%94%20Day%2023%20-%20EtherChannel.md) |
| 24 | [Dynamic Routing](CCNA%20%E2%80%94%20Day%2024%20-%20Dynamic%20Routing/CCNA%20%E2%80%94%20Day%2024%20-%20Dynamic%20Routing.md) |
| 25 | [RIP and EIGRP](CCNA%20%E2%80%94%20Day%2025%20-%20RIP%20and%20EIGRP/CCNA%20%E2%80%94%20Day%2025%20-%20RIP%20and%20EIGRP.md) |
| 26 | [OSPF (Part 1)](CCNA%20%E2%80%94%20Day%2026%20-%20OSPF%20%28Part%201%29/CCNA%20%E2%80%94%20Day%2026%20-%20OSPF%20%28Part%201%29.md) |
| 27 | [OSPF (Part 2)](CCNA%20%E2%80%94%20Day%2027%20-%20OSPF%20%28Part%202%29/CCNA%20%E2%80%94%20Day%2027%20-%20OSPF%20%28Part%202%29.md) |
| 28 | [OSPF (Part 3)](CCNA%20%E2%80%94%20Day%2028%20-%20OSPF%20%28Part%203%29/CCNA%20%E2%80%94%20Day%2028%20-%20OSPF%20%28Part%203%29.md) |
| 29 | [First Hop Redundancy Protocols](CCNA%20%E2%80%94%20Day%2029%20-%20First%20Hop%20Redundancy%20Protocols/CCNA%20%E2%80%94%20Day%2029%20-%20First%20Hop%20Redundancy%20Protocols.md) |
| 30 | [TCP and UDP](CCNA%20%E2%80%94%20Day%2030%20-%20TCP%20and%20UDP/CCNA%20%E2%80%94%20Day%2030%20-%20TCP%20and%20UDP.md) |
| 31 | [IPv6 (Part 1)](CCNA%20%E2%80%94%20Day%2031%20-%20IPv6%20%28Part%201%29/CCNA%20%E2%80%94%20Day%2031%20-%20IPv6%20%28Part%201%29.md) |
| 32 | [IPv6 (Part 2)](CCNA%20%E2%80%94%20Day%2032%20-%20IPv6%20%28Part%202%29/CCNA%20%E2%80%94%20Day%2032%20-%20IPv6%20%28Part%202%29.md) |
| 33 | [IPv6 (Part 3)](CCNA%20%E2%80%94%20Day%2033%20-%20IPv6%20%28Part%203%29/CCNA%20%E2%80%94%20Day%2033%20-%20IPv6%20%28Part%203%29.md) |
| 34 | [Standard ACLs](CCNA%20%E2%80%94%20Day%2034%20-%20Standard%20ACLs/CCNA%20%E2%80%94%20Day%2034%20-%20Standard%20ACLs.md) |
| 35 | [Extended ACLs](CCNA%20%E2%80%94%20Day%2035%20-%20Extended%20ACLs/CCNA%20%E2%80%94%20Day%2035%20-%20Extended%20ACLs.md) |
| 36 | [CDP and LLDP](CCNA%20%E2%80%94%20Day%2036%20-%20CDP%20and%20LLDP/CCNA%20%E2%80%94%20Day%2036%20-%20CDP%20and%20LLDP.md) |
| 37 | [Network Time Protocol (NTP)](CCNA%20%E2%80%94%20Day%2037%20-%20Network%20Time%20Protocol%20%28NTP%29/CCNA%20%E2%80%94%20Day%2037%20-%20Network%20Time%20Protocol%20%28NTP%29.md) |
| 38 | [Domain Name System (DNS)](CCNA%20%E2%80%94%20Day%2038%20-%20Domain%20Name%20System%20%28DNS%29/CCNA%20%E2%80%94%20Day%2038%20-%20Domain%20Name%20System%20%28DNS%29.md) |
| 39 | [Dynamic Host Configuration Protocol (DHCP)](CCNA%20%E2%80%94%20Day%2039%20-%20Dynamic%20Host%20Configuration%20Protocol%20%28DHCP%29/CCNA%20%E2%80%94%20Day%2039%20-%20Dynamic%20Host%20Configuration%20Protocol%20%28DHCP%29.md) |
| 40 | [Simple Network Management Protocol (SNMP)](CCNA%20%E2%80%94%20Day%2040%20-%20Simple%20Network%20Management%20Protocol%20%28SNMP%29/CCNA%20%E2%80%94%20Day%2040%20-%20Simple%20Network%20Management%20Protocol%20%28SNMP%29.md) |
| 41 | [Syslog](CCNA%20%E2%80%94%20Day%2041%20-%20Syslog/CCNA%20%E2%80%94%20Day%2041%20-%20Syslog.md) |
| 42 | [Secure Shell (SSH)](CCNA%20%E2%80%94%20Day%2042%20-%20Secure%20Shell%20%28SSH%29/CCNA%20%E2%80%94%20Day%2042%20-%20Secure%20Shell%20%28SSH%29.md) |
| 43 | [FTP and TFTP](CCNA%20%E2%80%94%20Day%2043%20-%20FTP%20and%20TFTP/CCNA%20%E2%80%94%20Day%2043%20-%20FTP%20and%20TFTP.md) |
| 44 | [Network Address Translation (Part 1)](CCNA%20%E2%80%94%20Day%2044%20-%20Network%20Address%20Translation%20%28Part%201%29/CCNA%20%E2%80%94%20Day%2044%20-%20Network%20Address%20Translation%20%28Part%201%29.md) |
| 45 | [Network Address Translation (Part 2)](CCNA%20%E2%80%94%20Day%2045%20-%20Network%20Address%20Translation%20%28Part%202%29/CCNA%20%E2%80%94%20Day%2045%20-%20Network%20Address%20Translation%20%28Part%202%29.md) |
| 46 | [Quality of Service (Part 1)](CCNA%20%E2%80%94%20Day%2046%20-%20Quality%20of%20Service%20%28Part%201%29/CCNA%20%E2%80%94%20Day%2046%20-%20Quality%20of%20Service%20%28Part%201%29.md) |
| 47 | [Quality of Service (Part 2)](CCNA%20%E2%80%94%20Day%2047%20-%20Quality%20of%20Service%20%28Part%202%29/CCNA%20%E2%80%94%20Day%2047%20-%20Quality%20of%20Service%20%28Part%202%29.md) |
| 48 | [Security Fundamentals](CCNA%20%E2%80%94%20Day%2048%20-%20Security%20Fundamentals/CCNA%20%E2%80%94%20Day%2048%20-%20Security%20Fundamentals.md) |
| 49 | [Port Security](CCNA%20%E2%80%94%20Day%2049%20-%20Port%20Security/CCNA%20%E2%80%94%20Day%2049%20-%20Port%20Security.md) |
| 50 | [DHCP Snooping](CCNA%20%E2%80%94%20Day%2050%20-%20DHCP%20Snooping/CCNA%20%E2%80%94%20Day%2050%20-%20DHCP%20Snooping.md) |
| 51 | [Dynamic ARP Inspection](CCNA%20%E2%80%94%20Day%2051%20-%20Dynamic%20ARP%20Inspection/CCNA%20%E2%80%94%20Day%2051%20-%20Dynamic%20ARP%20Inspection.md) |
| 52 | [LAN Architectures](CCNA%20%E2%80%94%20Day%2052%20-%20LAN%20Architectures/CCNA%20%E2%80%94%20Day%2052%20-%20LAN%20Architectures.md) |
| 53 | [WAN Architectures](CCNA%20%E2%80%94%20Day%2053%20-%20WAN%20Architectures/CCNA%20%E2%80%94%20Day%2053%20-%20WAN%20Architectures.md) |
| 54 | [Virtualization & Cloud](CCNA%20%E2%80%94%20Day%2054%20-%20Virtualization%20%26%20Cloud/CCNA%20%E2%80%94%20Day%2054%20-%20Virtualization%20%26%20Cloud.md) |
| 55 | [Wireless Fundamentals](CCNA%20%E2%80%94%20Day%2055%20-%20Wireless%20Fundamentals/CCNA%20%E2%80%94%20Day%2055%20-%20Wireless%20Fundamentals.md) |
| 56 | [Wireless Architectures](CCNA%20%E2%80%94%20Day%2056%20-%20Wireless%20Architectures/CCNA%20%E2%80%94%20Day%2056%20-%20Wireless%20Architectures.md) |
| 57 | [Wireless Security](CCNA%20%E2%80%94%20Day%2057%20-%20Wireless%20Security/CCNA%20%E2%80%94%20Day%2057%20-%20Wireless%20Security.md) |
| 58 | [Wireless Configuration](CCNA%20%E2%80%94%20Day%2058%20-%20Wireless%20Configuration/CCNA%20%E2%80%94%20Day%2058%20-%20Wireless%20Configuration.md) |
| 59 | [Intro to Network Automation](CCNA%20%E2%80%94%20Day%2059%20-%20Intro%20to%20Network%20Automation/CCNA%20%E2%80%94%20Day%2059%20-%20Intro%20to%20Network%20Automation.md) |
| 60 | [JSON, XML, & YAML](CCNA%20%E2%80%94%20Day%2060%20-%20JSON%2C%20XML%2C%20%26%20YAML/CCNA%20%E2%80%94%20Day%2060%20-%20JSON%2C%20XML%2C%20%26%20YAML.md) |
| 61 | [REST APIs](CCNA%20%E2%80%94%20Day%2061%20-%20REST%20APIs/CCNA%20%E2%80%94%20Day%2061%20-%20REST%20APIs.md) |
| 62 | [Software-Defined Networking](CCNA%20%E2%80%94%20Day%2062%20-%20Software-Defined%20Networking/CCNA%20%E2%80%94%20Day%2062%20-%20Software-Defined%20Networking.md) |
| 63 | [Ansible, Puppet, Chef & Terraform](CCNA%20%E2%80%94%20Day%2063%20-%20Ansible%2C%20Puppet%2C%20Chef%20%26%20Terraform/CCNA%20%E2%80%94%20Day%2063%20-%20Ansible%2C%20Puppet%2C%20Chef%20%26%20Terraform.md) |

## Command notation

| Written as | Meaning | Example |
|---|---|---|
| `lowercase` | Keyword: type it exactly | `switchport port-security` |
| `UPPERCASE` | Placeholder: replace with your own value | `MAC-ADDRESS` → `000a.000a.000a` |
| `{a \| b \| c}` | Pick exactly one | `violation {shutdown \| restrict \| protect}` |
| `[x]` | Optional | `logging buffered [SIZE] LEVEL` |
| `! ...` | Comment (IOS style); don't type it | `! default 300` |
| `SW1(config-if)#` | Prompt: shows the mode, don't type it | |

Inside the notes, lines with real values (`10.0.0.1`, `g0/1`, `vlan 10`) are worked examples from the labs.

## Command list

Syntax only, no examples. Click a topic to expand it.

<details>
<summary><b>CLI basics, passwords and saving</b></summary>

```text
enable
configure terminal
exit
end
do COMMAND
hostname HOSTNAME
enable password PASSWORD
enable secret PASSWORD
enable algorithm-type scrypt secret PASSWORD
username USERNAME {secret | password} PASSWORD
username USERNAME algorithm-type scrypt secret PASSWORD
service password-encryption
show running-config
show startup-config
show running-config | {include | exclude | section} TEXT
copy running-config startup-config
write memory
write
show version
reload
```
</details>

<details>
<summary><b>Interfaces</b></summary>

```text
interface INTERFACE-ID
interface range INTERFACE-TYPE FIRST - LAST [, INTERFACE-TYPE FIRST - LAST]
ip address IP-ADDRESS SUBNET-MASK
ip address dhcp
description TEXT
speed {10 | 100 | 1000 | auto}
duplex {half | full | auto}
shutdown
no shutdown
mac-address MAC-ADDRESS
interface loopback NUMBER
show ip interface brief
show ip interface INTERFACE-ID
show interfaces [INTERFACE-ID]
show interfaces description
show interfaces status
show interfaces INTERFACE-ID switchport
show controllers INTERFACE-ID
clock rate BPS
encapsulation ppp
```
</details>

<details>
<summary><b>MAC and ARP tables</b></summary>

```text
show mac address-table
clear mac address-table dynamic [interface INTERFACE-ID]
show arp
```
</details>

<details>
<summary><b>Static routing</b></summary>

```text
ip route DESTINATION-NETWORK SUBNET-MASK NEXT-HOP-IP
ip route DESTINATION-NETWORK SUBNET-MASK EXIT-INTERFACE
ip route DESTINATION-NETWORK SUBNET-MASK EXIT-INTERFACE NEXT-HOP-IP
ip route DESTINATION-NETWORK SUBNET-MASK NEXT-HOP-IP AD
show ip route [connected | static | ospf | eigrp]
traceroute DESTINATION-IP
```
</details>

<details>
<summary><b>VLANs, trunks and inter-VLAN routing</b></summary>

```text
vlan VLAN-ID
name VLAN-NAME
switchport mode {access | trunk}
switchport access vlan VLAN-ID
switchport voice vlan VLAN-ID
switchport trunk encapsulation dot1q
switchport trunk allowed vlan {VLAN-LIST | add VLAN-LIST | remove VLAN-LIST | all | none | except VLAN-LIST}
switchport trunk native vlan VLAN-ID
interface INTERFACE-ID.SUBINTERFACE-NUMBER
encapsulation dot1q VLAN-ID [native]
ip routing
no switchport
interface vlan VLAN-ID
ip default-gateway GATEWAY-IP
show vlan brief
show interfaces trunk
```
</details>

<details>
<summary><b>DTP and VTP</b></summary>

```text
switchport mode dynamic {desirable | auto}
switchport nonegotiate
vtp domain DOMAIN-NAME
vtp mode {server | client | transparent}
vtp version {1 | 2 | 3}
show vtp status
```
</details>

<details>
<summary><b>STP and RSTP</b></summary>

```text
spanning-tree mode {pvst | rapid-pvst}
spanning-tree vlan VLAN-ID root {primary | secondary}
spanning-tree vlan VLAN-ID priority PRIORITY
spanning-tree vlan VLAN-ID cost COST
spanning-tree vlan VLAN-ID port-priority PRIORITY
spanning-tree portfast [trunk]
spanning-tree portfast default
spanning-tree bpduguard {enable | disable}
spanning-tree portfast bpduguard default
spanning-tree bpdufilter {enable | disable}
spanning-tree portfast bpdufilter default
spanning-tree guard {root | loop | none}
spanning-tree loopguard default
spanning-tree link-type {point-to-point | shared}
errdisable recovery cause CAUSE
errdisable recovery interval SECONDS
show errdisable recovery
show spanning-tree [vlan VLAN-ID]
show spanning-tree {detail | summary}
```
</details>

<details>
<summary><b>EtherChannel</b></summary>

```text
channel-group GROUP-NUMBER mode {active | passive | desirable | auto | on}
channel-protocol {lacp | pagp}
interface port-channel GROUP-NUMBER
port-channel load-balance METHOD
show etherchannel summary
show etherchannel port-channel
show etherchannel load-balance
```
</details>

<details>
<summary><b>RIP and EIGRP</b></summary>

```text
router rip
version 2
router eigrp AS-NUMBER
eigrp router-id ROUTER-ID
network NETWORK-ADDRESS [WILDCARD-MASK]
no auto-summary
passive-interface INTERFACE-ID
variance MULTIPLIER
distance AD
maximum-paths NUMBER-OF-PATHS
default-information originate
show ip protocols
show ip eigrp neighbors
show ip eigrp topology
```
</details>

<details>
<summary><b>OSPF</b></summary>

```text
router ospf PROCESS-ID
router-id ROUTER-ID
network NETWORK-ADDRESS WILDCARD-MASK area AREA-ID
ip ospf PROCESS-ID area AREA-ID
passive-interface {INTERFACE-ID | default}
no passive-interface INTERFACE-ID
default-information originate [always]
auto-cost reference-bandwidth MBPS
ip ospf cost COST
bandwidth KBPS
ip ospf network {broadcast | point-to-point | non-broadcast}
ip ospf priority PRIORITY
ip ospf hello-interval SECONDS
ip ospf dead-interval SECONDS
ip ospf authentication
ip ospf authentication-key PASSWORD
shutdown
clear ip ospf process
show ip ospf neighbor
show ip ospf interface [brief | INTERFACE-ID]
show ip ospf database
```
</details>

<details>
<summary><b>HSRP</b></summary>

```text
standby version 2
standby GROUP-NUMBER ip VIRTUAL-IP
standby GROUP-NUMBER priority PRIORITY
standby GROUP-NUMBER preempt
show standby
```
</details>

<details>
<summary><b>IPv6</b></summary>

```text
ipv6 unicast-routing
ipv6 address IPV6-ADDRESS/PREFIX-LENGTH
ipv6 address IPV6-PREFIX/PREFIX-LENGTH eui-64
ipv6 address IPV6-ADDRESS/PREFIX-LENGTH anycast
ipv6 enable
ipv6 route DESTINATION-PREFIX/PREFIX-LENGTH NEXT-HOP-IPV6
ipv6 route DESTINATION-PREFIX/PREFIX-LENGTH EXIT-INTERFACE
ipv6 route DESTINATION-PREFIX/PREFIX-LENGTH EXIT-INTERFACE NEXT-HOP-IPV6 [AD]
show ipv6 interface brief
show ipv6 route
show ipv6 neighbor
```
</details>

<details>
<summary><b>ACLs</b></summary>

```text
access-list ACL-NUMBER {permit | deny} SOURCE-IP WILDCARD-MASK
access-list ACL-NUMBER {permit | deny} PROTOCOL SOURCE DESTINATION
access-list ACL-NUMBER remark TEXT
ip access-list {standard | extended} {ACL-NAME | ACL-NUMBER}
[SEQUENCE-NUMBER] {permit | deny} SOURCE-IP WILDCARD-MASK
[SEQUENCE-NUMBER] {permit | deny} PROTOCOL SOURCE-IP SOURCE-WILDCARD DESTINATION-IP DESTINATION-WILDCARD
{permit | deny} {tcp | udp} SOURCE [eq SOURCE-PORT] DESTINATION [eq DESTINATION-PORT]
no SEQUENCE-NUMBER
ip access-list resequence {ACL-NUMBER | ACL-NAME} STARTING-SEQUENCE-NUMBER INCREMENT
ip access-group {ACL-NUMBER | ACL-NAME} {in | out}
show access-lists
show ip access-lists
```
</details>

<details>
<summary><b>CDP and LLDP</b></summary>

```text
cdp run
cdp enable
cdp timer SECONDS
cdp holdtime SECONDS
cdp advertise-v2
lldp run
lldp transmit
lldp receive
lldp timer SECONDS
lldp holdtime SECONDS
lldp reinit SECONDS
show {cdp | lldp}
show {cdp | lldp} traffic
show {cdp | lldp} interface [INTERFACE-ID]
show {cdp | lldp} neighbors [detail]
show {cdp | lldp} entry NEIGHBOR-NAME
```
</details>

<details>
<summary><b>NTP and clock</b></summary>

```text
clock set HH:MM:SS DAY MONTH YEAR
calendar set HH:MM:SS DAY MONTH YEAR
clock read-calendar
clock update-calendar
clock timezone ZONE-NAME HOURS-OFFSET [MINUTES-OFFSET]
clock summer-time ZONE-NAME recurring [START END [OFFSET]]
ntp server NTP-SERVER-IP [prefer] [key KEY-NUMBER]
ntp peer PEER-IP
ntp master [STRATUM]
ntp source INTERFACE-ID
ntp update-calendar
ntp authenticate
ntp authentication-key KEY-NUMBER md5 KEY
ntp trusted-key KEY-NUMBER
show clock [detail]
show calendar
show ntp associations
show ntp status
```
</details>

<details>
<summary><b>DNS</b></summary>

```text
ip dns server
ip host HOSTNAME IP-ADDRESS
ip name-server DNS-SERVER-IP
ip domain lookup
ip domain name DOMAIN-NAME
show hosts
```
</details>

<details>
<summary><b>DHCP</b></summary>

```text
ip dhcp excluded-address LOW-ADDRESS [HIGH-ADDRESS]
ip dhcp pool POOL-NAME
network NETWORK-ADDRESS {SUBNET-MASK | /PREFIX-LENGTH}
default-router DEFAULT-GATEWAY-IP
dns-server DNS-SERVER-IP
domain-name DOMAIN-NAME
lease {DAYS HOURS MINUTES | infinite}
option 43 ip WLC-IP
ip helper-address DHCP-SERVER-IP
ip address dhcp
show ip dhcp binding
```
</details>

<details>
<summary><b>SNMP and Syslog</b></summary>

```text
snmp-server contact CONTACT-INFO
snmp-server location LOCATION
snmp-server community COMMUNITY-STRING {ro | rw}
snmp-server host MANAGER-IP version 2c COMMUNITY-STRING
snmp-server enable traps [TRAP-TYPES]
logging console LEVEL
logging monitor LEVEL
logging buffered [SIZE] LEVEL
logging [host] SYSLOG-SERVER-IP
logging trap LEVEL
logging synchronous
service timestamps log {datetime | uptime} [msec]
service sequence-numbers
terminal monitor
show logging
```
</details>

<details>
<summary><b>Console, VTY and SSH</b></summary>

```text
line console 0
line vty 0 15
password PASSWORD
login
login local
exec-timeout MINUTES [SECONDS]
transport input {telnet | ssh | telnet ssh | all | none}
access-class ACL-NUMBER in
ip domain name DOMAIN-NAME
crypto key generate rsa [modulus KEY-LENGTH]
ip ssh version 2
show ip ssh
ssh -l USERNAME IP-ADDRESS
```
</details>

<details>
<summary><b>FTP, TFTP and IOS upgrade</b></summary>

```text
show file systems
show flash
copy SOURCE DESTINATION
copy {tftp: | ftp:} flash:
ip ftp username USERNAME
ip ftp password PASSWORD
boot system flash:FILENAME
delete flash:FILENAME
```
</details>

<details>
<summary><b>NAT and PAT</b></summary>

```text
ip nat inside
ip nat outside
ip nat inside source static INSIDE-LOCAL-IP INSIDE-GLOBAL-IP
ip nat pool POOL-NAME START-IP END-IP {prefix-length PREFIX-LENGTH | netmask SUBNET-MASK}
ip nat inside source list ACL-NUMBER pool POOL-NAME [overload]
ip nat inside source list ACL-NUMBER interface INTERFACE-ID overload
show ip nat translations
show ip nat statistics
clear ip nat translation *
```
</details>

<details>
<summary><b>QoS and PoE</b></summary>

```text
class-map [match-all | match-any] CLASS-MAP-NAME
match protocol PROTOCOL
policy-map POLICY-MAP-NAME
class CLASS-MAP-NAME
set ip dscp DSCP-VALUE
priority percent PERCENT
bandwidth percent PERCENT
service-policy {input | output} POLICY-MAP-NAME
power inline police [action {errdisable | log}]
```
</details>

<details>
<summary><b>Port security, DHCP snooping and DAI</b></summary>

```text
switchport port-security
switchport port-security maximum NUMBER
switchport port-security mac-address {MAC-ADDRESS | sticky}
switchport port-security violation {shutdown | restrict | protect}
switchport port-security aging time MINUTES
switchport port-security aging type {absolute | inactivity}
switchport port-security aging static
show port-security [interface INTERFACE-ID]
show mac address-table secure
ip dhcp snooping
ip dhcp snooping vlan VLAN-ID
ip dhcp snooping trust
ip dhcp snooping limit rate PACKETS-PER-SECOND
no ip dhcp snooping information option
show ip dhcp snooping binding
ip arp inspection vlan VLAN-ID
ip arp inspection trust
ip arp inspection limit rate PACKETS-PER-SECOND [burst interval SECONDS]
ip arp inspection validate [src-mac] [dst-mac] [ip]
arp access-list ARP-ACL-NAME
permit ip host IP-ADDRESS mac host MAC-ADDRESS
ip arp inspection filter ARP-ACL-NAME vlan VLAN-ID
show ip arp inspection [interfaces]
```
</details>

<details>
<summary><b>GRE tunnel and VRF</b></summary>

```text
interface tunnel NUMBER
tunnel source INTERFACE-ID
tunnel destination REMOTE-WAN-IP
ip vrf VRF-NAME
ip vrf forwarding VRF-NAME
```
</details>

<details>
<summary><b>Windows host commands</b></summary>

```text
ipconfig [/all]
ipconfig /release
ipconfig /renew
ipconfig /displaydns
ipconfig /flushdns
arp -a
ping [-t] DESTINATION
tracert DESTINATION-IP
nslookup NAME
```
</details>

## Subnetting cheat sheet

```text
Group Size  | 128 |  64 |  32 |  16 |   8 |   4 |   2 |   1 |
Subnet      | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |
------------+-----+-----+-----+-----+-----+-----+-----+-----+
4th octet   | /25 | /26 | /27 | /28 | /29 | /30 | /31 | /32 |
3rd octet   | /17 | /18 | /19 | /20 | /21 | /22 | /23 | /24 |
2nd octet   |  /9 | /10 | /11 | /12 | /13 | /14 | /15 | /16 |
1st octet   |  /1 |  /2 |  /3 |  /4 |  /5 |  /6 |  /7 |  /8 |
```

**Rebuild it:** group sizes double from 1 on the right. Subnet value = 256 − group size.

**Method:**

1. Find the prefix's column. It gives the **group size** and the **relevant octet**.
2. In that octet, count by the group size until you **pass** the target.
3. The number before the target is the **Network ID**, and the number after it is the **Next Network**.

```text
Broadcast  = Next Network − 1        First Host = Network ID + 1
Last Host  = Broadcast − 1           Total IPs  = 2^(32 − prefix)
Usable IPs = Total − 2
```

**Example:** 10.1.1.55/28. The group size is 16, so count 0, 16, 32, **48**, **64**.

```text
Network 10.1.1.48 · First 10.1.1.49 · Last 10.1.1.62 · Broadcast 10.1.1.63 · Next 10.1.1.64
```

**Speed tips:**

- Jump straight to a multiple near the target (e.g. 8 × 20 = 160), or start at 128 for targets above 128.
- Count backward from a landmark (128, 192, 224, 240 …).
- If you land exactly on the target, it's the Network ID. Keep counting to find the Next Network.
- Hitting 256 means the octet resets to 0 and the octet to its left goes up by 1 (`10.2.2.192/26` → next `10.2.3.0`).
