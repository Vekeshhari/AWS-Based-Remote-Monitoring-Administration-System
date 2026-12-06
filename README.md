# Remote Screen C

This repository contains a networked remote-screen and terminal-control laboratory project.

## Structure

- `src/relay/`: Relay server that connects viewers to remote endpoints.
- `src/screen/`: Screen-capture victim and desktop-viewer programs.
- `src/terminal/`: Terminal victim and interactive attacker programs.
- `build/spec/`: Local PyInstaller specifications.
- `secrets/`: Local credentials, intentionally excluded from Git.
- `docs/`: Setup and security documentation.
- `tests/`: Automated tests.

## Security notice

Use this project only on systems and networks you own or are explicitly authorized to test. Do not commit credentials, private keys, or compiled remote-access executables.

## Configuration

Before running the project:

1. Replace host placeholders with approved test-host addresses.
2. Replace hard-coded shared secrets with environment variables or secure credentials.
3. Store private keys outside the repository.
4. Use TLS and certificate verification for network traffic.
5. Remove persistence, sandbox-evasion, hidden-console, and unattended-command features unless they are specifically required for an authorized laboratory.
