# Niveau 09 — Advanced AI & Autonomous Systems Security — Learning Resources

**5 modules · 50 cours · 42 identifiants de ressources dans ce niveau**

[Retour au niveau](./README.md) · [Index des ressources de tous les niveaux](../RESOURCES-INDEX.md) · [Curriculum complet](../../CURRICULUM.md)

[Catalogue par module](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-MODULE.md) · [Catalogue par leçon](../../resources/CLOUD-AI-SECURITY-RESOURCES-BY-LESSON.md)

## Objectif du niveau

Analyser la sécurité des modèles avancés, agents autonomes et systèmes multimodaux.

## Comment apprendre

1. Choisis le module dans son ordre de progression. Commence par les deux références prioritaires; ne cherche pas à lire tout le catalogue.
2. Ouvre la fiche de la leçon et utilise les références spécifiques indiquées. Les compléments sont à consulter selon le besoin.
3. Fais des notes courtes, un schéma, un exercice et un test de rappel actif. Documente seulement le travail effectivement réalisé.
4. Les ressources sont des points de départ, pas des correspondances page à page ni des certifications acquises. Les contenus, langues, tarifs et conditions d’accès peuvent évoluer.
5. Pour les laboratoires, utilise uniquement des environnements autorisés et isolés, des données fictives et des budgets de test. Ne publie pas de secrets ou de données privées.

## Ressources prioritaires par module

| Module | Leçons | Commencer par |
|---|---:|---|
| [049 — Foundation Model Security](module-049-foundation-model-security/README.md) | 10 | [R111 · NIST AI 100-2e2025](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108 · OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) |
| [050 — Multimodal AI Security](module-050-multimodal-ai-security/README.md) | 10 | [X04 · Stanford CS231n](https://vision.stanford.edu/cs231n/) · [R094 · PyTorch Tutorials — Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/) |
| [051 — Advanced Autonomous Agent Security](module-051-advanced-autonomous-agent-security/README.md) | 10 | [R116 · OWASP Agentic AI Goat](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124 · Model Context Protocol — specification repository](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) |
| [052 — Advanced AI Safety Engineering](module-052-advanced-ai-safety-engineering/README.md) | 10 | [X05 · ARENA AI Safety Curriculum](https://www.arena.education/curriculum) · [R110 · NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) |
| [053 — Formal Methods for AI Security](module-053-formal-methods-for-ai-security/README.md) | 10 | [R130 · Learn TLA+](https://www.learntla.com/) · [R131 · Leslie Lamport — TLA+ Video Course](https://lamport.azurewebsites.net/video/videos.html) |

## Ressources détaillées par module

### Module 049 — Foundation Model Security

[Ouvrir le module](module-049-foundation-model-security/README.md) · 10 cours planifiés

**Commencer par :** [R111 · NIST AI 100-2e2025](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108 · OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R111 · NIST AI 100-2e2025](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) | Référence principale · Rapport | Libre / EN | Taxonomie adversarial ML; version finale 2025, consulter versions plus récentes. |
| [R108 · OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) | Référence principale · Référence | Libre / EN | Catégories de risques et pratiques de sécurité; vérifier la version lors de l'étude. |
| [R119 · Adversarial Robustness Toolbox](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) | Référence principale · Documentation/labs | Libre / EN | Mesures et défenses ML sur modèles autorisés. |
| [X05 · ARENA AI Safety Curriculum](https://www.arena.education/curriculum) | Référence principale · Cours et exercices | Lecture généralement libre; services/examens éventuels payants / EN | Interpretability and alignment |
| [R137 · NeurIPS Proceedings](https://proceedings.neurips.cc/) | Référence principale · Recherche | Libre / EN | Articles et recherche ML. |
| [R126 · Privacy and Security for Large Language Models](https://www.oreilly.com/library/view/privacy-and-security/9781098160838/) | Référence principale · Livre | Commercial / EN | Confidentialité et sécurité LLM. |
| [P06 · OWASP Threat Dragon](https://github.com/owasp/threat-dragon) | Complément · Outil open source | À vérifier / Vérifier langue / traduction | Modéliser les flux, actifs, frontières de confiance et menaces |
| [P32 · Stanford HELM](https://crfm.stanford.edu/helm/) | Complément · Benchmark LLM | À vérifier / Vérifier langue / traduction | Comparer des résultats d'évaluation et leurs limites |
| [M44 · NIST AI RMF — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) | Complément · Additional module reference — Référentiel | À vérifier / Vérifier langue / traduction | Gestion des risques spécifiques à l'IA générative. Accès et version à vérifier. |
| [M65 · NIST TEVV-Athlon Framework](https://www.nist.gov/artificial-intelligence/ai-research/tevv-athlon-framework-evaluating-ai-systems) | Complément · Additional module reference — Recherche / programme | À vérifier / Vérifier langue / traduction | Tests, évaluations et validation des systèmes IA. Accès et version à vérifier. |
| [M67 · PyTorch Serialization Semantics](https://docs.pytorch.org/docs/stable/notes/serialization) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Comprendre la sérialisation, les options de chargement et leurs limites. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0706 — Foundation Model Threat Modeling](module-049-foundation-model-security/courses/0706-foundation-model-threat-modeling.md) | [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) · [P06](https://github.com/owasp/threat-dragon) |
| [0707 — Pretraining Data Security](module-049-foundation-model-security/courses/0707-pretraining-data-security.md) | [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) |
| [0708 — Training Dataset Provenance](module-049-foundation-model-security/courses/0708-training-dataset-provenance.md) | [R071](https://slsa.dev/spec/v1.2/) · [X35](https://scorecard.dev/) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) |
| [0709 — Model Checkpoint Integrity](module-049-foundation-model-security/courses/0709-model-checkpoint-integrity.md) | [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) |
| [0710 — Model Weight Protection](module-049-foundation-model-security/courses/0710-model-weight-protection.md) | [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) |
| [0711 — Mixture-of-Experts Security](module-049-foundation-model-security/courses/0711-mixture-of-experts-security.md) | [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) |
| [0712 — Model Distillation Security](module-049-foundation-model-security/courses/0712-model-distillation-security.md) | [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) |
| [0713 — Model Quantization Security Evaluation](module-049-foundation-model-security/courses/0713-model-quantization-security-evaluation.md) | [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) |
| [0714 — Model Unlearning](module-049-foundation-model-security/courses/0714-model-unlearning.md) | [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) |
| [0715 — Foundation Model Security Benchmarking](module-049-foundation-model-security/courses/0715-foundation-model-security-benchmarking.md) | [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [R108](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) · [P32](https://crfm.stanford.edu/helm/) |

### Module 050 — Multimodal AI Security

[Ouvrir le module](module-050-multimodal-ai-security/README.md) · 10 cours planifiés

**Commencer par :** [X04 · Stanford CS231n](https://vision.stanford.edu/cs231n/) · [R094 · PyTorch Tutorials — Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [X04 · Stanford CS231n](https://vision.stanford.edu/cs231n/) | Référence principale · Cours universitaire | Lecture généralement libre; services/examens éventuels payants / EN | Vision, deep learning |
| [R094 · PyTorch Tutorials — Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/) | Référence principale · Documentation/labs | Libre / EN | Tenseurs, autograd, modèles et entraînement. |
| [R098 · Deep Learning — Goodfellow, Bengio et Courville](https://www.deeplearningbook.org/) | Référence principale · Livre | Libre en ligne / EN | Fondements mathématiques et architectures. |
| [R107 · OWASP GenAI Security Project](https://owasp.org/projects/genai-security) | Référence principale · Guides et communauté | Libre / EN | Risques LLM, RAG, agents et contrôles. |
| [R109 · MITRE ATLAS](https://atlas.mitre.org/) | Référence principale · Référence | Libre / EN | Menaces et tactiques visant les systèmes IA. |
| [X43 · OpenAI Evals](https://github.com/openai/evals/blob/main/README.md) | Référence principale · GitHub / outil | Lecture généralement libre; services/examens éventuels payants / EN | LLM evaluation |
| [M61 · MIT CSAIL — Multimodal Interpretability](https://multimodal-interpretability.csail.mit.edu/) | Complément · Additional module reference — Recherche | À vérifier / Vérifier langue / traduction | Étudier les méthodes d'interprétabilité multimodale et leurs limites. Accès et version à vérifier. |
| [M65 · NIST TEVV-Athlon Framework](https://www.nist.gov/artificial-intelligence/ai-research/tevv-athlon-framework-evaluating-ai-systems) | Complément · Additional module reference — Recherche / programme | À vérifier / Vérifier langue / traduction | Tests, évaluations et validation des systèmes IA. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0716 — Vision-Language Model Security](module-050-multimodal-ai-security/courses/0716-vision-language-model-security.md) | [X04](https://vision.stanford.edu/cs231n/) · [R094](https://docs.pytorch.org/tutorials/beginner/basics/) · [R098](https://www.deeplearningbook.org/) |
| [0717 — Computer Vision Robustness](module-050-multimodal-ai-security/courses/0717-computer-vision-robustness.md) | [R119](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) · [R135](https://robustbench.github.io/) · [X04](https://vision.stanford.edu/cs231n/) |
| [0718 — Audio Model Security](module-050-multimodal-ai-security/courses/0718-audio-model-security.md) | [X04](https://vision.stanford.edu/cs231n/) · [R094](https://docs.pytorch.org/tutorials/beginner/basics/) · [R098](https://www.deeplearningbook.org/) |
| [0719 — Speech Recognition Security](module-050-multimodal-ai-security/courses/0719-speech-recognition-security.md) | [X04](https://vision.stanford.edu/cs231n/) · [R094](https://docs.pytorch.org/tutorials/beginner/basics/) · [R098](https://www.deeplearningbook.org/) |
| [0720 — Video AI Security](module-050-multimodal-ai-security/courses/0720-video-ai-security.md) | [X04](https://vision.stanford.edu/cs231n/) · [R094](https://docs.pytorch.org/tutorials/beginner/basics/) · [R098](https://www.deeplearningbook.org/) |
| [0721 — Diffusion Model Security](module-050-multimodal-ai-security/courses/0721-diffusion-model-security.md) | [X04](https://vision.stanford.edu/cs231n/) · [R094](https://docs.pytorch.org/tutorials/beginner/basics/) · [R098](https://www.deeplearningbook.org/) |
| [0722 — Cross-Modal Security Risks](module-050-multimodal-ai-security/courses/0722-cross-modal-security-risks.md) | [X04](https://vision.stanford.edu/cs231n/) · [R094](https://docs.pytorch.org/tutorials/beginner/basics/) · [R098](https://www.deeplearningbook.org/) |
| [0723 — Multimodal Prompt Injection Defense](module-050-multimodal-ai-security/courses/0723-multimodal-prompt-injection-defense.md) | [R108](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [R122](https://www.promptfoo.dev/docs/red-team/) · [X04](https://vision.stanford.edu/cs231n/) |
| [0724 — Deepfake Detection](module-050-multimodal-ai-security/courses/0724-deepfake-detection.md) | [X04](https://vision.stanford.edu/cs231n/) · [R094](https://docs.pytorch.org/tutorials/beginner/basics/) · [R098](https://www.deeplearningbook.org/) |
| [0725 — Digital Content Authenticity](module-050-multimodal-ai-security/courses/0725-digital-content-authenticity.md) | [X04](https://vision.stanford.edu/cs231n/) · [R094](https://docs.pytorch.org/tutorials/beginner/basics/) · [R098](https://www.deeplearningbook.org/) |

### Module 051 — Advanced Autonomous Agent Security

[Ouvrir le module](module-051-advanced-autonomous-agent-security/README.md) · 10 cours planifiés

**Commencer par :** [R116 · OWASP Agentic AI Goat](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124 · Model Context Protocol — specification repository](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R116 · OWASP Agentic AI Goat](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) | Référence principale · Lab local | Libre / EN | Apprendre les défauts des systèmes agentiques dans un lab isolé. |
| [R124 · Model Context Protocol — specification repository](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) | Référence principale · Spécification | Libre / EN | Autorisation et frontières de confiance; consulter la spécification actuelle. |
| [R118 · OWASP Artificial Intelligence Security Verification Standard](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) | Référence principale · Standard en développement / référence | Libre / EN | Exigences de vérification; vérifier état et version. |
| [R108 · OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) | Référence principale · Référence | Libre / EN | Catégories de risques et pratiques de sécurité; vérifier la version lors de l'étude. |
| [R127 · SPIFFE / SPIRE](https://spiffe.io/docs/latest/spire-about/) | Référence principale · Documentation | Libre / EN | Identité de workload et fédération. |
| [R122 · Promptfoo LLM Red Teaming](https://www.promptfoo.dev/docs/red-team/) | Référence principale · Documentation | Libre / options payantes possibles / EN | Tests de régression et évaluation des risques dans lab autorisé. |
| [P06 · OWASP Threat Dragon](https://github.com/owasp/threat-dragon) | Complément · Outil open source | À vérifier / Vérifier langue / traduction | Modéliser les flux, actifs, frontières de confiance et menaces |
| [M13 · OWASP AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html) | Complément · Additional module reference — Guide | À vérifier / Vérifier langue / traduction | Frontières de confiance, identités et contrôle d'actions des agents. Accès et version à vérifier. |
| [M68 · OpenAI ChatGPT Agent — Safeguard Design](https://deploymentsafety.openai.com/chatgpt-agent/safeguard-design) | Complément · Additional module reference — Étude de cas | À vérifier / Vérifier langue / traduction | Étudier des mesures de protection documentées d'agents et leurs limites. Accès et version à vérifier. |
| [M47 · Docker Rootless Mode](https://docs.docker.com/engine/security/rootless/) | Complément · Additional module reference — Documentation | À vérifier / Vérifier langue / traduction | Réduction de privilèges pour les conteneurs compatibles. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0726 — Agent Trust Boundaries](module-051-advanced-autonomous-agent-security/courses/0726-agent-trust-boundaries.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) · [P06](https://github.com/owasp/threat-dragon) |
| [0727 — Agent Identity Federation](module-051-advanced-autonomous-agent-security/courses/0727-agent-identity-federation.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) |
| [0728 — Delegated Authorization](module-051-advanced-autonomous-agent-security/courses/0728-delegated-authorization.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) · [R118](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) |
| [0729 — Agent-to-Agent Trust](module-051-advanced-autonomous-agent-security/courses/0729-agent-to-agent-trust.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) |
| [0730 — Agent Memory Isolation](module-051-advanced-autonomous-agent-security/courses/0730-agent-memory-isolation.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) |
| [0731 — Autonomous Action Verification](module-051-advanced-autonomous-agent-security/courses/0731-autonomous-action-verification.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) · [R118](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs) |
| [0732 — Agent Permission Revocation](module-051-advanced-autonomous-agent-security/courses/0732-agent-permission-revocation.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) |
| [0733 — Agent Supply Chain Security](module-051-advanced-autonomous-agent-security/courses/0733-agent-supply-chain-security.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) |
| [0734 — Agent Transaction Integrity](module-051-advanced-autonomous-agent-security/courses/0734-agent-transaction-integrity.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) |
| [0735 — Agent Runtime Policy Enforcement](module-051-advanced-autonomous-agent-security/courses/0735-agent-runtime-policy-enforcement.md) | [R116](https://github.com/OWASP/OWASP-Agentic-AI-Goat/) · [R124](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/authorization/security-considerations.mdx) |

### Module 052 — Advanced AI Safety Engineering

[Ouvrir le module](module-052-advanced-ai-safety-engineering/README.md) · 10 cours planifiés

**Commencer par :** [X05 · ARENA AI Safety Curriculum](https://www.arena.education/curriculum) · [R110 · NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [X05 · ARENA AI Safety Curriculum](https://www.arena.education/curriculum) | Référence principale · Cours et exercices | Lecture généralement libre; services/examens éventuels payants / EN | Interpretability and alignment |
| [R110 · NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Référence principale · Framework | Libre / EN | Gouvernance, cartographie, mesure et traitement du risque IA. |
| [R111 · NIST AI 100-2e2025](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) | Référence principale · Rapport | Libre / EN | Taxonomie adversarial ML; version finale 2025, consulter versions plus récentes. |
| [R119 · Adversarial Robustness Toolbox](https://adversarial-robustness-toolbox.readthedocs.io/en/main/) | Référence principale · Documentation/labs | Libre / EN | Mesures et défenses ML sur modèles autorisés. |
| [R137 · NeurIPS Proceedings](https://proceedings.neurips.cc/) | Référence principale · Recherche | Libre / EN | Articles et recherche ML. |
| [P32 · Stanford HELM](https://crfm.stanford.edu/helm/) | Complément · Benchmark LLM | À vérifier / Vérifier langue / traduction | Comparer des résultats d'évaluation et leurs limites |
| [P34 · MIT AI Risk Repository](https://airisk.mit.edu/risks) | Complément · Taxonomie et recherche | À vérifier / Vérifier langue / traduction | Classer les risques IA et structurer un registre de risques |
| [LAB-R30 · Giskard Library](https://docs.giskard.ai/oss) | Complément · Laboratoire / documentation pratique | À vérifier / Vérifier langue / traduction | Study evaluation design and test an owned toy model using synthetic inputs. |
| [P33 · AI Incident Database](https://incidentdatabase.ai/) | Complément · Base d'incidents | À vérifier / Vérifier langue / traduction | Analyser les défaillances documentées et proposer des mesures de prévention |
| [M51 · Transformer Circuits — Mathematical Framework](https://transformer-circuits.pub/2021/framework/index.html) | Complément · Additional module reference — Article de recherche | À vérifier / Vérifier langue / traduction | Interprétabilité mécaniste des transformers. Accès et version à vérifier. |
| [M52 · OpenAI — Understanding neural networks through sparse circuits](https://openai.com/index/understanding-neural-networks-through-sparse-circuits/) | Complément · Additional module reference — Recherche | À vérifier / Vérifier langue / traduction | Interprétation de représentations et limites. Accès et version à vérifier. |
| [M68 · OpenAI ChatGPT Agent — Safeguard Design](https://deploymentsafety.openai.com/chatgpt-agent/safeguard-design) | Complément · Additional module reference — Étude de cas | À vérifier / Vérifier langue / traduction | Étudier des mesures de protection documentées d'agents et leurs limites. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0736 — AI Alignment Theory](module-052-advanced-ai-safety-engineering/courses/0736-ai-alignment-theory.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) |
| [0737 — Scalable Oversight](module-052-advanced-ai-safety-engineering/courses/0737-scalable-oversight.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) |
| [0738 — Mechanistic Interpretability](module-052-advanced-ai-safety-engineering/courses/0738-mechanistic-interpretability.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) |
| [0739 — AI Behavioral Evaluation](module-052-advanced-ai-safety-engineering/courses/0739-ai-behavioral-evaluation.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [LAB-R30](https://docs.giskard.ai/oss) · [P32](https://crfm.stanford.edu/helm/) |
| [0740 — Reward Hacking Prevention](module-052-advanced-ai-safety-engineering/courses/0740-reward-hacking-prevention.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) |
| [0741 — AI Deception Risk Assessment](module-052-advanced-ai-safety-engineering/courses/0741-ai-deception-risk-assessment.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [P34](https://airisk.mit.edu/risks) |
| [0742 — AI Control Engineering](module-052-advanced-ai-safety-engineering/courses/0742-ai-control-engineering.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) |
| [0743 — AI Fail-Safe Mechanisms](module-052-advanced-ai-safety-engineering/courses/0743-ai-fail-safe-mechanisms.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) |
| [0744 — AI Capability Evaluation](module-052-advanced-ai-safety-engineering/courses/0744-ai-capability-evaluation.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [P32](https://crfm.stanford.edu/helm/) |
| [0745 — Frontier AI Risk Management](module-052-advanced-ai-safety-engineering/courses/0745-frontier-ai-risk-management.md) | [X05](https://www.arena.education/curriculum) · [R110](https://www.nist.gov/itl/ai-risk-management-framework) · [R111](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) · [P33](https://incidentdatabase.ai/) · [P34](https://airisk.mit.edu/risks) |

### Module 053 — Formal Methods for AI Security

[Ouvrir le module](module-053-formal-methods-for-ai-security/README.md) · 10 cours planifiés

**Commencer par :** [R130 · Learn TLA+](https://www.learntla.com/) · [R131 · Leslie Lamport — TLA+ Video Course](https://lamport.azurewebsites.net/video/videos.html)

| Ressource | Format | Accès / langue indicatifs | Objectif |
|---|---|---|---|
| [R130 · Learn TLA+](https://www.learntla.com/) | Référence principale · Cours | Libre / EN | Spécification et model checking des systèmes. |
| [R131 · Leslie Lamport — TLA+ Video Course](https://lamport.azurewebsites.net/video/videos.html) | Référence principale · Cours vidéo | Libre / EN | Modèles d'états, invariants et spécification. |
| [X38 · Microsoft Z3 Guide](https://microsoft.github.io/z3guide/docs/logic/intro/) | Référence principale · Cours / documentation | Lecture généralement libre; services/examens éventuels payants / EN | Formal logic and verification |
| [R086 · MIT OCW — Mathematics for Computer Science](https://www.ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/resources/mit6_042js15_textbook_pdf/) | Référence principale · Livre universitaire | Libre / EN | Logique, graphes, combinatoire et probabilités. |
| [R132 · A Graduate Course in Applied Cryptography — Boneh et Shoup](https://crypto.stanford.edu/~dabo/cryptobook/) | Référence principale · Livre | Libre en ligne / EN | Cryptographie moderne et preuves. |
| [M24 · Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/index.html) | Complément · Additional module reference — Cours / documentation | À vérifier / Vérifier langue / traduction | Raisonnement formel et preuves. Accès et version à vérifier. |
| [M05 · Convex Optimization — Boyd and Vandenberghe](https://web.stanford.edu/~boyd/cvxbook/) | Complément · Additional module reference — Livre / ressources | À vérifier / Vérifier langue / traduction | Optimisation convexe et formulations mathématiques. Accès et version à vérifier. |

#### Ressources par leçon

Les identifiants ci-dessous ouvrent directement les références du catalogue par leçon. Les compléments P, LAB-R et E sont ajoutés selon le titre, et les autres références sont orientées par leçon ou module.

| Leçon / cours | Ressources conseillées |
|---|---|
| [0746 — Mathematical Logic](module-053-formal-methods-for-ai-security/courses/0746-mathematical-logic.md) | [R130](https://www.learntla.com/) · [R131](https://lamport.azurewebsites.net/video/videos.html) · [X38](https://microsoft.github.io/z3guide/docs/logic/intro/) |
| [0747 — Formal Specification](module-053-formal-methods-for-ai-security/courses/0747-formal-specification.md) | [R130](https://www.learntla.com/) · [R131](https://lamport.azurewebsites.net/video/videos.html) · [X38](https://microsoft.github.io/z3guide/docs/logic/intro/) |
| [0748 — Model Checking](module-053-formal-methods-for-ai-security/courses/0748-model-checking.md) | [R130](https://www.learntla.com/) · [X38](https://microsoft.github.io/z3guide/docs/logic/intro/) · [R131](https://lamport.azurewebsites.net/video/videos.html) |
| [0749 — Temporal Logic](module-053-formal-methods-for-ai-security/courses/0749-temporal-logic.md) | [R130](https://www.learntla.com/) · [X38](https://microsoft.github.io/z3guide/docs/logic/intro/) · [R131](https://lamport.azurewebsites.net/video/videos.html) |
| [0750 — Automated Theorem Proving](module-053-formal-methods-for-ai-security/courses/0750-automated-theorem-proving.md) | [R130](https://www.learntla.com/) · [R131](https://lamport.azurewebsites.net/video/videos.html) · [X38](https://microsoft.github.io/z3guide/docs/logic/intro/) |
| [0751 — TLA+](module-053-formal-methods-for-ai-security/courses/0751-tla-plus.md) | [R130](https://www.learntla.com/) · [R131](https://lamport.azurewebsites.net/video/videos.html) · [X38](https://microsoft.github.io/z3guide/docs/logic/intro/) |
| [0752 — SMT Solvers](module-053-formal-methods-for-ai-security/courses/0752-smt-solvers.md) | [R130](https://www.learntla.com/) · [X38](https://microsoft.github.io/z3guide/docs/logic/intro/) · [R131](https://lamport.azurewebsites.net/video/videos.html) |
| [0753 — Z3](module-053-formal-methods-for-ai-security/courses/0753-z3.md) | [R130](https://www.learntla.com/) · [R131](https://lamport.azurewebsites.net/video/videos.html) · [X38](https://microsoft.github.io/z3guide/docs/logic/intro/) |
| [0754 — Neural Network Verification](module-053-formal-methods-for-ai-security/courses/0754-neural-network-verification.md) | [R094](https://docs.pytorch.org/tutorials/beginner/basics/) · [R098](https://www.deeplearningbook.org/) · [R130](https://www.learntla.com/) |
| [0755 — Provable AI Security Guarantees](module-053-formal-methods-for-ai-security/courses/0755-provable-ai-security-guarantees.md) | [R130](https://www.learntla.com/) · [R131](https://lamport.azurewebsites.net/video/videos.html) · [X38](https://microsoft.github.io/z3guide/docs/logic/intro/) |

## Preuve de compétence à produire

Extension de LAB-11 : tests de sécurité contrôlés et limites d’interprétation.

[Catalogue des laboratoires et projets](../../resources/CLOUD-AI-SECURITY-PRACTICAL-LABS-AND-PROJECTS.md)

- [ ] J’ai étudié les ressources prioritaires pertinentes.
- [ ] Je peux expliquer les concepts sans recopier le cours.
- [ ] J’ai réalisé un exercice personnel ou une étude de cas documentée.
- [ ] J’ai vérifié les résultats, les limites et les risques de l’exercice.
- [ ] J’ai supprimé les secrets et données privées avant publication.

**Périmètre :** extraction et réorganisation des index de ressources disponibles (versions enrichies du 18 décembre 2026). La structure des dossiers et les chemins de leçons ont été vérifiés sur la copie de travail, pas sur l’intégralité de la version distante actuelle. Cette page n’écrase aucun cours ni index existant.
