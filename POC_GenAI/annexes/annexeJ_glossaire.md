# Annexe J : Glossaire complet

## Termes GenAI

### Concepts Fondamentaux
- **RAG (Retrieval-Augmented Generation)** : Combinaison recherche documentaire + génération de réponses pour améliorer précision et réduire hallucinations
- **LLM (Large Language Model)** : Modèle de langage massif entraîné sur milliards de tokens pour comprendre et générer du texte
- **Embedding** : Représentation vectorielle numérique d'un texte capturant sa sémantique pour recherche de similarité
- **Chunking** : Découpage de documents longs en segments plus petits pour optimisation RAG
- **Reranking** : Réordonnancement des résultats de recherche par pertinence sémantique
- **Hallucination** : Invention d'informations fausses ou inexactes par le modèle
- **Token** : Unité de texte (mot, partie de mot, ponctuation) traitée par les LLM
- **Prompt Engineering** : Art de formuler des instructions pour obtenir de meilleurs résultats des LLM
- **Few-shot Learning** : Technique où le modèle apprend de quelques exemples dans le prompt
- **Zero-shot Learning** : Capacité du modèle à effectuer des tâches sans exemples spécifiques

### Composants Techniques
- **Vector Database** : Base de données optimisée pour stockage et recherche de vecteurs (embeddings)
- **Knowledge Base** : Collection organisée de documents et informations de référence
- **Guardrails** : Système de sécurité filtrant inputs/outputs dangereux
- **Agent** : Système autonome capable d'exécuter des actions via des outils
- **Tool** : Fonction ou API qu'un agent peut appeler pour effectuer des actions
- **Chain** : Séquence d'appels LLM et outils pour accomplir une tâche complexe

## Métriques

### Qualité
- **p95 (95e percentile)** : Valeur en dessous de laquelle se situent 95% des mesures (résiste aux outliers)
- **TTFB (Time To First Byte)** : Délai entre requête et première réponse utilisateur
- **TSR (Task Success Rate)** : Pourcentage de tâches accomplies avec succès par les utilisateurs
- **TTR (Time To Resolution)** : Temps moyen pour résoudre un problème ou répondre à une requête
- **Fidélité (Faithfulness)** : Degré de conformité de la réponse aux sources documentaires
- **Pertinence (Relevance)** : Degré de correspondance entre réponse et besoin utilisateur
- **Utilité (Usefulness)** : Capacité de la réponse à aider l'utilisateur dans sa tâche

### Performance
- **Latence p95** : 95e percentile du temps de réponse
- **Throughput** : Nombre de requêtes traitées par unité de temps
- **Tokens/seconde** : Vitesse de génération du modèle
- **Cache Hit Rate** : Pourcentage de requêtes servies par le cache

### Sécurité
- **PII Leak Rate** : Taux de fuite de données personnelles identifiables
- **Injection Success Rate** : Pourcentage d'attaques d'injection réussies
- **Policy Compliance** : Respect des règles métier et sécurité

### Business
- **ROI (Return on Investment)** : Retour sur investissement
- **Payback Period** : Temps pour récupérer l'investissement initial
- **NPS (Net Promoter Score)** : Mesure de satisfaction et recommandation client
- **Adoption Rate** : Pourcentage d'utilisateurs actifs sur utilisateurs cibles

## Ops (Operations)

### MLOps / LLMOps
- **MLOps** : Pratiques DevOps appliquées au Machine Learning
- **LLMOps** : MLOps spécialisé pour les Large Language Models
- **CI/CD** : Intégration Continue / Déploiement Continu
- **Model Registry** : Catalogue versionné des modèles
- **Feature Store** : Stockage centralisé des features pour ML
- **Model Monitoring** : Surveillance continue des performances modèles
- **Drift Detection** : Détection de dégradation des performances modèles

### Observabilité
- **Logs** : Enregistrements structurés des événements système
- **Métriques** : Mesures quantitatives de performance (latence, erreurs, etc.)
- **Traces** : Suivi de l'exécution à travers les composants distribués
- **OpenTelemetry** : Standard ouvert pour observabilité
- **Prometheus** : Système de collecte et stockage de métriques
- **Grafana** : Outil de visualisation de métriques et dashboards

### Sécurité Opérationnelle
- **RBAC (Role-Based Access Control)** : Contrôle d'accès basé sur les rôles
- **IAM (Identity and Access Management)** : Gestion des identités et accès
- **SSO (Single Sign-On)** : Authentification unique
- **MFA (Multi-Factor Authentication)** : Authentification multi-facteurs
- **Zero Trust** : Modèle où aucune connexion n'est implicitement fiable
- **Runbook** : Guide opérationnel pour gérer incidents et procédures

## Sécurité

### Données Personnelles
- **PII (Personally Identifiable Information)** : Informations permettant d'identifier une personne
- **Données Sensibles** : Informations nécessitant protection particulière (médical, financier, etc.)
- **RGPD (GDPR)** : Règlement européen protection des données personnelles
- **Anonymisation** : Processus rendant des données non identifiables
- **Masquage (Masking)** : Remplacement de données sensibles par des valeurs neutres

### Menaces IA
- **Prompt Injection** : Technique manipulant le modèle via des inputs malveillants
- **Jailbreak** : Contournement des restrictions de sécurité du modèle
- **Data Poisoning** : Corruption des données d'entraînement
- **Model Inversion** : Extraction d'informations sensibles du modèle
- **Adversarial Attacks** : Inputs conçus pour tromper le modèle

### Conformité
- **SOC 2** : Standard de sécurité pour services cloud
- **HIPAA** : Réglementation santé USA
- **ISO 27001** : Standard international management sécurité information
- **PCI DSS** : Standard sécurité cartes de paiement

## Évaluation

### Jeux de Test
- **Golden Set** : Collection de cas de test représentatifs et annotés
- **Red Team Set** : Collection de tests sécurité et robustesse
- **Baseline** : Performance du système actuel avant amélioration
- **Ground Truth** : Réponses de référence correctes pour évaluation

### Méthodologies
- **Ablation Testing** : Test impact de chaque composant individuellement
- **Cross-Validation** : Validation robuste sur sous-ensembles de données
- **Human Evaluation** : Jugement humain sur qualité des réponses
- **Automated Metrics** : Métriques calculées automatiquement (BLEU, ROUGE, etc.)

## Cloud & Infrastructure

### Services AWS
- **Bedrock** : Service managé pour modèles de base IA
- **SageMaker** : Plateforme complète ML/IA
- **OpenSearch** : Moteur de recherche et analytics
- **Lambda** : Calcul serverless
- **ECS/EKS** : Conteneurs managés/Kubernetes
- **S3** : Stockage objet scalable

### Concepts Cloud
- **Serverless** : Exécution sans gestion de serveurs
- **Auto-scaling** : Ajustement automatique des ressources
- **Multi-AZ** : Déploiement multi-zones pour haute disponibilité
- **CDN (Content Delivery Network)** : Distribution globale de contenu
- **IaC (Infrastructure as Code)** : Gestion infrastructure via code

## Business & Stratégie

### Concepts Métier
- **Use Case** : Scénario d'usage concret pour une technologie
- **Proof of Concept (POC)** : Démonstration de faisabilité technique
- **Proof of Value** : Démonstration de valeur business
- **Pilot** : Déploiement limité pour validation à échelle réduite
- **Production** : Déploiement complet et opérationnel

### Décisions
- **Go/No-Go** : Décision d'arrêter ou continuer le projet
- **Pivot** : Changement de direction basé sur apprentissages
- **Kill Criteria** : Conditions entraînant l'arrêt du projet
- **Definition of Done (DoD)** : Critères de réussite clairement définis

### Économie
- **FinOps** : Gestion financière du cloud et IA
- **Total Cost of Ownership (TCO)** : Coût total sur la durée de vie
- **Unit Economics** : Rentabilité par unité (requête, utilisateur, etc.)
- **Break-even Analysis** : Analyse du point mort

Ce glossaire constitue une référence complète pour tous les termes techniques et concepts rencontrés dans les POC GenAI.
