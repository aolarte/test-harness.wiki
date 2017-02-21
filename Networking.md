

# TCP/IP 

## Layers

<table>
<tr>  <th colspan="2">TCP/IP</th> <th colspan="2">OSI</th>  </tr>

<tr> <td rowspan="3">4</td> <td rowspan="3">Application</td> <td>Application</td> <td>7</td> </tr>
<tr>                        <td>Presentation</td> <td>6</td> </tr>
<tr>                        <td>Session</td> <td>5</td> </tr>

<tr> <td >2</td> <td >TCP (host-host)</td> <td>Transport</td> <td>4</td> </tr>
<tr> <td >2</td> <td >IP</td> <td>Network</td> <td>3</td> </tr>

<tr> <td rowspan="2">1</td> <td rowspan="2">Network Access</td> <td>Data Link</td> <td>2</td> </tr>
<tr>                                                            <td>Physical</td> <td>1</td> </tr>
</table>

|Layer | Addressing | Device | 
|------|------------|--------|
| 4    | TCP        | Layer 4 / Session Switch |
| 3    | IP         | Router / Layer 3 Switch |
| 2    | MAC        | Switch |
| 1    | N/A        | Hub    |

## Handshake

Only for TCP, since UDP is connectionless.

Initial Sequence Number (ISN) 

|A      |B           |
|-------|------------|
|SYN -> |            |
|       | <- SYN ACK |
|ACK -> |            |

## Routing

* Interior gateway protocols
    * **Open Shortest Path First (OSPF)** A link-state routing protocol. Each router calculates its own map. Transmit neighbor information.  Layer 3 protocol that runs on top of IP (protocol type 83).
    * **Routing Information Protocol (RIP)** Uses hop count as a routing metric (Distance-vector)
    * **Intermediate System to Intermediate System (IS-IS)** Similar to OSPF. Layer 2 protocol, does not use IP. 
    * **Enhanced Interior Gateway Routing Protocol (EIGRP)** Uses partial updates triggered by changes in topology.
    * **Interior Gateway Routing Protocol (IGRP)**  *Obsolete*
* Exterior gateway protocols
    * **Border Gateway Protocol (BGP)**
    * **Exterior Gateway Protocol (EGP)** *Obsolete*