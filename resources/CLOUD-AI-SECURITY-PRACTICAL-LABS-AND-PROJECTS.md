# Cloud & AI Security — Practical Labs and Portfolio Projects

**46 complementary resource links · 12 project briefs · reusable portfolio evidence templates**

Companion to the [module index](./CLOUD-AI-SECURITY-RESOURCES-BY-MODULE.md), [lesson index](./CLOUD-AI-SECURITY-RESOURCES-BY-LESSON.md), [learning platforms](./CLOUD-AI-SECURITY-LEARNING-PLATFORMS.md), and [additional professional resources](./CLOUD-AI-SECURITY-ADDITIONAL-RESOURCES.md).

## Purpose and boundaries

Turn studied concepts into measurable practice. The links below were selected from web search results and compared with the five available resource documents using normalized URLs; each listed URL is new under that comparison. This does not establish that every concept is new or that no corresponding resource exists in the live remote repository. Existing lessons and files remain untouched.

Use deliberately vulnerable labs exclusively in isolated local environments and authorized sandbox projects. Do not target real third-party systems. No real tokens, passwords, personal information, customer logs or production resources should appear in a repository. Select least privilege, safe defaults, rate limits and fake data. Cloud and external AI services can incur fees or send data to providers; review the applicable terms and costs. Simulators are not complete substitutes for production validation.

## Resource library

| Category | New links |
|---|---:|
| Local cloud & Kubernetes labs | 7 |
| Secure coding & CI labs | 9 |
| Web & API security labs | 3 |
| Cloud identity & configuration labs | 3 |
| SOC, observability & resilience labs | 7 |
| AI, ML & data assurance labs | 10 |
| Portfolio, collaboration & architecture | 7 |

### Local cloud & Kubernetes labs

| Resource | Suggested level | Study objective |
|---|---|---|
| [LAB-R01 — Moto — AWS service mocks](https://docs.getmoto.org/en/latest/docs/getting_started.html) | Beginner / Intermediate | Simulate AWS API behavior locally in Python unit tests; not a complete AWS security simulator. |
| [LAB-R02 — Azurite — Azure Storage emulator](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite) | Intermediate | Test storage interactions locally with fake data; verify real Azure security properties separately. |
| [LAB-R03 — Firebase Local Emulator Suite](https://firebase.google.com/docs/emulator-suite/) | Intermediate | Develop and test Firebase applications locally; do not assume full GCP IAM equivalence. |
| [LAB-R04 — kind](https://kind.sigs.k8s.io/) | Intermediate | Create an isolated Kubernetes development cluster using container nodes. |
| [LAB-R05 — minikube](https://minikube.sigs.k8s.io/docs/start/) | Intermediate | Run a local Kubernetes cluster for basic workload and policy experiments. |
| [LAB-R06 — Docker Compose Quickstart](https://docs.docker.com/compose/gettingstarted/) | Beginner | Create reproducible multi-service local applications and separate configuration from code. |
| [LAB-R07 — Kubernetes NetworkPolicy API](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/) | Intermediate | Document and test allowed workload communication in a cluster configured with compatible networking. |

### Secure coding & CI labs

| Resource | Suggested level | Study objective |
|---|---|---|
| [LAB-R08 — Gitleaks](https://github.com/gitleaks/gitleaks) | Intermediate | Detect deliberately seeded dummy secrets in a personal exercise repository; never commit real secrets. |
| [LAB-R09 — Semgrep Basics](https://semgrep.dev/learn/basics/1) | Intermediate | Learn static analysis and evaluate findings against a toy application. |
| [LAB-R10 — Bandit](https://bandit.readthedocs.io/en/latest/man/bandit.html) | Intermediate | Inspect security-relevant patterns in your own Python code. |
| [LAB-R11 — pip-audit](https://pypi.org/project/pip-audit/) | Intermediate | Review known dependency vulnerabilities for your own project. |
| [LAB-R12 — GitHub Dependabot Quickstart](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/dependabot-quickstart) | Intermediate | Configure dependency update and review workflows on a practice repository. |
| [LAB-R13 — GitHub CodeQL code scanning](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-code-scanning) | Intermediate | Evaluate static analysis results where the repository and plan support CodeQL. |
| [LAB-R14 — Python unittest](https://docs.python.org/3/library/unittest.html) | Beginner | Create automated tests for validation, errors, and security assumptions. |
| [LAB-R15 — Pydantic Validation](https://pydantic.dev/docs/validation/latest/get-started/) | Intermediate | Validate untrusted input shape and types; authorization remains separate. |
| [LAB-R16 — Renovate](https://docs.renovatebot.com/getting-started/running/) | Intermediate | Study automated dependency update workflows; evaluate changes before merging. |

### Web & API security labs

| Resource | Suggested level | Study objective |
|---|---|---|
| [LAB-R17 — OWASP WebGoat](https://devguide.owasp.org/en/07-training-education/01-vulnerable-apps/02-webgoat/) | Intermediate | Practice identifying and correcting deliberately vulnerable examples in an isolated environment. |
| [LAB-R18 — OWASP ZAP Baseline Scan](https://www.zaproxy.org/docs/docker/baseline-scan/) | Intermediate | Study passive checks on your own local test web application and document findings. |
| [LAB-R19 — OWASP Web Security Testing Guide](https://wstg.owasp.org/) | Intermediate | Plan scoped, authorized security verification and remediation. |

### Cloud identity & configuration labs

| Resource | Suggested level | Study objective |
|---|---|---|
| [LAB-R20 — AWS IAM Access Analyzer policy validation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-checks-validating-policies.html) | Intermediate | Review example policies and explain least privilege using an authorized sandbox. |
| [LAB-R21 — Google Cloud Policy Simulator](https://docs.cloud.google.com/policy-intelligence/docs/iam-simulator-overview) | Advanced | Explore proposed allow-policy changes and understand the scope of simulated results. |
| [LAB-R22 — Azure Policy assignment quickstart](https://learn.microsoft.com/en-us/azure/governance/policy/assign-policy-powershell) | Intermediate | Understand policy assignments and compliance in a disposable approved Azure subscription. |

### SOC, observability & resilience labs

| Resource | Suggested level | Study objective |
|---|---|---|
| [LAB-R23 — OSSEM](https://github.com/OTRF/OSSEM) | Advanced | Review security-event metadata and relate logs to a detection specification. |
| [LAB-R24 — Splunk Attack Range](https://github.com/splunk/attack_range) | Advanced | Study instrumented security lab architecture; use only approved disposable systems. |
| [LAB-R25 — Elastic Kibana sample data](https://www.elastic.co/docs/extend/kibana/getting-started/add-data) | Intermediate | Visualize sample events and practice querying and dashboards. |
| [LAB-R26 — Microsoft Sentinel detection templates](https://github.com/Azure/Azure-Sentinel/blob/master/Detections/readme.md) | Intermediate | Read detection templates and document expected data, logic, and false positives. |
| [LAB-R27 — OpenTelemetry Demo](https://opentelemetry.io/docs/demo/) | Intermediate | Practice telemetry pipelines with a demo application and non-sensitive data. |
| [LAB-R28 — Prometheus getting started](https://prometheus.io/docs/prometheus/latest/getting_started/) | Intermediate | Learn metrics and monitoring with a local demo service. |
| [LAB-R29 — Grafana first dashboard](https://grafana.com/docs/grafana/latest/fundamentals/getting-started/first-dashboards/) | Beginner / Intermediate | Create dashboards for sample monitoring metrics. |

### AI, ML & data assurance labs

| Resource | Suggested level | Study objective |
|---|---|---|
| [LAB-R30 — Giskard Library](https://docs.giskard.ai/oss) | Advanced | Study evaluation design and test an owned toy model using synthetic inputs. |
| [LAB-R31 — DeepEval](https://github.com/confident-ai/deepeval) | Advanced | Build repeatable LLM evaluation criteria with controlled test cases; avoid sending private data. |
| [LAB-R32 — Microsoft Presidio](https://microsoft.github.io/presidio/) | Intermediate | Experiment with identification and de-identification of fictional personal data; verify failures rather than assuming anonymity. |
| [LAB-R33 — NVIDIA NeMo Guardrails](https://docs.nvidia.com/nemo/guardrails/latest/home) | Advanced | Study guardrail configuration and evaluate limitations with a local or approved test application. |
| [LAB-R34 — Evidently ML monitoring quickstart](https://github.com/evidentlyai/docs/blob/main/quickstart_ml.mdx) | Intermediate | Compare data and model monitoring results on synthetic datasets. |
| [LAB-R35 — Great Expectations Core](https://docs.greatexpectations.io/docs/core/introduction/gx_overview/) | Intermediate | Validate dataset quality using controlled schema and data rules. |
| [LAB-R36 — DVC](https://doc.dvc.org/start) | Intermediate | Version synthetic datasets and experiment artifacts without including confidential files. |
| [LAB-R37 — Fairlearn](https://fairlearn.org/) | Advanced | Evaluate fairness metrics, assumptions and trade-offs with an artificial dataset. |
| [LAB-R38 — IBM AI Fairness 360](https://aif360.readthedocs.io/en/stable/Getting%20Started.html) | Advanced | Explore bias indicators and explain measurement limitations. |
| [LAB-R39 — OWASP LLM Security Verification Standard](https://owasp.org/projects/llm-security-verification-standard) | Advanced | Define security acceptance criteria for a controlled LLM application. |

### Portfolio, collaboration & architecture

| Resource | Suggested level | Study objective |
|---|---|---|
| [LAB-R40 — NIST NICE Framework Resource Center](https://www.nist.gov/itl/applied-cybersecurity/nice/nice-framework-resource-center) | All | Map project evidence to tasks, knowledge and skills rather than claiming professional titles. |
| [LAB-R41 — Mermaid](https://mermaid.js.org/intro/) | Beginner | Draw architecture, data flows and trust boundaries in Markdown. |
| [LAB-R42 — Architecture Decision Record templates](https://adr.github.io/adr-templates/) | Intermediate | Document architectural decisions, alternatives, constraints and residual risks. |
| [LAB-R43 — GitHub issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository) | Beginner | Standardize learning tasks and reproducible bug reports. |
| [LAB-R44 — GitHub CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) | Intermediate | Practice code review governance in a toy collaborative repository. |
| [LAB-R45 — GitHub workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts) | Intermediate | Preserve sanitized test results and reports from practice CI workflows. |
| [LAB-R46 — REUSE Specification](https://reuse.software/spec/) | Intermediate | Document source code licensing and respect third-party content rights. |

## 12 progressive portfolio project briefs

These are original practice briefs, not completed projects or certifications. Complete them in sequence according to your actual skills; the course schedule is not a guarantee of employment.

### LAB-01 — Linux and networking lab

- **Level:** Beginner
- **Resources and tools:** Virtual or local isolated test machine, simple shell and network utilities
- **Work to complete:** Explain the filesystem, process lifecycle, user permissions, DNS and basic client/server traffic. Record how to restore the test environment.
- **Evidence to publish:** A concise README, network diagram, simulated test checklist, personally written command notes.
- **Status:** Not started

### LAB-02 — Secure Python REST API

- **Level:** Beginner / Intermediate
- **Resources and tools:** Python, FastAPI from the module index, Pydantic, unittest
- **Work to complete:** Create a small synthetic API with input validation, basic access-boundary tests, and safe error handling. Use fake records.
- **Evidence to publish:** Test suite, interface diagram, threat model, sample requests to localhost only, limitations.
- **Status:** Not started

### LAB-03 — Local cloud storage application

- **Level:** Intermediate
- **Resources and tools:** Moto or Azurite; Python; synthetic records
- **Work to complete:** Build a local storage example, test allowed and denied operations where the emulator supports them, distinguish simulated behavior from provider validation.
- **Evidence to publish:** Unit tests, data-flow diagram, permissions assumptions and limitations.
- **Status:** Not started

### LAB-04 — Reproducible containerized app

- **Level:** Intermediate
- **Resources and tools:** Docker Compose; previously indexed SBOM/scanning tools
- **Work to complete:** Containerize a toy API. Document component inventory, run scans locally, interpret and fix findings, and retain sanitized reports.
- **Evidence to publish:** Compose file, SBOM, before/after report, clean setup and teardown steps.
- **Status:** Not started

### LAB-05 — Kubernetes security baseline

- **Level:** Intermediate
- **Resources and tools:** kind or minikube; NetworkPolicy; kube-bench from additional resources
- **Work to complete:** Run a local demo workload; observe allowed and blocked test traffic when the chosen CNI supports policy; review basic security configuration.
- **Evidence to publish:** Manifests, architecture diagram, test outcomes, CNI limitations, remediation plan.
- **Status:** Not started

### LAB-06 — Secure CI workflow

- **Level:** Intermediate
- **Resources and tools:** Gitleaks, Semgrep or Bandit, pip-audit, Dependabot, workflow artifacts
- **Work to complete:** Set up review checks for an owned demo repository; use only clearly dummy credentials for secret-detection tests. Do not publish actual secrets or false security claims.
- **Evidence to publish:** Workflow, sanitized findings, tests, explanation of each check and false positives.
- **Status:** Not started

### LAB-07 — Cloud least privilege review

- **Level:** Intermediate / Advanced
- **Resources and tools:** AWS IAM Access Analyzer, Azure Policy or Google Cloud Policy Simulator
- **Work to complete:** Choose only one provider first. Review fictitious policies, propose least-privilege controls and test in an approved disposable account if necessary.
- **Evidence to publish:** Policy diagrams, review table, rationale, cost controls and cleanup record.
- **Status:** Not started

### LAB-08 — SOC detection and dashboard

- **Level:** Intermediate
- **Resources and tools:** Elastic sample data or authorized sample dataset; Sentinel templates; OSSEM
- **Work to complete:** Normalize sample events, define a detection hypothesis, test the rule on exercise logs, and document both expected alerts and false positives.
- **Evidence to publish:** Detection logic, dashboard screenshots with fake data, triage report, response checklist.
- **Status:** Not started

### LAB-09 — Observability and reliability

- **Level:** Intermediate
- **Resources and tools:** OpenTelemetry Demo, Prometheus, Grafana
- **Work to complete:** Instrument a local demo application, monitor latency and errors, simulate a benign service failure, and design an alert for the exercise.
- **Evidence to publish:** Dashboard, metric definitions, incident timeline, recovery test, no private telemetry.
- **Status:** Not started

### LAB-10 — Data and model assurance

- **Level:** Intermediate / Advanced
- **Resources and tools:** Great Expectations, DVC, Evidently, Fairlearn or AIF360
- **Work to complete:** Prepare a synthetic dataset, validate quality, track versions, compare monitoring metrics, evaluate fairness assumptions and document limitations.
- **Evidence to publish:** Dataset schema, reproducible tests, results, data/model cards and caveats.
- **Status:** Not started

### LAB-11 — LLM application security evaluation

- **Level:** Advanced
- **Resources and tools:** Giskard or DeepEval; Presidio; OWASP LLM verification standard; optional NeMo Guardrails
- **Work to complete:** Build a small owned demo with synthetic prompts; define benign acceptance and adversarial-resilience test cases, assess output handling and document residual risk. Review provider data policies before using APIs.
- **Evidence to publish:** Evaluation matrix, regression tests, aggregate results, threat model, mitigation and limitations.
- **Status:** Not started

### LAB-12 — Enterprise Cloud & AI Architecture design

- **Level:** Advanced / Architect study
- **Resources and tools:** Mermaid, architecture decision records, NICE Framework, prior NIST/OWASP/CSA references
- **Work to complete:** Design a fictional enterprise service using identity boundaries, secure data flows, monitoring, AI evaluation, incident response, resilience and governance. Review assumptions and trade-offs without claiming production experience.
- **Evidence to publish:** Context/container diagrams, threat model, control matrix, ADRs, residual risk and operating model.
- **Status:** Not started

## Portfolio structure (optional, create only when doing real work)

```text
projects/
  lab-01-linux-networking/
    README.md
    architecture.md
    notes.md
    tests/
    evidence/
  lab-02-secure-api/
    README.md
    src/
    tests/
    docs/
```

Use your own material and license third-party excerpts appropriately. Do not copy course solutions or customer work into a public repository.

## Personal evidence checklist

- [ ] Define the problem, scope, assumptions and authorization.
- [ ] Draw the architecture or local lab setup.
- [ ] Implement the smallest reproducible example.
- [ ] Record test criteria and results, including failing cases.
- [ ] Explain observed security issues and proposed mitigations.
- [ ] Document limitations, costs and cleanup.
- [ ] Review all content for secrets and personal data.
- [ ] Add your own README, code and sanitized evidence to GitHub.
- [ ] Link the project to relevant curriculum modules.
- [ ] Update your personal tracking status honestly.

## Project log

| Project | Status | Relevant module(s) | Evidence URL | Next action |
|---|---|---|---|---|
| LAB-01 — Linux and networking lab | Not started | To map upon study | — | Read prerequisites |
| LAB-02 — Secure Python REST API | Not started | To map upon study | — | Read prerequisites |
| LAB-03 — Local cloud storage application | Not started | To map upon study | — | Read prerequisites |
| LAB-04 — Reproducible containerized app | Not started | To map upon study | — | Read prerequisites |
| LAB-05 — Kubernetes security baseline | Not started | To map upon study | — | Read prerequisites |
| LAB-06 — Secure CI workflow | Not started | To map upon study | — | Read prerequisites |
| LAB-07 — Cloud least privilege review | Not started | To map upon study | — | Read prerequisites |
| LAB-08 — SOC detection and dashboard | Not started | To map upon study | — | Read prerequisites |
| LAB-09 — Observability and reliability | Not started | To map upon study | — | Read prerequisites |
| LAB-10 — Data and model assurance | Not started | To map upon study | — | Read prerequisites |
| LAB-11 — LLM application security evaluation | Not started | To map upon study | — | Read prerequisites |
| LAB-12 — Enterprise Cloud & AI Architecture design | Not started | To map upon study | — | Read prerequisites |

## Recommended starting order

Start with LAB-01 and LAB-02. Use two or three complementary resources per project instead of trying all platforms simultaneously. Record learning in short notes and use repeated practice. Move on only when you can reproduce and explain the work without copying instructions.
