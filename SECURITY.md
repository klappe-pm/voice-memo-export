# Security Policy

## Reporting a Vulnerability

Report vulnerabilities privately through GitHub security advisories: open the repository's Security tab and choose "Report a vulnerability", or go to <https://github.com/klappe-pm/voice-memo-export/security/advisories/new>. Do not open a public issue, pull request or discussion for a suspected vulnerability.

Include the affected version or commit, the steps to reproduce, and the impact you observed. You will receive an acknowledgement, and the fix and disclosure are coordinated with you through the advisory.

## Scope

- The `vmea` command and the Python package in `src/vmea`.
- Any way the export writes files outside the configured output folder, or overwrites files it did not create.
- Any way the tool sends a recording or transcript to a host other than the configured Ollama server.
- Any way a configuration file or instruction file can run code.

Vulnerabilities in Apple's Voice Memos app, macOS, Ollama or Whisper are out of scope. Report those to their maintainers.

## Supported Versions

Only the latest release and the `main` branch receive security fixes.
