# Web Security Notes

Personal, lab-driven web security notes and cheatsheets (primarily built around PortSwigger Web Security Academy).

Kept concise, searchable, and focused on **signals, methodology, payloads, and bypasses** rather than copy-pasted theory.

> Individual PortSwigger lab writeups live in [`ctf-writeups/portswigger`](https://github.com/atharvachauhan25/ctf-writeups).

## Structure

```text
web-sec-notes/
├── README.md          # Index & progress tracker
├── _template.md       # Standard template for vulnerability notes
├── burp-tips.md       # Burp Suite shortcuts, workflows & extensions
└── <NN-topic>/        # Added as each topic is studied (e.g., 01-sql-injection/)
    └── README.md
```

## Learning Paths

### 1. Server-Side Vulnerabilities (Apprentice) — *Current*
Path: [Server-side vulnerabilities (Apprentice)](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice)

| # | Topic | Status | Notes |
|---|-------|--------|-------|
| 01 | Path Traversal | Completed | [01-path-traversal](./01-path-traversal/README.md) |
| 02 | Access Control | In Progress | [02-access-control](./02-access-control/README.md) |
| 03 | Authentication | Not Started | — |
| 04 | Server-Side Request Forgery (SSRF) | Not Started | — |
| 05 | File Upload Vulnerabilities | Not Started | — |

*(Additional learning paths and topics will be added here as we progress.)*
