# CCNA — Day 43: FTP and TFTP

## FTP and TFTP

**FTP** stands for **File Transfer Protocol**. **TFTP** stands for **Trivial File Transfer Protocol**. Both are client-server protocols used to transfer files over a network.

A client can copy files **from** a server or **to** a server. A common network-administration use is transferring an IOS image to a router or switch before an operating-system upgrade.

---

## TFTP

TFTP is designed to be simple and lightweight. It only allows a client to copy a file to or from a server; it cannot browse directories or provide more advanced file-management functions.

TFTP:

- uses **UDP**
- listens on **UDP port 69** for the initial request
- does **not** use username/password authentication
- does **not** encrypt its data
- is best suited to controlled environments and simple file transfers

Although UDP itself does not provide reliable delivery, TFTP implements basic reliability using acknowledgments and retransmissions.

```text
Client                         TFTP Server
  |                                |
  |------ Read Request ----------->|
  |<--------- Data ----------------|
  |----------- ACK --------------->|
  |<--------- Data ----------------|
  |----------- ACK --------------->|
```

<br>
Every TFTP data message must be acknowledged. If the expected message is not received before a timer expires, the previous message is retransmitted. This alternating send-and-wait behavior is called **lock-step communication**.

A TFTP file transfer has three phases:

1. **Connection** — the client sends a request and the server responds.
2. **Data transfer** — data and ACK messages are exchanged.
3. **Connection termination** — the final data message is acknowledged.

---

## TFTP Transfer IDs

A **TID (Transfer ID)** is the UDP port used by a TFTP endpoint during a transfer.

The client sends its initial request to server port **69**, using a random source port. The server then selects a random port of its own for the transfer. Subsequent data and acknowledgment messages use these two TIDs rather than continuing to use server port 69.

---

## FTP

FTP provides more functionality than TFTP and uses **TCP** for reliable transport.

FTP uses two kinds of connection:

| Connection | TCP port | Purpose |
| --- | ---: | --- |
| **Control** | **21** | FTP commands and replies |
| **Data** | **20** in active mode | File/data transfer |

FTP uses username/password authentication, but standard FTP does **not** encrypt the transferred information. **FTPS** adds security features, but is separate from standard FTP.

---

## Active and Passive FTP

The client always initiates the FTP **control connection**.

For the **data connection**:

```text
Active FTP
Client <---------------- Server
          Server initiates

Passive FTP
Client ----------------> Server
          Client initiates
```

<br>
In **active mode**, the server initiates the data connection. In **passive mode**, the client initiates it. Passive mode is useful when the client is behind a firewall that would block an inbound connection initiated by the server.

---

## FTP vs TFTP

| Feature | FTP | TFTP |
| --- | --- | --- |
| Transport | TCP | UDP |
| Server port | TCP 21 control; TCP 20 active-mode data | UDP 69 initial request |
| Authentication | Username/password | None |
| Encryption | No | No |
| Functionality | File transfer plus additional file-management functions | Copy a file to/from a server only |
| Complexity | More complex | Lightweight and simple |

---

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

View the contents of flash memory:

```text
R1# show flash
```

View the running IOS version:

```text
R1# show version
```

---

## Copying a File with TFTP

The general IOS copy syntax is:

```text
R1# copy SOURCE DESTINATION
```

Copy a file from a TFTP server to flash:

```text
R1# copy tftp: flash:
```

IOS then prompts for the server address, source filename, and destination filename.

---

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

If no `boot system` command is configured, the router uses the first IOS file it finds in flash.

---

## Copying a File with FTP

Configure the credentials the device will use to authenticate to the FTP server:

```text
R1(config)# ip ftp username USERNAME
R1(config)# ip ftp password PASSWORD
```

Copy the file to flash:

```text
R1# copy ftp: flash:
```

The remaining IOS-upgrade steps are the same as with TFTP: configure the boot image, save the configuration, reload, verify the new version, and remove an obsolete image if required.
