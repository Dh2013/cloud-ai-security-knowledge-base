# Cloud & AI Security — Additional Professional Resources

**45 additional source links** supporting the Cloud & AI Security Knowledge Base, alongside the existing [platform directory](./CLOUD-AI-SECURITY-LEARNING-PLATFORMS.md), [module resources](./CLOUD-AI-SECURITY-RESOURCES-BY-MODULE.md) and [lesson resources](./CLOUD-AI-SECURITY-RESOURCES-BY-LESSON.md).

This complementary index focuses on professional reference material, defensive tooling, vulnerability databases, benchmarks, datasets and technical monitoring—not duplicated lessons or generic course catalogs.

## Scope and use

- The URLs were checked against the four existing local resource documents, with URL normalization. Each additional link is distinct under that comparison. Related topics, providers and tools may overlap intentionally (e.g., the existing MITRE ATT&CK resource and the additional D3FEND resource).
- The remote repository has not been independently re-audited. The source selection is based on web research and the available local copies.
- Check the current access terms and licensing before use; public documentation does not guarantee a free hosted deployment or free certification.
- Use only your own isolated environments, intentionally vulnerable learning labs or explicitly authorized systems. Use synthetic data and never publish real credentials, sensitive logs or customer information. Cloud charges can occur; set budgets and tear down resources.
- For standards or regulations use the applicable current version. This file is technical learning material, not medical, legal or compliance advice.

## Index by subject

| Domain | New links |
|---|---:|
| Security engineering & architecture | 8 |
| Vulnerability management | 4 |
| DevSecOps & software supply chain | 7 |
| Cloud & Kubernetes security | 6 |
| SOC & detection engineering | 4 |
| AI Security, AI Safety & evaluation | 7 |
| Veille et recherche | 6 |
| HealthTech security — option | 3 |


## Security engineering & architecture

| ID | Resource | Type | Level | Study objective |
|---|---|---|---|---|
| P01 | [MITRE D3FEND](https://d3fend.mitre.org/faq/) | Référentiel défensif | Intermediate | Cartographier les mesures de défense et les contrôles techniques |
| P02 | [CISA Secure by Design Pledge](https://www.cisa.gov/sites/default/files/2024-05/CISA%20Secure%20by%20Design%20Pledge_508c.pdf#page=1) | Guide institutionnel | Intermediate | Étudier les principes de conception sécurisée des produits |
| P03 | [CIS Critical Security Controls](https://www.cisecurity.org/controls) | Référentiel | Intermediate | Construire un plan de contrôles et de durcissement |
| P04 | [OWASP SAMM](https://owasp.org/projects/samm) | Modèle de maturité | Advanced | Évaluer la maturité de la sécurité des logiciels |
| P05 | [OWASP Cheat Sheet Series](https://owasp.org/projects/cheat-sheet-series) | Guides techniques | Beginner / Intermediate | Consulter les bonnes pratiques par domaine applicatif |
| P06 | [OWASP Threat Dragon](https://github.com/owasp/threat-dragon) | Outil open source | Intermediate | Modéliser les flux, actifs, frontières de confiance et menaces |
| P07 | [NIST NCCoE](https://www.nist.gov/itl/applied-cybersecurity/national-cybersecurity-center-excellence-nccoe) | Guides et projets | Advanced | Étudier des architectures de référence et pratiques de cybersécurité |
| P08 | [Microsoft Cloud Security Benchmark](https://learn.microsoft.com/security/benchmark/azure/introduction) | Référentiel cloud | Intermediate / Advanced | Comparer les contrôles cloud à une baseline documentée |

## Vulnerability management

| ID | Resource | Type | Level | Study objective |
|---|---|---|---|---|
| P09 | [CISA KEV data mirror](https://github.com/CISAGov/kev-data) | Données officielles sur GitHub | Intermediate | Prioriser les vulnérabilités dans un inventaire fictif selon les preuves d'exploitation et le contexte |
| P10 | [NIST NVD](https://nvd.nist.gov/vuln) | Base de vulnérabilités | Intermediate | Consulter les fiches CVE et les métadonnées de vulnérabilités |
| P11 | [FIRST CVSS v4.0](https://www.first.org/cvss/specification-document) | Spécification | Intermediate | Apprendre à évaluer la gravité sans la confondre avec le risque métier |
| P12 | [OSV](https://osv.dev/) | Base de vulnérabilités open source | Intermediate | Analyser les dépendances d'un projet d'exercice |

## DevSecOps & software supply chain

| ID | Resource | Type | Level | Study objective |
|---|---|---|---|---|
| P13 | [OWASP CycloneDX](https://owasp.org/projects/cyclonedx?tab=about) | Standard SBOM | Intermediate | Documenter les composants d'une application personnelle |
| P14 | [OpenVEX](https://github.com/openvex) | Spécification et outils | Advanced | Comprendre la communication de l'impact des vulnérabilités |
| P15 | [Trivy](https://www.trivy.dev/docs/latest/getting-started/) | Outil d'analyse | Intermediate | Analyser ses propres images de conteneurs et dépendances |
| P16 | [Checkov](https://www.checkov.io/1.Welcome/What%20is%20Checkov.html) | Analyse IaC | Intermediate | Vérifier ses propres configurations Terraform et Kubernetes |
| P17 | [Syft](https://github.com/anchore/syft) | Outil SBOM | Intermediate | Produire un inventaire de composants pour une image de test |
| P18 | [Grype](https://github.com/anchore/grype) | Outil d'analyse | Intermediate | Évaluer les vulnérabilités de dépendances d'un projet personnel |
| P19 | [GitHub secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning) | Documentation | Intermediate | Détecter les secrets accidentellement ajoutés à un dépôt autorisé |

## Cloud & Kubernetes security

| ID | Resource | Type | Level | Study objective |
|---|---|---|---|---|
| P20 | [Prowler](https://github.com/prowler-cloud/prowler/blob/master/docs/user-guide/tutorials/prowler-app.mdx) | Audit de configuration | Advanced | Étudier les évaluations de configuration de ses comptes cloud de laboratoire |
| P21 | [Cloud Custodian](https://cloudcustodian.io/docs/) | Policy as code | Advanced | Définir des contrôles reproductibles sur un environnement sandbox |
| P22 | [kube-bench](https://github.com/aquasecurity/kube-bench) | Audit Kubernetes | Intermediate | Comparer son cluster de test aux recommandations CIS |
| P23 | [Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat) | Laboratoire pédagogique | Advanced | Observer et corriger des configurations vulnérables dans un cluster local isolé |
| P24 | [Google Cloud Security Command Center — best practices](https://docs.cloud.google.com/security-command-center/docs/optimize-security-command-center?hl=en) | Documentation officielle | Advanced | Concevoir le suivi des risques et des alertes cloud |
| P25 | [OpenTelemetry Security](https://opentelemetry.io/docs/security/) | Documentation sécurité | Intermediate | Protéger un pipeline de télémétrie et éviter les données sensibles dans les logs |

## SOC & detection engineering

| ID | Resource | Type | Level | Study objective |
|---|---|---|---|---|
| P26 | [OCSF](https://ocsf.io/) | Schéma de données sécurité | Advanced | Normaliser des événements de sécurité pour un SIEM de laboratoire |
| P27 | [Security Onion](https://docs.securityonion.net/en/3/main/introduction/) | Documentation / outil | Advanced | Étudier la surveillance réseau et la recherche d'événements sur des captures autorisées |
| P28 | [Splunk Boss of the SOC](https://github.com/splunk/bots) | Données et exercices | Intermediate | Explorer les événements d'incident fournis par le jeu de données |
| P29 | [OTRF Security Datasets](https://github.com/OTRF/Security-Datasets) | Jeux de données | Advanced | Concevoir et tester des règles de détection avec des logs d'exercice |

## AI Security, AI Safety & evaluation

| ID | Resource | Type | Level | Study objective |
|---|---|---|---|---|
| P30 | [NIST Dioptra](https://pages.nist.gov/dioptra/index.html) | Framework d'expérimentation | Advanced | Comparer la robustesse de modèles de test avec une méthodologie reproductible |
| P31 | [MLCommons AILuminate](https://mlcommons.org/benchmarks/ailuminate/) | Benchmark de sécurité IA | Advanced | Comprendre et interpréter les résultats d'évaluation de la sécurité des modèles |
| P32 | [Stanford HELM](https://crfm.stanford.edu/helm/) | Benchmark LLM | Advanced | Comparer des résultats d'évaluation et leurs limites |
| P33 | [AI Incident Database](https://incidentdatabase.ai/) | Base d'incidents | Intermediate | Analyser les défaillances documentées et proposer des mesures de prévention |
| P34 | [MIT AI Risk Repository](https://airisk.mit.edu/risks) | Taxonomie et recherche | Intermediate / Advanced | Classer les risques IA et structurer un registre de risques |
| P35 | [Hugging Face Model Cards](https://huggingface.co/docs/hub/main/en/model-cards) | Documentation | Intermediate | Rédiger une fiche de modèle présentant usages prévus, limites et évaluations |
| P36 | [CSA AI Controls Matrix](https://cloudsecurityalliance.org/artifacts/ai-controls-matrix-v1-1) | Référentiel | Advanced / Architect | Établir une matrice de contrôles de sécurité et de gouvernance IA |

## Veille et recherche

| ID | Resource | Type | Level | Study objective |
|---|---|---|---|---|
| P37 | [AWS Security Blog](https://aws.amazon.com/blogs/security/) | Blog officiel | All | Suivre les évolutions de l'ingénierie et de la sécurité AWS |
| P38 | [Microsoft Security Blog](https://www.microsoft.com/en-us/security/blog/) | Blog officiel | All | Suivre les tendances de défense, identité et cloud |
| P39 | [Google Cloud — threat detection and response](https://cloud.google.com/blog/products/identity-security/how-google-cloud-detects-contains-and-protects-against-emerging-threats) | Article technique officiel | Intermediate | Étudier le retour d'expérience de détection et de réponse de Google Cloud |
| P40 | [ENISA Threat Landscape](https://op.europa.eu/en/publication-detail/-/publication/49be0415-e949-11f1-b745-01aa75ed71a1/language-en) | Rapport institutionnel | Intermediate | Analyser les risques et menaces à l'échelle européenne |
| P41 | [Semantic Scholar](https://webflow.semanticscholar.org/about) | Moteur scientifique | All | Rechercher des articles et leurs citations, puis vérifier les sources primaires |
| P42 | [Google Security Research](https://google.github.io/security-research/) | Dépôt de recherche | Advanced | Lire les publications et apprendre à documenter des problèmes de sécurité en laboratoire |

## HealthTech security — option

| ID | Resource | Type | Level | Study objective |
|---|---|---|---|---|
| P43 | [HL7 FHIR](https://hl7.org/fhir/) | Spécification interopérabilité | Intermediate | Comprendre les ressources et API de données de santé |
| P44 | [SMART on FHIR — App Launch](https://build.fhir.org/ig/HL7/smart-app-launch/app-launch.html) | Spécification d'autorisation | Advanced | Étudier les frontières d'accès et le modèle d'autorisation d'une application FHIR |
| P45 | [Synthea](https://github.com/synthetichealth/synthea) | Données synthétiques | Intermediate | Générer des dossiers fictifs pour expérimenter sans données de patients réels |

## Suggested hands-on portfolio exercises

| Project | Use these resources | Evidence to publish |
|---|---|---|
| Secure software architecture | OWASP Threat Dragon, SAMM, CIS Controls | Diagram, trust boundaries, prioritized controls, short threat model |
| Vulnerability prioritization | CISA KEV, NVD, FIRST CVSS, OSV | Synthetic asset inventory, severity and exposure assessment, remediation plan |
| Secure container build | CycloneDX, Syft, Grype, Trivy | SBOM, sanitized scan summary, remediation before/after, test results |
| Policy-as-code lab | Checkov, Cloud Custodian, kube-bench | Sandbox configuration, test cases and secure configuration changes |
| Cloud posture management | Prowler, Microsoft Cloud Security Benchmark, Google Security Command Center | Baseline and findings from an authorized test account, remediations and budget cleanup |
| Detection engineering lab | OCSF, Security Onion, Splunk BOTS, OTRF datasets | Synthetic event mapping, detection rule, false-positive notes and investigation report |
| Responsible AI evaluation | Dioptra, HELM, AILuminate, Model Cards | Evaluation protocol, reproducible results, limitations and model card |
| AI governance and architecture | MIT AI Risk Repository, AI Incident Database, CSA AI Controls Matrix | Risk register, control mapping, evaluation criteria and architecture review |
| Optional HealthTech security lab | HL7 FHIR, SMART on FHIR, Synthea | Diagram and authorization test cases in a fictional healthcare environment; no personal health data |

## Research and professional development routine

- Once a week, choose one report or technical article from the monitoring sources. Record source, date, summary, applicability and mitigation.
- Once a month, reproduce a defensive experiment on synthetic data. Document limitations and reproducibility requirements.
- Treat a portfolio lab as evidence of a specific skill, not a professional certification or job experience.

## Learning tracker

| Date | Source ID | Goal | Status | Evidence / notes |
|---|---|---|---|---|
| YYYY-MM-DD | Pxx | Personal goal | Not started | Link to your own lab or notes |
