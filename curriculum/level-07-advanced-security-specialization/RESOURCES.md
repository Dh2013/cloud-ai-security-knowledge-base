# Niveau 07 — Advanced Security Specialization — Learning Resources

**5 modules · 50 cours · 33 identifiants de ressources dans ce niveau**

[Retour au niveau](./README.md) · [Index des ressources de tous les niveaux](../RESOURCES-INDEX.md) · [Curriculum complet](../../CURRICULUM.md)

[Catalogue par module](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-MODULE.md) · [Catalogue par leçon](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-LESSON.md)

## Objectif du niveau

Approfondir la sécurité des systèmes, réseaux, cryptographie et plateformes.

## Comment apprendre

1. Choisis le module dans son ordre de progression. Commence par les deux références prioritaires; ne cherche pas à lire tout le catalogue.
2. Ouvre la fiche de la leçon et utilise les références spécifiques indiquées. Les compléments sont à consulter selon le besoin.
3. Fais des notes courtes, un schéma, un exercice et un test de rappel actif. Documente seulement le travail effectivement réalisé.
4. Les ressources sont des points de départ, pas des correspondances page à page ni des certifications acquises. Les contenus, langues, tarifs et conditions d’accès peuvent évoluer.
5. Pour les laboratoires, utilise uniquement des environnements autorisés et isolés, des données fictives et des budgets de test. Ne publie pas de secrets ou de données privées.

## Ressources prioritaires par module

| Module | Leçons | Commencer par |
|---|---:|---|
| [039 — Advanced Operating System Security](module-039-advanced-operating-system-security/README.md) | 10 | [R016 · Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [X01 · Linux Kernel documentation](https://docs.kernel.org/) |
| [040 — Advanced Network Security](module-040-advanced-network-security/README.md) | 10 | [R018 · Computer Networking: A Top-Down Approach — Kurose et Ross](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019 · Wireshark User's Guide](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) |
| [041 — Cryptographic Engineering](module-041-cryptographic-engineering/README.md) | 10 | [R132 · A Graduate Course in Applied Cryptography — Boneh et Shoup](https://crypto.stanford.edu/~dabo/cryptobook/) · [R133 · MIT Advanced Topics in Cryptography](https://advancedcrypto.github.io/) |
| [042 — Post-Quantum Security](module-042-post-quantum-security/README.md) | 10 | [R134 · NIST Post-Quantum Cryptography — FIPS](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132 · A Graduate Course in Applied Cryptography — Boneh et Shoup](https://crypto.stanford.edu/~dabo/cryptobook/) |
| [043 — Advanced Application Security](module-043-advanced-application-security/README.md) | 10 | [R030 · PortSwigger Web Security Academy](https://portswigger.net/web-security) · [R031 · OWASP Juice Shop](https://owasp.org/projects/juice-shop?tab=overview) |

## Ressources détaillées par module

### Module 039 — Advanced Operating System Security

[Ouvrir le module](module-039-advanced-operating-system-security/README.md) · 10 cours planifiés

**Commencer par :** [R016 · Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [X01 · Linux Kernel documentation](https://docs.kernel.org/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R016 · Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) | Référence principale · Livre | Libre / EN | Virtualisation, concurrence, mémoire et stockage. |
| [X01 · Linux Kernel documentation](https://docs.kernel.org/) | Référence principale · Documentation | Lecture généralement libre; services/examens éventuels payants / EN | Linux kernel, isolation, memory, security |
| [R036 · MIT OCW — Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) | Référence principale · Cours universitaire | Libre / EN | Principes de sécurité des systèmes; cours historique, compléter avec docs actuelles. |
| [R037 · Security Engineering — Ross Anderson](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) | Référence principale · Livre | Commercial / extraits / EN | Ingénierie de systèmes fiables et sécurisés. |
| [X32 · CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) | Référence principale · Guides | Lecture généralement libre; services/examens éventuels payants / EN | Configuration hardening |
| [E14 · Microsoft Sysinternals Suite](https://learn.microsoft.com/sysinternals/downloads/sysinternals-suite) | Complément · Documentation officielle / spécification | À vérifier / Vérifier langue / traduction | Documentation ciblée : Microsoft Sysinternals Suite |
| [P25 · OpenTelemetry Security](https://opentelemetry.io/docs/security/) | Complément · Documentation sécurité | À vérifier / Vérifier langue / traduction | Protéger un pipeline de télémétrie et éviter les données sensibles dans les logs |
| [M20 · Linux Kernel Self-Protection](https://docs.kernel.org/security/self-protection.html) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Mécanismes de protection et durcissement du noyau. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0606 — Linux Kernel Architecture](module-039-advanced-operating-system-security/courses/0606-linux-kernel-architecture.md) | [X01](https://docs.kernel.org/) · [R016](https://pages.cs.wisc.edu/~remzi/OSTEP/) |
| [0607 — Linux Kernel Security](module-039-advanced-operating-system-security/courses/0607-linux-kernel-security.md) | [X01](https://docs.kernel.org/) · [R016](https://pages.cs.wisc.edu/~remzi/OSTEP/) |
| [0608 — Windows Internals](module-039-advanced-operating-system-security/courses/0608-windows-internals.md) | [R016](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [X01](https://docs.kernel.org/) · [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [E14](https://learn.microsoft.com/sysinternals/downloads/sysinternals-suite) |
| [0609 — Windows Kernel Security](module-039-advanced-operating-system-security/courses/0609-windows-kernel-security.md) | [X01](https://docs.kernel.org/) · [R016](https://pages.cs.wisc.edu/~remzi/OSTEP/) |
| [0610 — Memory Protection Mechanisms](module-039-advanced-operating-system-security/courses/0610-memory-protection-mechanisms.md) | [R016](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [X01](https://docs.kernel.org/) · [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) |
| [0611 — Secure Memory Management](module-039-advanced-operating-system-security/courses/0611-secure-memory-management.md) | [R016](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [X01](https://docs.kernel.org/) · [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) |
| [0612 — SELinux](module-039-advanced-operating-system-security/courses/0612-selinux.md) | [R016](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [X01](https://docs.kernel.org/) · [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) |
| [0613 — AppArmor](module-039-advanced-operating-system-security/courses/0613-apparmor.md) | [R016](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [X01](https://docs.kernel.org/) · [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) |
| [0614 — Seccomp Security](module-039-advanced-operating-system-security/courses/0614-seccomp-security.md) | [R016](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [X01](https://docs.kernel.org/) · [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) |
| [0615 — eBPF Security Monitoring](module-039-advanced-operating-system-security/courses/0615-ebpf-security-monitoring.md) | [R016](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [X01](https://docs.kernel.org/) · [R036](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) · [P25](https://opentelemetry.io/docs/security/) |

### Module 040 — Advanced Network Security

[Ouvrir le module](module-040-advanced-network-security/README.md) · 10 cours planifiés

**Commencer par :** [R018 · Computer Networking: A Top-Down Approach — Kurose et Ross](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019 · Wireshark User's Guide](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R018 · Computer Networking: A Top-Down Approach — Kurose et Ross](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) | Référence principale · Livre | Commercial / EN | Approfondissement des protocoles réseau. |
| [R019 · Wireshark User's Guide](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) | Référence principale · Documentation | Libre / EN | Capture et lecture du trafic réseau autorisé. |
| [R046 · Zeek Quick Start](https://docs.zeek.org/en/current/quickstart.html) | Référence principale · Documentation | Libre / EN | Observation réseau dans un lab autorisé. |
| [R047 · Suricata Quickstart](https://docs.suricata.io/en/suricata-7.0.14/quickstart.html) | Référence principale · Documentation | Libre / EN | IDS réseau en environnement isolé; consulter version actuelle. |
| [R038 · Practical Packet Analysis — Chris Sanders](https://nostarch.com/packetanalysis3) | Référence principale · Livre | Commercial / EN | Analyse de paquets et méthodes de diagnostic. |
| [R141 · NIST Zero Trust Architecture SP 800-207](https://www.nist.gov/publications/zero-trust-architecture) | Référence principale · Standard de référence | Libre / EN | Architecture Zero Trust et décisions d'accès. |
| [P27 · Security Onion](https://docs.securityonion.net/en/3/main/introduction/) | Complément · Documentation / outil | À vérifier / Vérifier langue / traduction | Étudier la surveillance réseau et la recherche d'événements sur des captures autorisées |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0616 — Software-Defined Networking](module-040-advanced-network-security/courses/0616-software-defined-networking.md) | [R018](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) · [R046](https://docs.zeek.org/en/current/quickstart.html) |
| [0617 — SDN Security](module-040-advanced-network-security/courses/0617-sdn-security.md) | [R018](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) · [R046](https://docs.zeek.org/en/current/quickstart.html) |
| [0618 — BGP Security](module-040-advanced-network-security/courses/0618-bgp-security.md) | [R018](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) · [R046](https://docs.zeek.org/en/current/quickstart.html) |
| [0619 — DNSSEC](module-040-advanced-network-security/courses/0619-dnssec.md) | [R018](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) · [R046](https://docs.zeek.org/en/current/quickstart.html) |
| [0620 — Network Microsegmentation](module-040-advanced-network-security/courses/0620-network-microsegmentation.md) | [R018](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) · [R046](https://docs.zeek.org/en/current/quickstart.html) |
| [0621 — Network Access Control](module-040-advanced-network-security/courses/0621-network-access-control.md) | [R018](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) · [R046](https://docs.zeek.org/en/current/quickstart.html) |
| [0622 — Encrypted Traffic Analysis](module-040-advanced-network-security/courses/0622-encrypted-traffic-analysis.md) | [R018](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) · [R046](https://docs.zeek.org/en/current/quickstart.html) |
| [0623 — Advanced Network Forensics](module-040-advanced-network-security/courses/0623-advanced-network-forensics.md) | [X30](https://csrc.nist.gov/Projects/incident-response) · [R029](https://cyberdefenders.org/blue-team-labs/) · [R018](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [P27](https://docs.securityonion.net/en/3/main/introduction/) |
| [0624 — Network Detection and Response](module-040-advanced-network-security/courses/0624-network-detection-and-response.md) | [R018](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) · [R046](https://docs.zeek.org/en/current/quickstart.html) · [P27](https://docs.securityonion.net/en/3/main/introduction/) |
| [0625 — Distributed Network Security](module-040-advanced-network-security/courses/0625-distributed-network-security.md) | [R018](https://www.pearson.com/en-us/subject-catalog/p/computer-networking-a-top-down-approach/P200000013385) · [R019](https://www.wireshark.org/download/docs/Wireshark%20User%27s%20Guide.pdf) · [R046](https://docs.zeek.org/en/current/quickstart.html) |

### Module 041 — Cryptographic Engineering

[Ouvrir le module](module-041-cryptographic-engineering/README.md) · 10 cours planifiés

**Commencer par :** [R132 · A Graduate Course in Applied Cryptography — Boneh et Shoup](https://crypto.stanford.edu/~dabo/cryptobook/) · [R133 · MIT Advanced Topics in Cryptography](https://advancedcrypto.github.io/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R132 · A Graduate Course in Applied Cryptography — Boneh et Shoup](https://crypto.stanford.edu/~dabo/cryptobook/) | Référence principale · Livre | Libre en ligne / EN | Cryptographie moderne et preuves. |
| [R133 · MIT Advanced Topics in Cryptography](https://advancedcrypto.github.io/) | Référence principale · Cours universitaire | Libre pour supports publics / EN | Cryptographie avancée; prérequis mathématiques. |
| [R037 · Security Engineering — Ross Anderson](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) | Référence principale · Livre | Commercial / extraits / EN | Ingénierie de systèmes fiables et sécurisés. |
| [R139 · IETF Standards Process](https://www.ietf.org/process/process/) | Référence principale · Standards | Libre / EN | Spécifications, consensus, interopérabilité et processus. |
| [M23 · NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/Projects/Cryptographic-Standards-and-Guidelines/) | Complément · Additional module reference — Références | À vérifier / Vérifier langue / traduction | Normes et recommandations cryptographiques. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0626 — Number Theory for Cryptography](module-041-cryptographic-engineering/courses/0626-number-theory-for-cryptography.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R133](https://advancedcrypto.github.io/) |
| [0627 — Abstract Algebra](module-041-cryptographic-engineering/courses/0627-abstract-algebra.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R133](https://advancedcrypto.github.io/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) |
| [0628 — Elliptic Curve Cryptography](module-041-cryptographic-engineering/courses/0628-elliptic-curve-cryptography.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R133](https://advancedcrypto.github.io/) |
| [0629 — Cryptographic Protocol Design](module-041-cryptographic-engineering/courses/0629-cryptographic-protocol-design.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R133](https://advancedcrypto.github.io/) |
| [0630 — Zero-Knowledge Proofs](module-041-cryptographic-engineering/courses/0630-zero-knowledge-proofs.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R133](https://advancedcrypto.github.io/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) |
| [0631 — Threshold Cryptography](module-041-cryptographic-engineering/courses/0631-threshold-cryptography.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R133](https://advancedcrypto.github.io/) |
| [0632 — Cryptographic Key Lifecycle](module-041-cryptographic-engineering/courses/0632-cryptographic-key-lifecycle.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R133](https://advancedcrypto.github.io/) |
| [0633 — Cryptographic Agility](module-041-cryptographic-engineering/courses/0633-cryptographic-agility.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R133](https://advancedcrypto.github.io/) |
| [0634 — Cryptographic Implementation Security](module-041-cryptographic-engineering/courses/0634-cryptographic-implementation-security.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R133](https://advancedcrypto.github.io/) |
| [0635 — Cryptographic Protocol Verification](module-041-cryptographic-engineering/courses/0635-cryptographic-protocol-verification.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R133](https://advancedcrypto.github.io/) |

### Module 042 — Post-Quantum Security

[Ouvrir le module](module-042-post-quantum-security/README.md) · 10 cours planifiés

**Commencer par :** [R134 · NIST Post-Quantum Cryptography — FIPS](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132 · A Graduate Course in Applied Cryptography — Boneh et Shoup](https://crypto.stanford.edu/~dabo/cryptobook/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R134 · NIST Post-Quantum Cryptography — FIPS](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) | Référence principale · Référence | Libre / EN | Point d'entrée vers standards post-quantiques; consulter versions officielles. |
| [R132 · A Graduate Course in Applied Cryptography — Boneh et Shoup](https://crypto.stanford.edu/~dabo/cryptobook/) | Référence principale · Livre | Libre en ligne / EN | Cryptographie moderne et preuves. |
| [R133 · MIT Advanced Topics in Cryptography](https://advancedcrypto.github.io/) | Référence principale · Cours universitaire | Libre pour supports publics / EN | Cryptographie avancée; prérequis mathématiques. |
| [R137 · NeurIPS Proceedings](https://proceedings.neurips.cc/) | Référence principale · Recherche | Libre / EN | Articles et recherche ML. |
| [P06 · OWASP Threat Dragon](https://github.com/owasp/threat-dragon) | Complément · Outil open source | À vérifier / Vérifier langue / traduction | Modéliser les flux, actifs, frontières de confiance et menaces |
| [M23 · NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/Projects/Cryptographic-Standards-and-Guidelines/) | Complément · Additional module reference — Références | À vérifier / Vérifier langue / traduction | Normes et recommandations cryptographiques. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0636 — Quantum Computing Fundamentals](module-042-post-quantum-security/courses/0636-quantum-computing-fundamentals.md) | [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R133](https://advancedcrypto.github.io/) |
| [0637 — Quantum Threat Modeling](module-042-post-quantum-security/courses/0637-quantum-threat-modeling.md) | [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R133](https://advancedcrypto.github.io/) · [P06](https://github.com/owasp/threat-dragon) |
| [0638 — Quantum-Safe Architecture](module-042-post-quantum-security/courses/0638-quantum-safe-architecture.md) | [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R133](https://advancedcrypto.github.io/) |
| [0639 — Lattice-Based Cryptography](module-042-post-quantum-security/courses/0639-lattice-based-cryptography.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) |
| [0640 — ML-KEM](module-042-post-quantum-security/courses/0640-ml-kem.md) | [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R133](https://advancedcrypto.github.io/) |
| [0641 — ML-DSA](module-042-post-quantum-security/courses/0641-ml-dsa.md) | [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R133](https://advancedcrypto.github.io/) |
| [0642 — SLH-DSA](module-042-post-quantum-security/courses/0642-slh-dsa.md) | [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R133](https://advancedcrypto.github.io/) |
| [0643 — Post-Quantum TLS](module-042-post-quantum-security/courses/0643-post-quantum-tls.md) | [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132](https://crypto.stanford.edu/~dabo/cryptobook/) |
| [0644 — Post-Quantum Cloud Security](module-042-post-quantum-security/courses/0644-post-quantum-cloud-security.md) | [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) · [R132](https://crypto.stanford.edu/~dabo/cryptobook/) |
| [0645 — Cryptographic Migration Strategy](module-042-post-quantum-security/courses/0645-cryptographic-migration-strategy.md) | [R132](https://crypto.stanford.edu/~dabo/cryptobook/) · [R037](https://www.oreilly.com/library/view/security-engineering-3rd/9781119642787/) · [R134](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved) |

### Module 043 — Advanced Application Security

[Ouvrir le module](module-043-advanced-application-security/README.md) · 10 cours planifiés

**Commencer par :** [R030 · PortSwigger Web Security Academy](https://portswigger.net/web-security) · [R031 · OWASP Juice Shop](https://owasp.org/projects/juice-shop?tab=overview)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R030 · PortSwigger Web Security Academy](https://portswigger.net/web-security) | Référence principale · Cours/labs | Libre / EN | Sécurité web, vulnérabilités et défenses en labs autorisés. |
| [R031 · OWASP Juice Shop](https://owasp.org/projects/juice-shop?tab=overview) | Référence principale · Lab local | Libre / EN | Application intentionnellement vulnérable, à isoler. |
| [X44 · OWASP ASVS](https://asvs.owasp.org/) | Référence principale · Référentiel | Lecture généralement libre; services/examens éventuels payants / EN | Application security verification |
| [X45 · OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) | Référence principale · Guide | Lecture généralement libre; services/examens éventuels payants / EN | API security |
| [R036 · MIT OCW — Computer Systems Security](https://ocw.mit.edu/courses/6-858-computer-systems-security-fall-2014/) | Référence principale · Cours universitaire | Libre / EN | Principes de sécurité des systèmes; cours historique, compléter avec docs actuelles. |
| [R142 · NIST SSDF SP 800-218](https://csrc.nist.gov/Projects/ssdf) | Référence principale · Framework | Libre / EN | Développement logiciel sécurisé; consulter les versions. |
| [P42 · Google Security Research](https://google.github.io/security-research/) | Complément · Dépôt de recherche | À vérifier / Vérifier langue / traduction | Lire les publications et apprendre à documenter des problèmes de sécurité en laboratoire |
| [P10 · NIST NVD](https://nvd.nist.gov/vuln) | Complément · Base de vulnérabilités | À vérifier / Vérifier langue / traduction | Consulter les fiches CVE et les métadonnées de vulnérabilités |
| [LAB-R19 · OWASP Web Security Testing Guide](https://wstg.owasp.org/) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Plan scoped, authorized security verification and remediation. |
| [P05 · OWASP Cheat Sheet Series](https://owasp.org/projects/cheat-sheet-series) | Complément · Guides techniques | À vérifier / Vérifier langue / traduction | Consulter les bonnes pratiques par domaine applicatif |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0646 — Secure Application Design Patterns](module-043-advanced-application-security/courses/0646-secure-application-design-patterns.md) | [R030](https://portswigger.net/web-security) · [R031](https://owasp.org/projects/juice-shop?tab=overview) · [X44](https://asvs.owasp.org/) |
| [0647 — Memory-Safe Programming](module-043-advanced-application-security/courses/0647-memory-safe-programming.md) | [R030](https://portswigger.net/web-security) · [R031](https://owasp.org/projects/juice-shop?tab=overview) · [X44](https://asvs.owasp.org/) |
| [0648 — Rust Security Engineering](module-043-advanced-application-security/courses/0648-rust-security-engineering.md) | [R030](https://portswigger.net/web-security) · [R031](https://owasp.org/projects/juice-shop?tab=overview) · [X44](https://asvs.owasp.org/) |
| [0649 — Binary Analysis Fundamentals](module-043-advanced-application-security/courses/0649-binary-analysis-fundamentals.md) | [R030](https://portswigger.net/web-security) · [R031](https://owasp.org/projects/juice-shop?tab=overview) · [X44](https://asvs.owasp.org/) |
| [0650 — Secure Code Auditing](module-043-advanced-application-security/courses/0650-secure-code-auditing.md) | [R030](https://portswigger.net/web-security) · [R031](https://owasp.org/projects/juice-shop?tab=overview) · [X44](https://asvs.owasp.org/) |
| [0651 — Fuzz Testing](module-043-advanced-application-security/courses/0651-fuzz-testing.md) | [R030](https://portswigger.net/web-security) · [R031](https://owasp.org/projects/juice-shop?tab=overview) · [X44](https://asvs.owasp.org/) |
| [0652 — Symbolic Execution](module-043-advanced-application-security/courses/0652-symbolic-execution.md) | [R030](https://portswigger.net/web-security) · [R031](https://owasp.org/projects/juice-shop?tab=overview) · [X44](https://asvs.owasp.org/) |
| [0653 — Software Vulnerability Research](module-043-advanced-application-security/courses/0653-software-vulnerability-research.md) | [R030](https://portswigger.net/web-security) · [R031](https://owasp.org/projects/juice-shop?tab=overview) · [X44](https://asvs.owasp.org/) · [P10](https://nvd.nist.gov/vuln) · [P42](https://google.github.io/security-research/) |
| [0654 — Browser Security Architecture](module-043-advanced-application-security/courses/0654-browser-security-architecture.md) | [R030](https://portswigger.net/web-security) · [R031](https://owasp.org/projects/juice-shop?tab=overview) · [X44](https://asvs.owasp.org/) · [P42](https://google.github.io/security-research/) |
| [0655 — WebAssembly Security](module-043-advanced-application-security/courses/0655-webassembly-security.md) | [R030](https://portswigger.net/web-security) · [R031](https://owasp.org/projects/juice-shop?tab=overview) · [X44](https://asvs.owasp.org/) |

## Preuve de compétence à produire

Rapport comparatif et test défensif ciblé dans un laboratoire isolé.

[Catalogue des laboratoires et projets](../../resources/CLOUD-AI-SECURITY-PRACTICAL-LABS-AND-PROJECTS.md)

- [ ] J’ai étudié les ressources prioritaires pertinentes.
- [ ] Je peux expliquer les concepts sans recopier le cours.
- [ ] J’ai réalisé un exercice personnel ou une étude de cas documentée.
- [ ] J’ai vérifié les résultats, les limites et les risques de l’exercice.
- [ ] J’ai supprimé les secrets et données privées avant publication.

**Périmètre :** extraction et réorganisation des index de ressources disponibles (versions enrichies du 18 décembre 2026). La structure des dossiers et les chemins de leçons ont été vérifiés sur la copie de travail, pas sur l’intégralité de la version distante actuelle. Cette page n’écrase aucun cours ni index existant.
