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

The client opens the control connection to **TCP 21** in both modes. Follow the first packet of the separate data connection to tell them apart.

| Mode | Who supplies the listening port? | Who opens the data connection? |
| --- | --- | --- |
| Active | Client | Server, traditionally from TCP 20, to the client’s port |
| Passive | Server | Client to the server’s advertised port |

> **Memory aid:** The client always opens FTP control on **21**. For data, the **active server calls out** and the **passive server waits**.

**Login works but the directory listing stalls:** login uses the control connection. Listings and files use the data connection. If the client’s firewall blocks incoming connections, passive mode lets the client initiate both.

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

Use `show flash` to see stored files and `show version` to check the running IOS version.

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

After copying, `show flash` should list the new image. `show version` still reports the current image until the router boots the new one.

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
