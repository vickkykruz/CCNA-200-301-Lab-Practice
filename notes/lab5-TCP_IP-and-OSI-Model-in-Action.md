# Lab 5: TCP/IP and OSI Model in Action

**Objective**: Use Packet Tracer’s Simulation Mode to watch data move through the layers -- encapsulation on the way out, decapsulation on the way in.

**Topology**

Reuse your Lab 3 or Lab 4 topology. You just need:

```
PC1 ---> SW1 ---> R1 ---> SW2 ---> Server1
```

Make sure everything is up and pinging before you start.

**Task 1: Switch to Simulation Mode**

In Packet Tracer, bottom-right corner -- switch from Realtime to Simulation (the clock icon).

In the Event List Filters, make sure ICMP is ticked. Untick everything else for now.

**Task 2: Send a Ping and Step Through It**

On PC1, open the Command Prompt and type:

```
ping 192.168.1.x   (Server1's IP)
```

Don’t press Enter yet. Click Capture / Forward (the Play button) one step at a time.

At each hop, click on the envelope icon that appears on the device. You’ll see a PDU Information window. Look at the OSI Model tab.

Answer these questions at each device:

Question	Your answer
What layer does PC1 process first when sending?	
What is the PDU called at Layer 3?	
What is the PDU called at Layer 2?	
What does SW1 look at to forward the frame?	
What does R1 look at to route the packet?	
At what layer does SW1 NOT process anything?

**Task 3: Spot Encapsulation**

Click on the PDU at PC1 before it leaves. In the Outbound PDU Details tab, find:

* The Ethernet header -- what are the source and destination MAC addresses?
* The IP header -- what are the source and destination IP addresses?
* The ICMP data -- this is the actual payload

Then click through to R1. Notice the Ethernet header changes (new source/destination MACs) but the IP header stays the same. That is Layer 2 re-encapsulation at a router.

Write down what changed and what stayed the same.

**Task 4: Add HTTP Traffic (Bonus)**

In the Simulation filters, also tick HTTP and TCP.

From PC1’s browser (or use a simple PDU), send an HTTP request to Server1 (you may need to set Server1’s HTTP service to On in its Services tab).

This time you’ll see TCP do a three-way handshake before any data moves:

```
SYN  -->
     <-- SYN-ACK
ACK  -->
```

Step through it. At what OSI layer does the handshake happen?

Verification Questions

Before you move on, answer these without looking:

A switch operates at which OSI layer, and what does it use to make decisions?
A router operates at which layer, and what does it use?
What is the PDU name at Layer 4 when using TCP?
At which layer does IP addressing live?
When a packet passes through a router, what two things in the frame change?