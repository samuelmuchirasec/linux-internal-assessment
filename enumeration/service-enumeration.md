
# Safe Service Enumeration

## 1. Target Information

- Target IP: 10.0.2.15
- Port: 8834/tcp
- Protocol: HTTPS
- Identified service: NessusWWW
- Service identification source: HTTP response headers

## 2. Objective

Identify the service running on TCP port 8834,
inspect its HTTP response headers and document
observable security-related configurations.

## 3. Enumeration Command

```bash
curl -k -sS -D - -o /dev/null \
https://10.0.2.15:8834
```

## 4. Observed Results

| Header | Value |
|---|---|
| HTTP Status | 200 OK |
| Server | NessusWWW |
| Content-Type | text/html |
| X-Frame-Options | DENY |
| X-Content-Type-Options | nosniff |
| X-XSS-Protection | 1; mode=block |
| Strict-Transport-Security | max-age=31536000; includeSubDomains |
| Content-Security-Policy | Present |
| Content-Length | 1613 |

## 5. Security Observations

### Positive Controls

- X-Frame-Options restricts framing.
- X-Content-Type-Options prevents MIME sniffing.
- Strict-Transport-Security requests HTTPS enforcement.
- Content-Security-Policy restricts permitted content sources.

### Further Investigation Required

- TLS certificate validity and trust.
- Nessus version and patch status.
- Management interface access restrictions.
- Network exposure of the management service.
- Authentication and session security.

## 6. Assessment Limitations

The HTTP response identifies the server as NessusWWW.
It does not establish the exact installed Nessus version
or prove that the application contains a vulnerability.

The use of curl -k bypasses certificate verification.
Therefore, this command does not establish whether
the TLS certificate is trusted.

## 7. Evidence

- Screenshot: evidence/screenshots/13-service-enumeration.png
- Scan output: scans/service-version-detection.txt
- HTTP enumeration output: enumeration/8834-http-headers.txt

## 8. Conclusion

The target exposes an HTTPS web service on TCP port 8834.
The Server response header identifies the service as NessusWWW.
Several browser security headers are present.

Further investigation is required to establish the installed
version, TLS certificate status and management access controls.
