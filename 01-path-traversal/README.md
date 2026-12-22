# Path Traversal (Directory Traversal)

## Core Idea

Path traversal allows an attacker to read arbitrary files on the server running an application—such as source code, application data, backend credentials, and sensitive OS files (e.g., `/etc/passwd`). It happens when user-supplied input is concatenated directly into a filesystem path without proper validation or sanitization.

In some cases, an attacker can also **write** arbitrary files to the server, enabling modification of application data or behavior and potentially full server takeover.

## How to Spot It (Signals)

- **Where to look:** Parameters that reference filenames, paths, templates, or downloads (e.g., `?filename=218.png`, `?file=`, `?doc=`, `?page=`).
- **Typical pattern:** `<img src="/loadImage?filename=218.png">` where the backend appends the `filename` value to a base directory like `/var/www/images/` and reads it via a filesystem API.
- **Response signs:** Contents of system files returned in the HTTP response, or filesystem/path-related error messages.

## Methodology / Checklist

1. **Initial probe:** Replace the filename/path parameter with a basic traversal sequence targeting a known OS file:
   - Unix/Linux: `../../../etc/passwd`
   - Windows: `../../../windows/win.ini` or `..\..\..\windows\win.ini`
2. **If filtered/blocked:** *(To be expanded as bypasses are covered in upcoming labs.)*
3. **Escalation:** Look for application source code, config files, database/backend credentials, or arbitrary file write primitives.

## Working Payloads

- `../../../etc/passwd` — Basic Unix traversal sequence to climb out of the web/image base directory (e.g., `/var/www/images/`) and read `/etc/passwd`.
- `../` (Unix) and `../` or `..\` (Windows) — Standard parent-directory traversal sequences.

## Bypasses & Quirks

- Unix systems only recognize `/` as a path separator (`../`).
- Windows systems accept both `/` and `\` (`../` and `..\`).

## Failed Attempts / Lessons Learned

- *None logged yet.*

## Remediation

- Avoid passing user-supplied input directly to filesystem APIs.
- If unavoidable, validate input against a strict allowlist of permitted filenames/IDs, or canonicalize the resolved path and verify it starts with the intended base directory before reading.
