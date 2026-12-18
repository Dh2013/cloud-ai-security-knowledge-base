# Niveau 03 — Cloud Security & DevSecOps — Learning Resources

**8 modules · 131 cours · 112 identifiants de ressources dans ce niveau**

[Retour au niveau](./README.md) · [Index des ressources de tous les niveaux](../RESOURCES-INDEX.md) · [Curriculum complet](../../CURRICULUM.md)

[Catalogue par module](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-MODULE.md) · [Catalogue par leçon](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-LESSON.md)

## Objectif du niveau

Apprendre à sécuriser les configurations cloud, les identités, les conteneurs et les pipelines.

## Comment apprendre

1. Choisis le module dans son ordre de progression. Commence par les deux références prioritaires; ne cherche pas à lire tout le catalogue.
2. Ouvre la fiche de la leçon et utilise les références spécifiques indiquées. Les compléments sont à consulter selon le besoin.
3. Fais des notes courtes, un schéma, un exercice et un test de rappel actif. Documente seulement le travail effectivement réalisé.
4. Les ressources sont des points de départ, pas des correspondances page à page ni des certifications acquises. Les contenus, langues, tarifs et conditions d’accès peuvent évoluer.
5. Pour les laboratoires, utilise uniquement des environnements autorisés et isolés, des données fictives et des budgets de test. Ne publie pas de secrets ou de données privées.

## Ressources prioritaires par module

| Module | Leçons | Commencer par |
|---|---:|---|
| [011 — Cloud Security Fundamentals](module-011-cloud-security-fundamentals/README.md) | 16 | [R063 · Practical Cloud Security — Chris Dotson](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) |
| [012 — Identity & Access Security](module-012-identity-and-access-security/README.md) | 17 | [R141 · NIST Zero Trust Architecture SP 800-207](https://www.nist.gov/publications/zero-trust-architecture) · [R050 · AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| [013 — AWS Security](module-013-aws-security/README.md) | 17 | [R049 · AWS Security Workshops](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [R050 · AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| [014 — Azure Security](module-014-azure-security/README.md) | 15 | [R055 · Microsoft Learn — Azure network security](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [R056 · Microsoft Learn — Azure architecture sécurisée](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) |
| [015 — Google Cloud Security](module-015-google-cloud-security/README.md) | 11 | [R060 · Google Cloud Networking and Security Courses](https://cloud.google.com/learn/training/networking-security) · [R061 · Google Cloud Well-Architected — Security](https://docs.cloud.google.com/architecture/framework/security) |
| [016 — Container & Kubernetes Security](module-016-container-and-kubernetes-security/README.md) | 18 | [R064 · Docker Get Started](https://docs.docker.com/get-started) · [R065 · Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) |
| [017 — DevSecOps & Software Supply Chain Security](module-017-devsecops-and-software-supply-chain-security/README.md) | 21 | [R069 · GitHub Actions Secure Use](https://docs.github.com/en/actions/reference/security/secure-use) · [R070 · OpenSSF Training](https://openssf.org/training/) |
| [018 — Cloud SOC & Incident Response](module-018-cloud-soc-and-incident-response/README.md) | 16 | [R025 · TryHackMe — SOC Level 1](https://tryhackme.com/path/outline/soclevel1) · [R028 · LetsDefend — SOC Analyst](https://letsdefend.io/soc-analyst-career) |

## Ressources détaillées par module

### Module 011 — Cloud Security Fundamentals

[Ouvrir le module](module-011-cloud-security-fundamentals/README.md) · 16 cours planifiés

**Commencer par :** [R063 · Practical Cloud Security — Chris Dotson](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R063 · Practical Cloud Security — Chris Dotson](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) | Référence principale · Livre | Commercial / EN | Sécurité Cloud appliquée. |
| [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) | Référence principale · Framework | Libre / EN | Objectifs de sécurité pour architectures AWS. |
| [R056 · Microsoft Learn — Azure architecture sécurisée](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) | Référence principale · Cours | Libre pour supports en ligne / EN | Conception d'infrastructures sécurisées. |
| [R061 · Google Cloud Well-Architected — Security](https://docs.cloud.google.com/architecture/framework/security) | Référence principale · Framework | Libre / EN | Sécurité, confidentialité et conformité. |
| [R143 · CSA Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix) | Référence principale · Framework | Libre pour ressources publiques / EN | Cartographie des contrôles cloud. |
| [P06 · OWASP Threat Dragon](https://github.com/owasp/threat-dragon) | Complément · Outil open source | À vérifier / Vérifier langue / traduction | Modéliser les flux, actifs, frontières de confiance et menaces |
| [P03 · CIS Critical Security Controls](https://www.cisecurity.org/controls) | Complément · Référentiel | À vérifier / Vérifier langue / traduction | Construire un plan de contrôles et de durcissement |
| [P07 · NIST NCCoE](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) | Complément · Guides et projets | À vérifier / Vérifier langue / traduction | Étudier des architectures de référence et pratiques de cybersécurité |
| [P01 · MITRE D3FEND](https://d3fend.mitre.org/faq/) | Complément · Référentiel défensif | À vérifier / Vérifier langue / traduction | Cartographier les mesures de défense et les contrôles techniques |
| [P09 · CISA KEV data mirror](https://github.com/CISAGov/kev-data) | Complément · Données officielles sur GitHub | À vérifier / Vérifier langue / traduction | Prioriser les vulnérabilités dans un inventaire fictif selon les preuves d'exploitation et le contexte |
| [P10 · NIST NVD](https://nvd.nist.gov/vuln) | Complément · Base de vulnérabilités | À vérifier / Vérifier langue / traduction | Consulter les fiches CVE et les métadonnées de vulnérabilités |
| [P20 · Prowler](https://github.com/prowler-cloud/prowler/blob/master/docs/user-guide/tutorials/prowler-app.mdx) | Complément · Audit de configuration | À vérifier / Vérifier langue / traduction | Étudier les évaluations de configuration de ses comptes cloud de laboratoire |
| [P21 · Cloud Custodian](https://cloudcustodian.io/docs/) | Complément · Policy as code | À vérifier / Vérifier langue / traduction | Définir des contrôles reproductibles sur un environnement sandbox |
| [P24 · Google Cloud Security Command Center — best practices](https://docs.cloud.google.com/security-command-center/docs/optimize-security-command-center?hl=en) | Complément · Documentation officielle | À vérifier / Vérifier langue / traduction | Concevoir le suivi des risques et des alertes cloud |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0137 — Cloud Security Principles](module-011-cloud-security-fundamentals/courses/0137-cloud-security-principles.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [P03](https://www.cisecurity.org/controls) |
| [0138 — Cloud Threat Modeling](module-011-cloud-security-fundamentals/courses/0138-cloud-threat-modeling.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [P06](https://github.com/owasp/threat-dragon) |
| [0139 — Cloud Attack Surface Management](module-011-cloud-security-fundamentals/courses/0139-cloud-attack-surface-management.md) | [R033](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) · [R041](https://www.oreilly.com/library/view/threat-modeling/9781118810057/) · [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [P06](https://github.com/owasp/threat-dragon) |
| [0140 — Cloud Security Architecture](module-011-cloud-security-fundamentals/courses/0140-cloud-security-architecture.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [P07](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) |
| [0141 — Zero Trust Security](module-011-cloud-security-fundamentals/courses/0141-zero-trust-security.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R127](https://spiffe.io/docs/latest/spire-about/) · [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) |
| [0142 — Defense in Depth](module-011-cloud-security-fundamentals/courses/0142-defense-in-depth.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [P01](https://d3fend.mitre.org/faq/) |
| [0143 — Cloud Network Security](module-011-cloud-security-fundamentals/courses/0143-cloud-network-security.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) |
| [0144 — Cloud Data Security](module-011-cloud-security-fundamentals/courses/0144-cloud-data-security.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) |
| [0145 — Cloud Workload Protection](module-011-cloud-security-fundamentals/courses/0145-cloud-workload-protection.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) |
| [0146 — Cloud Vulnerability Management](module-011-cloud-security-fundamentals/courses/0146-cloud-vulnerability-management.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [P09](https://github.com/CISAGov/kev-data) · [P10](https://nvd.nist.gov/vuln) |
| [0147 — Cloud Security Posture Management (CSPM)](module-011-cloud-security-fundamentals/courses/0147-cloud-security-posture-management-cspm.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [P20](https://github.com/prowler-cloud/prowler/blob/master/docs/user-guide/tutorials/prowler-app.mdx) · [P21](https://cloudcustodian.io/docs/) · [P24](https://docs.cloud.google.com/security-command-center/docs/optimize-security-command-center?hl=en) |
| [0148 — Cloud Infrastructure Entitlement Management (CIEM)](module-011-cloud-security-fundamentals/courses/0148-cloud-infrastructure-entitlement-management-ciem.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) |
| [0149 — Cloud-Native Application Protection (CNAPP)](module-011-cloud-security-fundamentals/courses/0149-cloud-native-application-protection-cnapp.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) |
| [0150 — Cloud Access Security Broker (CASB)](module-011-cloud-security-fundamentals/courses/0150-cloud-access-security-broker-casb.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) |
| [0151 — Security Service Edge (SSE)](module-011-cloud-security-fundamentals/courses/0151-security-service-edge-sse.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) |
| [0152 — SASE Architecture](module-011-cloud-security-fundamentals/courses/0152-sase-architecture.md) | [R063](https://www.oreilly.com/library/view/practical-cloud-security/9781098148164/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) |

### Module 012 — Identity & Access Security

[Ouvrir le module](module-012-identity-and-access-security/README.md) · 17 cours planifiés

**Commencer par :** [R141 · NIST Zero Trust Architecture SP 800-207](https://www.nist.gov/publications/zero-trust-architecture) · [R050 · AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R141 · NIST Zero Trust Architecture SP 800-207](https://www.nist.gov/publications/zero-trust-architecture) | Référence principale · Standard de référence | Libre / EN | Architecture Zero Trust et décisions d'accès. |
| [R050 · AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) | Référence principale · Documentation officielle | Libre / EN | Identité, moindre privilège et identifiants. |
| [R054 · Microsoft Learn — SC-900 en français](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) | Référence principale · Cours | Libre pour supports en ligne / FR | Identité, sécurité et conformité Microsoft. |
| [R127 · SPIFFE / SPIRE](https://spiffe.io/docs/latest/spire-about/) | Référence principale · Documentation | Libre / EN | Identité de workload et fédération. |
| [X31 · NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) | Référence principale · Référentiel | Lecture généralement libre; services/examens éventuels payants / EN | Security and privacy controls |
| [P19 · GitHub secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning) | Complément · Documentation | À vérifier / Vérifier langue / traduction | Détecter les secrets accidentellement ajoutés à un dépôt autorisé |
| [M15 · SPIFFE Concepts](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Identités de workloads et confiance. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0153 — Advanced Identity and Access Management](module-012-identity-and-access-security/courses/0153-advanced-identity-and-access-management.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| [0154 — Role-Based Access Control (RBAC)](module-012-identity-and-access-security/courses/0154-role-based-access-control-rbac.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| [0155 — Attribute-Based Access Control (ABAC)](module-012-identity-and-access-security/courses/0155-attribute-based-access-control-abac.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0156 — Privileged Access Management (PAM)](module-012-identity-and-access-security/courses/0156-privileged-access-management-pam.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0157 — Identity Governance](module-012-identity-and-access-security/courses/0157-identity-governance.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0158 — Single Sign-On (SSO)](module-012-identity-and-access-security/courses/0158-single-sign-on-sso.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0159 — Multi-Factor Authentication](module-012-identity-and-access-security/courses/0159-multi-factor-authentication.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0160 — OAuth 2.0](module-012-identity-and-access-security/courses/0160-oauth-2-0.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0161 — OpenID Connect](module-012-identity-and-access-security/courses/0161-openid-connect.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0162 — SAML](module-012-identity-and-access-security/courses/0162-saml.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0163 — JWT Security](module-012-identity-and-access-security/courses/0163-jwt-security.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0164 — Passwordless Authentication](module-012-identity-and-access-security/courses/0164-passwordless-authentication.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0165 — Workload Identity](module-012-identity-and-access-security/courses/0165-workload-identity.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R127](https://spiffe.io/docs/latest/spire-about/) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| [0166 — Non-Human Identity Security](module-012-identity-and-access-security/courses/0166-non-human-identity-security.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0167 — Secrets Management](module-012-identity-and-access-security/courses/0167-secrets-management.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) · [P19](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning) |
| [0168 — HashiCorp Vault](module-012-identity-and-access-security/courses/0168-hashicorp-vault.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R054](https://learn.microsoft.com/fr-fr/training/courses/sc-900t00) |
| [0169 — Zero Trust Identity Architecture](module-012-identity-and-access-security/courses/0169-zero-trust-identity-architecture.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R127](https://spiffe.io/docs/latest/spire-about/) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Module 013 — AWS Security

[Ouvrir le module](module-013-aws-security/README.md) · 17 cours planifiés

**Commencer par :** [R049 · AWS Security Workshops](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [R050 · AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R049 · AWS Security Workshops](https://catalog.workshops.aws/security/en-US/workshops-and-events) | Référence principale · Labs | Mixte / coûts cloud possibles / EN | Ateliers d'identité, gouvernance et sécurité. |
| [R050 · AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) | Référence principale · Documentation officielle | Libre / EN | Identité, moindre privilège et identifiants. |
| [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) | Référence principale · Framework | Libre / EN | Objectifs de sécurité pour architectures AWS. |
| [R052 · AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/introduction.html) | Référence principale · Architecture | Libre / EN | Organisation multi-comptes, services et responsabilités. |
| [X39 · AWS Documentation](https://docs.aws.amazon.com/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | AWS services: read matching service guide |
| [R181 · AWS Certified Security — Specialty](https://aws.amazon.com/fr/certification/certified-security-specialty/) | Référence principale · Certification | Examen payant / FR/EN | Après expérience pratique AWS. |
| [P37 · AWS Security Blog](https://aws.amazon.com/blogs/security/) | Complément · Blog officiel | À vérifier / Vérifier langue / traduction | Suivre les évolutions de l'ingénierie et de la sécurité AWS |
| [LAB-R20 · AWS IAM Access Analyzer policy validation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-checks-validating-policies.html) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Review example policies and explain least privilege using an authorized sandbox. |
| [E26 · CloudTrail create a trail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/tutorial-trail.html) | Complément · Documentation officielle / spécification | À vérifier / Vérifier langue / traduction | Documentation ciblée : CloudTrail create a trail |
| [E23 · Amazon VPC introduction](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) | Complément · Documentation officielle / spécification | À vérifier / Vérifier langue / traduction | Documentation ciblée : Amazon VPC introduction |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0170 — Advanced AWS IAM](module-013-aws-security/courses/0170-advanced-aws-iam.md) | [X39](https://docs.aws.amazon.com/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [LAB-R20](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-checks-validating-policies.html) |
| [0171 — AWS Organizations](module-013-aws-security/courses/0171-aws-organizations.md) | [X39](https://docs.aws.amazon.com/) · [R048](https://aws.amazon.com/training/digital/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) |
| [0172 — AWS Control Tower](module-013-aws-security/courses/0172-aws-control-tower.md) | [X39](https://docs.aws.amazon.com/) · [R048](https://aws.amazon.com/training/digital/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) |
| [0173 — AWS Security Hub](module-013-aws-security/courses/0173-aws-security-hub.md) | [X39](https://docs.aws.amazon.com/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| [0174 — Amazon GuardDuty](module-013-aws-security/courses/0174-amazon-guardduty.md) | [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) |
| [0175 — Amazon Inspector](module-013-aws-security/courses/0175-amazon-inspector.md) | [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) |
| [0176 — Amazon Macie](module-013-aws-security/courses/0176-amazon-macie.md) | [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) |
| [0177 — AWS CloudTrail](module-013-aws-security/courses/0177-aws-cloudtrail.md) | [X39](https://docs.aws.amazon.com/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [E26](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/tutorial-trail.html) |
| [0178 — AWS Config](module-013-aws-security/courses/0178-aws-config.md) | [X39](https://docs.aws.amazon.com/) · [R048](https://aws.amazon.com/training/digital/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) |
| [0179 — AWS Key Management Service](module-013-aws-security/courses/0179-aws-key-management-service.md) | [X39](https://docs.aws.amazon.com/) · [R048](https://aws.amazon.com/training/digital/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) |
| [0180 — AWS Secrets Manager](module-013-aws-security/courses/0180-aws-secrets-manager.md) | [X39](https://docs.aws.amazon.com/) · [R048](https://aws.amazon.com/training/digital/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) |
| [0181 — AWS WAF](module-013-aws-security/courses/0181-aws-waf.md) | [X39](https://docs.aws.amazon.com/) · [R048](https://aws.amazon.com/training/digital/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) |
| [0182 — AWS Shield](module-013-aws-security/courses/0182-aws-shield.md) | [X39](https://docs.aws.amazon.com/) · [R048](https://aws.amazon.com/training/digital/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) |
| [0183 — AWS Network Firewall](module-013-aws-security/courses/0183-aws-network-firewall.md) | [X39](https://docs.aws.amazon.com/) · [R048](https://aws.amazon.com/training/digital/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) |
| [0184 — AWS VPC Security](module-013-aws-security/courses/0184-aws-vpc-security.md) | [X39](https://docs.aws.amazon.com/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [E23](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |
| [0185 — AWS Incident Response](module-013-aws-security/courses/0185-aws-incident-response.md) | [X39](https://docs.aws.amazon.com/) · [R048](https://aws.amazon.com/training/digital/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [P37](https://aws.amazon.com/blogs/security/) |
| [0186 — AWS Security Architecture](module-013-aws-security/courses/0186-aws-security-architecture.md) | [X39](https://docs.aws.amazon.com/) · [R049](https://catalog.workshops.aws/security/en-US/workshops-and-events) · [R050](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [P37](https://aws.amazon.com/blogs/security/) |

### Module 014 — Azure Security

[Ouvrir le module](module-014-azure-security/README.md) · 15 cours planifiés

**Commencer par :** [R055 · Microsoft Learn — Azure network security](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [R056 · Microsoft Learn — Azure architecture sécurisée](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R055 · Microsoft Learn — Azure network security](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) | Référence principale · Cours | Libre pour supports en ligne / EN | Contrôles réseau Azure. |
| [R056 · Microsoft Learn — Azure architecture sécurisée](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) | Référence principale · Cours | Libre pour supports en ligne / EN | Conception d'infrastructures sécurisées. |
| [R057 · Microsoft Learn — SC-500 cloud and AI workloads](https://learn.microsoft.com/en-us/training/courses/sc-500t00) | Référence principale · Cours | Libre pour supports en ligne / EN | Contrôles Cloud et IA; vérifier le parcours et sa disponibilité. |
| [R058 · Microsoft Learn — SC-100 architecture applications et données](https://learn.microsoft.com/en-us/training/paths/sc-100-design-security-solutions-applications-data/) | Référence principale · Cours | Libre pour supports en ligne / EN | Architecture de sécurité. |
| [X40 · Microsoft Azure Documentation](https://learn.microsoft.com/azure) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Azure services: read matching service guide |
| [R162 · John Savill's Technical Training](https://www.youtube.com/channel/UCpIn7ox7j7bH_OFj7tYouOQ) | Référence principale · Chaîne | Libre / EN | Azure, Entra ID, cloud et architecture. |
| [P38 · Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/) | Complément · Blog officiel | À vérifier / Vérifier langue / traduction | Suivre les tendances de défense, identité et cloud |
| [LAB-R26 · Microsoft Sentinel detection templates](https://github.com/Azure/Azure-Sentinel/blob/master/Detections/readme.md) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Read detection templates and document expected data, logic, and false positives. |
| [E27 · Azure Key Vault overview (FR)](https://learn.microsoft.com/fr-fr/azure/key-vault/general/overview) | Complément · Documentation officielle / spécification | À vérifier / FR | Documentation ciblée : Azure Key Vault overview (FR) |
| [LAB-R22 · Azure Policy assignment quickstart](https://learn.microsoft.com/en-us/azure/governance/policy/assign-policy-powershell) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Understand policy assignments and compliance in a disposable approved Azure subscription. |
| [P23 · Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat) | Complément · Laboratoire pédagogique | À vérifier / Vérifier langue / traduction | Observer et corriger des configurations vulnérables dans un cluster local isolé |
| [P08 · Microsoft Cloud Security Benchmark](https://learn.microsoft.com/security/benchmark/azure/introduction) | Complément · Référentiel cloud | À vérifier / Vérifier langue / traduction | Comparer les contrôles cloud à une baseline documentée |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0187 — Microsoft Entra ID Security](module-014-azure-security/courses/0187-microsoft-entra-id-security.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) |
| [0188 — Conditional Access](module-014-azure-security/courses/0188-conditional-access.md) | [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) |
| [0189 — Microsoft Defender for Cloud](module-014-azure-security/courses/0189-microsoft-defender-for-cloud.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [P38](https://www.microsoft.com/en-us/security/blog/) |
| [0190 — Microsoft Defender XDR](module-014-azure-security/courses/0190-microsoft-defender-xdr.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [P38](https://www.microsoft.com/en-us/security/blog/) |
| [0191 — Microsoft Sentinel](module-014-azure-security/courses/0191-microsoft-sentinel.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [P38](https://www.microsoft.com/en-us/security/blog/) · [LAB-R26](https://github.com/Azure/Azure-Sentinel/blob/master/Detections/readme.md) |
| [0192 — Azure Firewall](module-014-azure-security/courses/0192-azure-firewall.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) |
| [0193 — Azure Network Security Groups](module-014-azure-security/courses/0193-azure-network-security-groups.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) |
| [0194 — Azure Private Link](module-014-azure-security/courses/0194-azure-private-link.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) |
| [0195 — Azure Key Vault Security](module-014-azure-security/courses/0195-azure-key-vault-security.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [E27](https://learn.microsoft.com/fr-fr/azure/key-vault/general/overview) |
| [0196 — Azure Policy](module-014-azure-security/courses/0196-azure-policy.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [LAB-R22](https://learn.microsoft.com/en-us/azure/governance/policy/assign-policy-powershell) |
| [0197 — Azure Data Security](module-014-azure-security/courses/0197-azure-data-security.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) |
| [0198 — Azure Kubernetes Security](module-014-azure-security/courses/0198-azure-kubernetes-security.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [P23](https://github.com/madhuakula/kubernetes-goat) |
| [0199 — Azure Incident Response](module-014-azure-security/courses/0199-azure-incident-response.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [P38](https://www.microsoft.com/en-us/security/blog/) |
| [0200 — Azure Security Architecture](module-014-azure-security/courses/0200-azure-security-architecture.md) | [X40](https://learn.microsoft.com/azure) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) · [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [P08](https://learn.microsoft.com/security/benchmark/azure/introduction) |
| [0201 — Microsoft Purview](module-014-azure-security/courses/0201-microsoft-purview.md) | [R055](https://learn.microsoft.com/en-us/training/paths/implement-network-security-controls-azure/) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R057](https://learn.microsoft.com/en-us/training/courses/sc-500t00) |

### Module 015 — Google Cloud Security

[Ouvrir le module](module-015-google-cloud-security/README.md) · 11 cours planifiés

**Commencer par :** [R060 · Google Cloud Networking and Security Courses](https://cloud.google.com/learn/training/networking-security) · [R061 · Google Cloud Well-Architected — Security](https://docs.cloud.google.com/architecture/framework/security)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R060 · Google Cloud Networking and Security Courses](https://cloud.google.com/learn/training/networking-security) | Référence principale · Cours | Mixte / EN | VPC, IAM, sécurité et réseau. |
| [R061 · Google Cloud Well-Architected — Security](https://docs.cloud.google.com/architecture/framework/security) | Référence principale · Framework | Libre / EN | Sécurité, confidentialité et conformité. |
| [R062 · Google Cloud Enterprise Foundations Blueprint](https://docs.cloud.google.com/architecture/blueprints/security-foundations) | Référence principale · Architecture | Libre / EN | Fondations, gouvernance, réseau, contrôles. |
| [X41 · Google Cloud Documentation](https://docs.cloud.google.com/docs) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | GCP services: read matching service guide |
| [R182 · Google Professional Cloud Security Engineer](https://cloud.google.com/learn/certification/cloud-security-engineer?hl=fr) | Référence principale · Certification | Examen payant / FR/EN | Après maîtrise de GCP Security. |
| [P24 · Google Cloud Security Command Center — best practices](https://docs.cloud.google.com/security-command-center/docs/optimize-security-command-center?hl=en) | Complément · Documentation officielle | À vérifier / Vérifier langue / traduction | Concevoir le suivi des risques et des alertes cloud |
| [P39 · Google Cloud — threat detection and response](https://cloud.google.com/blog/products/identity-security/how-google-cloud-detects-contains-and-protects-against-emerging-threats) | Complément · Article technique officiel | À vérifier / Vérifier langue / traduction | Étudier le retour d'expérience de détection et de réponse de Google Cloud |
| [LAB-R21 · Google Cloud Policy Simulator](https://docs.cloud.google.com/policy-intelligence/docs/iam-simulator-overview) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Explore proposed allow-policy changes and understand the scope of simulated results. |
| [E28 · Google Secret Manager overview](https://docs.cloud.google.com/secret-manager/docs/overview) | Complément · Documentation officielle / spécification | À vérifier / Vérifier langue / traduction | Documentation ciblée : Google Secret Manager overview |
| [P07 · NIST NCCoE](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) | Complément · Guides et projets | À vérifier / Vérifier langue / traduction | Étudier des architectures de référence et pratiques de cybersécurité |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0202 — Google Cloud IAM Security](module-015-google-cloud-security/courses/0202-google-cloud-iam-security.md) | [X41](https://docs.cloud.google.com/docs) · [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) · [LAB-R21](https://docs.cloud.google.com/policy-intelligence/docs/iam-simulator-overview) |
| [0203 — Security Command Center](module-015-google-cloud-security/courses/0203-security-command-center.md) | [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) · [R062](https://docs.cloud.google.com/architecture/blueprints/security-foundations) · [P24](https://docs.cloud.google.com/security-command-center/docs/optimize-security-command-center?hl=en) |
| [0204 — Google Cloud KMS](module-015-google-cloud-security/courses/0204-google-cloud-kms.md) | [X41](https://docs.cloud.google.com/docs) · [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0205 — Google Secret Manager](module-015-google-cloud-security/courses/0205-google-secret-manager.md) | [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) · [R062](https://docs.cloud.google.com/architecture/blueprints/security-foundations) · [E28](https://docs.cloud.google.com/secret-manager/docs/overview) |
| [0206 — Google Cloud Armor](module-015-google-cloud-security/courses/0206-google-cloud-armor.md) | [X41](https://docs.cloud.google.com/docs) · [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0207 — VPC Service Controls](module-015-google-cloud-security/courses/0207-vpc-service-controls.md) | [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) · [R062](https://docs.cloud.google.com/architecture/blueprints/security-foundations) |
| [0208 — Google Cloud Data Security](module-015-google-cloud-security/courses/0208-google-cloud-data-security.md) | [X41](https://docs.cloud.google.com/docs) · [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0209 — GKE Security](module-015-google-cloud-security/courses/0209-gke-security.md) | [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) · [R062](https://docs.cloud.google.com/architecture/blueprints/security-foundations) |
| [0210 — Google Security Operations](module-015-google-cloud-security/courses/0210-google-security-operations.md) | [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) · [R062](https://docs.cloud.google.com/architecture/blueprints/security-foundations) |
| [0211 — Google Cloud Incident Response](module-015-google-cloud-security/courses/0211-google-cloud-incident-response.md) | [X41](https://docs.cloud.google.com/docs) · [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) · [P24](https://docs.cloud.google.com/security-command-center/docs/optimize-security-command-center?hl=en) · [P39](https://cloud.google.com/blog/products/identity-security/how-google-cloud-detects-contains-and-protects-against-emerging-threats) |
| [0212 — Google Cloud Security Architecture](module-015-google-cloud-security/courses/0212-google-cloud-security-architecture.md) | [X41](https://docs.cloud.google.com/docs) · [R060](https://cloud.google.com/learn/training/networking-security) · [R061](https://docs.cloud.google.com/architecture/framework/security) · [P39](https://cloud.google.com/blog/products/identity-security/how-google-cloud-detects-contains-and-protects-against-emerging-threats) · [P07](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) · [P24](https://docs.cloud.google.com/security-command-center/docs/optimize-security-command-center?hl=en) |

### Module 016 — Container & Kubernetes Security

[Ouvrir le module](module-016-container-and-kubernetes-security/README.md) · 18 cours planifiés

**Commencer par :** [R064 · Docker Get Started](https://docs.docker.com/get-started) · [R065 · Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R064 · Docker Get Started](https://docs.docker.com/get-started) | Référence principale · Documentation/labs | Libre / EN | Images, conteneurs, stockage, réseaux. |
| [R065 · Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) | Référence principale · Documentation/labs | Libre / EN | Pods, déploiements, services. |
| [R066 · Kubernetes Security Checklist](https://kubernetes.io/docs/concepts/security/security-checklist/) | Référence principale · Guide | Libre / EN | Contrôles de sécurité des clusters. |
| [R068 · Killercoda Kubernetes scenarios](https://killercoda.com/kubernetes) | Référence principale · Labs | Mixte / EN | Scénarios pratiques dans navigateur. |
| [R078 · Kubernetes Security — Rice et Hausenblas](https://www.oreilly.com/library/view/kubernetes-security/9781492039075/) | Référence principale · Livre | Commercial / EN | Sécurité Kubernetes; actualiser avec la documentation. |
| [R075 · Falco](https://falco.org/docs/) | Référence principale · Documentation | Libre / EN | Surveillance de la sécurité runtime. |
| [P23 · Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat) | Complément · Laboratoire pédagogique | À vérifier / Vérifier langue / traduction | Observer et corriger des configurations vulnérables dans un cluster local isolé |
| [P15 · Trivy](https://www.trivy.dev/docs/latest/getting-started/) | Complément · Outil d'analyse | À vérifier / Vérifier langue / traduction | Analyser ses propres images de conteneurs et dépendances |
| [E18 · Dockerfile overview](https://docs.docker.com/build/concepts/dockerfile) | Complément · Documentation officielle / spécification | À vérifier / Vérifier langue / traduction | Documentation ciblée : Dockerfile overview |
| [P17 · Syft](https://github.com/anchore/syft) | Complément · Outil SBOM | À vérifier / Vérifier langue / traduction | Produire un inventaire de composants pour une image de test |
| [E19 · Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) | Complément · Documentation officielle / spécification | À vérifier / Vérifier langue / traduction | Documentation ciblée : Kubernetes RBAC |
| [LAB-R07 · Kubernetes NetworkPolicy API](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Document and test allowed workload communication in a cluster configured with compatible networking. |
| [E21 · Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) | Complément · Documentation officielle / spécification | À vérifier / Vérifier langue / traduction | Documentation ciblée : Kubernetes Secrets |
| [E20 · Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) | Complément · Documentation officielle / spécification | À vérifier / Vérifier langue / traduction | Documentation ciblée : Kubernetes Pod Security Standards |
| [P05 · OWASP Cheat Sheet Series](https://owasp.org/projects/cheat-sheet-series) | Complément · Guides techniques | À vérifier / Vérifier langue / traduction | Consulter les bonnes pratiques par domaine applicatif |
| [P22 · kube-bench](https://github.com/aquasecurity/kube-bench) | Complément · Audit Kubernetes | À vérifier / Vérifier langue / traduction | Comparer son cluster de test aux recommandations CIS |
| [P03 · CIS Critical Security Controls](https://www.cisecurity.org/controls) | Complément · Référentiel | À vérifier / Vérifier langue / traduction | Construire un plan de contrôles et de durcissement |
| [M47 · Docker Rootless Mode](https://docs.docker.com/engine/security/rootless/) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Réduction de privilèges pour les conteneurs compatibles. Accès et version à vérifier. |
| [M20 · Linux Kernel Self-Protection](https://docs.kernel.org/security/self-protection.html) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Mécanismes de protection et durcissement du noyau. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0213 — Docker Security](module-016-container-and-kubernetes-security/courses/0213-docker-security.md) | [R064](https://docs.docker.com/get-started) · [R077](https://tag-security.cncf.io/community/resources/security-whitepaper/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [P15](https://www.trivy.dev/docs/latest/getting-started/) |
| [0214 — Container Image Security](module-016-container-and-kubernetes-security/courses/0214-container-image-security.md) | [R064](https://docs.docker.com/get-started) · [R077](https://tag-security.cncf.io/community/resources/security-whitepaper/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [E18](https://docs.docker.com/build/concepts/dockerfile) · [P15](https://www.trivy.dev/docs/latest/getting-started/) · [P17](https://github.com/anchore/syft) |
| [0215 — Container Runtime Security](module-016-container-and-kubernetes-security/courses/0215-container-runtime-security.md) | [R064](https://docs.docker.com/get-started) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) |
| [0216 — Kubernetes RBAC](module-016-container-and-kubernetes-security/courses/0216-kubernetes-rbac.md) | [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R064](https://docs.docker.com/get-started) · [E19](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) |
| [0217 — Kubernetes Network Policies](module-016-container-and-kubernetes-security/courses/0217-kubernetes-network-policies.md) | [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R064](https://docs.docker.com/get-started) · [LAB-R07](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/) |
| [0218 — Kubernetes Secrets](module-016-container-and-kubernetes-security/courses/0218-kubernetes-secrets.md) | [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R064](https://docs.docker.com/get-started) · [E21](https://kubernetes.io/docs/concepts/configuration/secret/) |
| [0219 — Kubernetes Pod Security Standards](module-016-container-and-kubernetes-security/courses/0219-kubernetes-pod-security-standards.md) | [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R064](https://docs.docker.com/get-started) · [E20](https://kubernetes.io/docs/concepts/security/pod-security-standards/) · [P23](https://github.com/madhuakula/kubernetes-goat) |
| [0220 — Kubernetes Admission Controllers](module-016-container-and-kubernetes-security/courses/0220-kubernetes-admission-controllers.md) | [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R064](https://docs.docker.com/get-started) · [P23](https://github.com/madhuakula/kubernetes-goat) |
| [0221 — Kubernetes API Security](module-016-container-and-kubernetes-security/courses/0221-kubernetes-api-security.md) | [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R064](https://docs.docker.com/get-started) · [P23](https://github.com/madhuakula/kubernetes-goat) · [P05](https://owasp.org/projects/cheat-sheet-series) |
| [0222 — Service Mesh Security](module-016-container-and-kubernetes-security/courses/0222-service-mesh-security.md) | [R064](https://docs.docker.com/get-started) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) |
| [0223 — Mutual TLS (mTLS)](module-016-container-and-kubernetes-security/courses/0223-mutual-tls-mtls.md) | [R064](https://docs.docker.com/get-started) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) |
| [0224 — Istio Security](module-016-container-and-kubernetes-security/courses/0224-istio-security.md) | [R064](https://docs.docker.com/get-started) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) |
| [0225 — Cilium](module-016-container-and-kubernetes-security/courses/0225-cilium.md) | [R064](https://docs.docker.com/get-started) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) |
| [0226 — Falco](module-016-container-and-kubernetes-security/courses/0226-falco.md) | [R075](https://falco.org/docs/) · [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R064](https://docs.docker.com/get-started) |
| [0227 — Trivy](module-016-container-and-kubernetes-security/courses/0227-trivy.md) | [R064](https://docs.docker.com/get-started) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) |
| [0228 — Kyverno](module-016-container-and-kubernetes-security/courses/0228-kyverno.md) | [R074](https://kyverno.io/docs/policy-types/overview/) · [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R064](https://docs.docker.com/get-started) |
| [0229 — Open Policy Agent](module-016-container-and-kubernetes-security/courses/0229-open-policy-agent.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) · [R064](https://docs.docker.com/get-started) |
| [0230 — Kubernetes Hardening](module-016-container-and-kubernetes-security/courses/0230-kubernetes-hardening.md) | [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R064](https://docs.docker.com/get-started) · [P22](https://github.com/aquasecurity/kube-bench) · [P23](https://github.com/madhuakula/kubernetes-goat) · [P03](https://www.cisecurity.org/controls) |

### Module 017 — DevSecOps & Software Supply Chain Security

[Ouvrir le module](module-017-devsecops-and-software-supply-chain-security/README.md) · 21 cours planifiés

**Commencer par :** [R069 · GitHub Actions Secure Use](https://docs.github.com/en/actions/reference/security/secure-use) · [R070 · OpenSSF Training](https://openssf.org/training/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R069 · GitHub Actions Secure Use](https://docs.github.com/en/actions/reference/security/secure-use) | Référence principale · Documentation | Libre / EN | Sécuriser pipelines et workflows. |
| [R070 · OpenSSF Training](https://openssf.org/training/) | Référence principale · Cours | Libre ou mixte selon cours / EN | Développement logiciel sécurisé et supply chain. |
| [R071 · SLSA Specification](https://slsa.dev/spec/v1.2/) | Référence principale · Standard technique | Libre / EN | Provenance et intégrité des builds; consulter versions ultérieures. |
| [R072 · Sigstore Documentation](https://docs.sigstore.dev/) | Référence principale · Documentation | Libre / EN | Signature et vérification d'artefacts. |
| [X35 · OpenSSF Scorecard](https://scorecard.dev/) | Référence principale · Outil / documentation | Lecture généralement libre; services/examens éventuels payants / EN | Software supply chain assessments |
| [R142 · NIST SSDF SP 800-218](https://csrc.nist.gov/Projects/ssdf) | Référence principale · Framework | Libre / EN | Développement logiciel sécurisé; consulter les versions. |
| [LAB-R17 · OWASP WebGoat](https://devguide.owasp.org/en/07-training-education/01-vulnerable-apps/02-webgoat/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Practice identifying and correcting deliberately vulnerable examples in an isolated environment. |
| [LAB-R18 · OWASP ZAP Baseline Scan](https://www.zaproxy.org/docs/docker/baseline-scan/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Study passive checks on your own local test web application and document findings. |
| [P16 · Checkov](https://www.checkov.io/1.Welcome/What%20is%20Checkov.html) | Complément · Analyse IaC | À vérifier / Vérifier langue / traduction | Vérifier ses propres configurations Terraform et Kubernetes |
| [P05 · OWASP Cheat Sheet Series](https://owasp.org/projects/cheat-sheet-series) | Complément · Guides techniques | À vérifier / Vérifier langue / traduction | Consulter les bonnes pratiques par domaine applicatif |
| [P13 · OWASP CycloneDX](https://owasp.org/projects/cyclonedx?tab=about) | Complément · Standard SBOM | À vérifier / Vérifier langue / traduction | Documenter les composants d'une application personnelle |
| [LAB-R45 · GitHub workflow artifacts](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Preserve sanitized test results and reports from practice CI workflows. |
| [LAB-R12 · GitHub Dependabot Quickstart](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/dependabot-quickstart) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Configure dependency update and review workflows on a practice repository. |
| [P02 · CISA Secure by Design Pledge](https://www.cisa.gov/sites/default/files/2024-05/CISA%20Secure%20by%20Design%20Pledge_508c.pdf#page=1) | Complément · Guide institutionnel | À vérifier / Vérifier langue / traduction | Étudier les principes de conception sécurisée des produits |
| [LAB-R09 · Semgrep Basics](https://semgrep.dev/learn/basics/1) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Learn static analysis and evaluate findings against a toy application. |
| [LAB-R08 · Gitleaks](https://github.com/gitleaks/gitleaks) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Detect deliberately seeded dummy secrets in a personal exercise repository; never commit real secrets. |
| [P19 · GitHub secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning) | Complément · Documentation | À vérifier / Vérifier langue / traduction | Détecter les secrets accidentellement ajoutés à un dépôt autorisé |
| [LAB-R11 · pip-audit](https://pypi.org/project/pip-audit/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Review known dependency vulnerabilities for your own project. |
| [LAB-R16 · Renovate](https://docs.renovatebot.com/getting-started/running/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Study automated dependency update workflows; evaluate changes before merging. |
| [P12 · OSV](https://osv.dev/) | Complément · Base de vulnérabilités open source | À vérifier / Vérifier langue / traduction | Analyser les dépendances d'un projet d'exercice |
| [P17 · Syft](https://github.com/anchore/syft) | Complément · Outil SBOM | À vérifier / Vérifier langue / traduction | Produire un inventaire de composants pour une image de test |
| [P14 · OpenVEX](https://github.com/openvex) | Complément · Spécification et outils | À vérifier / Vérifier langue / traduction | Comprendre la communication de l'impact des vulnérabilités |
| [P21 · Cloud Custodian](https://cloudcustodian.io/docs/) | Complément · Policy as code | À vérifier / Vérifier langue / traduction | Définir des contrôles reproductibles sur un environnement sandbox |
| [M45 · NIST Cybersecurity Supply Chain Risk Management](https://csrc.nist.gov/Projects/cyber-supply-chain-risk-management) | Complément · Additional module reference — Référentiel | À vérifier / Vérifier langue / traduction | Risques de chaîne d'approvisionnement et tiers. Accès et version à vérifier. |
| [M46 · safetensors](https://github.com/safetensors/safetensors) | Complément · Additional module reference — Documentation open source | À vérifier / Vérifier langue / traduction | Sérialisation de tenseurs; étudier les limites de protection. Accès et version à vérifier. |
| [M66 · NIST SP 800-161 Rev. 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) | Complément · Additional module reference — Référentiel | À vérifier / Vérifier langue / traduction | Gestion du risque cyber de chaîne d'approvisionnement. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0231 — DevSecOps Fundamentals](module-017-devsecops-and-software-supply-chain-security/courses/0231-devsecops-fundamentals.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) |
| [0232 — Secure Software Development Lifecycle](module-017-devsecops-and-software-supply-chain-security/courses/0232-secure-software-development-lifecycle.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) · [P02](https://www.cisa.gov/sites/default/files/2024-05/CISA%20Secure%20by%20Design%20Pledge_508c.pdf#page=1) |
| [0233 — Static Application Security Testing (SAST)](module-017-devsecops-and-software-supply-chain-security/courses/0233-static-application-security-testing-sast.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) · [LAB-R09](https://semgrep.dev/learn/basics/1) · [LAB-R17](https://devguide.owasp.org/en/07-training-education/01-vulnerable-apps/02-webgoat/) · [LAB-R18](https://www.zaproxy.org/docs/docker/baseline-scan/) |
| [0234 — Dynamic Application Security Testing (DAST)](module-017-devsecops-and-software-supply-chain-security/courses/0234-dynamic-application-security-testing-dast.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) · [LAB-R18](https://www.zaproxy.org/docs/docker/baseline-scan/) · [LAB-R17](https://devguide.owasp.org/en/07-training-education/01-vulnerable-apps/02-webgoat/) · [P05](https://owasp.org/projects/cheat-sheet-series) |
| [0235 — Interactive Application Security Testing (IAST)](module-017-devsecops-and-software-supply-chain-security/courses/0235-interactive-application-security-testing-iast.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) · [LAB-R17](https://devguide.owasp.org/en/07-training-education/01-vulnerable-apps/02-webgoat/) · [LAB-R18](https://www.zaproxy.org/docs/docker/baseline-scan/) · [P05](https://owasp.org/projects/cheat-sheet-series) |
| [0236 — Software Composition Analysis (SCA)](module-017-devsecops-and-software-supply-chain-security/courses/0236-software-composition-analysis-sca.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) · [P13](https://owasp.org/projects/cyclonedx?tab=about) |
| [0237 — Infrastructure as Code Security](module-017-devsecops-and-software-supply-chain-security/courses/0237-infrastructure-as-code-security.md) | [R067](https://docs.hashicorp.com/terraform/tutorials) · [R073](https://www.openpolicyagent.org/docs) · [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [P16](https://www.checkov.io/1.Welcome/What%20is%20Checkov.html) |
| [0238 — Terraform Security](module-017-devsecops-and-software-supply-chain-security/courses/0238-terraform-security.md) | [R067](https://docs.hashicorp.com/terraform/tutorials) · [R073](https://www.openpolicyagent.org/docs) · [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [P16](https://www.checkov.io/1.Welcome/What%20is%20Checkov.html) |
| [0239 — CI/CD Pipeline Security](module-017-devsecops-and-software-supply-chain-security/courses/0239-ci-cd-pipeline-security.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R142](https://csrc.nist.gov/Projects/ssdf) · [R070](https://openssf.org/training/) · [LAB-R45](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts) |
| [0240 — GitHub Actions Security](module-017-devsecops-and-software-supply-chain-security/courses/0240-github-actions-security.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R142](https://csrc.nist.gov/Projects/ssdf) · [R070](https://openssf.org/training/) · [LAB-R12](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/dependabot-quickstart) · [LAB-R45](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts) |
| [0241 — GitLab Security](module-017-devsecops-and-software-supply-chain-security/courses/0241-gitlab-security.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) |
| [0242 — Secret Detection](module-017-devsecops-and-software-supply-chain-security/courses/0242-secret-detection.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) · [LAB-R08](https://github.com/gitleaks/gitleaks) · [P19](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning) |
| [0243 — Dependency Security](module-017-devsecops-and-software-supply-chain-security/courses/0243-dependency-security.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) · [LAB-R11](https://pypi.org/project/pip-audit/) · [LAB-R12](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/dependabot-quickstart) · [LAB-R16](https://docs.renovatebot.com/getting-started/running/) · [P12](https://osv.dev/) |
| [0244 — Software Bill of Materials (SBOM)](module-017-devsecops-and-software-supply-chain-security/courses/0244-software-bill-of-materials-sbom.md) | [R071](https://slsa.dev/spec/v1.2/) · [X35](https://scorecard.dev/) · [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [P13](https://owasp.org/projects/cyclonedx?tab=about) · [P17](https://github.com/anchore/syft) · [P14](https://github.com/openvex) |
| [0245 — SLSA Framework](module-017-devsecops-and-software-supply-chain-security/courses/0245-slsa-framework.md) | [R071](https://slsa.dev/spec/v1.2/) · [X35](https://scorecard.dev/) · [R069](https://docs.github.com/en/actions/reference/security/secure-use) |
| [0246 — Sigstore & Cosign](module-017-devsecops-and-software-supply-chain-security/courses/0246-sigstore-and-cosign.md) | [R072](https://docs.sigstore.dev/) · [R071](https://slsa.dev/spec/v1.2/) · [R069](https://docs.github.com/en/actions/reference/security/secure-use) |
| [0247 — Artifact Signing](module-017-devsecops-and-software-supply-chain-security/courses/0247-artifact-signing.md) | [R072](https://docs.sigstore.dev/) · [R071](https://slsa.dev/spec/v1.2/) · [R069](https://docs.github.com/en/actions/reference/security/secure-use) |
| [0248 — Policy as Code](module-017-devsecops-and-software-supply-chain-security/courses/0248-policy-as-code.md) | [R073](https://www.openpolicyagent.org/docs) · [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [P16](https://www.checkov.io/1.Welcome/What%20is%20Checkov.html) · [P21](https://cloudcustodian.io/docs/) |
| [0249 — Automated Security Testing](module-017-devsecops-and-software-supply-chain-security/courses/0249-automated-security-testing.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) |
| [0250 — Security Automation](module-017-devsecops-and-software-supply-chain-security/courses/0250-security-automation.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) |
| [0251 — Secure GitOps](module-017-devsecops-and-software-supply-chain-security/courses/0251-secure-gitops.md) | [R069](https://docs.github.com/en/actions/reference/security/secure-use) · [R070](https://openssf.org/training/) · [R071](https://slsa.dev/spec/v1.2/) |

### Module 018 — Cloud SOC & Incident Response

[Ouvrir le module](module-018-cloud-soc-and-incident-response/README.md) · 16 cours planifiés

**Commencer par :** [R025 · TryHackMe — SOC Level 1](https://tryhackme.com/path/outline/soclevel1) · [R028 · LetsDefend — SOC Analyst](https://letsdefend.io/soc-analyst-career)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R025 · TryHackMe — SOC Level 1](https://tryhackme.com/path/outline/soclevel1) | Référence principale · Labs | Mixte / EN | Analyse de logs, alertes, SIEM et investigation. |
| [R028 · LetsDefend — SOC Analyst](https://letsdefend.io/soc-analyst-career) | Référence principale · Labs | Mixte / EN | Simulations d'alertes et d'investigation SOC. |
| [R032 · MITRE ATT&CK](https://attack.mitre.org/) | Référence principale · Référence | Libre / EN | Techniques adverses et objectifs de détection. |
| [R042 · Wazuh Getting Started](https://documentation.wazuh.com/current/getting-started/) | Référence principale · Documentation/lab | Libre / EN | Collecte et analyse de télémétrie de sécurité en lab. |
| [X30 · NIST Incident Response](https://csrc.nist.gov/Projects/incident-response) | Référence principale · Référentiel | Lecture généralement libre; services/examens éventuels payants / EN | Incident response publications |
| [R045 · Microsoft Sentinel Introduction](https://learn.microsoft.com/en-us/training/modules/intro-to-azure-sentinel/) | Référence principale · Cours | Libre pour supports en ligne / EN | Première manipulation du SIEM. |
| [LAB-R24 · Splunk Attack Range](https://github.com/splunk/attack_range) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Study instrumented security lab architecture; use only approved disposable systems. |
| [LAB-R25 · Elastic Kibana sample data](https://www.elastic.co/docs/extend/kibana/getting-started/add-data) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Visualize sample events and practice querying and dashboards. |
| [P26 · OCSF](https://ocsf.io/) | Complément · Schéma de données sécurité | À vérifier / Vérifier langue / traduction | Normaliser des événements de sécurité pour un SIEM de laboratoire |
| [P28 · Splunk Boss of the SOC](https://github.com/splunk/bots) | Complément · Données et exercices | À vérifier / Vérifier langue / traduction | Explorer les événements d'incident fournis par le jeu de données |
| [P40 · ENISA Threat Landscape](https://op.europa.eu/en/publication-detail/-/publication/49be0415-e949-11f1-b745-01aa75ed71a1/language-en) | Complément · Rapport institutionnel | À vérifier / Vérifier langue / traduction | Analyser les risques et menaces à l'échelle européenne |
| [LAB-R26 · Microsoft Sentinel detection templates](https://github.com/Azure/Azure-Sentinel/blob/master/Detections/readme.md) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Read detection templates and document expected data, logic, and false positives. |
| [P01 · MITRE D3FEND](https://d3fend.mitre.org/faq/) | Complément · Référentiel défensif | À vérifier / Vérifier langue / traduction | Cartographier les mesures de défense et les contrôles techniques |
| [P25 · OpenTelemetry Security](https://opentelemetry.io/docs/security/) | Complément · Documentation sécurité | À vérifier / Vérifier langue / traduction | Protéger un pipeline de télémétrie et éviter les données sensibles dans les logs |
| [P20 · Prowler](https://github.com/prowler-cloud/prowler/blob/master/docs/user-guide/tutorials/prowler-app.mdx) | Complément · Audit de configuration | À vérifier / Vérifier langue / traduction | Étudier les évaluations de configuration de ses comptes cloud de laboratoire |
| [P27 · Security Onion](https://docs.securityonion.net/en/3/main/introduction/) | Complément · Documentation / outil | À vérifier / Vérifier langue / traduction | Étudier la surveillance réseau et la recherche d'événements sur des captures autorisées |
| [LAB-R23 · OSSEM](https://github.com/OTRF/OSSEM) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Review security-event metadata and relate logs to a detection specification. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0252 — Security Operations Center](module-018-cloud-soc-and-incident-response/courses/0252-security-operations-center.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R028](https://letsdefend.io/soc-analyst-career) |
| [0253 — SIEM](module-018-cloud-soc-and-incident-response/courses/0253-siem.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R035](https://learn.microsoft.com/en-us/training/courses/sc-200t00) · [R028](https://letsdefend.io/soc-analyst-career) · [LAB-R25](https://www.elastic.co/docs/extend/kibana/getting-started/add-data) · [P26](https://ocsf.io/) · [P28](https://github.com/splunk/bots) |
| [0254 — SOAR](module-018-cloud-soc-and-incident-response/courses/0254-soar.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R028](https://letsdefend.io/soc-analyst-career) · [R032](https://attack.mitre.org/) |
| [0255 — Endpoint Detection and Response](module-018-cloud-soc-and-incident-response/courses/0255-endpoint-detection-and-response.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R028](https://letsdefend.io/soc-analyst-career) · [R032](https://attack.mitre.org/) |
| [0256 — Extended Detection and Response](module-018-cloud-soc-and-incident-response/courses/0256-extended-detection-and-response.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R028](https://letsdefend.io/soc-analyst-career) · [R032](https://attack.mitre.org/) |
| [0257 — Threat Intelligence](module-018-cloud-soc-and-incident-response/courses/0257-threat-intelligence.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R028](https://letsdefend.io/soc-analyst-career) · [R032](https://attack.mitre.org/) · [P40](https://op.europa.eu/en/publication-detail/-/publication/49be0415-e949-11f1-b745-01aa75ed71a1/language-en) |
| [0258 — MITRE ATT&CK](module-018-cloud-soc-and-incident-response/courses/0258-mitre-att-and-ck.md) | [R032](https://attack.mitre.org/) · [R034](https://sigmahq.io/docs/basics/rules.html) · [R025](https://tryhackme.com/path/outline/soclevel1) |
| [0259 — Threat Hunting](module-018-cloud-soc-and-incident-response/courses/0259-threat-hunting.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R028](https://letsdefend.io/soc-analyst-career) · [R032](https://attack.mitre.org/) |
| [0260 — Detection Engineering](module-018-cloud-soc-and-incident-response/courses/0260-detection-engineering.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R028](https://letsdefend.io/soc-analyst-career) · [R032](https://attack.mitre.org/) · [LAB-R24](https://github.com/splunk/attack_range) · [LAB-R26](https://github.com/Azure/Azure-Sentinel/blob/master/Detections/readme.md) · [P01](https://d3fend.mitre.org/faq/) |
| [0261 — Sigma Rules](module-018-cloud-soc-and-incident-response/courses/0261-sigma-rules.md) | [R034](https://sigmahq.io/docs/basics/rules.html) · [R032](https://attack.mitre.org/) · [R025](https://tryhackme.com/path/outline/soclevel1) |
| [0262 — YARA Rules](module-018-cloud-soc-and-incident-response/courses/0262-yara-rules.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R028](https://letsdefend.io/soc-analyst-career) · [R032](https://attack.mitre.org/) |
| [0263 — Cloud Digital Forensics](module-018-cloud-soc-and-incident-response/courses/0263-cloud-digital-forensics.md) | [X30](https://csrc.nist.gov/Projects/incident-response) · [R029](https://cyberdefenders.org/blue-team-labs/) · [R025](https://tryhackme.com/path/outline/soclevel1) |
| [0264 — Incident Response Automation](module-018-cloud-soc-and-incident-response/courses/0264-incident-response-automation.md) | [X30](https://csrc.nist.gov/Projects/incident-response) · [R029](https://cyberdefenders.org/blue-team-labs/) · [R025](https://tryhackme.com/path/outline/soclevel1) |
| [0265 — Cloud Security Monitoring](module-018-cloud-soc-and-incident-response/courses/0265-cloud-security-monitoring.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R028](https://letsdefend.io/soc-analyst-career) · [R032](https://attack.mitre.org/) · [P25](https://opentelemetry.io/docs/security/) |
| [0266 — Cloud Security Assessment](module-018-cloud-soc-and-incident-response/courses/0266-cloud-security-assessment.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R028](https://letsdefend.io/soc-analyst-career) · [R032](https://attack.mitre.org/) · [P20](https://github.com/prowler-cloud/prowler/blob/master/docs/user-guide/tutorials/prowler-app.mdx) |
| [0267 — Purple Teaming](module-018-cloud-soc-and-incident-response/courses/0267-purple-teaming.md) | [R025](https://tryhackme.com/path/outline/soclevel1) · [R028](https://letsdefend.io/soc-analyst-career) · [R032](https://attack.mitre.org/) · [LAB-R24](https://github.com/splunk/attack_range) |

## Preuve de compétence à produire

LAB-05 / LAB-06 / LAB-07 : contrôle Kubernetes, CI sécurisée et revue IAM.

[Catalogue des laboratoires et projets](../../resources/CLOUD-AI-SECURITY-PRACTICAL-LABS-AND-PROJECTS.md)

- [ ] J’ai étudié les ressources prioritaires pertinentes.
- [ ] Je peux expliquer les concepts sans recopier le cours.
- [ ] J’ai réalisé un exercice personnel ou une étude de cas documentée.
- [ ] J’ai vérifié les résultats, les limites et les risques de l’exercice.
- [ ] J’ai supprimé les secrets et données privées avant publication.

**Périmètre :** extraction et réorganisation des index de ressources disponibles (versions enrichies du 18 décembre 2026). La structure des dossiers et les chemins de leçons ont été vérifiés sur la copie de travail, pas sur l’intégralité de la version distante actuelle. Cette page n’écrase aucun cours ni index existant.
