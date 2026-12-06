# Remote Screen C

![Status: experimental](https://img.shields.io/badge/status-experimental-orange)
![Purpose: study only](https://img.shields.io/badge/purpose-study%20only-red)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D6?logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)

An experimental Windows/Python project exploring screen streaming and terminal-control concepts using a relay server. It is an unfinished learning prototype, **not** a production remote-support application.

> [!CAUTION]
> The code includes screen capture, remote command execution, file transfer, registry startup persistence, and sandbox-detection behavior. It is not designed as a consent-first support tool. Do not run it on devices or networks without explicit authorization, and do not expose it to the public internet.

## What is in the project?

The source is divided into three cooperating areas:

| Component | Role |
| --- | --- |
| `src/relay/` | Accepts screen and terminal connections and relays framed data between endpoints. |
| `src/screen/` | Captures screen frames on one side and decodes/displays them on the viewer side. |
| `src/terminal/` | Implements the terminal-control endpoint and its interactive controller, including command output and file-transfer handling. |

At a high level, the screen path captures and encodes frames before sending them through the relay to a viewer. The terminal path passes requests and responses through the relay. The current implementation has incomplete configuration and should be treated as source for study, not as a usable or secure system.

## Technology

- **Python** for the application and networking logic.
- **OpenCV** and **NumPy** for image conversion, encoding/decoding, and display.
- **PyAutoGUI** for screen capture.
- **psutil** for system/process inspection.
- **Python standard library** modules for sockets, threading, subprocess interaction, and Windows registry access.

Dependency declarations are in [`requirements.txt`](./requirements.txt).

## Project status and security

This project has not been hardened or security-reviewed. It uses placeholder connection settings and a shared in-source authentication value; it does not provide production-grade authentication or encrypted transport. Some configuration is incomplete. A disclaimer does not make the implementation safe.

No deployment instructions are provided. A legitimate remote-support design should be built around explicit per-session user consent, visible controls, authenticated and encrypted connections, least privilege, and no stealth, persistence, or evasion behavior.

### Credential hygiene

- Do not commit private keys, passwords, API keys, or real shared secrets.
- Treat any credential that was committed as compromised and rotate it.
- Keep experiments isolated from personal devices, accounts, and networks.

## Layout

```text
src/
├── relay/       # Relay server
├── screen/      # Screen capture and viewer
└── terminal/    # Terminal-control components
requirements.txt # Python dependencies
```
