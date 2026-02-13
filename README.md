# Supply Chain Security Scorer

A context-sensitive ObjectiveAI function that evaluates the supply chain security posture of software libraries and returns a score from 0 to 1 indicating appropriateness for the project context.

## Purpose

The supply chain has become a primary attack vector for software security. Every dependency represents a potential vulnerability — not just in the code itself, but in how that code is released, maintained, and governed. The supply-chain-security-scorer transforms the implicit trust we place in dependencies into an explicit, measurable assessment.

## How It Works

The function evaluates libraries across three interconnected dimensions:

### Task 1: Release Integrity and Governance
Assesses whether published artifacts can be cryptographically verified and whether governance controls prevent malicious actors from publishing compromised releases. Evaluates:
- Cryptographic signing (GPG, Sigstore, checksums)
- Maintainer identity verification and bus factor
- Governance structures and succession planning
- Organizational backing and account security

### Task 2: Vulnerability Response and Dependency Security
Evaluates the library's ability to respond to security issues and the health of its dependency chain. Assesses:
- Security policy existence and clarity
- Historical vulnerability handling quality
- Dependency count, maintenance status, and automation
- Reproducible build support
- Evidence of proactive security practices

### Task 3: Sustainability and Holistic Appropriateness
Synthesizes all dimensions into a context-aware assessment of whether the library is appropriate for the project's needs. Evaluates:
- Organizational backing and long-term sustainability
- Community health and contributor diversity
- Signs of maintainer burnout or abandonment
- Project activity level and maturity
- Interaction effects between dimensions
- Context-specific expectations

## Context-Sensitive Scoring

The same library practices are appropriate for different projects. A single-maintainer library with no formal security policy is perfect for a weekend hobby project but dangerously inadequate for a regulated financial system.

The function adapts expectations based on three context dimensions:

### Project Security Level
- **hobby**: Personal projects, learning exercises, no sensitive data
- **commercial**: Revenue-generating products, customer data
- **regulated**: Healthcare, finance, government, critical infrastructure

### Project Lifetime
- **short_term**: Days to weeks — current integrity is critical
- **medium_term**: Months to years — maintainer continuity matters
- **long_term**: Years to decades — governance and succession planning are essential

### Deployment Environment
Custom context for threat model (e.g., "public-facing web server" vs "air-gapped embedded system")

## Output

A single float from 0 to 1 representing supply chain security appropriateness for the given context.

- **0.0-0.2**: Inappropriate — Fatal flaws for the context
- **0.2-0.4**: Poor — Significant problems requiring compensating controls
- **0.4-0.6**: Acceptable — Adequate with some caveats or gaps
- **0.6-0.8**: Good/Very Good — Solid practices aligned to context
- **0.8-1.0**: Excellent — Defense-in-depth exceeding context requirements

## Example Usage

```json
{
  "library_description": "openssl v3.0.x: Critical cryptographic library. Releases signed with RSA keys. Large team with OpenSSF support. SECURITY.md with coordinated disclosure. Multiple CVEs handled rapidly with public advisories. ~5 dependencies. Reproducible builds supported. Annual security audits.",
  "project_security_level": "regulated",
  "project_lifetime": "long_term",
  "deployment_environment": "financial services infrastructure"
}
```

For a well-maintained library in a regulated context, this would return a score around 0.7-0.8, reflecting strong practices appropriate for the high-stakes environment.

## Key Philosophical Commitments

1. **Context-Sensitivity**: Appropriateness is contextual, not absolute
2. **Interaction Recognition**: Dimensions interact — signing without governance is theater
3. **Maturity Over Perfection**: Good incident response matters more than flawless records
4. **Holistic Assessment**: Fatal flaws in one area outweigh strengths elsewhere
5. **Actionable Scoring**: Scores should inform real decisions, not just assign grades

## Dimensions Evaluated

The function comprehensively evaluates:

1. **Cryptographic Release Integrity** — Artifact verification (GPG, Sigstore, checksums)
2. **Maintainer Identity & Governance** — Bus factor, succession planning, account security
3. **Security Policies & Vulnerability Handling** — Incident response and disclosure processes
4. **Dependency Hygiene** — Count, maintenance status, update practices
5. **Reproducible Builds** — Independent verification of published artifacts
6. **Organizational Backing** — Sustainability and governance infrastructure
7. **Historical Track Record** — Evidence of security maturity through incident handling

## Use Cases

- **Dependency Vetting**: Automated evaluation of new dependencies before adoption
- **Portfolio Risk**: Periodic scoring of existing dependencies to identify weakest links
- **Vendor Assessment**: Due diligence for regulated industries (SOC 2, FedRAMP, ISO 27001)
- **Comparative Selection**: Differentiating between libraries with similar functionality
- **Maintainer Self-Assessment**: Identifying security improvements for your own projects

## Important Notes

- The function does not evaluate code quality, performance, or feature set
- Absence of information is itself a signal (unsigned releases, no security policy, etc.)
- Context matters: a library appropriate for a hobby project may be unsuitable for regulated use
- Supply chain security is not a binary judgment but a multidimensional assessment
