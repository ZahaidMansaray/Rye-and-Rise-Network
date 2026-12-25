# Rye and Rise Bakery Network

I wanted to get deeper into networking, so I built a full network for a small bakery and cafe that doesn't exist. Rye and Rise has an office, a front counter with a point of sale, IP phones, printers and free WiFi for customers. All of it is built in Cisco Packet Tracer.

I picked a bakery because a small business like that has the same problems a real IT person would deal with. The staff need their computers and printers. The phones need to work. The card reader needs to be kept safe. And customers on the WiFi should be able to get online without getting anywhere near any of it.

I set it up like a real job. I worked through it in pieces, and nothing counted as done until I could prove it with a test.

![Topology](screenshots/Topology.png)

## How it's set up

Everything runs through one Cisco 2911 router and one Cisco 2960 switch in the back room. I split the network into five VLANs so each kind of device lives on its own network.

| VLAN | What's on it | Network |
|---|---|---|
| 10 | Staff computers, the server, switch management | 192.168.10.0/24 |
| 20 | IP phones | 192.168.20.0/24 |
| 30 | Printers | 192.168.30.0/24 |
| 40 | Point of sale | 192.168.40.0/24 |
| 50 | Customer WiFi | 192.168.50.0/24 |

The router handles traffic between the VLANs using router on a stick, with one subinterface per VLAN on a single trunk link to the switch. Each gateway is the .1 address of its network.

```mermaid
flowchart TB
    INET["Internet-Server<br/>8.8.8.8<br/>DNS + HTTP (simulated)"]
    ISP["ISP Router<br/>203.0.113.1"]
    R["Cisco 2911<br/>WAN 203.0.113.2<br/>Subinterfaces .10 .20 .30 .40 .50"]
    SW["Cisco 2960<br/>Mgmt 192.168.10.2"]

    INET --- ISP
    ISP ---|"203.0.113.0/30"| R
    R ===|"802.1Q trunk"| SW

    subgraph V10["VLAN 10 Business"]
        SRV["Internal-Server 192.168.10.10<br/>DHCP / DNS / HTTP"]
        OFPC["OF-PC-01"]
        ITPC["IT_PC"]
    end
    subgraph V20["VLAN 20 Voice"]
        OFPH["OF-Phone-01 ext 100"]
        FDPH["FD-Phone-01 ext 101"]
    end
    subgraph V30["VLAN 30 Printers"]
        OFPRT["OF-PRT-01"]
        FDPRT["FD-PRT-01"]
    end
    subgraph V40["VLAN 40 POS"]
        POS["FD-PC-01 (POS)"]
    end
    subgraph V50["VLAN 50 Guest WiFi"]
        AP["GuestAP"]
        CUST["Customer laptops and phone"]
    end

    SW --- V10
    SW --- V20
    SW --- V30
    SW --- V40
    SW --- V50
    AP -.- CUST
```

## What I built

**One server for everything.** Internal-Server hands out addresses to every VLAN, runs internal DNS and hosts a little staff portal with orders, low stock alerts and the schedule. The router forwards DHCP requests from the other VLANs to it with `ip helper-address`.

**Phones that actually call each other.** The office and front desk PCs plug into their IP phones, and the phones plug into the switch. One cable carries the computer on its normal VLAN and the phone on the voice VLAN. The router runs Cisco CME as the call manager, so the phones register as extension 100 and 101 and can call each other.

**A separate network for the point of sale.** The front desk POS sits on its own VLAN so nothing else in the building shares a network with it.

**Locked down customer WiFi.** Customers get an address and get online, but they can't reach the staff computers, the phones, the printers or the POS. That's handled by one access list on the guest side of the router.

```
ip access-list extended GUEST_ISOLATION
 10 permit udp host 0.0.0.0 host 255.255.255.255 eq bootps
 20 deny ip 192.168.50.0 0.0.0.255 192.168.10.0 0.0.0.255
 30 deny ip 192.168.50.0 0.0.0.255 192.168.20.0 0.0.0.255
 40 deny ip 192.168.50.0 0.0.0.255 192.168.30.0 0.0.0.255
 45 deny ip 192.168.50.0 0.0.0.255 192.168.40.0 0.0.0.255
 50 permit ip 192.168.50.0 0.0.0.255 any
```

Guests also use a public DNS server instead of the internal one, so the WiFi doesn't depend on anything inside the business.

**Internet for everyone.** I added an ISP router and a pretend internet server, then set up a default route and NAT so every device shares one public address on the way out.

## The part that taught me the most

Honestly the troubleshooting was where I learned the most.

**Customers stopped getting IP addresses.** As soon as I locked down the guest WiFi, the customer laptop started getting a 169.254 address. I checked the hit counters on my access list and nothing was being hit at all, not even the deny rules. That turned out to be the clue. A device with no address yet sends its DHCP request from 0.0.0.0, so none of my rules matched it, and the hidden deny at the end of every access list dropped it without counting anything. One narrow rule at the top fixed it without opening anything else up.

**The right setting on the wrong pool.** An office PC could reach the server but nothing on any other VLAN. Its gateway was pointing at the server instead of the router, even though my DHCP pool was set up correctly. It turned out Packet Tracer was answering that VLAN from its built in default pool, not the one I made. The setting looked right, it just wasn't the one being used.

**The phones wouldn't register.** They kept flipping between two loading screens. The router didn't even recognize the call manager commands until I turned on the voice license.

**The POS was open to customers.** When I moved the POS to its own VLAN, I forgot that my guest access list had never heard of that network. Customer traffic slipped right past to the final permit rule. Since an access list stops at the first rule that matches, the fix was a new deny placed above that permit.

The full list of everything that went wrong and how I fixed it is in the [troubleshooting log](docs/troubleshooting-log.md).

## Seeing it work

![Router interfaces and NAT](screenshots/Router_IP_Subinterface.png)
*All five gateways up, the internet link, both phones registering and NAT translating guest traffic*

![VLANs](screenshots/Vlans.png)
*The five VLANs and which switch ports are on each*

![DHCP pools](screenshots/Internal-Server.png)
*One DHCP pool per VLAN on the internal server*

![Guest ACL](screenshots/Guest_Network_Access_List.png)
*The guest access list (the counters reset whenever the router reboots)*

![Guest blocked](screenshots/Guest_Blocked.png)
*A customer laptop trying to reach the phones, printers and POS and getting turned away every time*

![Internet site](screenshots/Internet_Site.png)
*The same laptop getting online and loading a page by name*

![Phone call](screenshots/Phone_Call.png)
*The front desk calling the office*

## Planned improvements

- Limit what the POS network can reach to only what it needs
- SSH for managing the router and switch
- Port security on the switch ports
- Room for more phones

## Try it yourself

Download `Rye_and_Rise.pkt` and open it in Cisco Packet Tracer. Everything is already configured, so you can ping around, try the guest WiFi or make a call between the phones.

The internet side is simulated. The server at 8.8.8.8 is just a stand in so the guest DNS setup looks realistic, and it isn't connected to any real provider.
