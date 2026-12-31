# Web Security Lab

My hands-on lab for learning web application security: finding vulnerabilities, exploiting them in a safe environment, and writing down how to fix them. I keep the failures in the write-ups too, because that's where most of the learning happens.

> **Safety:** Everything here runs on my own machine against intentionally vulnerable apps. Never expose these apps to the internet, and never test against systems I don't own or have permission to test.

## Labs

| Lab | What I practice | Status |
|---|---|---|
| DVWA | SQL injection, XSS, command injection, file upload | Planned |
| OWASP Juice Shop | Broken access control, injection, XSS, session handling | Planned |
| PortSwigger Web Security Academy | Guided labs across the OWASP Top 10 | Planned |
| OverTheWire Natas | Web basics through CTF-style levels | Planned |

## Repository layout

```
web-security-lab/
  dvwa/          setup notes and write-ups
  juice-shop/    setup notes and write-ups
  portswigger/   write-ups
  natas/         notes only, no passwords
  README.md
```

## Running the labs

Each lab folder has its own setup notes. In short:

- **DVWA:** use the official repository's Docker setup, then open the local address it prints. Create the database on first visit and start at the Low security level.
- **Juice Shop:** `docker run -d -p 3000:3000 bkimminich/juice-shop`, then open http://localhost:3000.

## Write-up format

Each finding gets a short write-up:

1. **Goal:** what I was trying to do
2. **What I tried:** commands, payloads, and tools
3. **What broke:** failed attempts and why
4. **What worked:** the working approach
5. **Why it works:** the vulnerability, in my own words
6. **How to fix it:** the defensive side

## Rules for this repo

- No CTF flags, passwords, or full solutions for platforms that ask not to publish them.
- Mask any IPs, MACs, and tokens in screenshots.
- Credit the source of each lab and link to it.

## Skills I'm building

Burp Suite, browser dev tools, reading HTTP requests, SQL injection, XSS, access control, and session handling.
