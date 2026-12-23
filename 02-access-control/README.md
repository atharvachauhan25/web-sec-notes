# Access Control

## Core Idea

Access control enforces constraints on who (or what) is authorized to perform actions or access resources. It depends on two upstream layers:

- **Authentication:** Confirms the user is who they claim to be.
- **Session management:** Identifies which subsequent HTTP requests belong to that same authenticated user.
- **Access control:** Determines whether that user is allowed to carry out the requested action.

**Vertical privilege escalation** occurs when a lower-privileged (or unauthenticated) user gains access to functionality restricted to higher-privileged roles (e.g., a regular user accessing an admin panel to delete accounts).

## How to Spot It (Signals)

- **Where to look:**
  - Common admin/staff endpoints (`/admin`, `/administrator-panel`, `/manage`, etc.).
  - `/robots.txt` or `sitemap.xml` (may `Disallow:` sensitive paths, accidentally advertising them).
  - Client-side JavaScript / HTML source (role checks like `if (isAdmin)` that construct or reference hidden admin URLs).
- **Response signs:** Accessing a privileged URL directly without an admin session returns `200 OK` and renders admin actions instead of `401`/`403` or a redirect.

## Methodology / Checklist

1. **Initial probe:** Check common admin paths (`/admin`, `/administrator`, `/administrator-panel`) and `/robots.txt`.
2. **Inspect client-side code:** Search HTML and JS files for keywords like `admin`, `isAdmin`, `role`, `panel`, or `<script>` blocks that conditionally build UI links.
3. **Wordlist brute-forcing:** If URLs aren't disclosed in `robots.txt` or JS, fuzz for hidden endpoints with a wordlist (e.g., Intruder / ffuf / gobuster).
4. *(More techniques to be added as remaining sections are covered.)*

## Working Payloads & Vectors

- `/robots.txt` → `Disallow: /administrator-panel` — Directly browsing to the disallowed path bypasses missing UI links.
- Client-side JS leak (`var isAdmin = false; if (isAdmin) { ... setAttribute('href', '/admin-nt8taj'); }`) — Extracting the obfuscated URL from `<script>` tags grants direct access when server-side authorization is missing.

## Bypasses & Quirks

- **Security by obscurity fails:** Hiding an admin panel at an unpredictable URL (e.g., `/administrator-panel-yb556` or `/admin-nt8taj`) is not access control. If the URL is leaked in client-side JS, logs, or `robots.txt`, any user can browse to it directly.

## Failed Attempts / Lessons Learned

- `/admin` returned `Not Found`, which prompted checking `/robots.txt` and discovering `/administrator-panel`.

## Remediation

- Enforce server-side authorization checks on every sensitive endpoint and action—never rely on hiding UI links or using unpredictable URLs.
- Deny access by default unless the authenticated session explicitly holds the required role/permissions.
- Do not include admin-only URLs or logic in client-side JavaScript served to unprivileged users.
