# CCNA — Day 43: FTP and TFTP

## FTP and TFTP

**FTP** stands for **File Transfer Protocol**.

**TFTP** stands for **Trivial File Transfer Protocol**.

Both are client-server protocols used to transfer files over a network.

A client can copy files **from** a server or **to** a server.

A common network-administration use is transferring an IOS image to a router or switch before an operating-system upgrade.

## TFTP

TFTP is a lightweight protocol for copying files in controlled environments.

It doesn’t support directory browsing, username/password authentication or encryption.

The server listens on **UDP port 69** for the initial request.

**UDP doesn’t guarantee delivery, so TFTP handles acknowledgements and retransmissions itself.**

```text
Client                         TFTP Server
  |                                |
  |------ Read Request ----------->|
  |<--------- Data ----------------|
  |----------- ACK --------------->|
  |<--------- Data ----------------|
  |----------- ACK --------------->|
```

Every TFTP data message must be acknowledged.

If the expected message is not received before a timer expires, the previous message is retransmitted.

This alternating send-and-wait behavior is called **lock-step communication**.

A TFTP file transfer has three phases:

1. **Connection** — the client sends a request and the server responds.
2. **Data transfer** — data and ACK messages are exchanged.
3. **Connection termination** — the final data message is acknowledged.

## TFTP Transfer IDs

A **TID (Transfer ID)** is the UDP port used by a TFTP endpoint during a transfer.

| Phase | Client port | Server port |
| --- | --- | --- |
| Initial request | Client’s chosen TID | **69** |
| Data and acknowledgements | Same client TID | Server’s newly chosen TID |

**Port 69 starts the transfer.**

The server uses a different port for the data exchange.

## FTP

FTP provides more functionality than TFTP and uses **TCP** for reliable transport.

FTP uses two kinds of connection:

| Connection | TCP port | Purpose |
| --- | ---: | --- |
| **Control** | **21** | FTP commands and replies |
| **Data** | **20** in active mode | File/data transfer |

FTP uses username/password authentication, but standard FTP does **not** encrypt the transferred information.

**FTPS** adds security features, but is separate from standard FTP.

## Active and Passive FTP

The client always initiates the FTP **control connection**.

Only the initiator of the **data connection** changes.

| Mode | Who starts the data connection? |
| --- | --- |
| Active | Server → Client |
| Passive | Client → Server |

Passive mode helps when the client’s firewall blocks incoming connections initiated by the server.

## FTP vs TFTP

| Feature | FTP | TFTP |
| --- | --- | --- |
| Transport | TCP | UDP |
| Server port | TCP 21 control; TCP 20 active-mode data | UDP 69 initial request |
| Authentication | Username/password | None |
| Encryption | No | No |
| Functionality | File transfer plus additional file-management functions | Copy a file to/from a server only |
| Complexity | More complex | Lightweight and simple |

## IOS File Systems

A **file system** controls how data is stored and retrieved.

Display the file systems available on an IOS device:

```text
R1# show file systems
```

Important IOS file-system types include:

| Type | Purpose |
| --- | --- |
| **disk** | Storage devices such as flash memory |
| **opaque** | Internal IOS functions |
| **nvram** | Internal NVRAM; stores the startup configuration |
| **network** | External file systems such as FTP or TFTP servers |

Use `show flash` to see which files are stored.

Use `show version` to see which IOS version is running.

## Copy a file to flash

Read `copy SOURCE DESTINATION` from left to right.

### TFTP

```text
R1# copy tftp: flash:
```

IOS prompts for the server address, source filename and destination filename.

### FTP

Configure the server credentials first, then run the copy command:

```text
R1(config)# ip ftp username USERNAME
R1(config)# ip ftp password PASSWORD
R1(config)# exit
R1# copy ftp: flash:
```

The boot and verification steps are the same for both protocols.

## Upgrading Cisco IOS

After the new IOS image is copied to flash, specify which image should be used at the next boot:

```text
R1(config)# boot system flash:FILENAME
```

Save the configuration before reloading so the boot setting is retained:

```text
R1# write memory
R1# reload
```

After the reload, verify the running IOS version:

```text
R1# show version
```

An old IOS image can be removed when it is no longer required:

```text
R1# delete flash:FILENAME
```

In the router example, without a `boot system` command the router uses the first IOS image it finds in flash.
