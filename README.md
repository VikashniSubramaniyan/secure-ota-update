<h1 align="center">Secure OTA Firmware Update</h1>

<p align="center">Software simulation of authenticated, tamper-evident and rollback-protected firmware updates</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.13-1f6feb?style=flat-square" alt="Python 3.13" />
  <img src="https://img.shields.io/badge/Signature-RSA--2048-555555?style=flat-square" alt="RSA-2048" />
  <img src="https://img.shields.io/badge/Hash-SHA--256-555555?style=flat-square" alt="SHA-256" />
  <img src="https://img.shields.io/badge/Dashboard-React-2ea043?style=flat-square" alt="React" />
</p>

---

## Overview

How can an IoT device tell that a downloaded update is genuine, unmodified and new? In this project a vendor server, an optional man-in-the-middle proxy and a verifying device exchange signed firmware packages over TCP on one computer, and a web dashboard shows each verification step. Developed as a team course project.

## Features

- Five ordered verification checks on the device
- Twelve attack models run by the proxy
- Anti-rollback protection using a version counter
- Secure message module using AES-256-GCM, RSA-OAEP and RSA signatures
- Dashboard showing intermediate values and a package inspector

## Architecture

```mermaid
flowchart LR
    S[Update server] -->|signed package| A[Attacker proxy, optional]
    A --> D[IoT device]
    D --> C{Five checks}
    C -->|all pass| I[Install and update counter]
    C -->|any fail| R[Reject and keep current firmware]
```

## Package Format

A 45-byte header, followed by a 1024-byte payload. A separate 256-byte RSA signature covers the SHA-256 digest of the header.

| Field | Offset | Size (bytes) |
| --- | --- | --- |
| Magic `FWIM` | 0 | 4 |
| Key ID | 4 | 1 |
| Version | 5 | 4 |
| Payload length | 9 | 4 |
| Payload SHA-256 | 13 | 32 |

## Verification Pipeline

| Check | Rejects the update when |
| --- | --- |
| 1. Format | Magic or payload length is wrong |
| 2. Key ID | The signing key is unknown |
| 3. Signature | The header signature does not verify |
| 4. Anti-rollback | The version is not newer than the installed one |
| 5. Payload hash | The payload does not match the signed digest |

## Results

All twelve attacks were rejected for a device on version 1 with the server offering version 2. RSA verification averaged 0.42 ms on the test computer.

Full tables are in [docs/results.md](docs/results.md).

## Tech Stack

| Layer | Tools |
| --- | --- |
| Simulation and cryptography | Python, PyCryptodome |
| REST interface | FastAPI, Uvicorn |
| Dashboard | React, TypeScript, Vite, Tailwind CSS, Framer Motion |

## Repository Structure

```
secure-ota-update/
├── README.md
└── docs/
    └── results.md
```

The source code is not yet included in this repository.

## Known Limitations

- The firmware payload is sent unencrypted.
- A device whose counter is zero accepts a genuine old release.
- Keys are stored in files, not in protected hardware.
- All traffic stays on the loopback interface, so network delay and loss are not studied.

## Future Work

- Port the verifier to an ESP32
- Encrypt the firmware payload
- Add key rotation with multiple keys
- Store keys and the version counter in secure hardware
- Add a device nonce or signed time against replay on new devices
