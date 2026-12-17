# AI Security Engineering — From Scratch to Expert

A lifelong learning roadmap for AI Security Engineer, AI Security Architect, Principal Engineer and AI Security Researcher.

**Status:** learning curriculum, not a claim of existing expertise.  
**Scope:** 15 levels, 90 modules, 15 milestone projects.  
**Study estimate:** 4,400 hours of structured practice, plus professional experience. Reassess quarterly.  
**Safety:** use owned, isolated or explicitly authorized lab environments, synthetic/public licensed data, and responsible disclosure. Never publish credentials, private data or proprietary models.

## Curriculum

### Level 00 — Computer Science Foundations
- [ ] 00.01 Computer architecture: CPU, GPU, memory, storage, binary representation
- [ ] 00.02 Operating systems: processes, threads, scheduling, memory protection
- [ ] 00.03 Linux: files, permissions, services, logs, shell
- [ ] 00.04 Networks: TCP/IP, DNS, HTTP, TLS, routing, segmentation
- [ ] 00.05 Algorithms, data structures, complexity and problem solving
- [ ] 00.06 Databases, virtualization and distributed computing fundamentals

**Milestone:** Linux/network lab; document permissions, process isolation and network flow. Explain the architecture without notes.

### Level 01 — Software Engineering
- [ ] 01.01 Python: syntax, functions, OOP, typing and exceptions
- [ ] 01.02 Python automation, Bash, dependency and environment management
- [ ] 01.03 Git, GitHub, branching, review and technical documentation
- [ ] 01.04 REST APIs, FastAPI, input validation and authentication
- [ ] 01.05 SQL, NoSQL, transactions and secure data access
- [ ] 01.06 Testing, debugging, secure coding, CI and software design

**Milestone:** tested, documented API with authentication, authorization and structured logs.

### Level 02 — Cybersecurity Engineering
- [ ] 02.01 CIA triad, assets, threats, vulnerabilities and risk
- [ ] 02.02 Cryptography, PKI, TLS, keys and secrets
- [ ] 02.03 IAM, RBAC, ABAC, MFA, OAuth/OIDC and least privilege
- [ ] 02.04 Web/API security, OWASP ASVS and secure SDLC
- [ ] 02.05 Threat modeling (STRIDE), trust boundaries and risk prioritization
- [ ] 02.06 Hardening, vulnerability management, logging, incident response

**Milestone:** security review of own API; report findings, remediation and regression tests.

### Level 03 — Cloud & DevSecOps
- [ ] 03.01 Cloud fundamentals, shared responsibility and AWS core services
- [ ] 03.02 Cloud identity, network isolation, encryption and audit logging
- [ ] 03.03 Docker, container isolation and image security
- [ ] 03.04 Kubernetes, RBAC, network policies, workload identity
- [ ] 03.05 Terraform, GitOps, CI/CD and policy as code
- [ ] 03.06 Supply chain security, SBOM, signing, provenance and observability

**Milestone:** reproducible secure cloud-native API with IaC and a security-gated pipeline; set budget limits and delete paid lab resources after use.

### Level 04 — Mathematics & Data Engineering
- [ ] 04.01 Linear algebra: vectors, matrices, eigenvalues, SVD
- [ ] 04.02 Calculus, derivatives, gradients and chain rule
- [ ] 04.03 Probability, statistics, uncertainty and confidence intervals
- [ ] 04.04 Optimization, information theory and numerical stability
- [ ] 04.05 NumPy, pandas, SQL, ETL, data validation and lineage
- [ ] 04.06 Data classification, privacy, dataset licensing and quality

**Milestone:** reproducible data pipeline with validation, provenance and data-quality tests.

### Level 05 — Machine Learning & Deep Learning
- [ ] 05.01 Supervised and unsupervised learning, anomaly detection
- [ ] 05.02 Feature engineering, cross-validation, leakage and metrics
- [ ] 05.03 Neural networks, backpropagation and optimization
- [ ] 05.04 CNNs, sequence models, attention and transformers
- [ ] 05.05 scikit-learn, PyTorch, training and experiment tracking
- [ ] 05.06 Robustness, calibration, interpretability, fairness and uncertainty

**Milestone:** train and evaluate a classifier on public or synthetic data; publish a model card and reproducible baseline.

### Level 06 — Generative AI Engineering
- [ ] 06.01 NLP, tokenization, embeddings and transformer architecture
- [ ] 06.02 LLM inference, decoding, fine-tuning and model serving
- [ ] 06.03 RAG, retrieval evaluation, vector databases and reranking
- [ ] 06.04 Tool calling, structured outputs, agents and orchestration
- [ ] 06.05 MCP, agent communication, state and memory
- [ ] 06.06 Multimodal systems, evaluation, latency, cost and reliability

**Milestone:** local RAG application with an evaluation set and documented architecture. Use non-sensitive data.

### Level 07 — AI Security Foundations
- [ ] 07.01 AI asset inventory and AI-specific attack surface
- [ ] 07.02 AI lifecycle security and threat modeling
- [ ] 07.03 MITRE ATLAS and NIST adversarial ML taxonomy
- [ ] 07.04 OWASP GenAI risk guidance and AISVS verification requirements
- [ ] 07.05 AI data/model privacy, integrity, availability and resilience
- [ ] 07.06 AI risk assessment, controls, residual risk and security testing

**Milestone:** threat model for the RAG application with a data-flow diagram, prioritized risks, controls and verification plan.

### Level 08 — Adversarial Machine Learning
- [ ] 08.01 Threat models, attacker assumptions and robustness metrics
- [ ] 08.02 Evasion risks and defensive robustness evaluation
- [ ] 08.03 Training-data poisoning and backdoor risk detection
- [ ] 08.04 Model extraction, inversion and membership inference risks
- [ ] 08.05 Privacy-preserving ML, differential privacy and federated learning
- [ ] 08.06 Robust training, privacy/utility tradeoffs and reproducible evaluation

**Milestone:** compare defenses on a toy model and public benchmark; report clean accuracy, robustness, limitations and reproducibility.

### Level 09 — LLM, RAG & Agent Security
- [ ] 09.01 Prompt injection risk, trust boundaries and untrusted content handling
- [ ] 09.02 Output validation, disclosure prevention and resource limits
- [ ] 09.03 Secure RAG: retrieval ACLs, tenant isolation and provenance
- [ ] 09.04 Agent identity, authorization, tools and MCP security
- [ ] 09.05 Sandboxing, memory integrity, approvals and constrained autonomy
- [ ] 09.06 AI security gateway, policy enforcement and security regression evaluation

**Milestone:** secure multi-tenant RAG and constrained agent; prove cross-tenant isolation and denied unauthorized actions with tests.

### Level 10 — Secure MLOps & AI Infrastructure
- [ ] 10.01 Dataset and model lineage, versioning and registry security
- [ ] 10.02 Secure training pipelines, data access and workload identity
- [ ] 10.03 Model artifact integrity, safe loading, signing and attestations
- [ ] 10.04 Secure deployment, inference, rollback and admission controls
- [ ] 10.05 GPU isolation, cloud AI platform security and confidential computing
- [ ] 10.06 Continuous evaluation, drift monitoring, access logs and cost controls

**Milestone:** secure ML CI/CD pipeline with provenance, model checks, policy gates and rollback.

### Level 11 — AI Security Operations & Assurance
- [ ] 11.01 AI telemetry, audit trails, SIEM integration and privacy-aware logging
- [ ] 11.02 Detection engineering, baselines and alert evaluation
- [ ] 11.03 Authorized AI security assessment, scope and rules of engagement
- [ ] 11.04 AI security regression testing, assurance and evidence collection
- [ ] 11.05 Incident response, containment, forensics and recovery
- [ ] 11.06 Purple teaming, remediation validation and responsible disclosure

**Milestone:** AI security monitoring dashboard, simulated incident report and tested response playbook. Report false-positive rate and detection/recovery times.

### Level 12 — AI Security Architecture & Governance
- [ ] 12.01 Enterprise AI architecture, multi-cloud and secure landing zones
- [ ] 12.02 Zero Trust, identity architecture, data boundaries and isolation
- [ ] 12.03 Security design patterns, architecture decision records and review
- [ ] 12.04 NIST AI RMF, ISO/IEC 42001, ISO/IEC 27001 and risk governance
- [ ] 12.05 Data protection, regulatory scoping, third-party and model vendor risk
- [ ] 12.06 Resilience, business continuity, control evidence and security economics

**Milestone:** enterprise AI reference architecture with diagrams, control matrix, risk register, tradeoffs and recovery tests.

### Level 13 — Advanced AI Security Research
- [ ] 13.01 Scientific method, literature review, baselines and statistics
- [ ] 13.02 Foundation model, multimodal and reasoning-system security
- [ ] 13.03 Secure multi-agent systems, formal methods and runtime verification
- [ ] 13.04 Advanced privacy: DP accounting, secure computation and confidential AI
- [ ] 13.05 Distributed training, GPU isolation, hardware trust and attestation
- [ ] 13.06 AI safety, interpretability, robustness research and reproducibility

**Milestone:** reproduce a published defensive research result; release a lawful reproducibility package with limitations and ethical considerations.

### Level 14 — Principal AI Security Engineering
- [ ] 14.01 Enterprise AI security strategy and architecture governance
- [ ] 14.02 Security engineering platforms, paved roads and secure defaults
- [ ] 14.03 Threat-informed assurance, risk acceptance and security KPIs
- [ ] 14.04 Vendor assessment, security procurement and cost/risk tradeoffs
- [ ] 14.05 Mentoring, technical leadership and cross-functional communication
- [ ] 14.06 Open-source contributions, security standards and continuous research

**Milestone:** enterprise AI security program design, implementation roadmap, incident exercise and measurable control outcomes; seek independent professional review and real production experience.

## Learning and mastery criteria

For every module: read primary sources, write original notes, explain without notes, implement in a lab, write tests, document failures, publish a sanitized artifact and review at spaced intervals. Use 0 = not started, 1 = learning, 2 = can explain, 3 = can apply with assistance, 4 = independent application, 5 = can design, evaluate and teach. Only claim level 5 with evidence; seniority also requires real professional experience.

## Portfolio structure

Use one reference knowledge base and separate repositories for mature projects. For every project include README, architecture diagram, threat model, tests, security controls, results, limitations, references, and instructions to reproduce/clean up. Never commit secrets. Label planned work clearly.

## Primary references

- Python: https://docs.python.org/3/tutorial/
- Git: https://git-scm.com/book/en/v2
- PyTorch: https://docs.pytorch.org/
- scikit-learn: https://scikit-learn.org/stable/
- Hugging Face: https://huggingface.co/learn
- AWS: https://docs.aws.amazon.com/
- Kubernetes: https://kubernetes.io/docs/
- OWASP GenAI: https://genai.owasp.org/
- OWASP LLM Top 10 (2026): https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/
- OWASP Agentic Applications Top 10 (2026): https://genai.owasp.org/top-10-for-agentic-applications-2026/
- OWASP AISVS: https://github.com/OWASP/AISVS
- MITRE ATLAS: https://atlas.mitre.org/
- NIST AI RMF: https://www.nist.gov/itl/ai-risk-management-framework
- NIST AI 100-2 E2025: https://csrc.nist.gov/pubs/ai/100/2/e2025/final
- NCSC secure AI development: https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development
- Google SAIF: https://safety.google/safety/saif/
- SLSA: https://slsa.dev/spec/v1.2/

Record the version, date accessed and exact source for every lesson. Review frameworks periodically.
