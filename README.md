# HTB Academy — Network Foundations: FTP & HTTP

Hands-on learning notes from an authorized **Hack The Box Academy** environment. This repository records a practical workflow for discovering network services and understanding basic FTP and HTTP behavior.

## Learning Objectives

- Discover open ports and identify running services.
- Understand FTP service enumeration and anonymous authentication.
- Retrieve a file through an FTP client.
- Inspect HTTP requests and response behavior.
- Understand how a server may use the `User-Agent` request header.

## Lab Environment and Tools

| Tool / Platform | Purpose |
|---|---|
| Nmap | Host and service enumeration |
| FTP client | Connect to and inspect the FTP service |
| cURL | Send and inspect HTTP requests |
| Linux / Pwnbox | Lab workstation |
| Hack The Box Academy | Authorized practice environment |

## Methodology

### 1. Service Enumeration

Use Nmap in the assigned lab environment to identify exposed ports and service information. Record the discovered services before choosing the next test.

### 2. FTP Investigation

Inspect the FTP service and determine whether anonymous authentication is permitted in the lab. Review accessible directories and files.

### 3. File Retrieval

Use the FTP client's download functionality to retrieve the permitted lab file. Keep notes on the commands used and the resulting file.

### 4. HTTP Request Inspection

Inspect the HTTP request and response. Pay particular attention to request headers and the role of the `User-Agent` value.

### 5. Response Analysis

Compare the server's behavior when the request contains the expected header value. Record the observation and what it teaches about header-based filtering.

## Evidence

Screenshots from the practical workflow are stored in:

```text
Screenshots/
```

Each screenshot should be accompanied by a short explanation so that the evidence is understandable without needing to guess what happened.

## Key Takeaways

- Port discovery is only the first step; service identification guides further enumeration.
- FTP configuration can expose files if access controls are weak.
- HTTP headers are part of the request and may influence application behavior.
- A client can inspect and deliberately set request headers for authorized testing.
- Findings should be documented with evidence, impact, and remediation where applicable.

## Suggested Report Format

For each future lab, record:

1. **Objective** — What are you trying to verify?
2. **Scope** — Which authorized target is in scope?
3. **Enumeration** — What did you discover?
4. **Validation** — How did you confirm the behavior?
5. **Evidence** — Which screenshot or output supports the finding?
6. **Impact** — Why does the behavior matter?
7. **Remediation** — How could the issue be prevented?

## Disclaimer

All practical testing documented here was performed in the designated Hack The Box Academy lab environment. Do not scan, access, or test systems without explicit authorization.

**Platform:** Hack The Box Academy  
**Focus:** Network Foundations · FTP · HTTP
