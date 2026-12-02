# Engineering topic routing

All document links below are relative to this reference file. At lookup time,
discover and read the actual files; these routes are shortcuts, not a complete
catalog. Search other Markdown files in `docs` whenever a route is insufficient.

## Topic entry points

| User intent and synonyms | Start here | Narrow the search |
| --- | --- | --- |
| Engineering baseline, project standards, fundamentals | [Engineering checklist](../../../../docs/engineering-fundamentals-checklist.md) | [First week of a project](../../../../docs/the-first-week-of-an-ise-project.md) for engagement setup |
| Agile, scrum, sprint, backlog, delivery, team agreement | [Agile development](../../../../docs/agile-development/README.md) | `agile-development`: ceremonies, backlog management, definition of done/ready, working agreements |
| Testing, quality, unit, integration, e2e, CDC, contract tests | [Automated testing](../../../../docs/automated-testing/README.md) | `automated-testing`: choose the test type, test plan, or technology-specific recipe |
| Code review, PR, pull request, coding style, linting | [Code reviews](../../../../docs/code-reviews/README.md) | `code-reviews`: process guidance, author/reviewer guidance, language recipes |
| CI/CD, pipeline, build validation, deployment, DevSecOps, GitOps | [CI/CD](../../../../docs/CI-CD/README.md) | `CI-CD`: integration vs delivery, security practices, GitOps, platform recipes |
| Architecture, system design, ADR, design review, spike, sustainability | [Design](../../../../docs/design/readme.md) | `design`: design patterns, review recipes, decision log, diagrams, sustainable engineering |
| DevEx, inner loop, F5, onboarding, devcontainer, local development | [Developer experience](../../../../docs/developer-experience/README.md) | `developer-experience`: containers, local pipelines, fake services, onboarding template |
| Documentation, docs quality, README, wiki, API documentation | [Documentation](../../../../docs/documentation/README.md) | `documentation`: best practices, artifact-specific guidance, automation recipes |
| Engineering feedback, product blocker, reproducible feedback | [Engineering feedback](../../../../docs/engineering-feedback/README.md) | `engineering-feedback`: feedback guidance, examples, FAQ |
| ML, AI, machine learning, responsible AI, MLOps, model quality | [ML/AI fundamentals](../../../../docs/ml-and-ai-projects/README.md) | `ml-and-ai-projects`: model checklists, experimentation, data exploration, testing, responsible AI |
| NFR, quality attributes, availability, reliability, accessibility, privacy | [NFR capture guide](../../../../docs/design/design-patterns/non-functional-requirements-capture-guide.md) | `non-functional-requirements`: select the named attribute; this folder has no root README |
| Observability, telemetry, logs, metrics, tracing, monitoring, alerts | [Observability](../../../../docs/observability/README.md) | `observability`: pillars, correlation IDs, privacy, diagnostic tools, platform-specific guidance |
| Security, threat modeling/modelling, security review process | [Security](../../../../docs/security/README.md) | `security`: threat modelling, examples, rules of engagement; also search CI/CD DevSecOps |
| Git, source control, branching, merge, versioning, repository setup | [Source control](../../../../docs/source-control/README.md) | `source-control`: branch naming, merge strategies, Git guidance, component versioning |
| UI/UX, user interface, user experience, frontend design | [UI/UX engineering](../../../../docs/UI-UX/README.md) | `UI-UX`: recommended technologies; use NFR accessibility and usability for those attributes |

Folder names in the final column are relative to `docs`. For broad requests use
the entry point; for a specific request, prefer the matching specialist page.

## Specialist routes and overlaps

- **Language-specific coding standards:** search `code-reviews\recipes` for the
  requested language or technology, such as
  [Python](../../../../docs/code-reviews/recipes/python.md),
  [JavaScript and TypeScript](../../../../docs/code-reviews/recipes/javascript-and-typescript.md),
  [C#](../../../../docs/code-reviews/recipes/csharp.md),
  [Java](../../../../docs/code-reviews/recipes/java.md),
  [Go](../../../../docs/code-reviews/recipes/go.md), or
  [Terraform](../../../../docs/code-reviews/recipes/terraform.md).
  Add [reviewer guidance](../../../../docs/code-reviews/process-guidance/reviewer-guidance.md)
  only when it contributes relevant general review expectations. Finding a
  review checklist does not authorize reviewing or changing the user's code.
- **API design vs documentation:** use
  [REST API design](../../../../docs/design/design-patterns/rest-api-design-guidance.md)
  for contracts and design choices; use
  [REST API documentation](../../../../docs/documentation/guidance/rest-apis.md)
  for documenting APIs. Use both if the request explicitly covers both.
- **Credentials and secrets:** use
  [secrets in source control](../../../../docs/source-control/secrets-management.md)
  for keeping credentials out of Git,
  [secrets management](../../../../docs/CI-CD/dev-sec-ops/secrets-management/README.md)
  for broader and language-specific guidance,
  [credential scanning](../../../../docs/CI-CD/dev-sec-ops/secrets-management/credential_scanning.md)
  for detection, and
  [secrets rotation](../../../../docs/CI-CD/dev-sec-ops/secrets-management/secrets_rotation.md)
  for rotation. For deployment-specific questions, use
  [GitOps secrets management](../../../../docs/CI-CD/gitops/secret-management/README.md)
  or [secret rotation in pods](../../../../docs/CI-CD/gitops/secret-management/secret-rotation-in-pods.md).
- **Performance requirements vs tests:** use
  [performance](../../../../docs/non-functional-requirements/performance.md)
  for the quality attribute and the NFR capture guide for capturing requirements;
  use [performance testing](../../../../docs/automated-testing/performance-testing/README.md)
  for test strategy or
  [load testing](../../../../docs/automated-testing/performance-testing/load-testing.md)
  for that specific test type. Do not conflate requirements with test execution.
- **Architecture decisions, reviews, and templates:** use the
  [decision log and ADR guidance](../../../../docs/design/design-reviews/decision-log/README.md)
  for recording decisions,
  [design reviews](../../../../docs/design/design-reviews/README.md)
  for review practice, and
  [trade studies](../../../../docs/design/design-reviews/trade-studies/README.md)
  for evaluating alternatives. Search `design\design-reviews\recipes\templates`
  when a template is requested, for example the
  [technical spike template](../../../../docs/design/design-reviews/recipes/templates/template-technical-spike.md).
  Example ADRs under `decision-log\doc\adr` and example project files under
  `decision-log\examples\memory` are illustrations, not universal standards.
- **Privacy vs logging:** use
  [privacy fundamentals](../../../../docs/non-functional-requirements/privacy/README.md)
  for privacy principles and
  [logs and privacy](../../../../docs/observability/logs-privacy.md)
  for logging-specific concerns.
- **ML testing vs ML telemetry:** use
  [testing data science and MLOps code](../../../../docs/ml-and-ai-projects/testing-data-science-and-mlops-code.md)
  for test guidance and
  [ML observability](../../../../docs/observability/ml-observability.md)
  for monitoring guidance.

## Missing or ambiguous topics

Expand synonyms and search filenames, headings, and content across all local
`docs` Markdown files before concluding a topic is missing. For example, an
unlisted request about exception handling can still resolve through discovery.
If the source mainly points to an external standard, cite the local page and
explain that its detailed guidance is external; do not fetch it automatically.

For a genuinely ambiguous request such as "naming standards" without context,
clarify whether the user means branches, API names, or a particular language when
that distinction affects the answer. Do not ask for details already provided.
