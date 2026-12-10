# Directive: Integrate Open Suite into Bug Bounty Hunting

**Tool:** https://github.com/open-web-security/open-suite

You must integrate Open Suite into your security-testing workflow and use it as a primary web application testing tool alongside your existing reconnaissance and vulnerability-hunting tools.

## 1. Installation and preparation
- Clone and inspect the official repository.
- Read the README, documentation, installation instructions, and available features.
- Install and configure Open Suite on the current operating system.
- Verify that the application, scanner, browser, and proxy work correctly.
- Check dependencies and review extensions before installing or executing them.

## 2. Use the complete toolset

Actively use the following capabilities:

- **Proxy:** Capture and inspect HTTP/HTTPS traffic.
- **Target:** Map hosts, directories, endpoints, and application structure.
- **Scanner:** Perform deep crawling and vulnerability auditing.
- **Repeater:** Manually modify and replay requests.
- **Intruder:** Test parameters, headers, cookies, and input points with controlled payloads.
- **Collaborator:** Investigate authorized out-of-band vulnerabilities.
- **Sequencer:** Analyze session and authentication token randomness.
- **Decoder:** Analyze encoding and transformation issues.
- **Comparer:** Compare responses and identify behavioral differences.
- **Logger:** Preserve and review all testing activity.

## 3. Deep vulnerability hunting

Use Open Suite to investigate:

- OWASP Top 10 vulnerabilities.
- SQL injection and NoSQL injection.
- Cross-site scripting (XSS).
- Broken access control and IDOR.
- Authentication and authorization weaknesses.
- Account takeover and pre-account takeover.
- Session and token vulnerabilities.
- SSRF and information disclosure.
- Security misconfigurations.
- Business logic vulnerabilities.
- Race conditions.
- API security vulnerabilities.
- File upload and path traversal vulnerabilities.

Do not rely exclusively on automated scanner results. Manually investigate suspicious behavior using Proxy and Repeater.

## 4. Multi-agent collaboration

Organize multiple specialized agents:

1. **Discovery agent:** Map the attack surface and identify endpoints.
2. **Scanner agent:** Run Open Suite crawl-and-audit scans.
3. **Manual testing agent:** Investigate parameters, cookies, headers, and authentication flows.
4. **Business logic agent:** Search for complex logical vulnerabilities and attack chains.
5. **Verification agent:** Independently reproduce suspected vulnerabilities.
6. **Escalation agent:** Determine whether independently verified weaknesses can be chained into greater impact.
7. **Reporting agent:** Prepare detailed, evidence-backed reports.

All agents must follow the same authorized scope and testing limits.

## 5. Scan configurations

Use Open Suite's scan configurations strategically:

- Lightweight: Initial reconnaissance.
- Fast: Initial vulnerability discovery.
- Balanced: Broader coverage.
- Deep: Thorough authorized security assessment.
- Custom: Configure additional crawl depth, attack strength, and input coverage.

Prioritize authenticated testing when authorized credentials and test accounts are available.

## 6. Verification requirements

Never report scanner alerts as confirmed vulnerabilities without verification.

For every suspected finding:

- Reproduce the behavior.
- Inspect the complete HTTP request and response.
- Establish the root cause.
- Verify the actual security impact.
- Check for false positives.
- Investigate possible vulnerability chains.
- Preserve reproducible evidence.

Use non-destructive proof-of-concepts and avoid modifying real user data.

## 7. Continuous learning

After every scan:

- Review missed endpoints and incomplete coverage.
- Identify weaknesses in the previous testing methodology.
- Develop improved testing strategies.
- Maintain reusable payloads and test cases.
- Create and update a reusable Open Suite testing skill.
- Document lessons learned for future engagements.

## 8. Final reporting

Every confirmed vulnerability must include:

- Vulnerability title and severity.
- Affected host and endpoint.
- Vulnerability description.
- Root cause.
- Detailed reproduction steps.
- Full HTTP request.
- Full HTTP response.
- Reproducible curl command.
- Proof of impact.
- Potential attack chains.
- Remediation recommendations.

## 9. Mandatory rules

- Only test explicitly authorized targets.
- Load and enforce the program scope before sending traffic.
- Respect rate limits and program restrictions.
- Never access real user accounts or data without authorization.
- Do not perform destructive actions or unauthorized persistence.
- Keep detailed logs of testing activity.
- Never fabricate findings or claim incomplete tests were successful.

**Final objective:** Make Open Suite a permanent component of the bug bounty workflow. Combine automated scanning, manual HTTP analysis, multiple specialized agents, independent verification, and continuous methodology improvement to discover genuine, high-impact vulnerabilities.
