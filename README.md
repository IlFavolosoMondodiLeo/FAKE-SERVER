[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

# FAKE SERVER

### A Windows Batch-based local server simulator

**FAKE SERVER 1.0** is a Windows Batch application designed to create a local server environment for testing client-server communication.

It combines Windows command-line scripting with Netcat to provide a lightweight environment in which developers can observe how an application communicates with a server and experiment with controlled responses.

The project also includes tools for managing and restoring the Windows `hosts` file, together with a console interface inspired by the classic Windows command prompt.

![FAKE SERVER main interface](docs/images/fake-server-menu.png)

---

## Overview

When an application communicates with a remote service, understanding the exchange of data can be useful for troubleshooting, compatibility testing and software development.

FAKE SERVER was created to explore this interaction by providing a local server simulation environment.

Its original design combines three main elements:

- **Windows HOSTS file:** controls hostname resolution on the local computer.
- **Netcat:** provides the network communication component.
- **Windows Batch:** coordinates the application workflow and provides the user interface.

The project is particularly interesting as an example of how traditional Windows command-line tools can be combined to build a small network-testing environment.

## Features

| Feature | Description |
|---|---|
| Console interface | Text-based menu with keyboard navigation |
| Local server simulation | Uses Netcat as its network component |
| HOSTS management | Provides tools for managing local hostname mappings |
| Backup creation | Creates copies of the HOSTS file |
| Backup restoration | Allows previous HOSTS configurations to be restored |
| Activity logging | Records connection information |
| Custom configuration | Supports hostname and port selection |

## Screenshots

### Main menu

The main screen provides access to the application's available functions.

![FAKE SERVER main menu](docs/images/fake-server-menu.png)

### Hostname configuration

The application includes an interface for specifying the hostname associated with a local test environment.

![Hostname configuration screen](docs/images/fake-server-hostname.png)

### Restoration and recovery

FAKE SERVER includes functions for stopping its activity and restoring previously saved HOSTS configurations.

![HOSTS restoration screen](docs/images/fake-server-restore.png)

## Architecture

The application is based on the interaction between three components:

```mermaid
flowchart TD
    A["Windows Batch application"] --> B["HOSTS file management"]
    A --> C["Netcat"]
    C --> D["Local test service"]
    E["Test client"] --> D
    D --> F["Connection logging"]
    B --> G["Backup and restoration"]
```

The HOSTS file is used by Windows to associate hostnames with IP addresses. Netcat provides the network communication functionality, while the Batch scripts coordinate the different operations.

## Project structure

The original distribution is based on the following components:

| Component | Purpose |
|---|---|
| `SERVER.BAT` | Main application and console interface |
| `INPUT\HOSTNAME` | Stored hostname selections |
| `INPUT\PORT` | Stored port selections |
| `OUTPUT.TXT` | Text file used by the server component |
| `LOG.TXT` | Connection log |
| `BACKUP\` | HOSTS file backups |
| Netcat | Network communication utility |

The exact contents may vary depending on the distributed package.

## Requirements

- Microsoft Windows
- Windows Command Prompt
- Netcat
- Administrator privileges for operations that modify the system HOSTS file

## Getting started

1. Download the project from the GitHub repository.
2. Extract the archive into a local directory.
3. Check that the required files and Netcat component are present.
4. Read the project documentation before running the application.
5. Use the software only in a controlled environment with applications and services you own or are explicitly authorized to test.

**Important:** Changes to the Windows HOSTS file affect hostname resolution for the entire computer. Always preserve the original configuration and verify that it has been restored after testing.

## HOSTS file management

The Windows HOSTS file is normally located at:

```text
C:\Windows\System32\drivers\etc\hosts
```

FAKE SERVER includes functions intended to help manage changes and preserve previous versions of this file.

The backup and restoration functionality is an important part of the project because it allows the original configuration to be recovered after a test.

## Technical background

The project demonstrates several useful Windows networking concepts:

- Local hostname resolution
- Loopback networking
- TCP communication
- Client-server architecture
- Network troubleshooting
- Command-line automation
- Configuration backup and recovery

For more advanced network analysis, consider using [Wireshark](https://www.wireshark.org/).

For information about Netcat and the Nmap project, visit [Nmap.org](https://nmap.org/).

## Original project information

| Property | Value |
|---|---|
| Project | FAKE SERVER |
| Version | 1.0 |
| Original release | April 20, 2023 |
| Platform | Microsoft Windows |
| Language | English |
| Main technology | Windows Batch |
| Network component | Netcat |
| Original archive size | 5,599,683 bytes |
| Original archive MD5 | `b4239647ed67c161775522ed9a8068ab` |
| Author | Leonardo Pumo |

The MD5 value refers to the original archive described in the 2023 publication. It does not identify subsequent repackaged or modified versions.

## License

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0).

[Read the license](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Credits

Developed by **Leonardo Pumo**.

Original article: [Intromettersi fra un'applicazione ed il server che usa per ricevere dati](https://ilfavolosomondodileo.wordpress.com/2023/04/20/intromettersi-fra-un-applicazione-ed-il-server-che-usa-per-ricevere-dati/).

---

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)
