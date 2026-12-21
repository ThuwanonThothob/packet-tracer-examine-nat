# Packet Tracer Lab: Examine NAT on a Wireless Router

Examine how a wireless router uses NAT (Network Address Translation) to let hosts with private addresses reach a public web server. Packets are traced in Simulation mode to see the source IP address change as traffic leaves the router.

**Tools:** Cisco Packet Tracer · **Topics:** NAT, private vs. public IP addresses, DHCP, Simulation mode, PDU header analysis

---

## The problem NAT solves

Home hosts use **private** addresses (`192.168.1.x`), which cannot be routed on the Internet. The ISP assigns a single **public** address to the router's Internet port. NAT lets every host in the home network share that one public address.

## Key addresses

| Item | Value |
|---|---|
| Router Internet IP (public, from ISP via DHCP) | `209.165.200.227` |
| Subnet mask / default gateway (ISP side) | `255.255.255.224` / `209.165.200.225` |
| Internal network (private) | `192.168.1.x` |
| Example host (PC0) | `192.168.1.100` |
| Web server `ciscolearn.nat.com` | `209.165.200.228` |

![Router status](screenshots/01-router-status.png)

---

## Step-by-step guide

### Part 1: Examine the external (Internet) configuration
1. Add a PC and connect it to the wireless router with a copper straight-through cable.
2. PC → **Desktop → IP Configuration → DHCP**. Note the default gateway.
3. Open **Web Browser**, enter the gateway address, and log in with the router's credentials.
4. **Status → Router**, scroll to **Internet connection**.
5. The Internet IP address (`209.165.200.227`) is the address assigned by the ISP.

**Is it private or public?** Public. It is outside the private ranges and was assigned by the ISP.

### Part 2: Examine the internal configuration
1. **Status → Local Network**.
2. Review the router's internal address and the DHCP address range.

**Private or public?** Private (`192.168.1.x`).

### Part 3: Connect 3 more PCs
1. Add 3 PCs and connect each to the router with straight-through cables.
2. Set each to **DHCP**, then run `ipconfig /all` in Command Prompt to verify.
3. All four PCs receive private addresses, so NAT is required to reach the Internet.

### Part 4: Generate traffic in Simulation mode
1. Switch to the **Simulation** tab.
2. **Show All/None**, then **Edit Filters → Misc**: enable **TCP** and **HTTP**.
3. Add a **Complex PDU**: source = one PC, application = **HTTP**, destination = server `ciscolearn.nat.com`, source port = `1000`, **Periodic** with a 120-second interval.
4. Click **Play** (use *View Previous Events* if the buffer is full).

![Event list](screenshots/02-event-list.png)

### Part 5: Inspect the packet headers
1. In the Event List, open the event where **At Device = Wireless Router** (PC0 → Wireless Router).
2. Compare **Inbound PDU Details** and **Outbound PDU Details**.

![NAT at the router](screenshots/03-nat-osi-model.png)

---

## Result: the NAT translation

| | Inbound (into router) | Outbound (out of router) |
|---|---|---|
| Source IP | `192.168.1.100` (private) | `209.165.200.227` (public) |
| Destination IP | `209.165.200.228` | `209.165.200.228` |

The router rewrites only the **source** address on the way out. On the return path the server replies to `209.165.200.227`, and the router translates the **destination** address back to the private address of the host that made the request.

```
PC0 192.168.1.100 ──▶ [Router NAT] ──▶ SRC 209.165.200.227 ──▶ Server 209.165.200.228
```

## Private address ranges

- `10.0.0.0` – `10.255.255.255`
- `172.16.0.0` – `172.31.255.255`
- `192.168.0.0` – `192.168.255.255`

## Troubleshooting

| Problem | Fix |
|---|---|
| Internet IP shows `0.0.0.0` | The router is still getting an address from the ISP DHCP server. Close the window, wait, and reopen |
| Event List is full of unrelated events | Set the filters to TCP and HTTP only |
| No visible difference in SRC IP | Open the event at the **Wireless Router**, not at PC0 or the switch. Compare the Inbound and Outbound tabs |
| Buffer Full message | Click **View Previous Events** |

## What I learned

- Why private addresses need NAT to reach the Internet
- A router's Internet port uses a public address assigned by the ISP, while the LAN side uses private addresses
- NAT rewrites the source address on outbound traffic and the destination address on return traffic
- How to use Simulation mode, filters, and Complex PDUs to inspect headers at each device
- How ARP, DHCP, and the default gateway take part in the same flow

## Files

```
.
├── README.md
├── examine-nat-wireless-router.pka    # Packet Tracer activity file
└── screenshots/
    ├── 01-router-status.png
    ├── 02-event-list.png
    └── 03-nat-osi-model.png
```

## Source

Based on the Cisco Networking Academy Packet Tracer activity *Examine NAT on a Wireless Router*.
