A scalar.function that evaluates supply chain security of a software library. Returns a score from 0-1 where 0 indicates inadequate/risky supply chain practices for the project context, and 1 indicates robust supply chain practices. Evaluates cryptographic release signing, maintainer identity verification and multi-maintainer governance, published security policies and vulnerability handling, dependency hygiene, reproducible builds, organizational backing, and historical security track record. The evaluation is context-sensitive: hobby projects can tolerate some gaps; regulated industries cannot tolerate unsigned releases or single maintainers without succession plans.

Input schema:
- library_description: Text description of the library including its name, version, release practices, maintainer info, security policy
- project_security_level: One of 'hobby', 'commercial', 'regulated'
- project_lifetime: One of 'short_term', 'medium_term', 'long_term'
- deployment_environment: Where the project runs

Output: Single float from 0-1 representing supply chain security appropriateness for the context.