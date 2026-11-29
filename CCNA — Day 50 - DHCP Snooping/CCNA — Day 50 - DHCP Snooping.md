# Day 50 — DHCP Snooping

## Trust and Bindings

**DHCP snooping** filters DHCP traffic on selected VLANs. Client-facing ports are untrusted by default. Trust only the interfaces through which legitimate server messages should arrive.

| Incoming traffic | Handling on an untrusted port |
| --- | --- |
| Server Offer, Ack or Nak | Drop |
| Client Discover or Request | Permit if validation succeeds. IOS can compare the Ethernet source MAC with the DHCP client hardware address. |
| Client Release or Decline | Check the source IP and ingress interface against the binding |

A successful lease adds a **binding** containing the client's MAC, IP, VLAN, port and lease time. DAI can use those bindings to validate ARP. Rate limiting can protect against excess client DHCP traffic and helps mitigate DHCP starvation.

## Configure Snooping

```text
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10
SW1(config)# interface g0/1
SW1(config-if)# ip dhcp snooping trust
SW1(config-if)# exit
SW1(config)# interface range f0/1 - 12
SW1(config-if-range)# ip dhcp snooping limit rate 15
```

Here `G0/1` leads towards the authorised server. The limit is in packets per second. Exceeding it can err-disable a port. After fixing the cause, recover it manually or configure `errdisable recovery cause dhcp-rate-limit`.

## Option 82 and Verification

**Option 82** adds relay information, such as the ingress port or VLAN. Some Cisco switches insert it by default with snooping. A second switch can drop a packet that already contains Option 82 when it arrives on an untrusted port.

Use `show ip dhcp snooping` for enabled VLANs, trust, rate limits and Option 82 settings. Use `show ip dhcp snooping binding` after renewing a host lease. For an Option 82 mismatch in an isolated lab that does not use it, `no ip dhcp snooping information option` disables insertion.
