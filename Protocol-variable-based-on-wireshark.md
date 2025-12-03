### Protocol list

| No. | Protocol   | Type                        | Description                                                                              |
| --- | ---------- | --------------------------- | ---------------------------------------------------------------------------------------- |
| 1   | ETHERNET   | Data Link Layer             | Ethernet protocol for local area network (LAN) communication at the data link layer.     |
| 2   | IP         | Network Layer               | Internet Protocol (IPv4) for routing packets across networks at the network layer.       |
| 3   | IPv6       | Network Layer               | Internet Protocol version 6, the successor to IPv4 with larger address space.            |
| 4   | ARP        | Network Layer               | Address Resolution Protocol for mapping IP addresses to MAC addresses.                   |
| 5   | PPPoE      | Data Link Layer             | Point-to-Point Protocol over Ethernet, used for broadband internet access.               |
| 6   | VLAN       | Data Link Layer             | Virtual Local Area Network for logically segmenting a physical network.                  |
| 7   | MPLS       | Network Layer               | Multiprotocol Label Switching for high-performance traffic forwarding.                   |
| 8   | TCP        | Transport Layer             | Transmission Control Protocol for reliable, connection-oriented data transmission.       |
| 9   | UDP        | Transport Layer             | User Datagram Protocol for connectionless, low-overhead data transmission.               |
| 10  | ICMP       | Network Layer               | Internet Control Message Protocol for network diagnostics and error reporting.           |
| 11  | ICMPv6     | Network Layer               | Internet Control Message Protocol version 6 for IPv6 networks.                           |
| 12  | SCTP       | Transport Layer             | Stream Control Transmission Protocol for message-oriented, reliable communication.       |
| 13  | IPsec\_ESP | Tunnel Protocol             | IPsec Encapsulating Security Payload for encrypted tunneling and data transmission.      |
| 14  | L2TP       | Tunnel Protocol             | Layer 2 Tunneling Protocol for creating virtual private networks (VPNs).                 |
| 15  | GTP        | Tunnel Protocol             | GPRS Tunneling Protocol for mobile data communication in cellular networks.              |
| 16  | TEREDO     | Tunnel Protocol             | IPv6 transition mechanism for tunneling IPv6 traffic over IPv4 networks.                 |
| 17  | HTTP       | Application Layer           | Hypertext Transfer Protocol for web page and content transmission.                       |
| 18  | FTP        | Application Layer           | File Transfer Protocol for transferring files between client and server.                 |
| 19  | SMTP       | Application Layer           | Simple Mail Transfer Protocol for sending email messages.                                |
| 20  | POP3       | Application Layer           | Post Office Protocol version 3 for retrieving email from a server.                       |
| 21  | SNMP       | Application Layer           | Simple Network Management Protocol for monitoring network devices.                       |
| 22  | MODBUS     | Industrial Control Protocol | Industrial communication protocol for automation systems (PLC, sensors, etc.).           |
| 23  | IEC104     | Industrial Control Protocol | IEC 60870-5-104 protocol for power system monitoring and control.                        |
| 24  | PPTP       | Tunnel Protocol             | Point-to-Point Tunneling Protocol for creating VPN connections.                          |
| 25  | DNS        | Application Layer           | Domain Name System for resolving domain names to IP addresses.                           |
| 26  | DNP3       | Industrial Control Protocol | Distributed Network Protocol for utility and industrial automation (power, water, etc.). |
| 27  | SSL/TLS    | Application Layer           | Secure Sockets Layer / Transport Layer Security for encrypted communication.             |

### Data link layer
#### Ethernet

| Variable          | Data Type | Description                                     |
| :---------------- | :-------- | :---------------------------------------------- |
| `eth.src`         | MAC       | Source MAC Address                              |
| `eth.dst`         | MAC       | Destination MAC Address                         |
| `eth.type`        | UINT16    | EtherType (Protocol Type for Ethernet II Frame) |
| `eth.payload_len` | UINT16    | Payload Length                                  |
| `eth.payload`     | BINSTR    | Payload                                         |
#### VLAN

| Variable           | Data Type | Description                                 |
| :----------------- | :-------- | :------------------------------------------ |
| `vlan.pri_cfi`     | UINT8     | Priority & CFI (Canonical Format Indicator) |
| `vlan.id`          | UINT16    | VLAN Identifier                             |
| `vlan.etype`       | UINT16    | EtherType (Encapsulated Protocol Type)      |
| `vlan.header_len`  | UINT16    | Header Length                               |
| `vlan.header`      | BINSTR    | Header                                      |
| `vlan.payload_len` | UINT16    | Payload Length                              |
| `vlan.payload`     | BINSTR    | Payload                                     |
#### MPLS

| Variable           | Data Type | Description                                                       |
| :----------------- | :-------- | :---------------------------------------------------------------- |
| `mpls.label`       | UINT32    | Label (20-bit label value, used as forwarding pointer)            |
| `mpls.exp`         | UINT8     | EXP (Experimental bits, typically used for QoS/Class of Service)  |
| `mpls.bottom`      | UINT8     | Bottom of Stack (S-bit; set to 1 for the last label in the stack) |
| `mpls.ttl`         | UINT8     | Time To Live (TTL; equivalent to IP TTL)                          |
| `mpls.header_len`  | UINT16    | Header Length                                                     |
| `mpls.header`      | BINSTR    | Header                                                            |
| `mpls.payload_len` | UINT16    | Payload Length                                                    |
| `mpls.payload`     | BINSTR    | Payload                                                           |

### Network layer
#### ARP
| Variable             | Data Type | Description             |
| -------------------- | --------- | ----------------------- |
| `arp.src.proto_ip_4` | UINT32    | Sender IP Address       |
| `arp.dst.proto_ip_4` | UINT32    | Target IP Address       |
| `arp.htype`          | UINT16    | Hardware Type           |
| `arp.ptype`          | UINT16    | Protocol Type           |
| `arp.hlen`           | UINT8     | Hardware Address Length |
| `arp.plen`           | UINT8     | Protocol Address Length |
| `arp.opcode`         | UINT16    | Operation Code          |
| `arp.src.hw`         | MAC       | Sender Hardware Address |
| `arp.dst.hw`         | MAC       | Target Hardware Address |
#### IPv4
| Variable         | Data Type | Description                     |
| ---------------- | --------- | ------------------------------- |
| `ip.src`         | IP        | Source IP Address               |
| `ip.dst`         | IP        | Destination IP Address          |
| `ip.proto`       | UINT8     | Protocol (Upper Layer Protocol) |
| `ip.version`     | UINT8     | Version                         |
| `ip.len`         | UINT16    | Total Length                    |
| `ip.hdr`         | POINTER   | Header                          |
| `ip.hdr_len`     | UINT8     | Header Length                   |
| `ip.payload`     | BINSTR    | Payload                         |
| `ip.payload_len` | UINT16    | Payload Length                  |
| `ip.frag.id`     | UINT16    | Fragment Identification         |
| `ip.frag.offset` | UINT16    | Fragment Offset                 |
| `ip.flags.rb`    | INT       | Reserved Flag                   |
| `ip.flags.df`    | INT       | Don't Fragment Flag             |
| `ip.flags.mf`    | INT       | More Fragments Flag             |
| `ip.tos`         | INT       | Type of Service (ToS)           |
#### IPv6
| Variable               | Data Type | Description                       |
| ---------------------- | --------- | --------------------------------- |
| `ipv6.src`             | IPV6      | Source Address                    |
| `ipv6.dst`             | IPV6      | Destination Address               |
| `ipv6.proto`           | UINT8     | Next Header Protocol              |
| `ipv6.nxt`             | UINT8     | Next Header Type                  |
| `ipv6.version`         | UINT8     | Version                           |
| `ipv6.len`             | UINT16    | Payload Length                    |
| `ipv6.hlim`            | UINT8     | Hop Limit                         |
| `ipv6.class`           | UINT8     | Traffic Class                     |
| `ipv6.flow`            | UINT32    | Flow Label                        |
| `ipv6.hdr_len`         | UINT16    | Header Length                     |
| `ipv6.hop_opt`         | BINSTR    | Hop-by-Hop Options Header         |
| `ipv6.hop_opt.len`     | UINT16    | Hop-by-Hop Options Header Length  |
| `ipv6.dest_opt`        | BINSTR    | Destination Options Header        |
| `ipv6.dest_opt.len`    | UINT16    | Destination Options Header Length |
| `ipv6.routing_hdr`     | BINSTR    | Routing Header                    |
| `ipv6.routing_hdr.len` | UINT16    | Routing Header Length             |
| `ipv6.fragment`        | BINSTR    | Fragment Header                   |
| `ipv6.fragment.len`    | UINT16    | Fragment Header Length            |
| `ipv6.ah_hdr`          | BINSTR    | Authentication Header (AH)        |
| `ipv6.ah_hdr.len`      | UINT16    | Authentication Header Length      |
| `ipv6.payload`         | BINSTR    | Payload                           |
| `ipv6.payload_len`     | UINT16    | Payload Length                    |

### ICMP4

| Variable           | Data Type | Description     |
| ------------------ | --------- | --------------- |
| `icmp.type`        | UINT8     | Type            |
| `icmp.code`        | UINT8     | Code            |
| `icmp.checksum`    | UINT16    | Checksum        |
| `icmp.id`          | UINT16    | Identifier      |
| `icmp.seq`         | UINT16    | Sequence Number |
| `icmp.payload`     | BINSTR    | Payload         |
| `icmp.payload_len` | UINT16    | Payload Length  |
### ICMP6
| Variable             | Data Type | Description    |
| -------------------- | --------- | -------------- |
| `icmpv6.type`        | UINT8     | Type           |
| `icmpv6.code`        | UINT8     | Code           |
| `icmpv6.checksum`    | UINT16    | Checksum       |
| `icmpv6.payload`     | BINSTR    | Payload        |
| `icmpv6.payload_len` | UINT16    | Payload Length |

### Transport layer
#### TCP

| Variable          | Data Type | Description                |
| ----------------- | --------- | -------------------------- |
| `tcp.srcport`     | UINT16    | Source Port                |
| `tcp.dstport`     | UINT16    | Destination Port           |
| `tcp.flags`       | UINT8     | Flags                      |
| `tcp.flags.syn`   | UINT8     | SYN Flag (0 = off, 1 = on) |
| `tcp.flags.ack`   | UINT8     | ACK Flag (0 = off, 1 = on) |
| `tcp.flags.reset` | UINT8     | RST Flag (0 = off, 1 = on) |
| `tcp.flags.fin`   | UINT8     | FIN Flag (0 = off, 1 = on) |
| `tcp.flags.push`  | UINT8     | PSH Flag (0 = off, 1 = on) |
| `tcp.flags.urg`   | UINT8     | URG Flag (0 = off, 1 = on) |
| `tcp.seq`         | UINT32    | Sequence Number            |
| `tcp.ackseq`      | UINT32    | Acknowledgment Number      |
| `tcp.window_size` | UINT32    | Window Size                |
| `tcp.payload`     | BINSTR    | Payload                    |
| `tcp.payload_len` | UINT16    | Payload Length             |
#### UDP

| Variable          | Data Type | Description      |
| ----------------- | --------- | ---------------- |
| `udp.srcport`     | UINT16    | Source Port      |
| `udp.dstport`     | UINT16    | Destination Port |
| `udp.payload`     | BINSTR    | Payload          |
| `udp.payload_len` | UINT16    | Payload Length   |
#### SCTP
| Variable           | Data Type | Description      |
| ------------------ | --------- | ---------------- |
| `sctp.srcport`     | UINT16    | Source Port      |
| `sctp.dstport`     | UINT16    | Destination Port |
| `sctp.header_len`  | UINT16    | Header Length    |
| `sctp.header`      | BINSTR    | Header           |
| `sctp.payload`     | BINSTR    | Payload          |
| `sctp.payload_len` | UINT16    | Payload Length   |

### Application layer
#### FTP
| Variable           | Data Type | Description                       |
| ------------------ | --------- | --------------------------------- |
| `ftp.user`         | BINSTR    | FTP Login Username                |
| `ftp.user.len`     | UINT16    | Length of Variable                |
| `ftp.passwd`       | BINSTR    | FTP Login Password                |
| `ftp.passwd.len`   | UINT16    | Length of Variable                |
| `ftp.cmd`          | BINSTR    | FTP Command                       |
| `ftp.cmd.len`      | UINT16    | Length of Variable                |
| `ftp.retcode`      | UINT8     | FTP Command Return Code           |
| `ftp.retcode.len`  | UINT16    | Length of FTP Command Return Code |
| `ftp.method`       | UINT8     | FTP Method                        |
| `ftp.filename`     | BINSTR    | FTP Filename                      |
| `ftp.filename.len` | UINT16    | Length of Variable                |
#### POP3
| Variable                | Data Type | Description        |
| ----------------------- | --------- | ------------------ |
| `pop3.user`             | BINSTR    | POP3 Username      |
| `pop3.user.len`         | UINT16    | Length of Variable |
| `pop3.passwd`           | BINSTR    | POP3 Password      |
| `pop3.passwd.len`       | UINT16    | Length of Variable |
| `pop3.from`             | BINSTR    | POP3 Sender        |
| `pop3.from.len`         | UINT16    | Length of Variable |
| `pop3.to`               | BINSTR    | POP3 Recipient     |
| `pop3.to.len`           | UINT16    | Length of Variable |
| `pop3.cc`               | BINSTR    | POP3 CC Field      |
| `pop3.cc.len`           | UINT16    | Length of Variable |
| `pop3.date`             | BINSTR    | POP3 Date          |
| `pop3.date.len`         | UINT16    | Length of Variable |
| `pop3.subject`          | BINSTR    | POP3 Subject       |
| `pop3.subject.len`      | UINT16    | Length of Variable |
| `pop3.x_mailer`         | BINSTR    | Mail Client        |
| `pop3.x_mailer.len`     | UINT16    | Length of Variable |
| `pop3.message_id`       | BINSTR    | Message-ID Field   |
| `pop3.message_id.len`   | UINT16    | Length of Variable |
| `pop3.mime_version`     | BINSTR    | MIME-Version Field |
| `pop3.mime_version.len` | UINT16    | Length of Variable |
| `pop3.content_type`     | BINSTR    | Content-Type Field |
| `pop3.content_type.len` | UINT16    | Length of Variable |
#### SNMP
| Variable             | Data Type | Description                |
| -------------------- | --------- | -------------------------- |
| `snmp.version`       | UINT8     | SNMP Version               |
| `snmp.community`     | BINSTR    | Community String           |
| `snmp.community.len` | UINT16    | Length of Community String |
#### SMTP
| Variable                 | Data Type | Description                              |
| ------------------------ | --------- | ---------------------------------------- |
| `smtp.user`              | BINSTR    | SMTP Username                            |
| `smtp.user.len`          | UINT16    | Length of Variable                       |
| `smtp.user_base64`       | BINSTR    | SMTP Username (Base64 Decoded)           |
| `smtp.user_base64.len`   | UINT16    | Length of SMTP Username (Base64 Decoded) |
| `smtp.passwd`            | BINSTR    | SMTP Password                            |
| `smtp.passwd.len`        | UINT16    | Length of Variable                       |
| `smtp.passwd_base64`     | BINSTR    | SMTP Password (Base64 Decoded)           |
| `smtp.passwd_base64.len` | UINT16    | Length of SMTP Password (Base64 Decoded) |
| `smtp.from`              | BINSTR    | SMTP Sender                              |
| `smtp.from.len`          | UINT16    | Length of Variable                       |
| `smtp.to`                | BINSTR    | SMTP Recipient                           |
| `smtp.to.len`            | UINT16    | Length of Variable                       |
| `smtp.cc`                | BINSTR    | SMTP CC Field                            |
| `smtp.cc.len`            | UINT16    | Length of Variable                       |
| `smtp.date`              | BINSTR    | SMTP Date                                |
| `smtp.date.len`          | UINT16    | Length of Variable                       |
| `smtp.subject`           | BINSTR    | SMTP Subject                             |
| `smtp.subject.len`       | UINT16    | Length of Variable                       |
| `smtp.x_mailer`          | BINSTR    | Mail Client                              |
| `smtp.x_mailer.len`      | UINT16    | Length of Variable                       |
| `smtp.message_id`        | BINSTR    | Message-ID Field                         |
| `smtp.message_id.len`    | UINT16    | Length of Variable                       |
| `smtp.mime_version`      | BINSTR    | MIME-Version Field                       |
| `smtp.mime_version.len`  | UINT16    | Length of Variable                       |
| `smtp.content_type`      | BINSTR    | Content-Type Field                       |
| `smtp.content_type.len`  | UINT16    | Length of Variable                       |
#### DNS
| Variable                     | Data Type | Description                                               |
| ---------------------------- | --------- | --------------------------------------------------------- |
| `dns.flags`                  | UINT16    | DNS Flags                                                 |
| `dns.flags.qr`               | UINT8     | QR Bit (0 = Query, 1 = Response)                          |
| `dns.flags.opcode`           | UINT8     | Opcode (Usually 0 = Standard Query)                       |
| `dns.flags.authoritative`    | UINT8     | Authoritative Answer (AA)                                 |
| `dns.flags.truncated`        | UINT8     | Truncated (TC)                                            |
| `dns.flags.recdesired`       | UINT8     | Recursion Desired (RD)                                    |
| `dns.flags.recavail`         | UINT8     | Recursion Available (RA)                                  |
| `dns.flags.rcode`            | UINT8     | Response Code (RCODE)                                     |
| `dns.qry.type`               | UINT16    | Query Type                                                |
| `dns.qry.class`              | UINT16    | Query Class                                               |
| `dns.count.queries`          | UINT16    | Question Count                                            |
| `dns.count.answers`          | UINT16    | Answer Count                                              |
| `dns.count.auth_rr`          | UINT16    | Authority Records Count                                   |
| `dns.count.add_rr`           | UINT16    | Additional Records Count                                  |
| `dns.id`                     | UINT16    | Transaction ID                                            |
| `dns.qry.name`               | BINSTR    | Query Name                                                |
| `dns.qry.name.len`           | UINT16    | Length of Query Name                                      |
| `dns.resp.answers`           | BINSTR    | Response Answers (Concatenated String)                    |
| `dns.resp.answers.len`       | UINT16    | Length of Response Answers                                |
| `dns.resp.answers.cname`     | BINSTR    | Response CNAME Records (Concatenated)                     |
| `dns.resp.answers.cname.len` | UINT16    | Length of Response CNAME Records                          |
| `dns.resp.answers.a`         | BINSTR    | Response A Records (Concatenated: name.type.class.ttl.ip) |
| `dns.resp.answers.a.len`     | UINT16    | Length of Response A Records                              |
| `dns.resp.name`              | BINSTR    | Response Name                                             |
| `dns.resp.name.len`          | UINT16    | Length of Response Name                                   |
| `dns.resp.name1`             | BINSTR    | Response Names (Concatenated String)                      |
| `dns.resp.name1.len`         | UINT16    | Length of Response Names                                  |
| `dns.resp.name2`             | BINSTR    | Response Authority Names (Concatenated)                   |
| `dns.resp.name2.len`         | BINSTR    | Length of Response Authority Names                        |
| `dns.resp.name3`             | BINSTR    | Response Authority Names (Concatenated)                   |
| `dns.resp.name3.len`         | UINT16    | Length of Response Authority Names                        |
| `dns.resp.name4`             | BINSTR    | Response Additional Names (Concatenated)                  |
| `dns.resp.name4.len`         | UINT16    | Length of Response Additional Names                       |
| `dns.resp.name5`             | BINSTR    | Response CNAME Records (Concatenated)                     |
| `dns.resp.name5.len`         | UINT16    | Length of Response CNAME Records                          |
| `dns.resp.auth_rr`           | BINSTR    | Response Authority Records                                |
| `dns.resp.auth_rr.len`       | UINT16    | Length of Response Authority Records                      |
| `dns.resp.add_rr`            | BINSTR    | Response Additional Records                               |
| `dns.resp.add_rr.len`        | UINT16    | Length of Response Additional Records                     |
| `dns.ttl`                    | BINSTR    | Response TTL Values                                       |
| `dns.ttl.len`                | UINT16    | Length of Response TTL Values                             |
| `dns.ip`                     | BINSTR    | Response IP Addresses (Concatenated from dns.response)    |
| `dns.ip.len`                 | UINT16    | Length of Response IP Addresses                           |
| `dns.ip1`                    | BINSTR    | Response IP Address 1                                     |
| `dns.ip1.len`                | UINT16    | Length of Response IP Address 1                           |
| `dns.ip2`                    | BINSTR    | Response IP Address 2                                     |
| `dns.ip2.len`                | UINT16    | Length of Response IP Address 2                           |
| `dns.ip3`                    | BINSTR    | Response IP Address 3                                     |
| `dns.ip3.len`                | UINT16    | Length of Response IP Address 3                           |
| `dns.ip4`                    | BINSTR    | Response IP Address 4                                     |
| `dns.ip4.len`                | UINT16    | Length of Response IP Address 4                           |
| `dns.ip5`                    | BINSTR    | Response IP Address 5                                     |
| `dns.ip5.len`                | UINT16    | Length of Response IP Address 5                           |
| `dns.cname`                  | BINSTR    | CNAME Record                                              |
| `dns.cname.len`              | UINT16    | Length of CNAME Record                                    |
| `dns.cname1`                 | BINSTR    | CNAME Record 1                                            |
| `dns.cname1.len`             | UINT16    | Length of CNAME Record 1                                  |
| `dns.cname2`                 | BINSTR    | CNAME Record 2                                            |
| `dns.cname2.len`             | UINT16    | Length of CNAME Record 2                                  |
| `dns.cname3`                 | BINSTR    | CNAME Record 3                                            |
| `dns.cname3.len`             | UINT16    | Length of CNAME Record 3                                  |
| `dns.cname4`                 | BINSTR    | CNAME Record 4                                            |
| `dns.cname4.len`             | UINT16    | Length of CNAME Record 4                                  |
| `dns.cname5`                 | BINSTR    | CNAME Record 5                                            |
| `dns.cname5.len`             | UINT16    | Length of CNAME Record 5                                  |
#### SSL/TLS
| Variable      | Data Type | Description   |
| ------------- | --------- | ------------- |
| `ssl.state`   | UINT8     | SSL/TLS State |
| `ssl.version` | UINT16    | Version       |

### Tunnel protocol
### IPsec_ESP

| Variable       | Data Type | Description                     |
| -------------- | --------- | ------------------------------- |
| `esp.spi`      | UINT32    | Security Parameters Index (SPI) |
| `esp.sequence` | UINT32    | Sequence Number                 |
### L2TP
| Variable           | Data Type | Description                                                               |
| ------------------ | --------- | ------------------------------------------------------------------------- |
| `l2tp.type`        | UINT8     | Message Type (0 = Data Message, 1 = Control Message)                      |
| `l2tp.length_bit`  | UINT8     | Length Bit (Set to 1 when Length field is present; must be 1 for control) |
| `l2tp.seq_bit`     | UINT8     | Sequence Bit (Set to 1 when Ns and Nr present; must be 1 for control)     |
| `l2tp.version`     | UINT8     | Version (Must be 2, indicating L2TP datagram version)                     |
| `l2tp.payload`     | BINSTR    | L2TP Payload                                                              |
| `l2tp.payload_len` | UINT16    | L2TP Payload Length                                                       |
### GTP
| Variable          | Data Type | Description               |
| ----------------- | --------- | ------------------------- |
| `gtp.hdr`         | POINTER   | GTP Header                |
| `gtp.flags`       | UINT8     | GTP Flags                 |
| `gtp.message`     | UINT8     | GTP Message Type          |
| `gtp.length`      | UINT16    | GTP Message Length        |
| `gtp.teid`        | UINT32    | Tunnel Endpoint ID (TEID) |
| `gtp.seq_number`  | UINT16    | Sequence Number           |
| `gtp.npdu_number` | UINT8     | N-PDU Number              |
#### TEREDO
| Variable             | Data Type | Description                 |
| -------------------- | --------- | --------------------------- |
| `teredo.orig`        | BINSTR    | Teredo Origin Indication    |
| `teredo.orig.len`    | UINT16    | Length of Origin Indication |
| `teredo.auth`        | BINSTR    | Teredo Authentication       |
| `teredo.auth.len`    | UINT16    | Length of Authentication    |
| `teredo.payload`     | BINSTR    | Teredo Payload              |
| `teredo.payload_len` | UINT16    | Length of Teredo Payload    |
#### PPTP
| Variable                    | Data Type | Description                                                 |
| --------------------------- | --------- | ----------------------------------------------------------- |
| `pptp.length`               | UINT16    | PPTP Message Length (Total octets, including entire header) |
| `pptp.type`                 | UINT16    | Message Type (1 = Control Message, 2 = Management Message)  |
| `pptp.control_message_type` | UINT16    | Control Message Type                                        |
| `pptp.payload`              | BINSTR    | PPTP Payload                                                |
| `pptp.payload_len`          | UINT16    | PPTP Payload Length                                         |

### Custom protocol

| Variable         | Data Type | Description       |
| ---------------- | --------- | ----------------- |
| `flow.signature` | UINT32    | Signature ID      |
| `flow.protocol`  | UINT32    | Protocol ID       |
| `flow.appid`     | UINT32    | Application ID    |
| `flow.classid`   | UINT32    | Classification ID |
| reserved         | BINSTR    | Reserved          |

