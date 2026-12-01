# Xiongmai uc-httpd — Unauthenticated CGI Stack-Based Buffer Overflow (only on new firmware on Xiongmai firmware)

## Vulnerability Overview

| Attribute | Details |
|---|---|
| Severity | **CRITICAL (Provisional)** |
| Vendor | Xiongmai |
| Affected Component | `uc-httpd` CGI Request Handler |
| Affected Firmware | 2026 build — exact versions pending validation |
| Vulnerability Type | Stack-Based Buffer Overflow (Suspected) |
| Attack Vector | Network |
| Authentication Required | None (Suspected) |
| User Interaction | None |
| Primary Impact | Memory Corruption / Remote Denial of Service |
| CWE-121 | Stack-Based Buffer Overflow |
| CWE-787 | Out-of-bounds Write |

## Description

A suspected stack-based buffer overflow vulnerability exists within the CGI request-handling implementation of the Xiongmai `uc-httpd` embedded HTTP daemon.

The vulnerability appears to originate from insufficient bounds checking when processing user-controlled HTTP query strings within the camera's media-related CGI handlers.

Preliminary reverse engineering indicates that an unsafe `memcpy()` operation may permit attacker-controlled data to exceed the boundaries of stack-allocated buffers, resulting in stack corruption and potentially causing the HTTP daemon to terminate unexpectedly.

The affected request-processing functionality is suspected to be accessible without authentication.

## Affected Components

The vulnerability investigation concerns the following CGI handlers:

- `getPicture.cgi`
- `getVideo.cgi`

Both handlers are suspected of exposing unsafe request-processing functionality. Actual exposure may vary depending on firmware configuration, CGI route registration, and runtime initialization.

## Root Cause

Preliminary firmware analysis suggests that the CGI request handler performs a memory-copy operation using a length influenced by incoming HTTP request data without sufficiently validating the capacity of the destination buffer.

This creates a potential stack-based buffer overflow condition, allowing memory outside the intended destination to be overwritten.

The resulting corruption may affect adjacent stack variables, saved execution state, or other process-critical data.

## Proof of Concept

The Python proof of concept evaluates the suspected memory-safety vulnerability and its impact on HTTP service availability.

The script performs the following operations:

1. Establishes baseline HTTP service availability.
2. Submits a malformed HTTP request to the CGI handler.
3. Captures the HTTP response status and response body size.
4. Monitors the HTTP daemon for abnormal behavior.
5. Reports whether the service remains responsive or becomes unavailable.

The PoC uses raw TCP sockets and requires no external Python dependencies.

## Result Classification

| Result | Interpretation |
|---|---|
| `ALIVE` | HTTP service remains responsive. |
| `DEAD` | HTTP communication failed without a response. |
| `EMPTY` | No HTTP response body was received. |
| `400 Bad Request` | The server reported a malformed or rejected request. |
| `daemon stopped answering` | Behavior consistent with a potential daemon failure. |
| `survived` | No service interruption was detected during the observation period. |

## Security Impact

Successful exploitation could potentially result in:

- Unauthenticated remote denial of service.
- Stack-based memory corruption.
- HTTP daemon termination.
- Loss of remote device administration.
- Disruption of security-sensitive surveillance infrastructure.
- Potential corruption of execution-control data.

Remote code execution has not been demonstrated and remains an unconfirmed potential consequence of the suspected memory corruption.

## Severity Assessment

**CRITICAL — Provisional**

The proposed severity reflects the potentially unauthenticated exposure of a stack-based memory-corruption vulnerability within a network-accessible embedded HTTP service.

The final severity assessment depends on confirmation of the overflow, authentication requirements, exploitability, affected firmware versions, and demonstrated confidentiality, integrity, and availability impacts.

## Recommended Remediation

- Implement strict bounds checking before memory-copy operations.
- Validate HTTP query-string lengths against destination buffer capacities.
- Reject malformed or oversized requests.
- Enforce authentication before accessing sensitive CGI functionality.
- Enable stack protection and other compiler-supported exploit mitigations.
- Introduce regression testing and fuzz testing for HTTP request handlers.
- Restrict network access to device management interfaces.
- Apply vendor-provided firmware security updates when available.

## Requirements

- Python 3
- Network connectivity to an authorized test device
- A potentially affected Xiongmai firmware build

## Disclaimer

This proof of concept is provided exclusively for legitimate security research, vulnerability validation, and responsible disclosure.

Testing may cause memory corruption, service interruptions, or unexpected device behavior. Do not execute against systems without explicit authorization.
