# Niveau 06 — Cloud & AI Security Architecture — Learning Resources

**5 modules · 86 cours · 79 identifiants de ressources dans ce niveau**

[Retour au niveau](./README.md) · [Index des ressources de tous les niveaux](../RESOURCES-INDEX.md) · [Curriculum complet](../../CURRICULUM.md)

[Catalogue par module](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-MODULE.md) · [Catalogue par leçon](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-LESSON.md)

## Objectif du niveau

Concevoir des architectures cloud et IA en tenant compte des risques, contrôles et contraintes.

## Comment apprendre

1. Choisis le module dans son ordre de progression. Commence par les deux références prioritaires; ne cherche pas à lire tout le catalogue.
2. Ouvre la fiche de la leçon et utilise les références spécifiques indiquées. Les compléments sont à consulter selon le besoin.
3. Fais des notes courtes, un schéma, un exercice et un test de rappel actif. Documente seulement le travail effectivement réalisé.
4. Les ressources sont des points de départ, pas des correspondances page à page ni des certifications acquises. Les contenus, langues, tarifs et conditions d’accès peuvent évoluer.
5. Pour les laboratoires, utilise uniquement des environnements autorisés et isolés, des données fictives et des budgets de test. Ne publie pas de secrets ou de données privées.

## Ressources prioritaires par module

| Module | Leçons | Commencer par |
|---|---:|---|
| [034 — Enterprise Security Architecture](module-034-enterprise-security-architecture/README.md) | 20 | [R141 · NIST Zero Trust Architecture SP 800-207](https://www.nist.gov/publications/zero-trust-architecture) · [R149 · The Open Group — TOGAF Standard](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) |
| [035 — Governance, Risk & Compliance](module-035-governance-risk-and-compliance/README.md) | 23 | [R140 · NIST Cybersecurity Framework 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143 · CSA Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix) |
| [036 — Advanced Cloud & AI Security Research](module-036-advanced-cloud-and-ai-security-research/README.md) | 17 | [R136 · USENIX Security Proceedings / conference](https://www.usenix.org/conference/usenixsecurity26) · [R137 · NeurIPS Proceedings](https://proceedings.neurips.cc/) |
| [037 — AI for Cybersecurity](module-037-ai-for-cybersecurity/README.md) | 13 | [R032 · MITRE ATT&CK](https://attack.mitre.org/) · [R034 · Sigma — Detection Rules](https://sigmahq.io/docs/basics/rules.html) |
| [038 — Security Leadership & Engineering Management](module-038-security-leadership-and-engineering-management/README.md) | 13 | [R154 · Staff Engineer — Will Larson](https://staffeng.com/book/) · [R155 · The Staff Engineer's Path — Tanya Reilly](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) |

## Ressources détaillées par module

### Module 034 — Enterprise Security Architecture

[Ouvrir le module](module-034-enterprise-security-architecture/README.md) · 20 cours planifiés

**Commencer par :** [R141 · NIST Zero Trust Architecture SP 800-207](https://www.nist.gov/publications/zero-trust-architecture) · [R149 · The Open Group — TOGAF Standard](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R141 · NIST Zero Trust Architecture SP 800-207](https://www.nist.gov/publications/zero-trust-architecture) | Référence principale · Standard de référence | Libre / EN | Architecture Zero Trust et décisions d'accès. |
| [R149 · The Open Group — TOGAF Standard](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) | Référence principale · Référence | Documentation publique / accès et formation variables / EN | Méthode d'architecture entreprise. |
| [R150 · SABSA Executive Summary](https://sabsa.org/sabsa-executive-summary/) | Référence principale · Référence | Libre pour résumé / EN | Architecture sécurité orientée business. |
| [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) | Référence principale · Framework | Libre / EN | Objectifs de sécurité pour architectures AWS. |
| [R056 · Microsoft Learn — Azure architecture sécurisée](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) | Référence principale · Cours | Libre pour supports en ligne / EN | Conception d'infrastructures sécurisées. |
| [R061 · Google Cloud Well-Architected — Security](https://docs.cloud.google.com/architecture/framework/security) | Référence principale · Framework | Libre / EN | Sécurité, confidentialité et conformité. |
| [P07 · NIST NCCoE](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) | Complément · Guides et projets | À vérifier / Vérifier langue / traduction | Étudier des architectures de référence et pratiques de cybersécurité |
| [P02 · CISA Secure by Design Pledge](https://www.cisa.gov/sites/default/files/2024-05/CISA%20Secure%20by%20Design%20Pledge_508c.pdf#page=1) | Complément · Guide institutionnel | À vérifier / Vérifier langue / traduction | Étudier les principes de conception sécurisée des produits |
| [P06 · OWASP Threat Dragon](https://github.com/owasp/threat-dragon) | Complément · Outil open source | À vérifier / Vérifier langue / traduction | Modéliser les flux, actifs, frontières de confiance et menaces |
| [LAB-R42 · Architecture Decision Record templates](https://adr.github.io/adr-templates/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Document architectural decisions, alternatives, constraints and residual risks. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0520 — Enterprise Architecture](module-034-enterprise-security-architecture/courses/0520-enterprise-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0521 — Security Architecture Principles](module-034-enterprise-security-architecture/courses/0521-security-architecture-principles.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) · [P02](https://www.cisa.gov/sites/default/files/2024-05/CISA%20Secure%20by%20Design%20Pledge_508c.pdf#page=1) · [P07](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) |
| [0522 — Enterprise Cloud Architecture](module-034-enterprise-security-architecture/courses/0522-enterprise-cloud-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0523 — Enterprise AI Architecture](module-034-enterprise-security-architecture/courses/0523-enterprise-ai-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0524 — Multi-Cloud Security Architecture](module-034-enterprise-security-architecture/courses/0524-multi-cloud-security-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) · [P07](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) |
| [0525 — Hybrid Cloud Security Architecture](module-034-enterprise-security-architecture/courses/0525-hybrid-cloud-security-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) · [P07](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) |
| [0526 — Zero Trust Architecture](module-034-enterprise-security-architecture/courses/0526-zero-trust-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R127](https://spiffe.io/docs/latest/spire-about/) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) |
| [0527 — Identity-Centric Security Architecture](module-034-enterprise-security-architecture/courses/0527-identity-centric-security-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0528 — Data-Centric Security Architecture](module-034-enterprise-security-architecture/courses/0528-data-centric-security-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0529 — Secure Network Architecture](module-034-enterprise-security-architecture/courses/0529-secure-network-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0530 — Secure API Architecture](module-034-enterprise-security-architecture/courses/0530-secure-api-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0531 — Secure Microservices Architecture](module-034-enterprise-security-architecture/courses/0531-secure-microservices-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0532 — Distributed Systems Security](module-034-enterprise-security-architecture/courses/0532-distributed-systems-security.md) | [X02](https://pdos.csail.mit.edu/6.5840/) · [R099](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) · [R141](https://www.nist.gov/publications/zero-trust-architecture) |
| [0533 — Security Architecture Patterns](module-034-enterprise-security-architecture/courses/0533-security-architecture-patterns.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) · [P07](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) |
| [0534 — Security Reference Architecture](module-034-enterprise-security-architecture/courses/0534-security-reference-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) · [P07](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) |
| [0535 — Security Design Review](module-034-enterprise-security-architecture/courses/0535-security-design-review.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0536 — Architecture Risk Assessment](module-034-enterprise-security-architecture/courses/0536-architecture-risk-assessment.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0537 — Security Technical Strategy](module-034-enterprise-security-architecture/courses/0537-security-technical-strategy.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) |
| [0538 — TOGAF Fundamentals](module-034-enterprise-security-architecture/courses/0538-togaf-fundamentals.md) | [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R150](https://sabsa.org/sabsa-executive-summary/) · [R141](https://www.nist.gov/publications/zero-trust-architecture) |
| [0539 — SABSA Security Architecture](module-034-enterprise-security-architecture/courses/0539-sabsa-security-architecture.md) | [R150](https://sabsa.org/sabsa-executive-summary/) · [R149](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard) · [R141](https://www.nist.gov/publications/zero-trust-architecture) |

### Module 035 — Governance, Risk & Compliance

[Ouvrir le module](module-035-governance-risk-and-compliance/README.md) · 23 cours planifiés

**Commencer par :** [R140 · NIST Cybersecurity Framework 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143 · CSA Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R140 · NIST Cybersecurity Framework 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) | Référence principale · Framework | Libre / EN | Gouverner, identifier, protéger, détecter, répondre et récupérer. |
| [R143 · CSA Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix) | Référence principale · Framework | Libre pour ressources publiques / EN | Cartographie des contrôles cloud. |
| [R144 · ISO/IEC 27001](https://www.iso.org/fr/standard/27001) | Référence principale · Standard | Notice accessible / texte généralement payant / FR/EN | Système de management de la sécurité. |
| [R145 · ISO/IEC 42001](https://www.iso.org/standard/42001) | Référence principale · Standard | Notice accessible / texte généralement payant / EN | Système de management de l'IA. |
| [R148 · ANSSI EBIOS Risk Manager](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/) | Référence principale · Méthode | Libre / FR | Analyse de risques, scénarios et traitement. |
| [X31 · NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) | Référence principale · Référentiel | Lecture généralement libre; services/examens éventuels payants / EN | Security and privacy controls |
| [P34 · MIT AI Risk Repository](https://airisk.mit.edu/risks) | Complément · Taxonomie et recherche | À vérifier / Vérifier langue / traduction | Classer les risques IA et structurer un registre de risques |
| [P33 · AI Incident Database](https://incidentdatabase.ai/) | Complément · Base d'incidents | À vérifier / Vérifier langue / traduction | Analyser les défaillances documentées et proposer des mesures de prévention |
| [P36 · CSA AI Controls Matrix](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix-v1-1) | Complément · Référentiel | À vérifier / Vérifier langue / traduction | Établir une matrice de contrôles de sécurité et de gouvernance IA |
| [M44 · NIST AI RMF — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) | Complément · Additional module reference — Référentiel | À vérifier / Vérifier langue / traduction | Gestion des risques spécifiques à l'IA générative. Accès et version à vérifier. |
| [M45 · NIST Cybersecurity Supply Chain Risk Management](https://csrc.nist.gov/Projects/cyber-supply-chain-risk-management) | Complément · Additional module reference — Référentiel | À vérifier / Vérifier langue / traduction | Risques de chaîne d'approvisionnement et tiers. Accès et version à vérifier. |
| [M66 · NIST SP 800-161 Rev. 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) | Complément · Additional module reference — Référentiel | À vérifier / Vérifier langue / traduction | Gestion du risque cyber de chaîne d'approvisionnement. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0540 — Governance, Risk and Compliance (GRC)](module-035-governance-risk-and-compliance/courses/0540-governance-risk-and-compliance-grc.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0541 — Enterprise Risk Management](module-035-governance-risk-and-compliance/courses/0541-enterprise-risk-management.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0542 — ISO 27001](module-035-governance-risk-and-compliance/courses/0542-iso-27001.md) | [R144](https://www.iso.org/fr/standard/27001) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) |
| [0543 — ISO 27002](module-035-governance-risk-and-compliance/courses/0543-iso-27002.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0544 — ISO 27017](module-035-governance-risk-and-compliance/courses/0544-iso-27017.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0545 — ISO 27018](module-035-governance-risk-and-compliance/courses/0545-iso-27018.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0546 — ISO 27701](module-035-governance-risk-and-compliance/courses/0546-iso-27701.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0547 — ISO 42001](module-035-governance-risk-and-compliance/courses/0547-iso-42001.md) | [R145](https://www.iso.org/standard/42001) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) |
| [0548 — ISO 23894](module-035-governance-risk-and-compliance/courses/0548-iso-23894.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0549 — NIST Cybersecurity Framework](module-035-governance-risk-and-compliance/courses/0549-nist-cybersecurity-framework.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [X31](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) |
| [0550 — NIST AI Risk Management Framework](module-035-governance-risk-and-compliance/courses/0550-nist-ai-risk-management-framework.md) | [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [P33](https://incidentdatabase.ai/) · [P34](https://airisk.mit.edu/risks) |
| [0551 — NIST SP 800-53](module-035-governance-risk-and-compliance/courses/0551-nist-sp-800-53.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0552 — CIS Controls](module-035-governance-risk-and-compliance/courses/0552-cis-controls.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0553 — CIS Cloud Benchmarks](module-035-governance-risk-and-compliance/courses/0553-cis-cloud-benchmarks.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0554 — SOC 2](module-035-governance-risk-and-compliance/courses/0554-soc-2.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0555 — GDPR](module-035-governance-risk-and-compliance/courses/0555-gdpr.md) | [X12](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/application-gdpr_en) · [X13](https://www.nist.gov/privacy-framework/privacy-framework) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) |
| [0556 — EU AI Act](module-035-governance-risk-and-compliance/courses/0556-eu-ai-act.md) | [R147](https://digital-strategy.ec.europa.eu/en/policies/ai-act-governance-and-enforcement) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) |
| [0557 — NIS2](module-035-governance-risk-and-compliance/courses/0557-nis2.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0558 — Cloud Security Alliance CCM](module-035-governance-risk-and-compliance/courses/0558-cloud-security-alliance-ccm.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0559 — Third-Party Risk Management](module-035-governance-risk-and-compliance/courses/0559-third-party-risk-management.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0560 — AI Governance](module-035-governance-risk-and-compliance/courses/0560-ai-governance.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) · [P34](https://airisk.mit.edu/risks) · [P36](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix-v1-1) |
| [0561 — AI Regulatory Compliance](module-035-governance-risk-and-compliance/courses/0561-ai-regulatory-compliance.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |
| [0562 — Security Audit Management](module-035-governance-risk-and-compliance/courses/0562-security-audit-management.md) | [R140](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20) · [R143](https://cloudsecurityalliance.org/research/cloud-controls-matrix) · [R144](https://www.iso.org/fr/standard/27001) |

### Module 036 — Advanced Cloud & AI Security Research

[Ouvrir le module](module-036-advanced-cloud-and-ai-security-research/README.md) · 17 cours planifiés

**Commencer par :** [R136 · USENIX Security Proceedings / conference](https://www.usenix.org/conference/usenixsecurity26) · [R137 · NeurIPS Proceedings](https://proceedings.neurips.cc/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R136 · USENIX Security Proceedings / conference](https://www.usenix.org/conference/usenixsecurity26) | Référence principale · Recherche/conference | Libre pour supports publics / EN | Articles scientifiques, sécurité systèmes et IA. |
| [R137 · NeurIPS Proceedings](https://proceedings.neurips.cc/) | Référence principale · Recherche | Libre / EN | Articles et recherche ML. |
| [R111 · NIST AI 100-2e2025](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) | Référence principale · Rapport | Libre / EN | Taxonomie adversarial ML; version finale 2025, consulter versions plus récentes. |
| [R135 · RobustBench](https://robustbench.github.io/) | Référence principale · Benchmark | Libre / EN | Évaluation reproductible de robustesse ML. |
| [X33 · NeurIPS Paper Checklist](https://neurips.cc/public/guides/PaperChecklist) | Référence principale · Guide recherche | Lecture généralement libre; services/examens éventuels payants / EN | Evidence and reproducibility |
| [X05 · ARENA AI Safety Curriculum](https://www.arena.education/curriculum) | Référence principale · Cours et exercices | Lecture généralement libre; services/examens éventuels payants / EN | Interpretability and alignment |
| [P41 · Semantic Scholar](https://webflow.semanticscholar.org/about) | Complément · Moteur scientifique | À vérifier / Vérifier langue / traduction | Rechercher des articles et leurs citations, puis vérifier les sources primaires |
| [LAB-R36 · DVC](https://doc.dvc.org/start) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Version synthetic datasets and experiment artifacts without including confidential files. |
| [P42 · Google Security Research](https://google.github.io/security-research/) | Complément · Dépôt de recherche | À vérifier / Vérifier langue / traduction | Lire les publications et apprendre à documenter des problèmes de sécurité en laboratoire |
| [M39 · USENIX Security 2027 — Call for Artifacts](https://www.usenix.org/conference/usenixsecurity27/call-for-artifacts) | Complément · Additional module reference — Guide recherche | À vérifier / Vérifier langue / traduction | Préparer des artefacts de recherche vérifiables; règles spécifiques à cette édition. Accès et version à vérifier. |
| [M65 · NIST TEVV-Athlon Framework](https://www.nist.gov/artificial-intelligence/ai-research/tevv-athlon-framework-evaluating-ai-systems) | Complément · Additional module reference — Recherche / programme | À vérifier / Vérifier langue / traduction | Tests, évaluations et validation des systèmes IA. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0563 — Advanced Cryptography](module-036-advanced-cloud-and-ai-security-research/courses/0563-advanced-cryptography.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R136](https://www.usenix.org/conference/usenixsecurity26) |
| [0564 — Post-Quantum Cryptography](module-036-advanced-cloud-and-ai-security-research/courses/0564-post-quantum-cryptography.md) | [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R136](https://www.usenix.org/conference/usenixsecurity26) |
| [0565 — Confidential Computing](module-036-advanced-cloud-and-ai-security-research/courses/0565-confidential-computing.md) | [R128](https://confidentialcomputing.io/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R136](https://www.usenix.org/conference/usenixsecurity26) |
| [0566 — Trusted Execution Environments](module-036-advanced-cloud-and-ai-security-research/courses/0566-trusted-execution-environments.md) | [R128](https://confidentialcomputing.io/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R136](https://www.usenix.org/conference/usenixsecurity26) |
| [0567 — Hardware Security Modules](module-036-advanced-cloud-and-ai-security-research/courses/0567-hardware-security-modules.md) | [R136](https://www.usenix.org/conference/usenixsecurity26) · [R137](https://proceedings.neurips.cc/) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) |
| [0568 — GPU Hardware Security](module-036-advanced-cloud-and-ai-security-research/courses/0568-gpu-hardware-security.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R136](https://www.usenix.org/conference/usenixsecurity26) |
| [0569 — AI Infrastructure Isolation](module-036-advanced-cloud-and-ai-security-research/courses/0569-ai-infrastructure-isolation.md) | [R136](https://www.usenix.org/conference/usenixsecurity26) · [R137](https://proceedings.neurips.cc/) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) |
| [0570 — Formal Verification](module-036-advanced-cloud-and-ai-security-research/courses/0570-formal-verification.md) | [R130](https://www.learntla.com/) · [X38](https://microsoft.github.io/z3guide/docs/logic/intro/) · [R136](https://www.usenix.org/conference/usenixsecurity26) |
| [0571 — Automated Security Reasoning](module-036-advanced-cloud-and-ai-security-research/courses/0571-automated-security-reasoning.md) | [R136](https://www.usenix.org/conference/usenixsecurity26) · [R137](https://proceedings.neurips.cc/) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) |
| [0572 — Privacy-Enhancing Technologies](module-036-advanced-cloud-and-ai-security-research/courses/0572-privacy-enhancing-technologies.md) | [R136](https://www.usenix.org/conference/usenixsecurity26) · [R137](https://proceedings.neurips.cc/) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) |
| [0573 — Advanced AI Robustness](module-036-advanced-cloud-and-ai-security-research/courses/0573-advanced-ai-robustness.md) | [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) · [R135](https://robustbench.github.io/) · [R136](https://www.usenix.org/conference/usenixsecurity26) |
| [0574 — AI Alignment & Safety](module-036-advanced-cloud-and-ai-security-research/courses/0574-ai-alignment-and-safety.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R136](https://www.usenix.org/conference/usenixsecurity26) |
| [0575 — AI Interpretability](module-036-advanced-cloud-and-ai-security-research/courses/0575-ai-interpretability.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R136](https://www.usenix.org/conference/usenixsecurity26) |
| [0576 — AI Security Research Methodology](module-036-advanced-cloud-and-ai-security-research/courses/0576-ai-security-research-methodology.md) | [X33](https://neurips.cc/public/guides/PaperChecklist) · [X47](https://sigsim.acm.org/conf/pads/2021/reproducibility.htm) · [R136](https://www.usenix.org/conference/usenixsecurity26) · [P41](https://webflow.semanticscholar.org/about) |
| [0577 — Scientific Paper Analysis](module-036-advanced-cloud-and-ai-security-research/courses/0577-scientific-paper-analysis.md) | [R136](https://www.usenix.org/conference/usenixsecurity26) · [R137](https://proceedings.neurips.cc/) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) |
| [0578 — Security Research Reproducibility](module-036-advanced-cloud-and-ai-security-research/courses/0578-security-research-reproducibility.md) | [X33](https://neurips.cc/public/guides/PaperChecklist) · [X47](https://sigsim.acm.org/conf/pads/2021/reproducibility.htm) · [R136](https://www.usenix.org/conference/usenixsecurity26) · [P41](https://webflow.semanticscholar.org/about) · [LAB-R36](https://doc.dvc.org/start) |
| [0579 — Open Source Security Research](module-036-advanced-cloud-and-ai-security-research/courses/0579-open-source-security-research.md) | [X23](https://opensource.guide/) · [R070](https://openssf.org/training/) · [R136](https://www.usenix.org/conference/usenixsecurity26) · [P42](https://google.github.io/security-research/) |

### Module 037 — AI for Cybersecurity

[Ouvrir le module](module-037-ai-for-cybersecurity/README.md) · 13 cours planifiés

**Commencer par :** [R032 · MITRE ATT&CK](https://attack.mitre.org/) · [R034 · Sigma — Detection Rules](https://sigmahq.io/docs/basics/rules.html)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R032 · MITRE ATT&CK](https://attack.mitre.org/) | Référence principale · Référence | Libre / EN | Techniques adverses et objectifs de détection. |
| [R034 · Sigma — Detection Rules](https://sigmahq.io/docs/basics/rules.html) | Référence principale · Documentation | Libre / EN | Écriture et validation de règles de détection. |
| [R042 · Wazuh Getting Started](https://documentation.wazuh.com/current/getting-started/) | Référence principale · Documentation/lab | Libre / EN | Collecte et analyse de télémétrie de sécurité en lab. |
| [X54 · Microsoft Security Copilot overview](https://learn.microsoft.com/copilot/security/microsoft-security-copilot) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Security AI assistant |
| [R089 · Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) | Référence principale · Cours | Libre / EN | Régression, classification, métriques et ML. |
| [R109 · MITRE ATLAS](https://atlas.mitre.org/) | Référence principale · Référence | Libre / EN | Menaces et tactiques visant les systèmes IA. |
| [P29 · OTRF Security Datasets](https://github.com/OTRF/Security-Datasets) | Complément · Jeux de données | À vérifier / Vérifier langue / traduction | Concevoir et tester des règles de détection avec des logs d'exercice |
| [P27 · Security Onion](https://docs.securityonion.net/en/3/main/introduction/) | Complément · Documentation / outil | À vérifier / Vérifier langue / traduction | Étudier la surveillance réseau et la recherche d'événements sur des captures autorisées |
| [P40 · ENISA Threat Landscape](https://op.europa.eu/en/publication-detail/-/publication/49be0415-e949-11f1-b745-01aa75ed71a1/language-en) | Complément · Rapport institutionnel | À vérifier / Vérifier langue / traduction | Analyser les risques et menaces à l'échelle européenne |
| [P09 · CISA KEV data mirror](https://github.com/CISAGov/kev-data) | Complément · Données officielles sur GitHub | À vérifier / Vérifier langue / traduction | Prioriser les vulnérabilités dans un inventaire fictif selon les preuves d'exploitation et le contexte |
| [P11 · FIRST CVSS v4.0](https://www.first.org/cvss/specification-document) | Complément · Spécification | À vérifier / Vérifier langue / traduction | Apprendre à évaluer la gravité sans la confondre avec le risque métier |
| [LAB-R23 · OSSEM](https://github.com/OTRF/OSSEM) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Review security-event metadata and relate logs to a detection specification. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0580 — Artificial Intelligence for Cyber Defense](module-037-ai-for-cybersecurity/courses/0580-artificial-intelligence-for-cyber-defense.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) |
| [0581 — Machine Learning for Threat Detection](module-037-ai-for-cybersecurity/courses/0581-machine-learning-for-threat-detection.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) · [P29](https://github.com/OTRF/Security-Datasets) |
| [0582 — AI-Powered Anomaly Detection](module-037-ai-for-cybersecurity/courses/0582-ai-powered-anomaly-detection.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) |
| [0583 — AI for Malware Classification](module-037-ai-for-cybersecurity/courses/0583-ai-for-malware-classification.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) |
| [0584 — AI for Network Intrusion Detection](module-037-ai-for-cybersecurity/courses/0584-ai-for-network-intrusion-detection.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) · [P27](https://docs.securityonion.net/en/3/main/introduction/) |
| [0585 — AI for Fraud Detection](module-037-ai-for-cybersecurity/courses/0585-ai-for-fraud-detection.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) |
| [0586 — AI for Threat Intelligence](module-037-ai-for-cybersecurity/courses/0586-ai-for-threat-intelligence.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) · [P40](https://op.europa.eu/en/publication-detail/-/publication/49be0415-e949-11f1-b745-01aa75ed71a1/language-en) |
| [0587 — AI-Powered Security Operations](module-037-ai-for-cybersecurity/courses/0587-ai-powered-security-operations.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) |
| [0588 — AI for Incident Response](module-037-ai-for-cybersecurity/courses/0588-ai-for-incident-response.md) | [X30](https://csrc.nist.gov/Projects/incident-response) · [R029](https://cyberdefenders.org/blue-team-labs/) · [R032](https://attack.mitre.org/) |
| [0589 — AI for Vulnerability Prioritization](module-037-ai-for-cybersecurity/courses/0589-ai-for-vulnerability-prioritization.md) | [X15](https://www.first.org/epss/faq) · [X32](https://www.cisecurity.org/cis-benchmarks) · [R032](https://attack.mitre.org/) · [P09](https://github.com/CISAGov/kev-data) · [P11](https://www.first.org/cvss/specification-document) |
| [0590 — Secure SOC Copilot Development](module-037-ai-for-cybersecurity/courses/0590-secure-soc-copilot-development.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) |
| [0591 — Autonomous Cyber Defense Architecture](module-037-ai-for-cybersecurity/courses/0591-autonomous-cyber-defense-architecture.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) |
| [0592 — AI Security Automation Platforms](module-037-ai-for-cybersecurity/courses/0592-ai-security-automation-platforms.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R042](https://documentation.wazuh.com/current/getting-started/) |

### Module 038 — Security Leadership & Engineering Management

[Ouvrir le module](module-038-security-leadership-and-engineering-management/README.md) · 13 cours planifiés

**Commencer par :** [R154 · Staff Engineer — Will Larson](https://staffeng.com/book/) · [R155 · The Staff Engineer's Path — Tanya Reilly](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R154 · Staff Engineer — Will Larson](https://staffeng.com/book/) | Référence principale · Livre / articles | Commercial / articles libres / EN | Leadership technique sans management hiérarchique. |
| [R155 · The Staff Engineer's Path — Tanya Reilly](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) | Référence principale · Livre | Commercial / EN | Influence, alignement et projets transverses. |
| [R156 · The Manager's Path — Camille Fournier](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) | Référence principale · Livre | Commercial / EN | Coordination d'équipes et responsabilités de management. |
| [R081 · Google SRE Books](https://sre.google/books/) | Référence principale · Livres | Libre en ligne / EN | Fiabilité, SLO, incidents et exploitation. |
| [R150 · SABSA Executive Summary](https://sabsa.org/sabsa-executive-summary/) | Référence principale · Référence | Libre pour résumé / EN | Architecture sécurité orientée business. |
| [LAB-R43 · GitHub issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Standardize learning tasks and reproducible bug reports. |
| [LAB-R41 · Mermaid](https://mermaid.js.org/intro/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Draw architecture, data flows and trust boundaries in Markdown. |
| [M30 · Staff Engineer — Leadership beyond the management track](https://staffeng.com/guides/) | Complément · Additional module reference — Guides | À vérifier / Vérifier langue / traduction | Leadership technique et développement de la carrière. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0593 — Security Engineering Management](module-038-security-leadership-and-engineering-management/courses/0593-security-engineering-management.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) |
| [0594 — Security Program Management](module-038-security-leadership-and-engineering-management/courses/0594-security-program-management.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) |
| [0595 — Security Project Management](module-038-security-leadership-and-engineering-management/courses/0595-security-project-management.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) · [LAB-R43](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository) |
| [0596 — Security Budget Management](module-038-security-leadership-and-engineering-management/courses/0596-security-budget-management.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) |
| [0597 — Security KPIs & KRIs](module-038-security-leadership-and-engineering-management/courses/0597-security-kpis-and-kris.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) |
| [0598 — Security Consulting](module-038-security-leadership-and-engineering-management/courses/0598-security-consulting.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) |
| [0599 — Technical Documentation](module-038-security-leadership-and-engineering-management/courses/0599-technical-documentation.md) | [X21](https://developers.google.com/tech-writing) · [R153](https://www.oreilly.com/library/view/fundamentals-of-software/9781098175504/) · [R154](https://staffeng.com/book/) · [LAB-R41](https://mermaid.js.org/intro/) |
| [0600 — Executive Security Communication](module-038-security-leadership-and-engineering-management/courses/0600-executive-security-communication.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) |
| [0601 — Security Business Strategy](module-038-security-leadership-and-engineering-management/courses/0601-security-business-strategy.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) |
| [0602 — Security Product Management](module-038-security-leadership-and-engineering-management/courses/0602-security-product-management.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) |
| [0603 — Security Entrepreneurship](module-038-security-leadership-and-engineering-management/courses/0603-security-entrepreneurship.md) | [X27](https://www.startupschool.org/) · [R151](https://www.fairinstitute.org/frequently-asked-questions) · [R154](https://staffeng.com/book/) |
| [0604 — Cyber Crisis Management](module-038-security-leadership-and-engineering-management/courses/0604-cyber-crisis-management.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) |
| [0605 — Chief Information Security Officer Fundamentals](module-038-security-leadership-and-engineering-management/courses/0605-chief-information-security-officer-fundamentals.md) | [R154](https://staffeng.com/book/) · [R155](https://www.oreilly.com/library/view/thestaffengineers/9781098118723/) · [R156](https://www.oreilly.com/library/view/the-managers-path/9781491973882/) |

## Preuve de compétence à produire

LAB-12 : architecture fictive, diagrammes, threat model et décisions documentées.

[Catalogue des laboratoires et projets](../../resources/CLOUD-AI-SECURITY-PRACTICAL-LABS-AND-PROJECTS.md)

- [ ] J’ai étudié les ressources prioritaires pertinentes.
- [ ] Je peux expliquer les concepts sans recopier le cours.
- [ ] J’ai réalisé un exercice personnel ou une étude de cas documentée.
- [ ] J’ai vérifié les résultats, les limites et les risques de l’exercice.
- [ ] J’ai supprimé les secrets et données privées avant publication.

**Périmètre :** extraction et réorganisation des index de ressources disponibles (versions enrichies du 18 décembre 2026). La structure des dossiers et les chemins de leçons ont été vérifiés sur la copie de travail, pas sur l’intégralité de la version distante actuelle. Cette page n’écrase aucun cours ni index existant.
