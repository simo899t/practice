# Lecture 5b: Software Defined Networking by AI

## 1.1 Generalised forwarding
What can generalised forwarding do that destination-based forwarding cannot? (1 point)

### Answer
Match on many header fields from the link, network and transport layers, not just the destination IP address, and do more than forward: drop, modify or send to the controller.

## 1.2 Generalised forwarding
Which match and which action make a device behave as a) a router, b) a switch, c) a firewall and d) a NAT box? (2 points)

### Answer
a) **Router:** longest destination IP prefix → forward.
b) **Switch:** destination MAC address → forward or flood.
c) **Firewall:** IP addresses and TCP/UDP ports → permit or deny.
d) **NAT:** IP address and port → rewrite address and port.

## 1.3 Generalised forwarding
Two entries in a flow table match the same packet. Which one is used? (1 point)

### Answer
The one with the highest priority.

## 1.4 Generalised forwarding
> Subnet A is 10.3.0.0/16, and the web server 10.2.0.3 is reached via port 2. All other traffic goes out on port 1.

Write the flow table entries for a switch that sends web traffic (port 80) from subnet A to the server, drops all other traffic from A to the server, and forwards the rest. (2 points)

### Answer
**Priority 3:** src 10.3.0.0/16, dst 10.2.0.3, TCP dst port 80 → forward(2)
**Priority 2:** src 10.3.0.0/16, dst 10.2.0.3 → drop
**Priority 1:** any → forward(1)
The priorities matter, as the patterns overlap.

## 1.5 Generalised forwarding
Write a flow table entry that blocks all SSH traffic (TCP port 22) to the host 10.2.0.3. (1 point)

### Answer
dst 10.2.0.3, TCP dst port 22 → drop

## 2.1 SDN architecture
What is the core idea of software-defined networking? Explain in 1-2 sentences. (1 point)

### Answer
The control plane is separated from the switches. A logically centralised controller computes the flow tables and installs them in simple switches, which only forward.

## 2.2 SDN architecture
What do the northbound and southbound APIs connect? (1 point)

### Answer
**Northbound:** the controller and the network-control applications.
**Southbound:** the controller and the switches, e.g. with OpenFlow.

## 2.3 SDN architecture
"The controller is centralised, so it is a single point of failure." Is this right? Explain. (1 point)

### Answer
Not necessarily. It is only *logically* centralised. In practice it is usually implemented as a distributed system on several servers.

## 2.4 SDN architecture
Traffic from u to z should be split over two paths. Why is this difficult with traditional routing, but not with SDN? (1 point)

### Answer
Traditional routing only looks at the destination, so all traffic to z takes the same path, and the only thing you can adjust is link weights. SDN can also match on e.g. the source, and send the flows different ways.

## 3.1 OpenFlow
Which OpenFlow message is used in each case? a) A switch reports that a link has failed. b) A switch sends a packet to the controller. c) The controller adds an entry to a flow table. (1 point)

### Answer
a) Port-Status
b) Packet-In
c) Modify-State

## 3.2 OpenFlow
A link fails in an SDN. Describe what happens until traffic flows again. (2 points)

### Answer
1. The switch reports the failure to the controller (Port-Status).
2. The controller updates its link-state information.
3. The routing application is notified and computes new routes, e.g. with Dijkstra.
4. The controller computes the new flow tables and installs them in the affected switches.
