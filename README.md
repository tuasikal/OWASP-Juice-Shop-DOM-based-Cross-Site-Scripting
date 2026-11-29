# OWASP-Juice-Shop-DOM-based-Cross-Site-Scripting

Description: 
DOM-based Cross-Site Scripting (XSS) is a client-side vulnerability that occurs when a web application processes untrusted data within the browser's Document Object Model (DOM) without proper validation or sanitization. Unlike traditional XSS vulnerabilities that execute on the server, DOM-based XSS exploits client-side JavaScript code that dynamically writes user-controllable data to the page. Attackers can inject malicious scripts through URL parameters, hash fragments, or other client-side sources that are processed by vulnerable JavaScript code, causing the browser to execute arbitrary code in the context of the victim's session.



# OWASP-Juice-Shop-XSS

DOM-based Cross-Site Scripting (DOM XSS) vulnerability finding, reconnaissance notes, impact assessment, remediation, and OWASP Top 10 references on OWASP Juice Shop (http://localhost:3000) using Firefox and Burp Suite Professional.

## Finding Summary

- Vulnerability Type: DOM-based Cross-Site Scripting (DOM XSS)
- Target Application: OWASP Juice Shop (http://localhost:3000)
- Affected Route and Parameter: /#/search?q=
- Proof-of-Concept Payload: <img src=x onerror=alert("XSS")>
- Observed Behavior: Submitting the payload through the q parameter on the client-side search route is processed in the browser DOM and triggers JavaScript execution (alert dialog displaying XSS).

## Technical Notes and Reconnaissance

- Client-Side Route Behavior: The hash fragment (#/search?q=...) is handled on the client side in Firefox, executing the injected payload in the DOM, whereas sending a raw HTTP request to / in Repeater returns the base SPA HTML document.
- Burp Suite Pro Observations: Target site map and Logger captured requests to /, /robots.txt, /ftp, /ftp/, and /ftp/quarantine, along with response headers such as Access-Control-Allow-Origin: * and X-Recruiting: /#/jobs.
- Intruder Testing: Prepared a list of XSS payloads in Intruder (Simple list, 9 payloads) to test alternative event handlers and contexts.

## Impact

- Arbitrary JavaScript Execution in Browser Context: An attacker can craft a URL containing a malicious payload in the q parameter under /#/search?q= and trick a victim into visiting it, executing arbitrary JavaScript within the origin context of the application.
- Session and Sensitive Data Exposure Risk: Malicious scripts executed in the victim browser session may attempt to read accessible client-side data (such as tokens or storage items) or perform unauthorized actions on behalf of the user, subject to browser security controls and cookie attributes.
- Phishing and UI Manipulation: Attackers can alter page content dynamically in the DOM or deceive users through forged interface elements and prompts.


## Evidence Log

- Screenshot_2026-11-29_08_29_54.png: Burp Suite Pro Target tab showing http://localhost:3000 endpoints (/robots.txt, /ftp, /ftp/quarantine, JS chunks) and informational CORS findings.
- Screenshot_2026-11-29_08_30_02.png: Burp Suite Pro Logger showing GET requests and HTTP 200 responses with Access-Control-Allow-Origin: * and X-Recruiting headers.
- Screenshot_2026-11-29_08_30_32.png: Burp Suite Pro Repeater testing GET /#/search?q=xss against http://localhost:3000.
- Screenshot_2026-11-29_08_30_58.png: Burp Suite Pro Intruder Payloads tab configured with 9 XSS payloads.
- Screenshot_2026-11-29_08_31_27.png: Firefox rendering the XSS payload on http://localhost:3000/#/search?q= and triggering the XSS alert popup.


## References

- CVE Status: Not Applicable (No CVE ID assigned; OWASP Juice Shop is an intentionally vulnerable training application, so findings map to standard vulnerability classifications rather than specific software CVEs)
- OWASP Top 10:2021 - A03:2021 Injection (https://owasp.org/Top10/A03_2021-Injection/)
- OWASP Top 10:2017 - A7:2017 Cross-Site Scripting (XSS)
- CWE-79: Improper Neutralization of Input During Web Page Generation (Cross-site Scripting)
- OWASP Web Security Testing Guide: Testing for DOM-based Cross Site Scripting
- OWASP Juice Shop Documentation: https://pwning.owasp-juice.shop/
