# Supply Chain Security Scorer: An Essay

## Purpose and Philosophy

Software does not exist in isolation. Every library, framework, and dependency a project adopts is not merely a bundle of code — it is a relationship of trust. When an engineering team adds a dependency, they implicitly trust that the library's maintainers are who they claim to be, that the published artifacts correspond to the reviewed source code, that vulnerabilities will be handled responsibly, and that the project will not become an orphan at the worst possible moment. The supply-chain-security-scorer exists to make this implicit trust explicit, measurable, and context-sensitive.

The modern software supply chain has become a primary attack vector. The SolarWinds compromise, the event-stream incident, the ua-parser-js hijack, the xz utils backdoor — each of these demonstrated that attackers have shifted from targeting applications directly to poisoning the wells from which applications drink. A single compromised dependency can cascade through thousands of downstream projects. The cost of a supply chain breach is not merely technical; it is reputational, legal, and in regulated industries, existential.

This function evaluates the supply chain security posture of a software library and returns a single scalar score from 0 to 1. A score of 0 indicates that a library's supply chain practices are dangerously inadequate for the given project context. A score of 1 indicates that the library exhibits robust, defense-in-depth practices appropriate to the stakes involved. Crucially, the function does not evaluate the library's code quality, API design, performance, or feature set. It evaluates exclusively the practices, governance, and infrastructure that determine whether the library can be trusted as a link in the supply chain.

## Inputs

The function accepts four inputs that together define both the subject of evaluation and the context in which the evaluation matters.

### library_description (string)

A text description of the library under evaluation. This is intentionally free-form to accommodate the messy reality of how supply chain information is discovered. A thorough description might include: the library's name and version; its release signing practices (GPG-signed tags, Sigstore, unsigned); the number and identity of maintainers; whether the project has a published SECURITY.md or vulnerability disclosure policy; dependency counts and update practices; whether builds are reproducible; organizational backing (foundation, company, individual); historical security incidents and how they were handled; whether the project uses 2FA enforcement, branch protection, or other repository hardening; and any notable governance documents like succession plans or contributor agreements.

The function must be robust to incomplete descriptions. In practice, the absence of information is itself a signal — a library that publishes no security policy, has no visible release signing, and offers no maintainer identity verification is telling you something important about its supply chain posture.

### project_security_level (enum: 'hobby', 'commercial', 'regulated')

This parameter encodes the stakes. The same library practices that are perfectly acceptable for a weekend project become negligent for a payment processing system and potentially criminal for a medical device. This three-tier classification captures the essential gradations:

- **hobby**: Personal projects, learning exercises, internal tools with no sensitive data. Supply chain compromises here are annoying but not catastrophic. Unsigned releases from a single maintainer are tolerable. The primary concern is that the library does what it claims.
- **commercial**: Revenue-generating products, SaaS platforms, applications handling customer data. Supply chain compromises here have financial and reputational consequences. There is an implicit duty of care. Unsigned releases should raise concern. Single-maintainer projects should be evaluated for bus-factor risk. Security policies should exist.
- **regulated**: Healthcare, finance, government, critical infrastructure. Supply chain compromises here can result in regulatory sanctions, lawsuits, or harm to human safety. Unsigned releases are disqualifying. Single maintainers without succession plans represent unacceptable risk. Comprehensive security policies, audit trails, and reproducible builds shift from nice-to-have to mandatory.

### project_lifetime (enum: 'short_term', 'medium_term', 'long_term')

Time horizon fundamentally changes the risk calculus. A library used for a one-off data migration that runs once and is discarded faces a very different threat surface than a library embedded in a product that will be maintained for a decade.

- **short_term**: Days to weeks. The library's long-term governance barely matters. What matters is current integrity — is the artifact you're downloading right now what the maintainer intended?
- **medium_term**: Months to a few years. Maintainer continuity begins to matter. Will security patches be available when CVEs are discovered? Is the project active enough to respond to issues?
- **long_term**: Many years to decades. Everything matters. Bus-factor risk becomes existential. Governance structure, organizational backing, succession planning, and community health all become critical evaluation criteria. A library backed by a single hobbyist maintainer who might lose interest represents severe long-term risk regardless of current code quality.

### deployment_environment (string)

Where the software runs shapes the threat model. A library running in an air-gapped embedded system faces different supply chain threats than one running in a public-facing web server. A library used in a CI/CD pipeline has different implications than one embedded in a mobile app. This free-form field allows the evaluator to factor in environmental considerations like: internet exposure, access to sensitive data, ability to receive updates, blast radius of compromise, and the presence or absence of compensating controls.

## Output

A single floating-point number from 0 to 1 representing the supply chain security appropriateness of the library for the given context.

This is not an absolute measure. A score of 0.7 for a hobby project context is not equivalent to a score of 0.7 for a regulated context. The score already incorporates the context — it represents how well the library's practices match what the context demands. A single-maintainer library with no release signing might score 0.6 in a hobby context (tolerable, but room for improvement) and 0.1 in a regulated context (dangerously inadequate).

## The Dimensions of Supply Chain Security

Supply chain security is not a single quality. It is a constellation of practices, each addressing different threat vectors and failure modes. The function must evaluate each dimension individually while understanding that they interact and compound.

### 1. Cryptographic Release Integrity

This is the foundation. When a developer installs a library, are they getting what the maintainer intended to publish? Or could an attacker have substituted a malicious artifact?

**What to evaluate:**
- Are releases signed with GPG/PGP keys? Are those keys published and verifiable?
- Does the project use Sigstore or similar keyless signing infrastructure?
- Are checksums published alongside releases? Through what channels?
- Do package registry entries match source repository tags?
- Are there provenance attestations (e.g., SLSA provenance) linking artifacts to builds?

**Why it matters:**
Without cryptographic verification, every dependency installation is an act of blind faith. The developer trusts that the package registry hasn't been compromised, that DNS hasn't been poisoned, that the CDN hasn't been infiltrated. Cryptographic signing collapses this trust chain to a single question: do you trust this key holder?

**Contextual sensitivity:**
For hobby projects, the absence of signing is common and often tolerable — the threat model doesn't justify the overhead. For commercial projects, signed releases should be strongly preferred, and unsigned releases should trigger scrutiny. For regulated projects, unsigned releases should be treated as disqualifying unless compensating controls exist (e.g., vendoring with hash verification).

### 2. Maintainer Identity and Governance

Who stands behind this code? Can you verify they are who they claim to be? What happens if they disappear, are compromised, or turn malicious?

**What to evaluate:**
- Are maintainers identifiable real people or pseudonymous with verifiable track records?
- How many active maintainers exist? (The bus factor)
- Is there a governance structure (BDFL, committee, foundation)?
- Are there documented succession plans?
- Do maintainers use 2FA on their accounts?
- Has maintainer account compromise occurred before?
- Are there commit signing requirements?
- Is there a code review process, or can a single person push directly to the release branch?

**Why it matters:**
The xz utils backdoor was executed through social engineering of a single, overworked maintainer. The event-stream incident occurred when an active maintainer handed the project to a stranger who then injected malicious code. Single-maintainer projects are not inherently insecure, but they represent a single point of failure for trust.

**The nuances of governance evaluation:**
Multi-maintainer projects are not automatically more secure — they are more resilient. The critical question is whether there are meaningful checks on any single individual's ability to publish a release. A project with five maintainers but no code review requirements has five potential points of compromise rather than one.

Foundation backing (Apache, Linux Foundation, OpenJS) provides governance infrastructure — contributor agreements, trademark protection, succession planning — that individual projects rarely establish on their own. Company backing provides economic incentive for maintenance but introduces different risks: acqui-hire, strategic pivots, or discontinuation.

**Contextual sensitivity:**
Hobby projects can reasonably depend on single-maintainer libraries. Commercial projects should prefer multi-maintainer projects or at minimum evaluate the maintainer's track record and responsiveness. Regulated projects should treat single-maintainer dependencies without succession plans as high-risk items requiring explicit acceptance and compensating controls.

### 3. Security Policy and Vulnerability Handling

When (not if) a vulnerability is discovered, what happens? Is there a defined process? Can researchers report issues safely? Will patches be timely?

**What to evaluate:**
- Does a SECURITY.md or equivalent policy exist?
- Is there a private vulnerability reporting channel?
- Does the project participate in coordinated disclosure?
- What is the historical response time to reported vulnerabilities?
- Are security advisories published through official channels (GitHub Security Advisories, CVE)?
- Is there a history of proactive security auditing?
- Does the project have a security-focused release process (e.g., separate security branches, backporting)?

**Why it matters:**
A project's vulnerability handling process is tested only when it matters most. Projects without defined security policies often respond to vulnerability reports with public issue threads (leaking zero-day information), delayed patches (extending the exposure window), or denial (leaving users to fend for themselves). The existence of a security policy signals that the maintainers have thought about this failure mode before it occurs.

**Contextual sensitivity:**
Hobby projects rarely need formal security policies for their dependencies. Commercial projects benefit significantly from well-defined vulnerability handling — the ability to get a CVE number, receive an advisory, and deploy a patch through normal channels rather than scrambling through GitHub issues. Regulated projects may be legally required to demonstrate that their dependencies have vulnerability handling processes.

### 4. Dependency Hygiene

A library's supply chain security is only as strong as its own dependencies. A meticulously maintained library that depends on an abandoned, unsigned library inherits that risk.

**What to evaluate:**
- How many direct and transitive dependencies does the library have?
- Are dependencies pinned to specific versions or using wide ranges?
- Are dependencies regularly updated?
- Do any dependencies have known vulnerabilities?
- Are dependency updates automated (Dependabot, Renovate)?
- Does the library practice minimal dependency philosophy?
- Are any dependencies deprecated, unmaintained, or abandoned?

**Why it matters:**
The attack surface of a library is the union of its own attack surface and that of all its dependencies. Each additional dependency is another project that could be compromised, abandoned, or found to contain vulnerabilities. Libraries with hundreds of transitive dependencies create supply chain graphs so complex that meaningful auditing becomes impractical.

**The philosophical tension:**
There is a genuine tension between dependency minimalism (reimplementing functionality, introducing bugs through NIH syndrome) and dependency liberalism (reusing well-tested code at the cost of supply chain complexity). The function should not blindly penalize dependencies — it should evaluate whether the dependency practices reflect thoughtful risk management.

**Contextual sensitivity:**
For hobby projects, dependency counts are less concerning. For commercial and regulated projects, deep dependency trees should be scrutinized, particularly when they include unmaintained or single-maintainer sub-dependencies. The transitive nature of supply chain risk means that even a well-governed library is only as strong as its weakest dependency.

### 5. Reproducible Builds

Can you independently verify that the published binary/package was produced from the published source code?

**What to evaluate:**
- Does the project support reproducible builds?
- Are build instructions documented and functional?
- Do published artifacts match what independent builds produce?
- Is there a documented build environment?
- Are there multiple independent build verifiers?

**Why it matters:**
Reproducible builds are the strongest defense against compromised build infrastructure. If any developer can rebuild the published artifact from source and get an identical result, then the artifact's integrity is verified by the source code audit rather than trust in the build environment. Without reproducible builds, even complete source code review is insufficient — the published package could contain code not present in the repository.

**Contextual sensitivity:**
Reproducible builds are aspirational for most hobby projects and many commercial ones. They become important for high-assurance commercial contexts and essential for regulated environments, particularly those following frameworks like SLSA (Supply-chain Levels for Software Artifacts). The function should reward their presence but not harshly penalize their absence in lower-stakes contexts.

### 6. Organizational Backing and Community Health

Is this library a sustainable going concern, or a ticking time bomb of maintainer burnout?

**What to evaluate:**
- Is there organizational backing (company, foundation, government)?
- What does the funding model look like?
- Is the project part of a larger ecosystem with shared governance?
- What does contributor diversity look like? Single company or broad community?
- Are there signs of maintainer burnout (issue backlog, unanswered PRs, frustrated tones)?
- Is the project in active development or maintenance mode?
- What does the commit frequency and pattern look like?

**Why it matters:**
Software supply chain security is not just about preventing malicious actors — it is equally about ensuring continued maintenance. An abandoned library cannot receive security patches. A burned-out maintainer is more susceptible to social engineering. A library funded entirely by one company is one strategic pivot away from abandonment.

**Contextual sensitivity:**
Short-term projects can tolerate libraries in maintenance mode. Long-term projects need to evaluate whether their dependencies will outlast the project's lifetime. Regulated industries may need to demonstrate ongoing vendor viability for audit purposes.

### 7. Historical Security Track Record

Past behavior is the best predictor of future behavior — both for vulnerabilities and for the response to them.

**What to evaluate:**
- Has the library had previous security incidents?
- How were they handled? Quickly and transparently, or slowly and defensively?
- Were post-incident improvements made?
- Is there a pattern of similar vulnerabilities recurring?
- Have there been supply chain-specific incidents (compromised releases, maintainer account takeover)?

**Why it matters:**
A library with a history of security incidents that were handled well — quickly patched, clearly communicated, with root cause analysis and process improvements — demonstrates security maturity. A library with no security history at all may simply be under-scrutinized. A library with incidents that were handled poorly — denied, delayed, or repeated — reveals a cultural disposition toward security that is unlikely to change.

**The paradox of clean records:**
A library with zero historical security issues is not necessarily more secure than one with well-handled incidents. It may be less scrutinized, less tested, or less popular (and therefore a less attractive target). The function should interpret clean records with nuance — not as proof of security but as absence of evidence.

**Contextual sensitivity:**
For hobby projects, historical incidents matter mainly as evidence of current reliability. For commercial and regulated projects, the incident response quality is often more important than the incident count. A library that has been through the fire and emerged with better practices is often a safer choice than an untested library.

## Interaction Effects and Holistic Assessment

The seven dimensions above are not independent. They interact in ways that can amplify or mitigate risk:

- **Signing without governance is theater.** If a single compromised maintainer can sign a malicious release, signing provides false assurance rather than real security.
- **Governance without signing is aspirational.** Multiple maintainers reviewing code is excellent, but without signed releases, a compromise of the build or publishing infrastructure bypasses all review.
- **Dependency hygiene without reproducibility is incomplete.** You can audit your dependency tree, but without reproducible builds, you can't verify that the installed artifacts match the audited source.
- **Security policy without track record is untested.** A SECURITY.md that has never been exercised is a promise, not a demonstration.

The function must capture these interactions. A library that excels in one dimension but has a critical gap in another may be less secure than a library with moderate scores across the board. The holistic assessment must identify whether the library's practices form a coherent security posture or a collection of disconnected gestures.

## The Context-Sensitivity Imperative

The most distinctive philosophical commitment of this function is its insistence on context-sensitivity. There is no absolute standard for supply chain security. A library that is perfectly appropriate for a weekend hackathon may be dangerously inappropriate for a banking application. The function must not simply measure practices against an ideal — it must measure practices against what the context demands.

This creates a graduated scale of expectations:

**For hobby/short-term contexts:** The function should ask, "Is this library likely to do what it claims without causing harm right now?" The bar is functionality and current integrity. The absence of formal governance, security policies, or reproducible builds should not significantly penalize the score.

**For commercial/medium-term contexts:** The function should ask, "Can we depend on this library for the next few years, and will it respond appropriately if something goes wrong?" The bar rises to include maintainer continuity, vulnerability handling, and basic release integrity. Gaps in these areas should meaningfully reduce the score.

**For regulated/long-term contexts:** The function should ask, "Can we demonstrate due diligence in selecting this dependency, and can we defend this choice to auditors?" The bar encompasses all dimensions. Unsigned releases, single maintainers without succession plans, absent security policies, and unreproducible builds should each significantly reduce the score.

## Use Cases

### Dependency Vetting in CI/CD Pipelines

The most direct use case: automated evaluation of new dependencies before they enter a codebase. A development team adds a new library; the supply chain security scorer evaluates it against the project's security level and lifetime. Scores below a configurable threshold trigger warnings or blocks.

### Dependency Portfolio Assessment

Periodically scoring all existing dependencies to identify the weakest links. As libraries change ownership, lose maintainers, or fail to adopt modern security practices, their scores will drift. This enables proactive risk management rather than reactive scrambling.

### Vendor and Open-Source Risk Assessment

For organizations that must demonstrate due diligence in their software supply chain (SOC 2, FedRAMP, ISO 27001), this function provides a systematic, repeatable assessment methodology.

### Comparative Library Selection

When choosing between two libraries that provide similar functionality, supply chain security becomes a differentiating factor. The function enables apples-to-apples comparison by controlling for project context.

### Maintainer Self-Assessment

Library maintainers can use the function to evaluate their own project's supply chain posture and identify improvement areas. "What would my library score for a regulated customer?" is a powerful question for driving security improvements.

## Conclusion

The supply-chain-security-scorer encodes a simple but powerful idea: the trustworthiness of a software dependency is not a binary judgment but a contextual assessment across multiple interacting dimensions. By making this assessment systematic and repeatable, the function transforms supply chain security from a gut feeling into a measurable signal — one that can inform decisions, drive improvements, and ultimately reduce the risk that the next supply chain attack propagates through the links we failed to inspect.
