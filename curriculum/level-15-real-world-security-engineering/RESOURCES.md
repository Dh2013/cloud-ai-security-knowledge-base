# Niveau 15 — Real-World Security Engineering — Learning Resources

**5 modules · 50 cours · 58 identifiants de ressources dans ce niveau**

[Retour au niveau](./README.md) · [Index des ressources de tous les niveaux](../RESOURCES-INDEX.md) · [Curriculum complet](../../CURRICULUM.md)

[Catalogue par module](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-MODULE.md) · [Catalogue par leçon](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-LESSON.md)

## Objectif du niveau

Pratiquer la sécurité opérationnelle, l’investigation, les contrôles et la gestion de vulnérabilités.

## Comment apprendre

1. Choisis le module dans son ordre de progression. Commence par les deux références prioritaires; ne cherche pas à lire tout le catalogue.
2. Ouvre la fiche de la leçon et utilise les références spécifiques indiquées. Les compléments sont à consulter selon le besoin.
3. Fais des notes courtes, un schéma, un exercice et un test de rappel actif. Documente seulement le travail effectivement réalisé.
4. Les ressources sont des points de départ, pas des correspondances page à page ni des certifications acquises. Les contenus, langues, tarifs et conditions d’accès peuvent évoluer.
5. Pour les laboratoires, utilise uniquement des environnements autorisés et isolés, des données fictives et des budgets de test. Ne publie pas de secrets ou de données privées.

## Ressources prioritaires par module

| Module | Leçons | Commencer par |
|---|---:|---|
| [079 — Enterprise Security Operations](module-079-enterprise-security-operations/README.md) | 10 | [R035 · Microsoft Learn — SC-200](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025 · TryHackMe — SOC Level 1](https://tryhackme.com/path/outline/soclevel1) |
| [080 — Vulnerability Management Engineering](module-080-vulnerability-management-engineering/README.md) | 10 | [X15 · FIRST EPSS FAQ](https://www.first.org/epss/faq) · [X32 · CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) |
| [081 — Enterprise Security Tooling](module-081-enterprise-security-tooling/README.md) | 10 | [R042 · Wazuh Getting Started](https://documentation.wazuh.com/current/getting-started/) · [R043 · Elastic Detection Engine Basics](https://www.elastic.co/training/detection-engine-basics) |
| [082 — Security Assessment & Consulting](module-082-security-assessment-and-consulting/README.md) | 10 | [R148 · ANSSI EBIOS Risk Manager](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [R041 · Threat Modeling: Designing for Security — Adam Shostack](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) |
| [083 — Enterprise AI Security Operations](module-083-enterprise-ai-security-operations/README.md) | 10 | [R109 · MITRE ATLAS](https://atlas.mitre.org/) · [R118 · OWASP Artificial Intelligence Security Verification Standard](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) |

## Ressources détaillées par module

### Module 079 — Enterprise Security Operations

[Ouvrir le module](module-079-enterprise-security-operations/README.md) · 10 cours planifiés

**Commencer par :** [R035 · Microsoft Learn — SC-200](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025 · TryHackMe — SOC Level 1](https://tryhackme.com/path/outline/soclevel1)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R035 · Microsoft Learn — SC-200](https://learn.microsoft.com/en-us/training/courses/sc-200t00) | Référence principale · Cours | Libre pour supports en ligne / EN | Opérations de sécurité Microsoft et SIEM. |
| [R025 · TryHackMe — SOC Level 1](https://tryhackme.com/path/outline/soclevel1) | Référence principale · Labs | Mixte / EN | Analyse de logs, alertes, SIEM et investigation. |
| [R027 · HTB Academy — SOC Analyst](https://academy.hackthebox.com/path/preview/soc-analyst) | Référence principale · Labs | Mixte / EN | Parcours analyste SOC. |
| [R042 · Wazuh Getting Started](https://documentation.wazuh.com/current/getting-started/) | Référence principale · Documentation/lab | Libre / EN | Collecte et analyse de télémétrie de sécurité en lab. |
| [R045 · Microsoft Sentinel Introduction](https://learn.microsoft.com/en-us/training/modules/intro-to-azure-sentinel/) | Référence principale · Cours | Libre pour supports en ligne / EN | Première manipulation du SIEM. |
| [X30 · NIST Incident Response](https://csrc.nist.gov/Projects/incident-response) | Référence principale · Référentiel | Lecture généralement libre; services/examens éventuels payants / EN | Incident response publications |
| [P26 · OCSF](https://ocsf.io/) | Complément · Schéma de données sécurité | À vérifier / Vérifier langue / traduction | Normaliser des événements de sécurité pour un SIEM de laboratoire |
| [P27 · Security Onion](https://docs.securityonion.net/en/3/main/introduction/) | Complément · Documentation / outil | À vérifier / Vérifier langue / traduction | Étudier la surveillance réseau et la recherche d'événements sur des captures autorisées |
| [LAB-R26 · Microsoft Sentinel detection templates](https://github.com/Azure/Azure-Sentinel/blob/master/Detections/readme.md) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Read detection templates and document expected data, logic, and false positives. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [1006 — Enterprise Security Workflows](module-079-enterprise-security-operations/courses/1006-enterprise-security-workflows.md) | [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R027](https://academy.hackthebox.com/path/preview/soc-analyst) |
| [1007 — Security Ticket Management](module-079-enterprise-security-operations/courses/1007-security-ticket-management.md) | [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R027](https://academy.hackthebox.com/path/preview/soc-analyst) |
| [1008 — Alert Triage](module-079-enterprise-security-operations/courses/1008-alert-triage.md) | [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R027](https://academy.hackthebox.com/path/preview/soc-analyst) |
| [1009 — Incident Classification](module-079-enterprise-security-operations/courses/1009-incident-classification.md) | [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R027](https://academy.hackthebox.com/path/preview/soc-analyst) |
| [1010 — Security Incident Documentation](module-079-enterprise-security-operations/courses/1010-security-incident-documentation.md) | [X21](https://developers.google.com/tech-writing) · [R153](https://www.oreilly.com/library/view/fundamentals-of-software/9781098175504/) · [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) |
| [1011 — Security Escalation Procedures](module-079-enterprise-security-operations/courses/1011-security-escalation-procedures.md) | [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R027](https://academy.hackthebox.com/path/preview/soc-analyst) |
| [1012 — Security Playbook Development](module-079-enterprise-security-operations/courses/1012-security-playbook-development.md) | [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R027](https://academy.hackthebox.com/path/preview/soc-analyst) |
| [1013 — Security Runbook Development](module-079-enterprise-security-operations/courses/1013-security-runbook-development.md) | [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R027](https://academy.hackthebox.com/path/preview/soc-analyst) |
| [1014 — Incident Post-Mortem Analysis](module-079-enterprise-security-operations/courses/1014-incident-post-mortem-analysis.md) | [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R027](https://academy.hackthebox.com/path/preview/soc-analyst) |
| [1015 — Security Operations Reporting](module-079-enterprise-security-operations/courses/1015-security-operations-reporting.md) | [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R027](https://academy.hackthebox.com/path/preview/soc-analyst) |

### Module 080 — Vulnerability Management Engineering

[Ouvrir le module](module-080-vulnerability-management-engineering/README.md) · 10 cours planifiés

**Commencer par :** [X15 · FIRST EPSS FAQ](https://www.first.org/epss/faq) · [X32 · CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [X15 · FIRST EPSS FAQ](https://www.first.org/epss/faq) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Vulnerability prioritization |
| [X32 · CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) | Référence principale · Guides | Lecture généralement libre; services/examens éventuels payants / EN | Configuration hardening |
| [R140 · NIST Cybersecurity Framework 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) | Référence principale · Framework | Libre / EN | Gouverner, identifier, protéger, détecter, répondre et récupérer. |
| [R037 · Security Engineering — Ross Anderson](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) | Référence principale · Livre | Commercial / extraits / EN | Ingénierie de systèmes fiables et sécurisés. |
| [R142 · NIST SSDF SP 800-218](https://csrc.nist.gov/Projects/ssdf) | Référence principale · Framework | Libre / EN | Développement logiciel sécurisé; consulter les versions. |
| [P10 · NIST NVD](https://nvd.nist.gov/vuln) | Complément · Base de vulnérabilités | À vérifier / Vérifier langue / traduction | Consulter les fiches CVE et les métadonnées de vulnérabilités |
| [P09 · CISA KEV data mirror](https://github.com/CISAGov/kev-data) | Complément · Données officielles sur GitHub | À vérifier / Vérifier langue / traduction | Prioriser les vulnérabilités dans un inventaire fictif selon les preuves d'exploitation et le contexte |
| [P11 · FIRST CVSS v4.0](https://www.first.org/cvss/specification-document) | Complément · Spécification | À vérifier / Vérifier langue / traduction | Apprendre à évaluer la gravité sans la confondre avec le risque métier |
| [P15 · Trivy](https://www.trivy.dev/docs/latest/getting-started/) | Complément · Outil d'analyse | À vérifier / Vérifier langue / traduction | Analyser ses propres images de conteneurs et dépendances |
| [P18 · Grype](https://github.com/anchore/grype) | Complément · Outil d'analyse | À vérifier / Vérifier langue / traduction | Évaluer les vulnérabilités de dépendances d'un projet personnel |
| [P14 · OpenVEX](https://github.com/openvex) | Complément · Spécification et outils | À vérifier / Vérifier langue / traduction | Comprendre la communication de l'impact des vulnérabilités |
| [P12 · OSV](https://osv.dev/) | Complément · Base de vulnérabilités open source | À vérifier / Vérifier langue / traduction | Analyser les dépendances d'un projet d'exercice |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [1016 — Enterprise Asset Inventory](module-080-vulnerability-management-engineering/courses/1016-enterprise-asset-inventory.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) |
| [1017 — CVE Analysis](module-080-vulnerability-management-engineering/courses/1017-cve-analysis.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [P10](https://nvd.nist.gov/vuln) |
| [1018 — CVSS Scoring](module-080-vulnerability-management-engineering/courses/1018-cvss-scoring.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [P11](https://www.first.org/cvss/specification-document) |
| [1019 — EPSS Risk Prioritization](module-080-vulnerability-management-engineering/courses/1019-epss-risk-prioritization.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) |
| [1020 — Vulnerability Scanning](module-080-vulnerability-management-engineering/courses/1020-vulnerability-scanning.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [P10](https://nvd.nist.gov/vuln) · [P15](https://www.trivy.dev/docs/latest/getting-started/) · [P18](https://github.com/anchore/grype) |
| [1021 — Patch Management](module-080-vulnerability-management-engineering/courses/1021-patch-management.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [P09](https://github.com/CISAGov/kev-data) |
| [1022 — Vulnerability Remediation](module-080-vulnerability-management-engineering/courses/1022-vulnerability-remediation.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [P09](https://github.com/CISAGov/kev-data) · [P14](https://github.com/openvex) |
| [1023 — False Positive Analysis](module-080-vulnerability-management-engineering/courses/1023-false-positive-analysis.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) |
| [1024 — Risk Acceptance](module-080-vulnerability-management-engineering/courses/1024-risk-acceptance.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) |
| [1025 — Vulnerability Management Automation](module-080-vulnerability-management-engineering/courses/1025-vulnerability-management-automation.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [P09](https://github.com/CISAGov/kev-data) · [P10](https://nvd.nist.gov/vuln) |

### Module 081 — Enterprise Security Tooling

[Ouvrir le module](module-081-enterprise-security-tooling/README.md) · 10 cours planifiés

**Commencer par :** [R042 · Wazuh Getting Started](https://documentation.wazuh.com/current/getting-started/) · [R043 · Elastic Detection Engine Basics](https://www.elastic.co/training/detection-engine-basics)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R042 · Wazuh Getting Started](https://documentation.wazuh.com/current/getting-started/) | Référence principale · Documentation/lab | Libre / EN | Collecte et analyse de télémétrie de sécurité en lab. |
| [R043 · Elastic Detection Engine Basics](https://www.elastic.co/training/detection-engine-basics) | Référence principale · Cours | Accès à vérifier / EN | Moteur de détection et règles. |
| [R044 · Splunk Fundamentals](https://www.splunk.com/en_us/training/splunk-fundamentals.html) | Référence principale · Parcours de formation | Mixte / EN | Recherche et analyse de logs; vérifier catalogue actuel. |
| [R045 · Microsoft Sentinel Introduction](https://learn.microsoft.com/en-us/training/modules/intro-to-azure-sentinel/) | Référence principale · Cours | Libre pour supports en ligne / EN | Première manipulation du SIEM. |
| [R034 · Sigma — Detection Rules](https://sigmahq.io/docs/basics/rules.html) | Référence principale · Documentation | Libre / EN | Écriture et validation de règles de détection. |
| [R076 · OpenTelemetry](https://opentelemetry.io/fr/docs/) | Référence principale · Documentation | Libre / FR/EN | Traces, métriques et logs. |
| [LAB-R24 · Splunk Attack Range](https://github.com/splunk/attack_range) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Study instrumented security lab architecture; use only approved disposable systems. |
| [P28 · Splunk Boss of the SOC](https://github.com/splunk/bots) | Complément · Données et exercices | À vérifier / Vérifier langue / traduction | Explorer les événements d'incident fournis par le jeu de données |
| [LAB-R25 · Elastic Kibana sample data](https://www.elastic.co/docs/extend/kibana/getting-started/add-data) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Visualize sample events and practice querying and dashboards. |
| [P38 · Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/) | Complément · Blog officiel | À vérifier / Vérifier langue / traduction | Suivre les tendances de défense, identité et cloud |
| [LAB-R26 · Microsoft Sentinel detection templates](https://github.com/Azure/Azure-Sentinel/blob/master/Detections/readme.md) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Read detection templates and document expected data, logic, and false positives. |
| [LAB-R29 · Grafana first dashboard](https://grafana.com/docs/grafana/latest/fundamentals/getting-started/first-dashboards/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Create dashboards for sample monitoring metrics. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [1026 — Wazuh](module-081-enterprise-security-tooling/courses/1026-wazuh.md) | [R042](https://documentation.wazuh.com/current/getting-started/) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R043](https://www.elastic.co/training/detection-engine-basics) |
| [1027 — Splunk](module-081-enterprise-security-tooling/courses/1027-splunk.md) | [R044](https://www.splunk.com/en_us/training/splunk-fundamentals.html) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R042](https://documentation.wazuh.com/current/getting-started/) · [LAB-R24](https://github.com/splunk/attack_range) · [P28](https://github.com/splunk/bots) |
| [1028 — Elastic Security](module-081-enterprise-security-tooling/courses/1028-elastic-security.md) | [R043](https://www.elastic.co/training/detection-engine-basics) · [R025](https://tryhackme.com/path/outline/soclevel1) · [R042](https://documentation.wazuh.com/current/getting-started/) · [LAB-R25](https://www.elastic.co/docs/extend/kibana/getting-started/add-data) |
| [1029 — Microsoft Sentinel](module-081-enterprise-security-tooling/courses/1029-microsoft-sentinel.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R042](https://documentation.wazuh.com/current/getting-started/) · [P38](https://www.microsoft.com/en-us/security/blog/) · [LAB-R26](https://github.com/Azure/Azure-Sentinel/blob/master/Detections/readme.md) |
| [1030 — CrowdStrike Falcon Fundamentals](module-081-enterprise-security-tooling/courses/1030-crowdstrike-falcon-fundamentals.md) | [R042](https://documentation.wazuh.com/current/getting-started/) · [R043](https://www.elastic.co/training/detection-engine-basics) · [R044](https://www.splunk.com/en_us/training/splunk-fundamentals.html) |
| [1031 — Wiz Fundamentals](module-081-enterprise-security-tooling/courses/1031-wiz-fundamentals.md) | [R042](https://documentation.wazuh.com/current/getting-started/) · [R043](https://www.elastic.co/training/detection-engine-basics) · [R044](https://www.splunk.com/en_us/training/splunk-fundamentals.html) |
| [1032 — Prowler](module-081-enterprise-security-tooling/courses/1032-prowler.md) | [R042](https://documentation.wazuh.com/current/getting-started/) · [R043](https://www.elastic.co/training/detection-engine-basics) · [R044](https://www.splunk.com/en_us/training/splunk-fundamentals.html) |
| [1033 — ScoutSuite](module-081-enterprise-security-tooling/courses/1033-scoutsuite.md) | [R042](https://documentation.wazuh.com/current/getting-started/) · [R043](https://www.elastic.co/training/detection-engine-basics) · [R044](https://www.splunk.com/en_us/training/splunk-fundamentals.html) |
| [1034 — Tenable Fundamentals](module-081-enterprise-security-tooling/courses/1034-tenable-fundamentals.md) | [R042](https://documentation.wazuh.com/current/getting-started/) · [R043](https://www.elastic.co/training/detection-engine-basics) · [R044](https://www.splunk.com/en_us/training/splunk-fundamentals.html) |
| [1035 — Security Tool Integration](module-081-enterprise-security-tooling/courses/1035-security-tool-integration.md) | [R042](https://documentation.wazuh.com/current/getting-started/) · [R043](https://www.elastic.co/training/detection-engine-basics) · [R044](https://www.splunk.com/en_us/training/splunk-fundamentals.html) |

### Module 082 — Security Assessment & Consulting

[Ouvrir le module](module-082-security-assessment-and-consulting/README.md) · 10 cours planifiés

**Commencer par :** [R148 · ANSSI EBIOS Risk Manager](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [R041 · Threat Modeling: Designing for Security — Adam Shostack](https://www.oreilly.com/library/view/threat-modeling/9781118810057/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R148 · ANSSI EBIOS Risk Manager](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) | Référence principale · Méthode | Libre / FR | Analyse de risques, scénarios et traitement. |
| [R041 · Threat Modeling: Designing for Security — Adam Shostack](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) | Référence principale · Livre | Commercial / EN | Concevoir en fonction des menaces. |
| [R033 · OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) | Référence principale · Guide | Libre / EN | Modélisation des menaces et choix de contrôles. |
| [X44 · OWASP ASVS](https://asvs.owasp.org/) | Référence principale · Référentiel | Lecture généralement libre; services/examens éventuels payants / EN | Application security verification |
| [R140 · NIST Cybersecurity Framework 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) | Référence principale · Framework | Libre / EN | Gouverner, identifier, protéger, détecter, répondre et récupérer. |
| [R151 · FAIR Institute](https://www.fairinstitute.org/frequently-asked-questions) | Référence principale · Référence | Libre pour ressources publiques / EN | Quantification du risque et hypothèses. |
| [P05 · OWASP Cheat Sheet Series](https://owasp.org/projects/cheat-sheet-series) | Complément · Guides techniques | À vérifier / Vérifier langue / traduction | Consulter les bonnes pratiques par domaine applicatif |
| [P20 · Prowler](https://github.com/prowler-cloud/prowler/blob/master/docs/user-guide/tutorials/prowler-app.mdx) | Complément · Audit de configuration | À vérifier / Vérifier langue / traduction | Étudier les évaluations de configuration de ses comptes cloud de laboratoire |
| [P22 · kube-bench](https://github.com/aquasecurity/kube-bench) | Complément · Audit Kubernetes | À vérifier / Vérifier langue / traduction | Comparer son cluster de test aux recommandations CIS |
| [P23 · Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat) | Complément · Laboratoire pédagogique | À vérifier / Vérifier langue / traduction | Observer et corriger des configurations vulnérables dans un cluster local isolé |
| [M43 · OWASP AI Testing Guide](https://owasp.org/projects/ai-testing-guide?tab=main) | Complément · Additional module reference — Guide | À vérifier / Vérifier langue / traduction | Concevoir des tests autorisés et documenter leur périmètre. Accès et version à vérifier. |
| [P06 · OWASP Threat Dragon](https://github.com/owasp/threat-dragon) | Complément · Outil open source | À vérifier / Vérifier langue / traduction | Modéliser les flux, actifs, frontières de confiance et menaces |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [1036 — Cloud Security Audit](module-082-security-assessment-and-consulting/courses/1036-cloud-security-audit.md) | [R148](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [R041](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) · [R033](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) · [P20](https://github.com/prowler-cloud/prowler/blob/master/docs/user-guide/tutorials/prowler-app.mdx) |
| [1037 — Cloud Configuration Review](module-082-security-assessment-and-consulting/courses/1037-cloud-configuration-review.md) | [R148](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [R041](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) · [R033](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) |
| [1038 — IAM Permission Review](module-082-security-assessment-and-consulting/courses/1038-iam-permission-review.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R148](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) |
| [1039 — Kubernetes Security Audit](module-082-security-assessment-and-consulting/courses/1039-kubernetes-security-audit.md) | [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R148](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [P22](https://github.com/aquasecurity/kube-bench) · [P23](https://github.com/madhuakula/kubernetes-goat) |
| [1040 — Application Security Review](module-082-security-assessment-and-consulting/courses/1040-application-security-review.md) | [R148](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [R041](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) · [R033](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) · [P05](https://owasp.org/projects/cheat-sheet-series) |
| [1041 — AI Application Security Review](module-082-security-assessment-and-consulting/courses/1041-ai-application-security-review.md) | [R148](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [R041](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) · [R033](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) · [P05](https://owasp.org/projects/cheat-sheet-series) |
| [1042 — Security Control Validation](module-082-security-assessment-and-consulting/courses/1042-security-control-validation.md) | [R148](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [R041](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) · [R033](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) |
| [1043 — Security Gap Analysis](module-082-security-assessment-and-consulting/courses/1043-security-gap-analysis.md) | [R148](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [R041](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) · [R033](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) |
| [1044 — Remediation Planning](module-082-security-assessment-and-consulting/courses/1044-remediation-planning.md) | [R148](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [R041](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) · [R033](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) |
| [1045 — Professional Security Assessment Reporting](module-082-security-assessment-and-consulting/courses/1045-professional-security-assessment-reporting.md) | [R148](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) · [R041](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) · [R033](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) |

### Module 083 — Enterprise AI Security Operations

[Ouvrir le module](module-083-enterprise-ai-security-operations/README.md) · 10 cours planifiés

**Commencer par :** [R109 · MITRE ATLAS](https://atlas.mitre.org/) · [R118 · OWASP Artificial Intelligence Security Verification Standard](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R109 · MITRE ATLAS](https://atlas.mitre.org/) | Référence principale · Référence | Libre / EN | Menaces et tactiques visant les systèmes IA. |
| [R118 · OWASP Artificial Intelligence Security Verification Standard](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) | Référence principale · Standard en développement / référence | Libre / EN | Exigences de vérification; vérifier état et version. |
| [R122 · Promptfoo LLM Red Teaming](https://www.promptfoo.dev/docs/red-team/) | Référence principale · Documentation | Libre / options payantes possibles / EN | Tests de régression et évaluation des risques dans lab autorisé. |
| [R120 · Microsoft PyRIT](https://microsoft.github.io/PyRIT/) | Référence principale · Documentation | Libre / EN | Évaluations de sûreté et sécurité IA sur modèles autorisés. |
| [R076 · OpenTelemetry](https://opentelemetry.io/fr/docs/) | Référence principale · Documentation | Libre / FR/EN | Traces, métriques et logs. |
| [X30 · NIST Incident Response](https://csrc.nist.gov/Projects/incident-response) | Référence principale · Référentiel | Lecture généralement libre; services/examens éventuels payants / EN | Incident response publications |
| [P34 · MIT AI Risk Repository](https://airisk.mit.edu/risks) | Complément · Taxonomie et recherche | À vérifier / Vérifier langue / traduction | Classer les risques IA et structurer un registre de risques |
| [P33 · AI Incident Database](https://incidentdatabase.ai/) | Complément · Base d'incidents | À vérifier / Vérifier langue / traduction | Analyser les défaillances documentées et proposer des mesures de prévention |
| [M43 · OWASP AI Testing Guide](https://owasp.org/projects/ai-testing-guide?tab=main) | Complément · Additional module reference — Guide | À vérifier / Vérifier langue / traduction | Concevoir des tests autorisés et documenter leur périmètre. Accès et version à vérifier. |
| [M65 · NIST TEVV-Athlon Framework](https://www.nist.gov/artificial-intelligence/ai-research/tevv-athlon-framework-evaluating-ai-systems) | Complément · Additional module reference — Recherche / programme | À vérifier / Vérifier langue / traduction | Tests, évaluations et validation des systèmes IA. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [1046 — Enterprise AI Asset Inventory](module-083-enterprise-ai-security-operations/courses/1046-enterprise-ai-asset-inventory.md) | [R109](https://atlas.mitre.org/) · [R118](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) · [R122](https://www.promptfoo.dev/docs/red-team/) |
| [1047 — Shadow AI Discovery](module-083-enterprise-ai-security-operations/courses/1047-shadow-ai-discovery.md) | [R109](https://atlas.mitre.org/) · [R118](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) · [R122](https://www.promptfoo.dev/docs/red-team/) |
| [1048 — AI Application Risk Classification](module-083-enterprise-ai-security-operations/courses/1048-ai-application-risk-classification.md) | [R109](https://atlas.mitre.org/) · [R118](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) · [R122](https://www.promptfoo.dev/docs/red-team/) |
| [1049 — AI Vendor Security Assessment](module-083-enterprise-ai-security-operations/courses/1049-ai-vendor-security-assessment.md) | [R109](https://atlas.mitre.org/) · [R118](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) · [R122](https://www.promptfoo.dev/docs/red-team/) |
| [1050 — AI Model Risk Assessment](module-083-enterprise-ai-security-operations/courses/1050-ai-model-risk-assessment.md) | [R109](https://atlas.mitre.org/) · [R118](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) · [R122](https://www.promptfoo.dev/docs/red-team/) · [P34](https://airisk.mit.edu/risks) |
| [1051 — AI Data Loss Prevention](module-083-enterprise-ai-security-operations/courses/1051-ai-data-loss-prevention.md) | [R109](https://atlas.mitre.org/) · [R118](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) · [R122](https://www.promptfoo.dev/docs/red-team/) |
| [1052 — AI Security Incident Triage](module-083-enterprise-ai-security-operations/courses/1052-ai-security-incident-triage.md) | [R109](https://atlas.mitre.org/) · [R118](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) · [R122](https://www.promptfoo.dev/docs/red-team/) · [P33](https://incidentdatabase.ai/) |
| [1053 — AI Agent Activity Auditing](module-083-enterprise-ai-security-operations/courses/1053-ai-agent-activity-auditing.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) · [R109](https://atlas.mitre.org/) |
| [1054 — AI Security Metrics](module-083-enterprise-ai-security-operations/courses/1054-ai-security-metrics.md) | [R109](https://atlas.mitre.org/) · [R118](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) · [R122](https://www.promptfoo.dev/docs/red-team/) |
| [1055 — AI Security Operations Center](module-083-enterprise-ai-security-operations/courses/1055-ai-security-operations-center.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R109](https://atlas.mitre.org/) |

## Preuve de compétence à produire

LAB-08 : rapport d’alerte fictive, règle de détection, analyse et remédiation.

[Catalogue des laboratoires et projets](../../resources/CLOUD-AI-SECURITY-PRACTICAL-LABS-AND-PROJECTS.md)

- [ ] J’ai étudié les ressources prioritaires pertinentes.
- [ ] Je peux expliquer les concepts sans recopier le cours.
- [ ] J’ai réalisé un exercice personnel ou une étude de cas documentée.
- [ ] J’ai vérifié les résultats, les limites et les risques de l’exercice.
- [ ] J’ai supprimé les secrets et données privées avant publication.

**Périmètre :** extraction et réorganisation des index de ressources disponibles (versions enrichies du 18 décembre 2026). La structure des dossiers et les chemins de leçons ont été vérifiés sur la copie de travail, pas sur l’intégralité de la version distante actuelle. Cette page n’écrase aucun cours ni index existant.
