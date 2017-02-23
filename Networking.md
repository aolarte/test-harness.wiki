

# TCP/IP 

## Layers

<table>
<tr>  <th colspan="2">TCP/IP</th> <th colspan="2">OSI</th>  </tr>

<tr> <td rowspan="3">4</td> <td rowspan="3">Application</td> <td>Application</td> <td>7</td> </tr>
<tr>                        <td>Presentation</td> <td>6</td> </tr>
<tr>                        <td>Session</td> <td>5</td> </tr>

<tr> <td >3</td> <td >TCP (host-host)</td> <td>Transport</td> <td>4</td> </tr>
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

*LISTEN (server) represents waiting for a connection request from any remote TCP and port.
* SYN-SENT (client) represents waiting for a matching connection request after having sent a connection request.
* SYN-RECEIVED (server) represents waiting for a confirming connection request acknowledgment after having both received and sent a connection request.
* ESTABLISHED (both server and client) represents an open connection, data received can be delivered to the user. The normal state for the data transfer phase of the connection.
* FIN-WAIT-1 (both server and client) represents waiting for a connection termination request from the remote TCP, or an acknowledgment of the connection termination request previously sent.
* FIN-WAIT-2 (both server and client) represents waiting for a connection termination request from the remote TCP.
* CLOSE-WAIT (both server and client) represents waiting for a connection termination request from the local user.
* CLOSING (both server and client) represents waiting for a connection termination request acknowledgment from the remote TCP.
* LAST-ACK (both server and client) represents waiting for an acknowledgment of the connection termination request previously sent to the remote TCP (which includes an acknowledgment of its connection termination request).
* TIME-WAIT (either server or client) represents waiting for enough time to pass to be sure the remote TCP received the acknowledgment of its connection termination request. [According to RFC 793 a connection can stay in TIME-WAIT for a maximum of four minutes known as two MSL (maximum segment lifetime).]
* CLOSED (both server and client) represents no connection state at all.

## Connection establishment

Only for TCP, since UDP is connectionless.

Initial Sequence Number (ISN) 

|A      |B           |
|-------|------------|
|SYN -> |            |
|       | <- SYN ACK |
|ACK -> |            |

## Connection termination

| State       |A      |B           |State        |
|-------------|-------|------------|-------------|
| ESTABLISHED |       |            | ESTABLISHED |
| FIN_WAIT_1  |FIN -> |            | CLOSE_WAIT  |
| FIN_WAIT_2  |       | <- ACK     | CLOSE_WAIT  |
| TIME_WAIT   |       | <- FIN     | LAST_ACK    |
| TIME_WAIT   | ACK ->|            | CLOSED      |
| CLOSED      |       |            | CLOSED      |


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