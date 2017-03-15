

# TCP/IP 

* Version 4 bits
* Source / Destination (IPv4) 4 bytes
* Source / Destination (IPv6) 16 bytes
* Protocol (IPv4) / Next Header (IPv6)  1 byte 
* Port (Source / Destination) 2 bytes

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

# TCP

## Connection status

* **LISTEN (server)** Waiting for a connection request from any remote TCP and port.
* **SYN-SENT (client)** Waiting for a matching connection request after having sent a connection request **SYN**.
* **SYN-RECEIVED (server)** Waiting for a confirming connection request acknowledgment after having both received and sent a connection request **SYN-ACK**.
* **ESTABLISHED (both)** Open connection. Begins after client **ACK**.
* **FIN-WAIT-1 (both)** represents waiting for a connection termination request from the remote TCP, or an acknowledgment of the connection termination request previously sent.
* **FIN-WAIT-2 (both)** represents waiting for a connection termination request from the remote TCP.
* **CLOSE-WAIT (both)** represents waiting for a connection termination request from the local user.
* **CLOSING (both)** represents waiting for a connection termination request acknowledgment from the remote TCP.
* **LAST-ACK (both)** represents waiting for an acknowledgment of the connection termination request previously sent to the remote TCP (which includes an acknowledgment of its connection termination request).
* **TIME-WAIT (either)** represents waiting for enough time to pass to be sure the remote TCP received the acknowledgment of its connection termination request. [According to RFC 793 a connection can stay in TIME-WAIT for a maximum of four minutes known as two MSL (maximum segment lifetime).]
* **CLOSED (both)** represents no connection state at all.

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
    * **Routing Information Protocol (RIP)** Uses hop count as a routing metric (Distance-vector). Uses UDP at port 520.
    * **Intermediate System to Intermediate System (IS-IS)** Similar to OSPF. Layer 2 protocol, does not use IP. 
    * **Enhanced Interior Gateway Routing Protocol (EIGRP)** Uses partial updates triggered by changes in topology.
    * **Interior Gateway Routing Protocol (IGRP)**  *Obsolete*
* Exterior gateway protocols
    * **Border Gateway Protocol (BGP)**
    * **Exterior Gateway Protocol (EGP)** *Obsolete*

## SSL / TLS

### Basic TLS handshake

1. **ClientHello** 
    1. Highest TLS protocol version
    2. A random number
    3. List of suggested CipherSuite/compression methods
    4. Session ID (optional, for resumed handshake)
2. **ServerHello**
    1. TLS protocol version to use
    2. A random number
    3. CipherSuite and compression method to use
    4. Session ID (optional, confirming resuming handshake)
3. **Certificate** or **ServerKeyExchange***
    1. Depends on cipher suite
4. **ServerHelloDone**
    1. Server indicating it is done with handshake negotiation
5. **ClientKeyExchange** 
    1. May contain a PreMasterSecret (encrypted with server's public key), public key, or nothing
6. Client's **ChangeCipherSpec**: indicates further traffic will be authenticated / encrypted
    1. Client sends **Finished** message, containing a hash and MAC
    2. Server will attempt to decrypt **Finished** message
7. Server's **ChangeCipherSpec**: indicates further traffic will be authenticated / encrypted    
    1. Server sends **Finished** message, containing a hash and MAC
    2. Client will attempt to decrypt **Finished** message
8. Handshake is complete and the application protocol is enabled, with content type of 23

### Client-authenticated TLS handshake

After **ServerHelloDone**, server will request credentials:

1. Server sends **CertificateRequest** message
2. Client sends **Certificate** message
3. Client sends a **ClientKeyExchange** message
    1. May contain a PreMasterSecret (encrypted with server's public key), public key, or nothing
4. Client sends a **CertificateVerify** message
    1. Signature of previous handshake messages using the client's certificate's private key

### Resumed TLS handshake

1. **ClientHello** 
    1. Highest TLS protocol version
    2. A random number
    3. List of suggested CipherSuite/compression methods
    4. **Session ID: requesting session resume** 
2. **ServerHello**
    1. TLS protocol version to use
    2. A random number
    3. CipherSuite and compression method to use
    4. **Session ID: confirming resuming handshake, empty if session won't be resumed**
6. Client's **ChangeCipherSpec**: indicates further traffic will be authenticated / encrypted  
7. Server's **ChangeCipherSpec**: indicates further traffic will be authenticated / encrypted 

### SSL Certificate chain validation

| Field                        |           | Parent Field                 |
|------------------------------|-----------|------------------------------|
| Subject Distinguished Name   |           |                              |
| Subject Public Key           |           |                              |
| Subject Public Key Algorithm |           |                              |
| Attributes                   |           |                              |
| Issuer Distinguished Name    | matches   | Subject Distinguished Name   |
| Signature                    | generates | Subject Public Key           |
| Issuer Public Key Algorithm  | matches   | Subject Public Key Algorithm |

A **ROOT** certificate is signed by itself:

* Subject Distinguished Name = Issuer Distinguished Name
* Signature ≈ Subject Public Key           
* Subject Public Key Algorithm = Subject Public Key Algorithm