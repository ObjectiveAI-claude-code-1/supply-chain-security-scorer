# Supply Chain Security Scorer: Task Descriptions

## Task 1: Release Integrity and Governance Assessment

**Purpose:** Evaluate the foundational trustworthiness of the library by assessing cryptographic release integrity combined with maintainer identity and governance structures.

**What this task evaluates:**

This task addresses the core question: "Can we trust that the published artifacts come from who we think they come from, and are there meaningful checks on malicious or compromised actors?"

The task must evaluate:

- **Cryptographic signing practices**: Whether releases are signed with GPG/PGP keys, use Sigstore or similar infrastructure, publish checksums through secure channels, or include provenance attestations (SLSA). The task should recognize that unsigned releases represent different risk levels depending on context — tolerable for hobby projects, concerning for commercial ones, potentially disqualifying for regulated environments.

- **Maintainer identity verification**: Whether maintainers are identifiable real people with verifiable track records or pseudonymous individuals with established reputations. The task should assess the degree to which maintainer identities can be trusted and verified.

- **Governance structure and bus factor**: How many active maintainers exist, whether there are meaningful code review requirements, whether any single individual can unilaterally publish releases, and whether succession plans exist. The task must understand that multiple maintainers without review processes create multiple points of vulnerability rather than resilience.

- **Account security practices**: Whether maintainers use 2FA, whether commit signing is required, whether there's evidence of repository hardening (branch protection, required reviews), and whether there's any history of account compromise.

- **Organizational backing**: Whether the project is backed by a foundation (Apache, Linux Foundation, OpenJS), a company, or maintained by individuals. Foundation backing provides governance infrastructure; company backing provides economic incentive but introduces different risks.

**Context sensitivity:**

The task must adjust expectations based on `project_security_level` and `project_lifetime`:

- For **hobby/short-term** contexts: Focus primarily on current release integrity. Single maintainers and unsigned releases are acceptable if there's no evidence of compromise. Governance structures are less critical.

- For **commercial/medium-term** contexts: Unsigned releases should significantly reduce the score. Single-maintainer projects should be flagged for bus-factor risk. Evidence of code review processes and maintainer continuity becomes important.

- For **regulated/long-term** contexts: Unsigned releases should be nearly disqualifying. Single maintainers without documented succession plans represent severe risk. Comprehensive governance, organizational backing, and demonstrated account security practices are expected.

**Critical interaction to capture:**

Signing without governance is security theater. If a single compromised maintainer can sign a malicious release, the cryptographic signature provides false assurance. The task must recognize that strong release integrity requires both cryptographic verification AND governance controls that limit any individual's unilateral power.

**Output contribution:**

This task should produce a score component that heavily weights the interaction between signing and governance. A library with both strong signing and strong governance should score very highly. A library with neither should score very poorly in commercial/regulated contexts but may be acceptable in hobby contexts. A library with only one (signing without governance, or governance without signing) should score moderately — better than nothing, but incomplete.

---

## Task 2: Vulnerability Response and Dependency Security

**Purpose:** Evaluate the library's ability to respond to security issues when they arise, and assess the security posture of its own dependency chain.

**What this task evaluates:**

This task addresses: "If something goes wrong, will this library handle it appropriately? And are we inheriting hidden risks through its dependencies?"

The task must evaluate:

- **Security policy existence and quality**: Whether a SECURITY.md or equivalent exists, whether it defines a private vulnerability reporting channel, whether it describes a coordinated disclosure process, and whether the policy appears well-thought-out versus perfunctory.

- **Historical vulnerability handling**: If the library has had security incidents, how were they handled? Were patches timely? Were advisories published through official channels (GitHub Security Advisories, CVE)? Were post-incident improvements made? Was there transparency or defensiveness?

- **Security advisory infrastructure**: Whether the project publishes security advisories, participates in CVE processes, has security-focused release branches, and demonstrates that vulnerability handling is a practiced process rather than an untested promise.

- **Dependency count and complexity**: How many direct and transitive dependencies exist. Libraries with hundreds of transitive dependencies create supply chain graphs that are practically unauditable. The task should recognize the philosophical tension between dependency minimalism and reuse, not blindly penalizing dependencies but evaluating whether dependency choices reflect thoughtful risk management.

- **Dependency maintenance practices**: Whether dependencies are pinned to specific versions or use wide ranges, whether dependencies are regularly updated, whether dependency updates are automated (Dependabot, Renovate), and whether there's evidence of proactive dependency management.

- **Dependency vulnerability status**: Whether any direct or transitive dependencies have known vulnerabilities, are deprecated, unmaintained, or abandoned. A well-maintained library that depends on abandoned dependencies inherits that risk.

- **Reproducible build support**: Whether builds are reproducible, whether build instructions are documented and functional, and whether there are independent build verifiers. Reproducible builds are the strongest defense against compromised build infrastructure — they allow verification that published artifacts match source code.

**Context sensitivity:**

- For **hobby/short-term** contexts: Security policies and formal vulnerability processes are not critical. Dependency counts matter less. Focus on whether there are obvious signs of active malicious behavior or gross negligence.

- For **commercial/medium-term** contexts: The existence of a security policy becomes important. Historical vulnerability handling quality matters significantly. Deep dependency trees with unmaintained sub-dependencies should reduce the score. Reproducible builds are valued but not required.

- For **regulated/long-term** contexts: Comprehensive security policies, demonstrated vulnerability handling processes, and audit trails become mandatory. Deep dependency trees should be heavily scrutinized. Reproducible builds transition from valued to expected.

**Critical interaction to capture:**

Dependency hygiene without reproducibility is incomplete. Even if all dependencies are current and well-maintained, without reproducible builds, you cannot verify that installed artifacts match the audited source code. The task should reward libraries that combine both careful dependency management AND reproducible builds.

A security policy without a track record is an untested promise. The task should recognize that a library with well-handled historical incidents demonstrates security maturity, while a library with a pristine record may simply be under-scrutinized.

**Output contribution:**

This task should produce a score component that balances proactive security practices (policies, reproducible builds, dependency hygiene) with demonstrated responsiveness (historical handling quality). Libraries that have never been tested should not score higher than libraries that have been tested and responded well. The transitive nature of supply chain risk should be reflected — even excellent top-level practices cannot fully compensate for risky dependencies.

---

## Task 3: Sustainability and Holistic Risk Integration

**Purpose:** Evaluate the long-term sustainability of the library and integrate all dimensions into a final holistic, context-aware assessment.

**What this task evaluates:**

This task addresses: "Will this library still be here and well-maintained when we need it? And taking everything together, does this library's overall supply chain posture match what our context demands?"

The task must evaluate:

- **Organizational backing and funding**: Whether there's sustainable organizational backing (foundation, company, government), what the funding model looks like, whether the project is part of a larger ecosystem with shared governance, and whether the project shows signs of financial sustainability.

- **Community health and maintainer sustainability**: Whether contributor diversity exists (single company vs. broad community), whether there are signs of maintainer burnout (growing issue backlogs, unanswered PRs, frustrated communication tones), whether the project is in active development or maintenance mode, and what commit frequency and patterns reveal.

- **Project maturity and activity**: Whether the project appears stable and mature, whether it's actively maintained or in decline, and whether the maintenance pattern matches what the `project_lifetime` demands.

- **Deployment environment considerations**: Whether the `deployment_environment` (internet exposure, sensitive data access, ability to receive updates, blast radius of compromise, compensating controls) creates special requirements or mitigations that affect the overall risk assessment.

- **Holistic pattern recognition**: Whether the library's practices form a coherent security posture or a collection of disconnected gestures. Does the library demonstrate thoughtful, comprehensive supply chain security, or does it check boxes without substance?

- **Fatal flaw identification**: Whether any dimension has a critical gap that makes the library inappropriate for the context, regardless of strength in other areas. For example, unsigned releases in a regulated environment, or single maintainer with signs of burnout for a long-term dependency.

- **Interaction synthesis**: How the seven dimensions (release integrity, governance, security policy, vulnerability handling, dependency hygiene, reproducible builds, organizational backing) interact and either amplify or mitigate each other. Strong scores across complementary dimensions should compound; weak scores in critical areas should dominate.

**Context sensitivity:**

This is where the context-sensitivity imperative is fully realized:

- For **hobby/short-term** contexts: Ask "Is this library likely to do what it claims without causing harm right now?" Sustainability matters little. Current integrity matters most. The absence of formal structures should not penalize significantly.

- For **commercial/medium-term** contexts: Ask "Can we depend on this library for the next few years, and will it respond appropriately if something goes wrong?" Maintainer continuity and vulnerability handling become critical. Signs of impending abandonment should significantly reduce the score.

- For **regulated/long-term** contexts: Ask "Can we demonstrate due diligence in selecting this dependency, and can we defend this choice to auditors?" All dimensions matter. The bar is comprehensive, defense-in-depth practices. Any critical gap should severely impact the score.

**Critical synthesis:**

This task must integrate outputs from the previous two tasks along with sustainability factors to produce the final holistic score. It must:

1. **Weight dimensions appropriately for context**: What's disqualifying in one context may be acceptable in another.

2. **Identify fatal flaws**: A single critical gap can make an otherwise strong library inappropriate.

3. **Recognize interaction effects**: Strengths compound when aligned; weaknesses in foundational areas cannot be compensated by strength elsewhere.

4. **Apply graduated expectations**: The same library should receive different scores for different contexts, reflecting that appropriateness is contextual, not absolute.

5. **Distinguish between absence of evidence and evidence of absence**: A library with no security incidents might be secure, under-scrutinized, or simply young. Missing information should be interpreted in context.

**Output contribution:**

This task produces the final 0-1 score that represents supply chain security appropriateness for the given context. The score should be:

- **Calibrated to context**: 0.7 in a hobby context is not equivalent to 0.7 in a regulated context.
- **Defensible**: The score should reflect a systematic evaluation that could be explained to stakeholders or auditors.
- **Actionable**: Scores should meaningfully differentiate between libraries and guide decision-making.
- **Nuanced**: The score should capture the reality that supply chain security is multidimensional, interactive, and contextual rather than a simple checklist.

The final score encapsulates the answer to: "Given what this project needs, how appropriate is this library's supply chain security posture?"
