# Niveau 14 — Production-Ready Engineering — Learning Resources

**5 modules · 50 cours · 37 identifiants de ressources dans ce niveau**

[Retour au niveau](./README.md) · [Index des ressources de tous les niveaux](../RESOURCES-INDEX.md) · [Curriculum complet](../../CURRICULUM.md)

[Catalogue par module](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-MODULE.md) · [Catalogue par leçon](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-LESSON.md)

## Objectif du niveau

Apprendre à exploiter des systèmes cloud et IA avec fiabilité, observabilité et maîtrise des coûts.

## Comment apprendre

1. Choisis le module dans son ordre de progression. Commence par les deux références prioritaires; ne cherche pas à lire tout le catalogue.
2. Ouvre la fiche de la leçon et utilise les références spécifiques indiquées. Les compléments sont à consulter selon le besoin.
3. Fais des notes courtes, un schéma, un exercice et un test de rappel actif. Documente seulement le travail effectivement réalisé.
4. Les ressources sont des points de départ, pas des correspondances page à page ni des certifications acquises. Les contenus, langues, tarifs et conditions d’accès peuvent évoluer.
5. Pour les laboratoires, utilise uniquement des environnements autorisés et isolés, des données fictives et des budgets de test. Ne publie pas de secrets ou de données privées.

## Ressources prioritaires par module

| Module | Leçons | Commencer par |
|---|---:|---|
| [074 — Production Cloud Engineering](module-074-production-cloud-engineering/README.md) | 10 | [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056 · Microsoft Learn — Azure architecture sécurisée](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) |
| [075 — Site Reliability Engineering](module-075-site-reliability-engineering/README.md) | 10 | [R081 · Google SRE Books](https://sre.google/books/) · [R076 · OpenTelemetry](https://opentelemetry.io/fr/docs/) |
| [076 — Platform Engineering](module-076-platform-engineering/README.md) | 10 | [R079 · Cloud Native DevOps with Kubernetes](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065 · Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) |
| [077 — Cloud FinOps](module-077-cloud-finops/README.md) | 10 | [R152 · FinOps Foundation Framework](https://www.finops.org/framework/) · [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) |
| [078 — Production AI Engineering](module-078-production-ai-engineering/README.md) | 10 | [R105 · Designing Machine Learning Systems — Chip Huyen](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106 · AI Engineering — Chip Huyen](https://huyenchip.com/books/) |

## Ressources détaillées par module

### Module 074 — Production Cloud Engineering

[Ouvrir le module](module-074-production-cloud-engineering/README.md) · 10 cours planifiés

**Commencer par :** [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056 · Microsoft Learn — Azure architecture sécurisée](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) | Référence principale · Framework | Libre / EN | Objectifs de sécurité pour architectures AWS. |
| [R056 · Microsoft Learn — Azure architecture sécurisée](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) | Référence principale · Cours | Libre pour supports en ligne / EN | Conception d'infrastructures sécurisées. |
| [R061 · Google Cloud Well-Architected — Security](https://docs.cloud.google.com/architecture/framework/security) | Référence principale · Framework | Libre / EN | Sécurité, confidentialité et conformité. |
| [R067 · Terraform Tutorials — HashiCorp](https://docs.hashicorp.com/terraform/tutorials) | Référence principale · Cours/labs | Libre / coûts cloud possibles / EN | Infrastructure as Code et états. |
| [R079 · Cloud Native DevOps with Kubernetes](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) | Référence principale · Livre | Commercial / EN | Opérations, Kubernetes et pipelines. |
| [X39 · AWS Documentation](https://docs.aws.amazon.com/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | AWS services: read matching service guide |
| [M48 · Google Cloud — Reliability pillar](https://docs.cloud.google.com/architecture/framework/reliability) | Complément · Additional module reference — Guide d'architecture | À vérifier / Vérifier langue / traduction | Fiabilité, objectifs et pratiques de résilience. Accès et version à vérifier. |
| [M53 · Microsoft Azure — Event-driven architecture](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven) | Complément · Additional module reference — Guide d'architecture | À vérifier / Vérifier langue / traduction | Systèmes distribués, découplage et événements. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0956 — Production Environment Design](module-074-production-cloud-engineering/courses/0956-production-environment-design.md) | [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0957 — Cloud Landing Zones](module-074-production-cloud-engineering/courses/0957-cloud-landing-zones.md) | [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0958 — Infrastructure Standardization](module-074-production-cloud-engineering/courses/0958-infrastructure-standardization.md) | [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0959 — Environment Separation](module-074-production-cloud-engineering/courses/0959-environment-separation.md) | [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0960 — Cloud Resource Tagging](module-074-production-cloud-engineering/courses/0960-cloud-resource-tagging.md) | [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0961 — Cloud Resource Lifecycle](module-074-production-cloud-engineering/courses/0961-cloud-resource-lifecycle.md) | [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0962 — Cloud Configuration Management](module-074-production-cloud-engineering/courses/0962-cloud-configuration-management.md) | [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0963 — Production Deployment Strategies](module-074-production-cloud-engineering/courses/0963-production-deployment-strategies.md) | [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0964 — Blue-Green Deployment](module-074-production-cloud-engineering/courses/0964-blue-green-deployment.md) | [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0965 — Canary Deployment](module-074-production-cloud-engineering/courses/0965-canary-deployment.md) | [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R056](https://learn.microsoft.com/en-us/training/paths/architect-secure-infrastructure/) · [R061](https://docs.cloud.google.com/architecture/framework/security) |

### Module 075 — Site Reliability Engineering

[Ouvrir le module](module-075-site-reliability-engineering/README.md) · 10 cours planifiés

**Commencer par :** [R081 · Google SRE Books](https://sre.google/books/) · [R076 · OpenTelemetry](https://opentelemetry.io/fr/docs/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R081 · Google SRE Books](https://sre.google/books/) | Référence principale · Livres | Libre en ligne / EN | Fiabilité, SLO, incidents et exploitation. |
| [R076 · OpenTelemetry](https://opentelemetry.io/fr/docs/) | Référence principale · Documentation | Libre / FR/EN | Traces, métriques et logs. |
| [R082 · Security Chaos Engineering](https://www.oreilly.com/library/view/security-chaos-engineering/9781098113810/) | Référence principale · Livre | Commercial / EN | Validation de résilience et tests de sécurité encadrés. |
| [R157 · Engineering Resilient Systems on AWS](https://www.oreilly.com/library/view/engineering-resilient-systems/9781098162412/) | Référence principale · Livre | Commercial / EN | Résilience et arbitrages architecturaux. |
| [R079 · Cloud Native DevOps with Kubernetes](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) | Référence principale · Livre | Commercial / EN | Opérations, Kubernetes et pipelines. |
| [LAB-R27 · OpenTelemetry Demo](https://opentelemetry.io/docs/demo/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Practice telemetry pipelines with a demo application and non-sensitive data. |
| [LAB-R28 · Prometheus getting started](https://prometheus.io/docs/prometheus/latest/getting_started/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Learn metrics and monitoring with a local demo service. |
| [LAB-R29 · Grafana first dashboard](https://grafana.com/docs/grafana/latest/fundamentals/getting-started/first-dashboards/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Create dashboards for sample monitoring metrics. |
| [M48 · Google Cloud — Reliability pillar](https://docs.cloud.google.com/architecture/framework/reliability) | Complément · Additional module reference — Guide d'architecture | À vérifier / Vérifier langue / traduction | Fiabilité, objectifs et pratiques de résilience. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0966 — SRE Fundamentals](module-075-site-reliability-engineering/courses/0966-sre-fundamentals.md) | [R081](https://sre.google/books/) · [R076](https://opentelemetry.io/fr/docs/) |
| [0967 — Service Level Indicators](module-075-site-reliability-engineering/courses/0967-service-level-indicators.md) | [R081](https://sre.google/books/) · [R076](https://opentelemetry.io/fr/docs/) · [R082](https://www.oreilly.com/library/view/security-chaos-engineering/9781098113810/) |
| [0968 — Service Level Objectives](module-075-site-reliability-engineering/courses/0968-service-level-objectives.md) | [R081](https://sre.google/books/) · [R076](https://opentelemetry.io/fr/docs/) |
| [0969 — Service Level Agreements](module-075-site-reliability-engineering/courses/0969-service-level-agreements.md) | [R081](https://sre.google/books/) · [R076](https://opentelemetry.io/fr/docs/) · [R082](https://www.oreilly.com/library/view/security-chaos-engineering/9781098113810/) |
| [0970 — Error Budgets](module-075-site-reliability-engineering/courses/0970-error-budgets.md) | [R081](https://sre.google/books/) · [R076](https://opentelemetry.io/fr/docs/) |
| [0971 — Infrastructure Reliability](module-075-site-reliability-engineering/courses/0971-infrastructure-reliability.md) | [R081](https://sre.google/books/) · [R076](https://opentelemetry.io/fr/docs/) · [R082](https://www.oreilly.com/library/view/security-chaos-engineering/9781098113810/) |
| [0972 — Observability Engineering](module-075-site-reliability-engineering/courses/0972-observability-engineering.md) | [R076](https://opentelemetry.io/fr/docs/) · [R081](https://sre.google/books/) · [LAB-R27](https://opentelemetry.io/docs/demo/) · [LAB-R28](https://prometheus.io/docs/prometheus/latest/getting_started/) · [LAB-R29](https://grafana.com/docs/grafana/latest/fundamentals/getting-started/first-dashboards/) |
| [0973 — Distributed Tracing](module-075-site-reliability-engineering/courses/0973-distributed-tracing.md) | [R076](https://opentelemetry.io/fr/docs/) · [R081](https://sre.google/books/) · [LAB-R27](https://opentelemetry.io/docs/demo/) |
| [0974 — Production Alerting](module-075-site-reliability-engineering/courses/0974-production-alerting.md) | [R081](https://sre.google/books/) · [R076](https://opentelemetry.io/fr/docs/) · [R082](https://www.oreilly.com/library/view/security-chaos-engineering/9781098113810/) |
| [0975 — Reliability Testing](module-075-site-reliability-engineering/courses/0975-reliability-testing.md) | [R081](https://sre.google/books/) · [R076](https://opentelemetry.io/fr/docs/) · [R082](https://www.oreilly.com/library/view/security-chaos-engineering/9781098113810/) |

### Module 076 — Platform Engineering

[Ouvrir le module](module-076-platform-engineering/README.md) · 10 cours planifiés

**Commencer par :** [R079 · Cloud Native DevOps with Kubernetes](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065 · Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R079 · Cloud Native DevOps with Kubernetes](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) | Référence principale · Livre | Commercial / EN | Opérations, Kubernetes et pipelines. |
| [R065 · Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) | Référence principale · Documentation/labs | Libre / EN | Pods, déploiements, services. |
| [R067 · Terraform Tutorials — HashiCorp](https://docs.hashicorp.com/terraform/tutorials) | Référence principale · Cours/labs | Libre / coûts cloud possibles / EN | Infrastructure as Code et états. |
| [X19 · Helm documentation](https://docs.helm.sh/docs/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Kubernetes packaging and deployments |
| [R073 · Open Policy Agent](https://www.openpolicyagent.org/docs) | Référence principale · Documentation | Libre / EN | Policy as Code, règles et validation. |
| [R127 · SPIFFE / SPIRE](https://spiffe.io/docs/latest/spire-about/) | Référence principale · Documentation | Libre / EN | Identité de workload et fédération. |
| [M49 · Backstage — What is Backstage?](https://backstage.io/docs/overview/what-is-backstage/) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Plateformes développeurs et catalogues logiciels. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0976 — Platform Engineering Fundamentals](module-076-platform-engineering/courses/0976-platform-engineering-fundamentals.md) | [R079](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R067](https://docs.hashicorp.com/terraform/tutorials) |
| [0977 — Internal Developer Platforms](module-076-platform-engineering/courses/0977-internal-developer-platforms.md) | [R079](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R067](https://docs.hashicorp.com/terraform/tutorials) |
| [0978 — Developer Self-Service](module-076-platform-engineering/courses/0978-developer-self-service.md) | [R079](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R067](https://docs.hashicorp.com/terraform/tutorials) |
| [0979 — Backstage](module-076-platform-engineering/courses/0979-backstage.md) | [R079](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R067](https://docs.hashicorp.com/terraform/tutorials) |
| [0980 — Golden Paths](module-076-platform-engineering/courses/0980-golden-paths.md) | [R079](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R067](https://docs.hashicorp.com/terraform/tutorials) |
| [0981 — Infrastructure Templates](module-076-platform-engineering/courses/0981-infrastructure-templates.md) | [R079](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R067](https://docs.hashicorp.com/terraform/tutorials) |
| [0982 — Kubernetes Operators](module-076-platform-engineering/courses/0982-kubernetes-operators.md) | [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R079](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) |
| [0983 — Crossplane](module-076-platform-engineering/courses/0983-crossplane.md) | [R079](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R067](https://docs.hashicorp.com/terraform/tutorials) |
| [0984 — Platform Security](module-076-platform-engineering/courses/0984-platform-security.md) | [R079](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R067](https://docs.hashicorp.com/terraform/tutorials) |
| [0985 — Secure AI Developer Platforms](module-076-platform-engineering/courses/0985-secure-ai-developer-platforms.md) | [R079](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R067](https://docs.hashicorp.com/terraform/tutorials) |

### Module 077 — Cloud FinOps

[Ouvrir le module](module-077-cloud-finops/README.md) · 10 cours planifiés

**Commencer par :** [R152 · FinOps Foundation Framework](https://www.finops.org/framework/) · [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R152 · FinOps Foundation Framework](https://www.finops.org/framework/) | Référence principale · Framework | Libre / EN | Valeur, coût et gouvernance des capacités cloud. |
| [R051 · AWS Well-Architected — Security](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) | Référence principale · Framework | Libre / EN | Objectifs de sécurité pour architectures AWS. |
| [R061 · Google Cloud Well-Architected — Security](https://docs.cloud.google.com/architecture/framework/security) | Référence principale · Framework | Libre / EN | Sécurité, confidentialité et conformité. |
| [X39 · AWS Documentation](https://docs.aws.amazon.com/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | AWS services: read matching service guide |
| [X40 · Microsoft Azure Documentation](https://learn.microsoft.com/azure) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Azure services: read matching service guide |
| [M29 · FinOps — Unit Economics](https://www.finops.org/framework/capabilities/unit-economics/) | Complément · Additional module reference — Référentiel | À vérifier / Vérifier langue / traduction | Coût unitaire et mesure de valeur. Accès et version à vérifier. |
| [M50 · Google Cloud — Cost optimization pillar](https://docs.cloud.google.com/architecture/framework/cost-optimization) | Complément · Additional module reference — Guide d'architecture | À vérifier / Vérifier langue / traduction | Conception cloud et optimisation des coûts. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0986 — FinOps Fundamentals](module-077-cloud-finops/courses/0986-finops-fundamentals.md) | [R152](https://www.finops.org/framework/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) |
| [0987 — Cloud Billing Management](module-077-cloud-finops/courses/0987-cloud-billing-management.md) | [R152](https://www.finops.org/framework/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0988 — Cloud Budgeting](module-077-cloud-finops/courses/0988-cloud-budgeting.md) | [R152](https://www.finops.org/framework/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0989 — Cloud Cost Monitoring](module-077-cloud-finops/courses/0989-cloud-cost-monitoring.md) | [R152](https://www.finops.org/framework/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) |
| [0990 — Resource Rightsizing](module-077-cloud-finops/courses/0990-resource-rightsizing.md) | [R152](https://www.finops.org/framework/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) · [R061](https://docs.cloud.google.com/architecture/framework/security) |
| [0991 — Kubernetes Cost Management](module-077-cloud-finops/courses/0991-kubernetes-cost-management.md) | [R066](https://kubernetes.io/docs/concepts/security/security-checklist/) · [R065](https://kubernetes.io/docs/tutorials/kubernetes-basics/) · [R152](https://www.finops.org/framework/) |
| [0992 — GPU Cost Optimization](module-077-cloud-finops/courses/0992-gpu-cost-optimization.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R152](https://www.finops.org/framework/) |
| [0993 — LLM Token Cost Optimization](module-077-cloud-finops/courses/0993-llm-token-cost-optimization.md) | [R084](https://www.khanacademy.org/math) · [R087](https://mml-book.github.io/) · [R152](https://www.finops.org/framework/) |
| [0994 — Security Cost Optimization](module-077-cloud-finops/courses/0994-security-cost-optimization.md) | [R084](https://www.khanacademy.org/math) · [R087](https://mml-book.github.io/) · [R152](https://www.finops.org/framework/) |
| [0995 — Cloud Cost Governance](module-077-cloud-finops/courses/0995-cloud-cost-governance.md) | [R152](https://www.finops.org/framework/) · [R051](https://docs.aws.amazon.com/wellarchitected/latest/framework/security.html) |

### Module 078 — Production AI Engineering

[Ouvrir le module](module-078-production-ai-engineering/README.md) · 10 cours planifiés

**Commencer par :** [R105 · Designing Machine Learning Systems — Chip Huyen](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106 · AI Engineering — Chip Huyen](https://huyenchip.com/books/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R105 · Designing Machine Learning Systems — Chip Huyen](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) | Référence principale · Livre | Commercial / EN | Architecture de systèmes ML de production. |
| [R106 · AI Engineering — Chip Huyen](https://huyenchip.com/books/) | Référence principale · Livre / page auteur | Commercial / EN | Construire des applications basées sur les modèles fondamentaux. |
| [R104 · Made With ML](https://madewithml.com/courses/mlops/) | Référence principale · Cours | Libre pour supports / EN | MLOps, tests et ingénierie des modèles. |
| [X53 · vLLM Quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Model serving |
| [X36 · MLflow Tracking Quickstart](https://www.mlflow.org/docs/latest/ml/getting-started/quickstart/) | Référence principale · Tutoriel | Lecture généralement libre; services/examens éventuels payants / EN | Tracking model experiments |
| [R076 · OpenTelemetry](https://opentelemetry.io/fr/docs/) | Référence principale · Documentation | Libre / FR/EN | Traces, métriques et logs. |
| [E17 · Redis documentation](https://redis.io/docs/latest/get-started/) | Complément · Documentation officielle / spécification | À vérifier / Vérifier langue / traduction | Documentation ciblée : Redis documentation |
| [M41 · Google Cloud Architecture Center — AI and ML](https://docs.cloud.google.com/architecture/ai-ml) | Complément · Additional module reference — Documentation d'architecture | À vérifier / Vérifier langue / traduction | Conception et production de systèmes IA. Accès et version à vérifier. |
| [M62 · OpenVINO Model Server](https://docs.openvino.ai/2025/model-server/ovms_what_is_openvino_model_server.html) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Déploiement et service de modèles d'inférence. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0996 — Production Machine Learning Systems](module-078-production-ai-engineering/courses/0996-production-machine-learning-systems.md) | [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106](https://huyenchip.com/books/) · [R104](https://madewithml.com/courses/mlops/) |
| [0997 — AI Application Scalability](module-078-production-ai-engineering/courses/0997-ai-application-scalability.md) | [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106](https://huyenchip.com/books/) · [R104](https://madewithml.com/courses/mlops/) |
| [0998 — Model Serving Performance](module-078-production-ai-engineering/courses/0998-model-serving-performance.md) | [X53](https://docs.vllm.ai/en/latest/getting_started/quickstart/) · [R106](https://huyenchip.com/books/) · [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) |
| [0999 — AI Application Availability](module-078-production-ai-engineering/courses/0999-ai-application-availability.md) | [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106](https://huyenchip.com/books/) · [R104](https://madewithml.com/courses/mlops/) |
| [1000 — LLM Caching](module-078-production-ai-engineering/courses/1000-llm-caching.md) | [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106](https://huyenchip.com/books/) · [R104](https://madewithml.com/courses/mlops/) · [E17](https://redis.io/docs/latest/get-started/) |
| [1001 — AI Gateway Management](module-078-production-ai-engineering/courses/1001-ai-gateway-management.md) | [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106](https://huyenchip.com/books/) · [R104](https://madewithml.com/courses/mlops/) |
| [1002 — AI API Rate Limiting](module-078-production-ai-engineering/courses/1002-ai-api-rate-limiting.md) | [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106](https://huyenchip.com/books/) · [R104](https://madewithml.com/courses/mlops/) |
| [1003 — Model Deployment Rollback](module-078-production-ai-engineering/courses/1003-model-deployment-rollback.md) | [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106](https://huyenchip.com/books/) · [R104](https://madewithml.com/courses/mlops/) |
| [1004 — AI Service Reliability](module-078-production-ai-engineering/courses/1004-ai-service-reliability.md) | [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106](https://huyenchip.com/books/) · [R104](https://madewithml.com/courses/mlops/) |
| [1005 — Production AI Troubleshooting](module-078-production-ai-engineering/courses/1005-production-ai-troubleshooting.md) | [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [R106](https://huyenchip.com/books/) · [R104](https://madewithml.com/courses/mlops/) |

## Preuve de compétence à produire

LAB-09 : tableau de bord, métriques, incident simulé et rapport de rétablissement.

[Catalogue des laboratoires et projets](../../resources/CLOUD-AI-SECURITY-PRACTICAL-LABS-AND-PROJECTS.md)

- [ ] J’ai étudié les ressources prioritaires pertinentes.
- [ ] Je peux expliquer les concepts sans recopier le cours.
- [ ] J’ai réalisé un exercice personnel ou une étude de cas documentée.
- [ ] J’ai vérifié les résultats, les limites et les risques de l’exercice.
- [ ] J’ai supprimé les secrets et données privées avant publication.

**Périmètre :** extraction et réorganisation des index de ressources disponibles (versions enrichies du 18 décembre 2026). La structure des dossiers et les chemins de leçons ont été vérifiés sur la copie de travail, pas sur l’intégralité de la version distante actuelle. Cette page n’écrase aucun cours ni index existant.
