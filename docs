# What Went Wrong and How I Fixed It

Not everything worked the first time. These are the problems I ran into while building the network and how I worked through them.

### Customers stopped getting IP addresses
Right after I locked down the guest WiFi, the customer laptop started showing a 169.254 address. My first guess was that one of my deny rules was catching it, but the hit counters showed nothing at all. I followed the request in simulation mode and watched the router drop it. The request was coming from 0.0.0.0, because the laptop didn't have an address yet, so it didn't match any of my rules and fell into the hidden deny at the end of the list. That deny doesn't count anything, which is why the counters stayed at zero.

**The fix** was one rule at the top that only lets DHCP requests through and nothing else.

### The printer had nowhere to go
I put the printers on their own VLAN and the printer still couldn't get anywhere. When I checked the router, there was no subinterface for that VLAN at all, so the printer had no gateway. Once I built it, I also caught that the DHCP pool was handing out the wrong gateway address, .30.10 instead of .30.1.

**The fix** was building the subinterface with its gateway and DHCP relay, then correcting the pool.

### The right setting on the wrong pool
The office PC could reach the server but nothing on any other VLAN. Its gateway was pointing at the server instead of the router, even though the DHCP pool I made had the right gateway. It turned out Packet Tracer was answering that VLAN from its built in default pool, not mine. The other VLANs were fine because their requests come through the router and match their own pools.

**The fix** was setting up the default pool as the business pool and removing the one I made. The setting looked right, it just wasn't the one being used.

### The phones wouldn't register
The phones kept flipping between two loading screens. They were getting addresses but had nothing to register to. When I went to set up the call manager on the router, it didn't even recognize the command. The voice license was turned off. Along the way I also almost had two DHCP servers handing out phone addresses, one on the router and one on the server, so I removed the router one to keep a single DHCP server for everything.

**The fix** was turning on the voice license, rebooting, then setting up CME so the phones registered as extension 100 and 101.

### I deleted the whole VLAN by accident
I put the office PC on the POS VLAN by mistake. While fixing it, I ran a command that removed VLAN 40 entirely instead of just taking the port off it. Now the office PC and the POS were both offline. The switch showed the port as "40 (Inactive)," which is how I figured out what happened.

**The fix** was moving the office port back to VLAN 10 and recreating VLAN 40. Lesson learned, `no vlan` deletes the whole thing.

### The POS was open to customers
When I moved the POS to its own VLAN, I forgot that my guest access list had never heard of that network. Customer traffic to the POS slipped right past all my deny rules and hit the final permit. While fixing it, I also typed the access list name short and accidentally created a second, empty access list.

**The fix** was a new deny for the POS network placed above the permit, since an access list stops at the first rule that matches. Then I removed the extra list.

### A test that passed for the wrong reason
I tested that customers couldn't reach the phones and the test failed, which is what I wanted. But the access list counter for the phone network didn't go up. The packet never even made it to the router, most likely because the laptop was still looking up the gateway's address on its first try. A failed test only proves something if it fails for the right reason.

**The fix** was running the ping again from the command prompt. This time the deny rule for the phone network picked up the hits.

### The switch login was on the guest WiFi
The switch's management address was sitting on the customer WiFi network. Nothing was broken, but any customer could have reached the switch's login.

**The fix** was moving switch management to the staff VLAN and removing the address from the guest network.

### The page that wouldn't load
Customers could ping the internet server but the web page wouldn't load by name. I checked each piece. The laptop had the right DNS server, the name resolved, and the web service was on. It just needed more time, because the first try was timing out.

**The fix** was nothing. Checking each layer first kept me from changing something that wasn't broken.

## What I took away from all this

- If an access list isn't counting anything, look at what happens before the router or at the hidden deny at the end
- A setting that looks right still has to be the one actually doing the work
- Read what a command deletes before running it
- Make sure a test fails for the right reason before calling it a pass
