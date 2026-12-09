# Lab 001 — Cisco Two-PC Network & Port Security

## Overview

Built a small switched network in Cisco Packet Tracer using two PCs and a Cisco 2960-24TT switch. Verified host connectivity, checked VLAN membership and MAC address learning, and secured both access ports with sticky MAC port security.

**Result:** PC1 reached PC2 with 4 packets sent, 4 received, and **0% loss**. Both switch ports learned one secure sticky MAC address, used a maximum of one address with restrict mode, and reported **zero security violations**. The switch configuration was saved successfully.

The results below are supported by the original screenshots recovered from the Home Lab Program conversation. This documentation does not represent a new simulator test.

## Objectives

- Connect two PCs through a Layer 2 switch.
- Verify IPv4 connectivity and ARP resolution.
- Inspect VLAN membership and the switch MAC address table.
- Enable sticky MAC learning with one secure address per access port.
- Verify the final secure MAC table and save the switch configuration.

## Topology and addressing

```text
PC1 (192.168.10.10) ── Fa0/1 [SW1: Cisco 2960-24TT] Fa0/2 ── PC2 (192.168.10.20)
                                VLAN 1
```

| Device | IPv4 address | Switch port | VLAN | Observed MAC address |
| --- | --- | --- | --- | --- |
| PC1 | 192.168.10.10 | Fa0/1 | 1 | 0001.43C4.B34E |
| PC2 | 192.168.10.20 | Fa0/2 | 1 | 00D0.D35E.0766 |
| SW1 | Management address not documented | — | 1 on both PC ports | — |

The PC addresses come from the validated lab record. The recovered screenshots do not show the subnet-mask settings, so the original masks are not asserted here. For a fresh reproduction, configure both PCs with `255.255.255.0` (/24); a default gateway is unnecessary for communication within that subnet. This is reproduction guidance, not an exported PC configuration.

## Configuration procedure

### 1. Connect and address the PCs

Connect PC1 to SW1 Fa0/1 and PC2 to SW1 Fa0/2 using copper straight-through cables. Configure the PC IPv4 settings in **Desktop → IP Configuration**. Both PC ports were verified in the default VLAN 1.

### 2. Verify connectivity and switching

From **PC1 → Desktop → Command Prompt**, run:

```text
ping 192.168.10.20
arp -a
```

From **SW1 → CLI**, enter privileged EXEC mode and inspect the switch:

```text
enable
show mac address-table
show vlan brief
```

The switch learned PC1 on Fa0/1 and PC2 on Fa0/2 in VLAN 1. The ping screenshot shows two successful four-packet tests with zero loss; the displayed average round-trip times are 4 ms and 6 ms.

### 3. Enable port security

The following commands reconstruct the configuration procedure documented in the conversation; they are not a full exported running configuration.

```text
configure terminal
interface fastEthernet 0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
exit
interface fastEthernet 0/2
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
exit
end
```

Sticky learning records the source MAC address of the connected PC in the running configuration. Restrict mode is configured to drop traffic that violates the secure-address policy without shutting down the port. An unauthorized-device test was not documented, so this lab verifies the configured policy and normal traffic, rather than claiming an observed violation test.

### 4. Generate traffic and verify learning

After enabling port security, generate traffic from PC1 again:

```text
ping 192.168.10.20
```

Then run these commands on SW1:

```text
show port-security
show port-security address
show port-security interface fastEthernet 0/1
show port-security interface fastEthernet 0/2
```

The intermediate screenshot shows zero learned secure addresses immediately after configuration. The final screenshot shows `CurrentAddr` equal to 1 on each port and both MAC addresses listed as `SecureSticky`.

### 5. Save the learned configuration

```text
copy running-config startup-config
```

Accept the default destination filename. The final screenshot shows `Building configuration...` followed by `[OK]` after the sticky addresses were learned. This verifies that the save command succeeded; a reboot persistence test was not documented.

## Validated results

| Check | Fa0/1 / PC1 | Fa0/2 / PC2 |
| --- | --- | --- |
| VLAN membership | VLAN 1 | VLAN 1 |
| Port security | Enabled | Enabled |
| Maximum secure MAC addresses | 1 | 1 |
| Learned secure MAC addresses | 1 | 1 |
| Learning type | SecureSticky | SecureSticky |
| Secure MAC address | 0001.43C4.B34E | 00D0.D35E.0766 |
| Violation action | Restrict | Restrict |
| Security violation count | 0 | 0 |

| Network / save check | Result |
| --- | --- |
| PC1 → PC2 ping | 4 sent, 4 received, 0 lost (0% loss) |
| ARP resolution for PC2 | 192.168.10.20 → 00D0.D35E.0766 |
| Total learned secure MAC addresses | 2, one per PC port |
| Save after learning | `copy running-config startup-config` completed with `[OK]` |

## Screenshot evidence

The four screenshots are preserved as supplied, including intermediate states and command-entry mistakes. The topology is partially visible behind the device windows; a separate unobstructed topology screenshot was not available.

### Successful ping and ARP resolution

![PC1 ping to 192.168.10.20 with zero packet loss and an ARP entry for PC2](screenshots/01-ping-and-arp.png)

### MAC address learning and VLAN 1 membership

![SW1 MAC address table and VLAN output before port security was enabled](screenshots/02-mac-table-and-vlan.png)

### Port-security configuration — intermediate state

![Port security configured with maximum one and restrict mode, before secure MAC learning](screenshots/03-port-security-before-learning.png)

### Final sticky MAC learning and saved configuration

![Both ports with one secure sticky MAC address, zero violations, and successful configuration save](screenshots/04-secure-macs-and-saved-config.png)

## Troubleshooting and lessons learned

- Cisco IOS `show` commands belong in the switch CLI. Running `show mac address-table` at the PC command prompt returned `Invalid Command`.
- Accurate syntax matters: the switch screenshot includes a mistyped command followed by a successful `show mac address-table` command.
- Sticky MAC counts can remain at zero until connected hosts send traffic. Generating traffic allowed each port to learn its PC's address.
- Save again after sticky addresses are learned, because learning updates the running configuration.
- A successful switch configuration save and saving the Packet Tracer project are separate steps.

## Project files

```text
Lab-001/
├── README.md
├── LAB-001-Two-PC-Network.pkt
└── screenshots/
    ├── 01-ping-and-arp.png
    ├── 02-mac-table-and-vlan.png
    ├── 03-port-security-before-learning.png
    └── 04-secure-macs-and-saved-config.png
```

**Packet Tracer project: included.** [Download LAB-001-Two-PC-Network.pkt](LAB-001-Two-PC-Network.pkt) and open it in Cisco Packet Tracer. This is the original user-supplied `cisco tacket pcs1 and pcs2.pkt` file, renamed for the portfolio without changing its contents. The project has not been reopened or retested during publication; the validated results above come from the original screenshot evidence.

Technical checks for the documented network and security configuration passed. Testing an unauthorized MAC address and reboot persistence would provide additional validation in a future extension.
