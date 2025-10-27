# Security Policy

## Supported Versions

We take security seriously and aim to address vulnerabilities promptly. The following versions of the Magento2 Helm Chart are currently supported with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 3.x.x   | :white_check_mark: |
| < 3.0   | :x:                |

## Security Updates

Security updates are provided for:
- The Helm chart templates and configurations
- Custom-built service images maintained by the project
- Dependencies and third-party charts

## Reporting a Vulnerability

We appreciate your efforts to responsibly disclose security vulnerabilities. If you discover a security issue, please follow these guidelines:

### How to Report

**DO NOT** open a public GitHub issue for security vulnerabilities.

Instead, please report security vulnerabilities through one of the following methods:

1. **GitHub Security Advisories** (Preferred):
   - Go to the [Security tab](../../security/advisories) of this repository
   - Click "Report a vulnerability"
   - Fill out the form with details about the vulnerability

2. **Email**:
   - Send an email to the project maintainer
   - Use the subject line: `[SECURITY] Brief description of the issue`
   - Include detailed information about the vulnerability

### What to Include

When reporting a vulnerability, please provide:

- **Description**: A clear description of the vulnerability
- **Impact**: The potential impact and severity of the issue
- **Affected Components**: Which parts of the chart are affected
- **Steps to Reproduce**: Detailed steps to reproduce the vulnerability
- **Proof of Concept**: Code or configuration that demonstrates the issue (if applicable)
- **Suggested Fix**: If you have a solution, please include it
- **Your Contact Information**: How we can reach you for follow-up

### Example Report

```
Subject: [SECURITY] Privilege escalation in Magento deployment

Description:
A vulnerability exists in the Magento deployment configuration that could
allow privilege escalation through improperly configured security contexts.

Impact:
An attacker with access to the Kubernetes cluster could potentially gain
elevated privileges within the Magento container.

Affected Components:
- templates/magento-deployment.yaml
- Chart versions 3.0.0 through 3.0.5

Steps to Reproduce:
1. Deploy the chart with default values
2. Execute into the Magento pod
3. Attempt to escalate privileges using [specific command]

Suggested Fix:
Set allowPrivilegeEscalation: false in the security context for all containers.
```

## Response Timeline

We are committed to addressing security issues promptly:

1. **Acknowledgment**: We will acknowledge receipt of your report within **48 hours**
2. **Initial Assessment**: We will provide an initial assessment within **5 business days**
3. **Status Updates**: We will keep you informed of our progress
4. **Resolution**: We aim to release a fix within **30 days** for critical vulnerabilities

The timeline may vary depending on:
- Severity of the vulnerability
- Complexity of the fix
- Need for coordination with upstream projects

## Disclosure Policy

We follow a coordinated disclosure process:

1. **Private Investigation**: We investigate and develop a fix privately
2. **Security Advisory**: We prepare a security advisory (if needed)
3. **Patch Release**: We release a patched version
4. **Public Disclosure**: We publicly disclose the vulnerability after a fix is available

We request that you:
- Give us reasonable time to address the issue before public disclosure
- Do not exploit the vulnerability beyond what is necessary to demonstrate it
- Keep the vulnerability confidential until we have released a fix

## Security Best Practices

When deploying this Helm chart, we recommend:

### 1. Keep Up to Date

- Regularly update to the latest chart version
- Subscribe to repository notifications for security updates
- Monitor the [releases page](../../releases) for security patches

### 2. Secure Configuration

- **Secrets Management**:
  - Use Kubernetes Secrets or External Secrets Operator (ESO)
  - Never commit secrets to version control
  - Rotate credentials regularly

- **Network Security**:
  - Enable TLS/SSL for all external endpoints
  - Use cert-manager for automatic certificate management
  - Implement network policies to restrict pod communication

- **Access Control**:
  - Use RBAC to limit access to Kubernetes resources
  - Apply the principle of least privilege
  - Regularly audit access permissions

- **Security Contexts**:
  - Run containers as non-root users (already configured)
  - Disable privilege escalation (already configured)
  - Use read-only root filesystems where possible

### 3. Infrastructure Security

- **Kubernetes Cluster**:
  - Keep Kubernetes up to date
  - Enable audit logging
  - Use Pod Security Standards/Admission

- **Container Images**:
  - Use custom-built images from trusted sources
  - Regularly scan images for vulnerabilities
  - Keep base images updated

- **Persistent Storage**:
  - Encrypt data at rest
  - Use secure storage classes
  - Implement proper backup strategies

### 4. Monitoring and Auditing

- Enable logging for all components
- Monitor for suspicious activities
- Set up alerts for security events
- Regularly review access logs

### 5. Magento-Specific Security

- Keep Magento up to date with security patches
- Enable two-factor authentication for admin users
- Use strong passwords and credential policies
- Implement rate limiting and bot protection
- Regular security scans of the Magento application

## Known Security Considerations

### Bitnami Dependencies

As noted in the README, this project has resolved all Bitnami-related issues following the [Bitnami Bombshell](https://medium.com/@talkimhi/bitnamis-august-28th-bombshell-the-end-of-free-container-images-as-we-know-them-74fe5cdfb882). All service images are now custom-built and maintained by the project maintainer, ensuring:

- Full control over security updates
- No dependency on external container registries
- Timely patching of vulnerabilities

### Security Context

The chart is configured with security best practices:
- Non-root user execution
- Privilege escalation disabled
- Security contexts properly configured

## Security Scanning

We recommend running security scans on your deployment:

### Container Scanning

```bash
# Scan images with Trivy
trivy image custom/magento:2.4.7-p6

# Scan Helm chart
trivy config .
```

### Kubernetes Security

```bash
# Use kubesec to scan Kubernetes resources
helm template magento . -f values.yaml | kubesec scan -

# Use kube-bench for CIS Kubernetes Benchmark
kube-bench run
```

## Security Resources

- [Kubernetes Security Best Practices](https://kubernetes.io/docs/concepts/security/)
- [Helm Security Best Practices](https://helm.sh/docs/topics/security/)
- [Magento Security Best Practices](https://experienceleague.adobe.com/docs/commerce-operations/implementation-playbook/best-practices/launch/security-best-practices.html)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

## Vulnerability Disclosure Credits

We believe in recognizing security researchers who help improve our project. With your permission, we will credit you in:
- The security advisory
- The release notes
- The project documentation

If you prefer to remain anonymous, please let us know.

## Questions?

If you have questions about this security policy or general security questions (not vulnerability reports), please:
- Open a discussion in the repository
- Contact the maintainers through the issue tracker

---

Thank you for helping keep the Magento2 Helm Chart and our community safe!
