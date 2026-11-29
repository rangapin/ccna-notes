# Day 43 — FTP and TFTP

## Transfer Protocols

| Property | FTP | TFTP |
| --- | --- | --- |
| Transport | TCP | UDP |
| Initial server port | 21 for control | 69 for the first request |
| Authentication | Usually username and password | None built in |
| Operations | File transfer and directory or file management | Basic file read and write |
| Encryption | None in plain FTP | None |

**FTP uses separate control and data connections.** In active mode, the server initiates the data connection, conventionally from TCP 20. In passive mode, the server advertises a port and the client opens the data connection. Passive mode often works more readily through client-side NAT or filtering.

**TFTP** uses transfer identifiers (TIDs), represented by UDP ports. After the first request goes to UDP 69, the client and server use their chosen TIDs for the rest of the transfer. Examine those ports when troubleshooting a transfer that starts and then stalls.

## IOS File Systems

| Prefix or type | Use |
| --- | --- |
| `flash:` / disk | Persistent images and files |
| `nvram:` | Startup configuration on classic IOS |
| `ftp:`, `tftp:` / network | Remote file transfer |
| Opaque file system | Internal IOS functions |

`show file systems` lists available prefixes. `show flash` checks files and available space. `show version` identifies the currently running image.

## Example — Classic IOS Image Transfer

Check the platform's supported image and boot procedure, available storage and expected checksum. Keep the previous image available as a fallback.

```text
R1# copy tftp: flash:
R1# verify /md5 flash:NEW_IMAGE_FILENAME
R1# configure terminal
R1(config)# boot system flash:NEW_IMAGE_FILENAME
R1(config)# end
R1# copy running-config startup-config
```

The copy command prompts for the server and filename. Compare the checksum output with the expected value. Verify the boot order before an authorised maintenance reload. After `reload`, confirm the running image with `show version`. Some platforms use a different installation workflow.

For FTP, use `copy ftp: flash:` with the server's required credentials. If a transfer fails, check the filename, server permissions and the data connection or TIDs as well as the initial port.
