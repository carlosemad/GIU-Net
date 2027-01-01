# GIU-Net

A UDP chat application in Java and a simulated campus network in Cisco Packet Tracer. Team project for CNET101: Computer Networks at the German International University, Spring 2026.

## Team

- Carlos Emad (team leader)
- Mark Tamer
- Ahmed Roshdy
- Omar Shaker

This is a cleaned copy of the team's project. Student IDs have been removed, so the handshake uses `00000000` where the original used the team leader's ID.

## Part 1: UDP chat

UDP does not guarantee delivery, so the client and server add their own reliability on top of it:

- **Handshake:** the client sends `HELLO-GIU-00000000-15`. The server answers `OK-GIU-00000000-15`, or `REJECTED` if the text is wrong.
- **Sequence numbers:** every packet starts with a 16-bit sequence number, followed by UTF-8 text.
- **Acknowledgements:** the receiver answers each message with `ACK:<sequence number>`.
- **Retransmission:** if no acknowledgement arrives within 3 seconds, the message is sent once more. If that fails too, the connection is reported as lost.
- **Two threads on each side:** one reads the keyboard and sends, the other receives. They pass acknowledgements through a `LinkedBlockingQueue`.

### Run it

You need Java 17 or newer. `GIULogger.class` is the packet logger provided by the course and must stay in the same folder.

```bash
javac -cp . GIUServer.java GIUClient.java
java -cp . GIUServer
```

In a second terminal:

```bash
java -cp . GIUClient
```

Type `CONNECT`, then any message. `EXIT` closes the connection. To use two computers, set `SERVER_IP` in `GIUClient.java` to the server's IPv4 address and compile again.

## Part 2: campus network

![Packet Tracer topology with four switches and two routers joined by a serial link](images/topology.png)

Five subnets were cut from `19.0.12.0/22` (1,024 addresses) with VLSM, largest first:

| Subnet | Purpose | Network | Usable hosts |
|---|---|---|---|
| C | Student housing | 19.0.12.0/24 | 254 |
| B | Student lab | 19.0.13.0/25 | 126 |
| A | Staff offices | 19.0.13.128/26 | 62 |
| E | Server DMZ | 19.0.13.192/28 | 14 |
| D | Link between the routers | 19.0.13.208/30 | 2 |

Static routes across the two routers connect the subnets. Here a housing PC reaches the server in the DMZ:

![Ping from a housing PC to 19.0.13.195 getting replies](images/ping-before-acl.png)

### Access control list

An extended ACL on Router 2 then blocks student housing from the DMZ and allows everything else:

```
access-list 101 deny ip 19.0.12.0 0.0.0.255 19.0.13.192 0.0.0.15
access-list 101 permit ip any any

interface FastEthernet0/0
ip access-group 101 in
```

With the ACL in place, the same kind of ping times out:

![Ping from a housing PC to 19.0.13.195 timing out](images/acl-blocks-housing.png)

## License

[MIT](LICENSE). Copyright (c) 2026 Mark Fahim. `GIULogger.class` was provided by the course.
