# Niveau 08 — AI Infrastructure & Systems Security — Learning Resources

**5 modules · 50 cours · 30 identifiants de ressources dans ce niveau**

[Retour au niveau](./README.md) · [Index des ressources de tous les niveaux](../RESOURCES-INDEX.md) · [Curriculum complet](../../CURRICULUM.md)

[Catalogue par module](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-MODULE.md) · [Catalogue par leçon](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-LESSON.md)

## Objectif du niveau

Étudier les contraintes de sécurité de l’infrastructure IA, du matériel et des systèmes distribués.

## Comment apprendre

1. Choisis le module dans son ordre de progression. Commence par les deux références prioritaires; ne cherche pas à lire tout le catalogue.
2. Ouvre la fiche de la leçon et utilise les références spécifiques indiquées. Les compléments sont à consulter selon le besoin.
3. Fais des notes courtes, un schéma, un exercice et un test de rappel actif. Documente seulement le travail effectivement réalisé.
4. Les ressources sont des points de départ, pas des correspondances page à page ni des certifications acquises. Les contenus, langues, tarifs et conditions d’accès peuvent évoluer.
5. Pour les laboratoires, utilise uniquement des environnements autorisés et isolés, des données fictives et des budgets de test. Ne publie pas de secrets ou de données privées.

## Ressources prioritaires par module

| Module | Leçons | Commencer par |
|---|---:|---|
| [044 — Hardware & Firmware Security](module-044-hardware-and-firmware-security/README.md) | 10 | [R036 · MIT OCW — Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037 · Security Engineering — Ross Anderson](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) |
| [045 — Confidential Computing](module-045-confidential-computing/README.md) | 10 | [R128 · Confidential Computing Consortium](https://confidentialcomputing.io/) · [R129 · NVIDIA Confidential Computing](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) |
| [046 — High-Performance Computing Security](module-046-high-performance-computing-security/README.md) | 10 | [X03 · NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42 · NVIDIA Confidential Computing](https://docs.nvidia.com/confidential-computing/overview.html) |
| [047 — Distributed Systems Security](module-047-distributed-systems-security/README.md) | 10 | [X02 · MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.5840/) · [R099 · Designing Data-Intensive Applications](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) |
| [048 — Advanced AI Platform Engineering](module-048-advanced-ai-platform-engineering/README.md) | 10 | [R102 · Full Stack Deep Learning — LLM Bootcamp](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105 · Designing Machine Learning Systems — Chip Huyen](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) |

## Ressources détaillées par module

### Module 044 — Hardware & Firmware Security

[Ouvrir le module](module-044-hardware-and-firmware-security/README.md) · 10 cours planifiés

**Commencer par :** [R036 · MIT OCW — Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037 · Security Engineering — Ross Anderson](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R036 · MIT OCW — Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) | Référence principale · Cours universitaire | Libre / EN | Principes de sécurité des systèmes; cours historique, compléter avec docs actuelles. |
| [R037 · Security Engineering — Ross Anderson](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) | Référence principale · Livre | Commercial / extraits / EN | Ingénierie de systèmes fiables et sécurisés. |
| [X01 · Linux Kernel documentation](https://docs.kernel.org/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Linux kernel, isolation, memory, security |
| [X03 · NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | GPU architecture and parallel computing |
| [R128 · Confidential Computing Consortium](https://confidentialcomputing.io/) | Référence principale · Référence | Libre / EN | Environnements d'exécution de confiance. |
| [M18 · Trusted Computing Group — TPM 2.0 Library](https://www.trustedcomputinggroup.org/resources/documents/tpm-library-specification) | Complément · Additional module reference — Spécification | À vérifier / Vérifier langue / traduction | Architecture de confiance matérielle. Accès et version à vérifier. |
| [M19 · UEFI Specification](https://uefi.org/sites/default/files/resources/UEFI_Spec_Final_2.11.pdf#page=1610) | Complément · Additional module reference — Spécification | À vérifier / Vérifier langue / traduction | Étude de l'architecture firmware dans un environnement de recherche. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0656 — CPU Security Architecture](module-044-hardware-and-firmware-security/courses/0656-cpu-security-architecture.md) | [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [X01](https://docs.kernel.org/) |
| [0657 — GPU Security Architecture](module-044-hardware-and-firmware-security/courses/0657-gpu-security-architecture.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) |
| [0658 — Hardware Root of Trust](module-044-hardware-and-firmware-security/courses/0658-hardware-root-of-trust.md) | [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [X01](https://docs.kernel.org/) |
| [0659 — Trusted Platform Module](module-044-hardware-and-firmware-security/courses/0659-trusted-platform-module.md) | [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [X01](https://docs.kernel.org/) |
| [0660 — UEFI Security](module-044-hardware-and-firmware-security/courses/0660-uefi-security.md) | [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [X01](https://docs.kernel.org/) |
| [0661 — Secure Boot](module-044-hardware-and-firmware-security/courses/0661-secure-boot.md) | [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [X01](https://docs.kernel.org/) |
| [0662 — Measured Boot](module-044-hardware-and-firmware-security/courses/0662-measured-boot.md) | [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [X01](https://docs.kernel.org/) |
| [0663 — Firmware Integrity](module-044-hardware-and-firmware-security/courses/0663-firmware-integrity.md) | [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [X01](https://docs.kernel.org/) |
| [0664 — Hardware Side-Channel Defense](module-044-hardware-and-firmware-security/courses/0664-hardware-side-channel-defense.md) | [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [X01](https://docs.kernel.org/) |
| [0665 — Hardware Supply Chain Security](module-044-hardware-and-firmware-security/courses/0665-hardware-supply-chain-security.md) | [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [X01](https://docs.kernel.org/) |

### Module 045 — Confidential Computing

[Ouvrir le module](module-045-confidential-computing/README.md) · 10 cours planifiés

**Commencer par :** [R128 · Confidential Computing Consortium](https://confidentialcomputing.io/) · [R129 · NVIDIA Confidential Computing](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R128 · Confidential Computing Consortium](https://confidentialcomputing.io/) | Référence principale · Référence | Libre / EN | Environnements d'exécution de confiance. |
| [R129 · NVIDIA Confidential Computing](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) | Référence principale · Article technique fournisseur | Libre / EN | Frontières d'attestation, inférence confidentielle. |
| [X42 · NVIDIA Confidential Computing](https://docs.nvidia.com/confidential-computing/overview.html) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Confidential GPU workloads |
| [R132 · A Graduate Course in Applied Cryptography — Boneh et Shoup](https://crypto.stanford.edu/~dabo/cryptobook/) | Référence principale · Livre | Libre en ligne / EN | Cryptographie moderne et preuves. |
| [R127 · SPIFFE / SPIRE](https://spiffe.io/docs/latest/spire-about/) | Référence principale · Documentation | Libre / EN | Identité de workload et fédération. |
| [M57 · Confidential Computing Consortium — Technical Analysis](https://confidentialcomputing.io/wp-content/uploads/sites/10/2023/04/CCC-A-Technical-Analysis-of-Confidential-Computing-v1.2_updated_2022-11-02.pdf#page=17) | Complément · Additional module reference — Livre blanc technique | À vérifier / Vérifier langue / traduction | Concepts de confidential computing et analyse de confiance. Accès et version à vérifier. |
| [M18 · Trusted Computing Group — TPM 2.0 Library](https://www.trustedcomputinggroup.org/resources/documents/tpm-library-specification) | Complément · Additional module reference — Spécification | À vérifier / Vérifier langue / traduction | Architecture de confiance matérielle. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0666 — Data-in-Use Protection](module-045-confidential-computing/courses/0666-data-in-use-protection.md) | [R128](https://confidentialcomputing.io/) · [R129](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0667 — Intel SGX](module-045-confidential-computing/courses/0667-intel-sgx.md) | [R128](https://confidentialcomputing.io/) · [R129](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0668 — Intel TDX](module-045-confidential-computing/courses/0668-intel-tdx.md) | [R128](https://confidentialcomputing.io/) · [R129](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0669 — AMD SEV-SNP](module-045-confidential-computing/courses/0669-amd-sev-snp.md) | [R128](https://confidentialcomputing.io/) · [R129](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0670 — ARM TrustZone](module-045-confidential-computing/courses/0670-arm-trustzone.md) | [R128](https://confidentialcomputing.io/) · [R129](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0671 — NVIDIA Confidential Computing](module-045-confidential-computing/courses/0671-nvidia-confidential-computing.md) | [R128](https://confidentialcomputing.io/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R129](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) |
| [0672 — Remote Attestation](module-045-confidential-computing/courses/0672-remote-attestation.md) | [R128](https://confidentialcomputing.io/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R129](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) |
| [0673 — Confidential Containers](module-045-confidential-computing/courses/0673-confidential-containers.md) | [R128](https://confidentialcomputing.io/) · [R129](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0674 — Confidential Virtual Machines](module-045-confidential-computing/courses/0674-confidential-virtual-machines.md) | [R128](https://confidentialcomputing.io/) · [R129](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0675 — Confidential AI Inference](module-045-confidential-computing/courses/0675-confidential-ai-inference.md) | [R128](https://confidentialcomputing.io/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R129](https://developer.nvidia.com/blog/enabling-private-high-performance-production-ai-inference-with-nvidia-confidential-computing) |

### Module 046 — High-Performance Computing Security

[Ouvrir le module](module-046-high-performance-computing-security/README.md) · 10 cours planifiés

**Commencer par :** [X03 · NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42 · NVIDIA Confidential Computing](https://docs.nvidia.com/confidential-computing/overview.html)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [X03 · NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | GPU architecture and parallel computing |
| [X42 · NVIDIA Confidential Computing](https://docs.nvidia.com/confidential-computing/overview.html) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Confidential GPU workloads |
| [R128 · Confidential Computing Consortium](https://confidentialcomputing.io/) | Référence principale · Référence | Libre / EN | Environnements d'exécution de confiance. |
| [X02 · MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.5840/) | Référence principale · Cours universitaire | Lecture généralement libre; services/examens éventuels payants / EN | Replication, fault tolerance, consistency |
| [R077 · CNCF Security Whitepaper](https://tag-security.cncf.io/community/resources/security-whitepaper/) | Référence principale · Guide | Libre / EN | Architecture et sécurité cloud native. |
| [M40 · NIST SP 800-234 — HPC Security Overlay](https://csrc.nist.gov/pubs/sp/800/234/final) | Complément · Additional module reference — Référentiel | À vérifier / Vérifier langue / traduction | Contrôles adaptés aux environnements HPC. Accès et version à vérifier. |
| [M42 · MLCommons — MLPerf Training v6.1 results](https://mlcommons.org/2026/11/mlperf-training-v6-1-results/) | Complément · Additional module reference — Résultats de benchmark | À vérifier / Vérifier langue / traduction | Comprendre l'évaluation de performance et ses limites. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0676 — High-Performance Computing](module-046-high-performance-computing-security/courses/0676-high-performance-computing.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R128](https://confidentialcomputing.io/) |
| [0677 — GPU Cluster Architecture](module-046-high-performance-computing-security/courses/0677-gpu-cluster-architecture.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0678 — CUDA Fundamentals](module-046-high-performance-computing-security/courses/0678-cuda-fundamentals.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0679 — GPU Memory Isolation](module-046-high-performance-computing-security/courses/0679-gpu-memory-isolation.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0680 — Distributed GPU Computing](module-046-high-performance-computing-security/courses/0680-distributed-gpu-computing.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0681 — NVIDIA NCCL Security](module-046-high-performance-computing-security/courses/0681-nvidia-nccl-security.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R128](https://confidentialcomputing.io/) |
| [0682 — Slurm Workload Security](module-046-high-performance-computing-security/courses/0682-slurm-workload-security.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R128](https://confidentialcomputing.io/) |
| [0683 — HPC Network Security](module-046-high-performance-computing-security/courses/0683-hpc-network-security.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |
| [0684 — Supercomputer Security Architecture](module-046-high-performance-computing-security/courses/0684-supercomputer-security-architecture.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R128](https://confidentialcomputing.io/) |
| [0685 — Multi-Tenant GPU Security](module-046-high-performance-computing-security/courses/0685-multi-tenant-gpu-security.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) |

### Module 047 — Distributed Systems Security

[Ouvrir le module](module-047-distributed-systems-security/README.md) · 10 cours planifiés

**Commencer par :** [X02 · MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.5840/) · [R099 · Designing Data-Intensive Applications](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [X02 · MIT 6.5840 Distributed Systems](https://pdos.csail.mit.edu/6.5840/) | Référence principale · Cours universitaire | Lecture généralement libre; services/examens éventuels payants / EN | Replication, fault tolerance, consistency |
| [R099 · Designing Data-Intensive Applications](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) | Référence principale · Livre | Commercial / EN | Systèmes distribués, données, cohérence et fiabilité. |
| [R130 · Learn TLA+](https://www.learntla.com/) | Référence principale · Cours | Libre / EN | Spécification et model checking des systèmes. |
| [R131 · Leslie Lamport — TLA+ Video Course](https://lamport.azurewebsites.net/video/videos.html) | Référence principale · Cours vidéo | Libre / EN | Modèles d'états, invariants et spécification. |
| [R141 · NIST Zero Trust Architecture SP 800-207](https://www.nist.gov/publications/zero-trust-architecture) | Référence principale · Standard de référence | Libre / EN | Architecture Zero Trust et décisions d'accès. |
| [P19 · GitHub secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning) | Complément · Documentation | À vérifier / Vérifier langue / traduction | Détecter les secrets accidentellement ajoutés à un dépôt autorisé |
| [M53 · Microsoft Azure — Event-driven architecture](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven) | Complément · Additional module reference — Guide d'architecture | À vérifier / Vérifier langue / traduction | Systèmes distribués, découplage et événements. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0686 — Distributed Systems Architecture](module-047-distributed-systems-security/courses/0686-distributed-systems-architecture.md) | [X02](https://pdos.csail.mit.edu/6.5840/) · [R099](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) |
| [0687 — Consensus Algorithms](module-047-distributed-systems-security/courses/0687-consensus-algorithms.md) | [X02](https://pdos.csail.mit.edu/6.5840/) · [R099](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) |
| [0688 — Byzantine Fault Tolerance](module-047-distributed-systems-security/courses/0688-byzantine-fault-tolerance.md) | [X02](https://pdos.csail.mit.edu/6.5840/) · [R099](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) |
| [0689 — Distributed Authentication](module-047-distributed-systems-security/courses/0689-distributed-authentication.md) | [X02](https://pdos.csail.mit.edu/6.5840/) · [R099](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) · [R130](https://www.learntla.com/) |
| [0690 — Distributed Authorization](module-047-distributed-systems-security/courses/0690-distributed-authorization.md) | [X02](https://pdos.csail.mit.edu/6.5840/) · [R099](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) · [R130](https://www.learntla.com/) |
| [0691 — SPIFFE Workload Identity](module-047-distributed-systems-security/courses/0691-spiffe-workload-identity.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R127](https://spiffe.io/docs/latest/spire-about/) · [X02](https://pdos.csail.mit.edu/6.5840/) |
| [0692 — SPIRE](module-047-distributed-systems-security/courses/0692-spire.md) | [R141](https://www.nist.gov/publications/zero-trust-architecture) · [R127](https://spiffe.io/docs/latest/spire-about/) · [X02](https://pdos.csail.mit.edu/6.5840/) |
| [0693 — Distributed Secrets Management](module-047-distributed-systems-security/courses/0693-distributed-secrets-management.md) | [X02](https://pdos.csail.mit.edu/6.5840/) · [R099](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) · [R130](https://www.learntla.com/) · [P19](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning) |
| [0694 — Distributed Trust Management](module-047-distributed-systems-security/courses/0694-distributed-trust-management.md) | [X02](https://pdos.csail.mit.edu/6.5840/) · [R099](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) · [R130](https://www.learntla.com/) |
| [0695 — Distributed System Resilience](module-047-distributed-systems-security/courses/0695-distributed-system-resilience.md) | [X02](https://pdos.csail.mit.edu/6.5840/) · [R099](https://www.oreilly.com/library/view/designing-data-intensive/9781098119058/) · [R130](https://www.learntla.com/) |

### Module 048 — Advanced AI Platform Engineering

[Ouvrir le module](module-048-advanced-ai-platform-engineering/README.md) · 10 cours planifiés

**Commencer par :** [R102 · Full Stack Deep Learning — LLM Bootcamp](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105 · Designing Machine Learning Systems — Chip Huyen](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R102 · Full Stack Deep Learning — LLM Bootcamp](https://fullstackdeeplearning.com/llm-bootcamp/) | Référence principale · Cours/vidéos | Libre / EN | Développement et évaluation des applications LLM. |
| [R105 · Designing Machine Learning Systems — Chip Huyen](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) | Référence principale · Livre | Commercial / EN | Architecture de systèmes ML de production. |
| [X53 · vLLM Quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Model serving |
| [X03 · NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | GPU architecture and parallel computing |
| [R079 · Cloud Native DevOps with Kubernetes](https://www.oreilly.com/library/view/cloud-native-devops/9781492040750/) | Référence principale · Livre | Commercial / EN | Opérations, Kubernetes et pipelines. |
| [X36 · MLflow Tracking Quickstart](https://www.mlflow.org/docs/latest/ml/getting-started/quickstart/) | Référence principale · Tutoriel | Lecture généralement libre; services/examens éventuels payants / EN | Tracking model experiments |
| [M16 · NVIDIA GPU Operator documentation](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/getting-started.html) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Architecture et gestion des workloads GPU; choisir la version déployée. Accès et version à vérifier. |
| [M42 · MLCommons — MLPerf Training v6.1 results](https://mlcommons.org/2026/11/mlperf-training-v6-1-results/) | Complément · Additional module reference — Résultats de benchmark | À vérifier / Vérifier langue / traduction | Comprendre l'évaluation de performance et ses limites. Accès et version à vérifier. |
| [M58 · vLLM — Distributed inference and serving](https://docs.vllm.ai/en/stable/serving/parallelism_scaling/) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Stratégies de parallélisme et mise à l’échelle des inférences distribuées. Accès et version à vérifier. |
| [M62 · OpenVINO Model Server](https://docs.openvino.ai/2025/model-server/ovms_what_is_openvino_model_server.html) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Déploiement et service de modèles d'inférence. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0696 — AI Data Center Architecture](module-048-advanced-ai-platform-engineering/courses/0696-ai-data-center-architecture.md) | [R102](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [X53](https://docs.vllm.ai/en/latest/getting_started/quickstart/) |
| [0697 — AI Supercomputing](module-048-advanced-ai-platform-engineering/courses/0697-ai-supercomputing.md) | [R102](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [X53](https://docs.vllm.ai/en/latest/getting_started/quickstart/) |
| [0698 — Secure Model Parallelism](module-048-advanced-ai-platform-engineering/courses/0698-secure-model-parallelism.md) | [R102](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [X53](https://docs.vllm.ai/en/latest/getting_started/quickstart/) |
| [0699 — Secure Data Parallelism](module-048-advanced-ai-platform-engineering/courses/0699-secure-data-parallelism.md) | [R102](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [X53](https://docs.vllm.ai/en/latest/getting_started/quickstart/) |
| [0700 — Distributed Inference Security](module-048-advanced-ai-platform-engineering/courses/0700-distributed-inference-security.md) | [R102](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [X53](https://docs.vllm.ai/en/latest/getting_started/quickstart/) |
| [0701 — AI Workload Scheduling](module-048-advanced-ai-platform-engineering/courses/0701-ai-workload-scheduling.md) | [R102](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [X53](https://docs.vllm.ai/en/latest/getting_started/quickstart/) |
| [0702 — Secure GPU Orchestration](module-048-advanced-ai-platform-engineering/courses/0702-secure-gpu-orchestration.md) | [X03](https://docs.nvidia.com/cuda/cuda-programming-guide/) · [X42](https://docs.nvidia.com/confidential-computing/overview.html) · [R102](https://fullstackdeeplearning.com/llm-bootcamp/) |
| [0703 — AI Model Isolation](module-048-advanced-ai-platform-engineering/courses/0703-ai-model-isolation.md) | [R102](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [X53](https://docs.vllm.ai/en/latest/getting_started/quickstart/) |
| [0704 — Secure Inference Acceleration](module-048-advanced-ai-platform-engineering/courses/0704-secure-inference-acceleration.md) | [R102](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [X53](https://docs.vllm.ai/en/latest/getting_started/quickstart/) |
| [0705 — Hyperscale AI Infrastructure Security](module-048-advanced-ai-platform-engineering/courses/0705-hyperscale-ai-infrastructure-security.md) | [R102](https://fullstackdeeplearning.com/llm-bootcamp/) · [R105](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) · [X53](https://docs.vllm.ai/en/latest/getting_started/quickstart/) |

## Preuve de compétence à produire

Étude architecturale avec hypothèses, limites et mesures reproductibles.

[Catalogue des laboratoires et projets](../../resources/CLOUD-AI-SECURITY-PRACTICAL-LABS-AND-PROJECTS.md)

- [ ] J’ai étudié les ressources prioritaires pertinentes.
- [ ] Je peux expliquer les concepts sans recopier le cours.
- [ ] J’ai réalisé un exercice personnel ou une étude de cas documentée.
- [ ] J’ai vérifié les résultats, les limites et les risques de l’exercice.
- [ ] J’ai supprimé les secrets et données privées avant publication.

**Périmètre :** extraction et réorganisation des index de ressources disponibles (versions enrichies du 18 décembre 2026). La structure des dossiers et les chemins de leçons ont été vérifiés sur la copie de travail, pas sur l’intégralité de la version distante actuelle. Cette page n’écrase aucun cours ni index existant.
