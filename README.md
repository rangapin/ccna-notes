# CCNA 200-301 — Study Notes

My own study notes for the CCNA 200-301 exam, written while working through
**Jeremy's IT Lab — Master Cisco CCNA 200-301: Comprehensive All-in-One Course**.

One folder per day, each holding the notes for that lesson. The course material
itself (slides, Anki flashcards, transcripts) is kept locally and not published here.

## Command notation

Every command block uses the same convention:

| Written as | Meaning | Example |
|---|---|---|
| `lowercase` | Keyword: type it exactly | `switchport port-security` |
| `UPPERCASE` | Placeholder: replace with your own value | `MAC-ADDRESS` → `000a.000a.000a` |
| `{a \| b \| c}` | Pick exactly one | `violation {shutdown \| restrict \| protect}` |
| `[x]` | Optional | `logging buffered [SIZE] LEVEL` |
| `! ...` | Comment (IOS style); don't type it | `! default 300` |
| `SW1(config-if)#` | Prompt: shows the mode, don't type it | |

Lines with real values (`10.0.0.1`, `g0/1`, `vlan 10`) are worked examples copied from the lessons.
Example names from the labs (`ENGINEERING`, `POOL1`, `HTTP_SRV1`) appear in uppercase, but they always sit next to the syntax line they fill in.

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
