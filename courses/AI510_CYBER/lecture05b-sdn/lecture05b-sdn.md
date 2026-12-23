# Lecture 5b: Software Defined Networking by AI

## Generalised Forwarding & SDN
What does generalised forwarding add to destination-based forwarding?

- [x] Many header fields can be matched, and many actions are possible
- [ ] Only the destination IP is matched, but with a much longer prefix
- [ ] Packets are always forwarded to every port except the ingress port
- [ ] Packets are matched on their payload instead of on their headers

## Generalised Forwarding & SDN
A match-plus-action rule matches IP addresses and TCP/UDP ports, and its action is permit or deny. What is the device?

- [x] A firewall
- [ ] A switch
  > Matches destination MAC; forwards or floods.
- [ ] A NAT box
  > Matches IP address and port; rewrites them.
- [ ] A router
  > Matches longest destination prefix; forwards.

## Generalised Forwarding & SDN
Overlapping patterns match the same packet in a flow table. What decides?

- [x] The priority field
- [ ] The packet counter
- [ ] The ingress port
- [ ] The order of arrival

## Generalised Forwarding & SDN
What is the core idea of SDN?

- [x] A remote controller computes the forwarding tables and installs them in the routers
- [ ] Each router computes its own forwarding table and shares it with its neighbours
- [ ] Hosts choose the full path of each packet and write it into the header
- [ ] Switches learn all routes by flooding every packet they do not recognise

## Generalised Forwarding & SDN
In the SDN stack, what does the southbound API connect?

- [x] Controller and switches
- [ ] Controller and network-control apps
  > That is the northbound API.
- [ ] Two controllers of different vendors
- [ ] Hosts and their first-hop router

## Generalised Forwarding & SDN
A link fails at a switch. Which OpenFlow message tells the controller?

- [x] Port-Status
- [ ] Packet-In
  > Transfers a packet to the controller.
- [ ] Flow-Removed
  > A flow table entry was deleted.
- [ ] Modify-State
  > Sent by the controller to change flow entries.

## Generalised Forwarding & SDN
Traffic from u to z should be split over two paths for load balancing. What is right?

- [x] Traditional destination-based routing cannot do it, but SDN can
- [ ] SDN cannot do it, but traditional link weights can
- [ ] Both can do it, by setting two equal link weights
- [ ] Neither can do it, since IP allows one path only

## SDN in Detail
What can a match in an OpenFlow table look at?

- [x] Header fields from the link, network and transport layers
- [ ] Header fields from the network layer only
- [ ] The content of the application's messages
- [ ] The certificate of the sending web server

## SDN in Detail
Which actions can a flow table entry have?

- [true] Forward the packet to a port
- [true] Drop the packet
- [true] Modify header fields
- [true] Send the packet to the controller
- [false] Decrypt the payload

## SDN in Detail
Which match and action make a device behave as a switch?

- [x] Destination MAC address; forward or flood
- [ ] Longest destination IP prefix; forward
- [ ] IP address and port; rewrite address and port
- [ ] IP addresses and ports; permit or deny

## SDN in Detail
What is the northbound API for?

- [x] Communication between the controller and the network-control apps
- [ ] Communication between the controller and the data-plane switches
- [ ] Communication between the switches in two neighbouring networks
- [ ] Communication between end users and their Internet provider

## SDN in Detail
Which are the "brains" of SDN?

- [x] The network-control applications
- [ ] The data-plane switches
- [ ] The southbound API
- [ ] The flow table counters

## SDN in Detail
A switch receives a packet and sends it to the controller. Which message is it?

- [x] Packet-In
- [ ] Send-Packet
- [ ] Modify-State
- [ ] Port-Status

## SDN in Detail
The controller adds a new flow entry to a switch. Which message is it?

- [x] Modify-State
- [ ] Read-State
- [ ] Packet-In
- [ ] Flow-Removed

## SDN in Detail
What is the drawback of traditional routing for traffic engineering?

- [x] Link weights are the only "knobs", so control is limited
- [ ] Every router must be from the same vendor to cooperate
- [ ] Routing tables have to be written by hand on every router
- [ ] Traffic can only be sent along the longest path available

## SDN in Detail
Which statements about SDN are true?

- [true] The control plane is logically centralised.
- [true] The controller is usually implemented as a distributed system.
- [false] Control and data plane are merged in each switch.
  > They are separated.
- [false] SDN requires proprietary hardware from one vendor.
  > It uses simple commodity switches and open interfaces.

## Written
A link fails in an SDN. Describe what happens until traffic flows again.

### Answer
1. The switch reports the failure with an OpenFlow Port-Status message.
2. The controller updates its link-state information.
3. The routing application, which has registered for such changes, is called.
4. It reads the network graph and computes new routes (e.g. with Dijkstra).
5. The controller computes the new flow tables.
6. It installs them in the affected switches using OpenFlow.

## Written
> Subnet A is 10.3.0.0/16 and the web server is 10.2.0.3, reached via port 2. All other traffic goes out on port 1.

Write flow table entries (match → action) for a switch that sends web traffic from subnet A to the server, drops all other traffic from A to the server, and forwards the rest.

### Answer
Priority 3: IP src 10.3.\*.\*, IP dst 10.2.0.3, TCP dst port 80 → forward(2)
Priority 2: IP src 10.3.\*.\*, IP dst 10.2.0.3 → drop
Priority 1: anything → forward(1)
The priorities matter, as the patterns overlap.
