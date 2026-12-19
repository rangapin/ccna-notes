# FTP and TFTP

FTP and TFTP transfer files between devices, commonly configuration backups and IOS images.

| Feature | FTP | TFTP |
| --- | --- | --- |
| Full name | File Transfer Protocol | Trivial File Transfer Protocol |
| Transport | TCP | UDP |
| Server port | 21 control, 20 active-mode data | 69 initial request |
| Authentication | Username/password | None |
| Encryption | None | None |
| Functionality | File transfer, directory listing, etc. | Simple file read/write |

FTPS adds TLS protection to FTP; SFTP is a different file-transfer protocol based on SSH. Prefer secure protocols where supported.

## 1. TFTP operation

TFTP uses UDP but provides its own simple reliability.

- Client sends a read or write request to UDP 69.
- Client and server choose Transfer IDs (TIDs), i.e. UDP ports for the transfer.
- DATA and ACK messages alternate in lock-step. Lost blocks can be retransmitted.
- The final data block is smaller than the negotiated block size (512 bytes by default), including a zero-length last block if needed.

UDP 69 is the initial request port, not the destination port for every subsequent block.

## 2. FTP connections

FTP uses two separate TCP connections.

| Connection | Purpose |
| --- | --- |
| Control | Commands and responses (TCP 21) |
| Data | Actual file transfer |

| Mode | Who initiates data connection? | Port behavior |
| --- | --- | --- |
| Active | Server | Server TCP 20 → client negotiated port |
| Passive | Client | Client ephemeral port → server negotiated port |

The client initiates the control connection in both modes. Passive mode is generally easier when the client is behind a firewall/NAT because both connections originate from the client.

## 3. IOS file systems

```
R1# show file systems
R1# show flash
R1# dir flash:
```

| File system type | Purpose |
| --- | --- |
| Disk | Flash/storage |
| NVRAM | Startup configuration |
| Opaque | Logical/internal functions |
| Network | External systems (FTP/TFTP) |

IOS images are stored in flash; startup configuration is stored in NVRAM on traditional IOS devices.

## 4. Copy files and back up configuration

Download an image (IOS prompts for the remote host and filenames):

```
R1# copy tftp: flash:
```

Set FTP credentials, then download using FTP:

```
R1(config)# ip ftp username labuser
R1(config)# ip ftp password LABPASS
R1(config)# end
R1# copy ftp: flash:
```

| Task | Command |
| --- | --- |
| Backup running configuration | `copy running-config tftp:` |
| Backup startup configuration | `copy startup-config ftp:` |
| Restore to RAM (merge) | `copy tftp: running-config` |
| Save running to startup | `copy running-config startup-config` |

`copy source destination`: order matters. Check reachability, available storage, server permissions and file names.

## 5. Upgrade classic Cisco IOS

1. Check version and available flash space.
2. Transfer a compatible image.
3. Verify the file/integrity against the expected image.
4. Configure boot image, save and reload.
5. Confirm the new version before removing the old image.

```
R1# show version
R1# show flash
R1# copy tftp: flash:
R1# configure terminal
R1(config)# boot system flash:NEW-IMAGE.bin
R1(config)# end
R1# copy running-config startup-config
R1# reload
R1# show version
```

The filename is a placeholder for the correct platform image. Check existing boot statements; multiple entries are tried in order. Remove obsolete boot statements only as needed.

`delete flash:OLD-IMAGE.bin` removes the old file; retain a known-good rollback image when space permits. Modern IOS XE install mode uses a different upgrade workflow; the course covers classic IOS boot-image selection.
