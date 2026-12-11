# Detection and Incident Response Handbook

A vendor-neutral guide to detecting and responding to attacks: security operations, telemetry and detection engineering, threat hunting, incident response, forensics, recovery, crisis management, regulatory notification and exercises.

## Overview

- Contributor rules: [`AGENTS.md`](AGENTS.md).
- Licensing and attribution: [`NOTICE.md`](NOTICE.md).
- Canonical manuscript sources live under `manuscript/`.

## Development and checks

Install the pinned toolkit in a local virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements.txt
make check
```

`make check` validates the book descriptor, reading order, and cross-references.
`make full` additionally renders and verifies all editions locally.
