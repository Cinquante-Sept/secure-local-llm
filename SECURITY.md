# Security Policy

## Status

This project is **experimental** and has **not** been security-audited. Its redaction, encryption, and key-management components are under active design. **Do not use it with real confidential data or production secrets yet.**

## Supported versions

There are no released versions yet. Only the latest `main` is worked on.

## Reporting a vulnerability

Please report security issues **privately** — do not open a public issue.

- Use GitHub's **"Report a vulnerability"** (Security tab → Private vulnerability reporting) on this repository.
- Include a description, reproduction steps, affected component, and potential impact.

We aim to acknowledge reports within a few days. Because this is a volunteer, experimental project, fix timelines are best-effort.

## Scope of particular concern

Given the project's purpose, we especially care about:

- Leakage of confidential data across the local/cloud boundary (the redaction gateway).
- Exposure of the reversible-token vault or encryption keys.
- Weaknesses in the P2P end-to-end encryption or member key revocation.
