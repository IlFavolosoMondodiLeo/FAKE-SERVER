[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

<div align="center">

# FAKE SERVER

### Windows Batch · Netcat · Network Testing

**A lightweight local server simulation environment for Windows.**

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.11.31.png" width="677" alt="FAKE SERVER 1.0 main interface">

*The original FAKE SERVER 1.0 console interface.*

</div>

---

## Overview

**FAKE SERVER** is a Windows Batch application developed to explore client-server communication by creating a local server simulation environment.

The project combines Windows command-line scripting, Netcat and the Windows `hosts` file to provide a configurable environment for network experiments.

It was designed around a text-based interface, with interactive configuration screens and dedicated functions for managing the HOSTS file and its backups.

The application was originally published on April 20, 2023.

## Main features

| Feature | Description |
|---|---|
| Console interface | Interactive menu with keyboard navigation |
| Netcat integration | Uses Netcat for network communication |
| Hostname configuration | Allows the hostname to be selected |
| Port configuration | Supports TCP port selection |
| Response file | Uses `OUTPUT.TXT` as a data source |
| Activity logging | Records received connection information |
| HOSTS backup | Creates backup copies before making changes |
| HOSTS restoration | Restores a previously saved configuration |
| Backup management | Allows previous backup files to be managed |
| Configuration history | Stores previously entered hostnames and ports |

## Interface

FAKE SERVER uses a classic Windows command prompt interface, with a green-on-black visual design.

### Main menu

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.11.31.png" width="677" alt="FAKE SERVER main menu">

The main menu provides access to the application's functions:

| Key | Function |
|---|---|
| `1` | Start FAKE SERVER |
| `2` | Stop the connection redirection |
| `3` | Restore a previous HOSTS backup |
| `4` | Delete HOSTS backup files |
| `5` | Restore the original HOSTS file |
| `6` | Open the currently used HOSTS file |
| `7` | Open the HOSTS directory |
| `8` | Exit FAKE SERVER |

The menu supports keyboard navigation using `TAB`.

### Hostname selection

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.12.15.png" width="677" alt="Hostname selection">

The application allows the hostname to be entered or selected from previously stored values.

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.12.19.png" width="677" alt="Hostname entered in FAKE SERVER">

Previously entered hostnames are stored in:

```text
INPUT\HOSTNAME
```

### Port configuration

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.12.28.png" width="677" alt="Port selection">

FAKE SERVER supports port numbers from `1` to `65535`.

If no port is specified, the default port is `80`.

Previously entered ports are stored in:

```text
INPUT\PORT
```

### Response file

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.12.45.png" width="677" alt="Output file configuration">

The application uses a file named `OUTPUT.TXT` as its response data source.

This file can be edited with a text editor. Its contents determine the data made available to the local test service.

The format must be consistent with the protocol and the expected response of the test client.

### Server status

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.12.57.png" width="677" alt="FAKE SERVER listening status">

Once started, the application displays its listening status and the selected port.

Netcat provides the underlying network communication functionality.

## HOSTS file management

FAKE SERVER includes functions for managing the Windows HOSTS file.

The standard location is:

```text
C:\Windows\System32\drivers\etc\hosts
```

Before modifying the file, the application creates backup copies.

The original project uses two backup naming patterns:

```text
BACKUP\hosts.fakeserver
BACKUP\hosts.YYYYMMDDHHMMSS
```

The first file is associated with the current FAKE SERVER session. The timestamped copy preserves a previous version of the HOSTS file.

### Stopping the redirection

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.13.12.png" width="677" alt="Stopping the connection redirection">

The application provides a dedicated function to stop the redirection and restore the previous HOSTS configuration.

### Selecting a previous backup

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.15.13.png" width="677" alt="Selecting a HOSTS backup">

Previous backups can be browsed and selected from the console interface.

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.15.20.png" width="677" alt="Selected HOSTS backup">

After selecting a backup, the application restores the chosen file.

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.15.27.png" width="677" alt="Successful HOSTS restoration">

The restoration process also performs a binary comparison to verify that the restored file matches the selected backup.

## Activity logging

FAKE SERVER generates a log file named:

```text
LOG.TXT
```

The log records information about incoming connections and the data received by the application.

It can be useful when studying network communication in a controlled testing environment.

## Project structure

The original application uses the following files and directories:

| File or directory | Purpose |
|---|---|
| `SERVER.BAT` | Main Batch application |
| `OUTPUT.TXT` | Response data file |
| `LOG.TXT` | Connection log |
| `INPUT\HOSTNAME` | Stored hostname selections |
| `INPUT\PORT` | Stored port selections |
| `BACKUP\` | HOSTS file backups |
| Netcat | Network communication component |

## Requirements

- Microsoft Windows
- Windows Command Prompt (`cmd.exe`)
- Netcat
- Administrator privileges for operations that modify the system HOSTS file

## Getting started

1. Download the project from the GitHub repository.
2. Extract the archive into a local directory.
3. Check that the original application files and Netcat component are present.
4. Review the project documentation.
5. Use the application only in a controlled environment with systems and services you own or are authorized to test.

**HOSTS file management:** changes to the HOSTS file affect hostname resolution on the entire computer. Preserve the original file and verify its restoration after testing.

## Technical background

FAKE SERVER brings together several Windows networking concepts:

- HOSTS file and local name resolution
- Loopback address (`127.0.0.1`)
- TCP ports
- Client-server communication
- Netcat
- Network activity logging
- Batch scripting and automation
- Backup and restoration

Useful external resources:

- [Netcat and Nmap](https://nmap.org/)
- [Wireshark](https://www.wireshark.org/)
- [Microsoft HOSTS file documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/hosts)

## Original release information

| Property | Value |
|---|---|
| Project | FAKE SERVER |
| Version | 1.0 |
| Author | Leonardo Pumo |
| Original publication | April 20, 2023 |
| Platform | Microsoft Windows |
| Main technology | Windows Batch |
| Network component | Netcat |
| Original archive | `FAKE SERVER 1.0 (ilfavolosomondodileo.wordpress.com).zip` |
| Original archive size | 5,599,683 bytes |
| Original MD5 | `b4239647ed67c161775522ed9a8068ab` |

The MD5 checksum refers to the original archive published in 2023. It does not identify modified or repackaged versions.

## License

FAKE SERVER © 2023 by Leonardo Pumo is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)**.

[Read the full license](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Credits

**Author:** Leonardo Pumo  
**Project:** Il Favoloso Mondo di Leo  
**Version:** 1.0

- [GitHub repository](YOUR_GITHUB_REPOSITORY_URL)
- [Original article](https://ilfavolosomondodileo.wordpress.com/2023/04/20/intromettersi-fra-un-applicazione-ed-il-server-che-usa-per-ricevere-dati/)
- [Nmap](https://nmap.org/)
- [Wireshark](https://www.wireshark.org/)

---

<div align="center">

**FAKE SERVER 1.0**

*Exploring local server simulation with Windows Batch and Netcat.*

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

</div>
