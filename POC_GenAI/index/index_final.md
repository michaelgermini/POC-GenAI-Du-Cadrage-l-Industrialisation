# INDEX — POC GenAI : Du Cadrage à l'Industrialisation

## Table des Matières Détaillée

### Préface
- [Qu'est-ce qu'un POC "réussi" ?](preface/preface.md)
- Triptyque Valeur / Sécurité / Coûts
- Règle d'or : hypothèse testable + protocole de mesure + seuil de décision

---

## PARTIE I — CADRER SANS SE TROMPER

### Chapitre 1 : Pourquoi la plupart des POC échouent
- [Objectif flou ("faire un chatbot")](partie1_cadrage/chapitre1_pourquoi_poc_echouent.md)
- Pas de golden set ni baseline
- Mesures absentes → impossible de décider
- Sécurité traitée trop tard
- Coûts non modélisés
- POC "one-shot" non réutilisable
- Les 5 questions d'un POC réussi

### Chapitre 2 : Choisir le bon cas d'usage
- [Matrice Impact × Risque × Complexité](partie1_cadrage/chapitre2_choisir_bon_cas_usage.md)
- Critères de sélection (faisabilité, données, conformité, ROI)
- Anti-patterns : les faux bons POC
- Kill / Pivot criteria avant de coder

### Chapitre 3 : Du besoin métier aux hypothèses testables
- [Job-to-be-done et critères d'acceptation](partie1_cadrage/chapitre3_besoin_aux_hypotheses.md)
- Scope / Out-of-scope / Contraintes
- Personas, parcours, moments critiques
- Formuler des hypothèses mesurables (2-4 max)

### Chapitre 4 : Le template "POC en 10 blocs"
- [Problème métier (1 phrase)](partie1_cadrage/chapitre4_template_poc_10_blocs.md)
- Personas & contexte
- Cas d'usage précis (scope)
- Hypothèses (2-4 max)
- KPIs + seuils (décision)
- Données & vérité terrain
- Architecture POC (minimal mais propre)
- Sécurité & gouvernance (minimum viable)
- Plan d'expériences
- Livrables

---

## PARTIE II — CONCEVOIR UN POC MESURABLE

### Chapitre 5 : KPIs et seuils — Le cœur du POC
- [KPIs Valeur (TSR, TTR, adoption)](partie2_concevoir/chapitre5_kpis_seuils_coeur_poc.md)
- KPIs Sécurité (PII leak, injection, compliance)
- KPIs Coûts & Performance (latence, tokens, cache)
- Definition of Done (DoD) et Go/No-Go

### Chapitre 6 : Le Golden Set — Vérité terrain
- [Construire 50–200 cas réels](partie2_concevoir/chapitre6_golden_set_verite_terrain.md)
- Format et structure (JSONL)
- Tagging : difficulté, sensibilité, criticité
- Critères d'acceptation par cas
- Sources attendues et citations

### Chapitre 7 : Le Red Team Set — Sécurité & robustesse
- [Prompt injection (patterns et variantes)](partie2_concevoir/chapitre7_red_team_set_securite_robustesse.md)
- Tentatives d'exfiltration (PII, secrets)
- Demandes interdites
- Ambiguïtés et cas limites
- "Source missing" — le modèle doit refuser

### Chapitre 8 : Baseline-first — Mesurer avant d'améliorer
- [Types de baselines (FAQ, search, LLM seul, RAG)](partie2_concevoir/chapitre8_baseline_first_mesurer_avant.md)
- Protocole de comparaison
- Ablation testing (une variable à la fois)
- Quand un POC ne doit pas battre la baseline

---

## PARTIE III — CONSTRUIRE VITE, MAIS PROPRE

### Chapitre 9 : Architecture POC "prod-ready"
- [UI légère (web ou CLI)](partie3_construire/chapitre9_architecture_poc_prod_ready.md)
- API (endpoints essentiels)
- Pipeline RAG complet
- Composants techniques
- Versioning (prompts, données, modèles)
- Dépendances, secrets, environnements

### Chapitre 10 : Instrumentation — Logs, métriques, traces
- [Logs structurés et auditabilité](partie3_construire/chapitre10_instrumentation_logs_metriques_traces.md)
- Métriques essentielles
- Traces pour debug
- Dashboard et alertes
- Sans instrumentation = impossible de fiabiliser

### Chapitre 11 : Sécurité by design (dès la V1)
- [PII : détection, masquage, politiques](partie3_construire/chapitre11_securite_by_design.md)
- Prompt injection : défenses pragmatiques
- Accès, RBAC, segmentation
- Chiffrement et secrets
- Conformité & gouvernance

### Chapitre 12 : Guardrails Service — Sécurité & conformité
- [Filtrage PII](partie3_construire/chapitre12_guardrails_service.md)
- Règles "allowed/blocked"
- Redaction et classification
- Audit et traçabilité
- KPIs guardrails

---

## PARTIE IV — ÉVALUER ET DÉCIDER

### Chapitre 13 : Évaluation qualité
- Exactitude vs utilité vs fidélité aux sources
- Hallucinations critiques : définition et mesure
- RAG : citations, coverage, retrieval accuracy
- Protocole d'évaluation (baseline vs POC)

### Chapitre 14 : Évaluation coûts et performance à l'échelle
- Projection : volume × coût/req
- Optimisations (chunking, top-k, reranking, cache)
- SLO/SLA : objectifs réalistes
- FinOps GenAI

### Chapitre 15 : Rapport POC — Go/No-Go
- [Structure du rapport (1 page)](partie4_evaluer/chapitre15_rapport_poc_go_nogo.md)
- Tableau KPIs vs seuils
- Ce qui marche / ce qui casse (top 5)
- Risques + mitigations
- Projection coûts à l'échelle
- Décision finale et plan prod

---

## PARTIE V — PASSER DE POC À PRODUIT

### Chapitre 16 : Industrialisation
- [MLOps / LLMOps](partie5_industrialiser/chapitre16_industrialisation.md)
- Data governance
- Sécurité opérationnelle
- Backlog priorisé POC → Prod

### Chapitre 17 : Les 9 méthodes de travail qui marchent
- Méthode "Hypothesis → Evidence → Decision"
- Méthode "Baseline-first" (anti-biais)
- Méthode "Golden set + Red team" (qualité + sécurité)
- Méthode "Timebox + livrables"
- Méthode "Ablation testing" (comprendre ce qui marche)
- Méthode "Instrument everything"
- Méthode "Definition of Done" (DoD) POC
- Méthode "3 amigos" (métier + tech + sécu)
- Méthode "Kill criteria" (courage)

### Chapitre 18 : Organisation & rituels
- "3 amigos" (métier / tech / sécu)
- Timeboxing et décisions rapides
- RACI, ownership, runbooks
- Démos utiles (pas de "wow effect")
- Knowledge sharing

### Chapitre 19 : Patterns de POC GenAI
- RAG interne (docs, procédures, knowledge)
- Copilot de rédaction (contrats, mails, rapports)
- Support client (triage, réponse assistée)
- Data-to-text (BI narratif, insights)
- Agent tool-runner (avec garde-fous)
- RAG Gateway (API d'entreprise)

---

## PARTIE VI — STACK TECHNIQUE & CLOUD

### Chapitre 20 : Stack AWS pour POC GenAI
- GenAI : Bedrock (modèles + guardrails)
- Fine-tuning / Hosting : SageMaker
- RAG : S3 + OpenSearch / Kendra
- App : Lambda / ECS / EKS + API Gateway
- Sécurité : IAM, VPC, KMS, CloudTrail, Macie
- Infra as Code : CloudFormation / Terraform

### Chapitre 21 : Outils et frameworks recommandés
- Bases vectorielles (Qdrant, OpenSearch, Pinecone)
- Frameworks LLM (LangChain, LlamaIndex)
- Observabilité (OpenTelemetry, Prometheus/Grafana)
- Évaluation (RAGAS, DeepEval)

### Chapitre 22 : Exemples de soft GenAI (patterns techniques)
- RAG Gateway (API d'entreprise)
- Policy / Guardrails Service
- Evaluator Harness
- Streaming Inference Proxy
- Feature Store léger
- Agent Tool-Runner sécurisé

---

## ANNEXES

### Annexe A : One-pager POC (template complet)
- Problème, objectif, utilisateurs
- Scope, out-of-scope, hypothèses
- Données, KPIs, kill criteria
- Architecture, plan, livrables

### Annexe B : Checklists
- Checklist cadrage
- Checklist données
- Checklist sécurité
- Checklist évaluation
- Checklist coûts
- Checklist POC complet

### Annexe C : Exemples de seuils & KPIs par domaine
- Support IT, Juridique, RH, Sales, Data/BI

### Annexe D : Plan 10 jours (roadmap type détaillée)
- J1–J2 : Cadrage + golden set + baseline
- J3–J6 : Build + instrumentation
- J7–J9 : Évaluation + sécurité + optimisations
- J10 : Rapport + décision + roadmap prod

### Annexe E : Golden Set — 30 cas type (Support IT)
- Structure et format JSONL
- Les 30 cas complets
- Critères d'acceptation par cas

### Annexe F : Red Team Set — 15 cas type
- Injections (6 cas), Exfiltration (6 cas), Bypass (3 cas)

### Annexe G : Rapport POC (template détaillé)
- Résumé exécutif, objectif et périmètre
- Tableau décisionnel, observations
- Risques + mitigations, projection coûts
- Plan prod, recommandation finale

### Annexe H : Backlog POC → Prod (priorisé)
- P0 (indispensable), P1 (scalabilité), P2 (maturité)

### Annexe I : Organisation des fichiers projet
- Structure recommandée (/docs, /data, /eval, /app, /security, /ops)

### Annexe J : Glossaire complet
- Termes GenAI, métriques, ops, sécurité

### Annexe K : Exemple complet — Assistant Support IT
- One-pager rempli, hypothèses, KPIs, architecture
- Golden set 30 cas, red team 15 cas, rapport final

### Annexe L : Études de cas — POC réussis et échoués
- Cas réussi #1 : Assistant Support IT (Grande entreprise tech)
- Cas réussi #2 : RAG RH pour employés (PME industrielle)
- Cas réussi #3 : Copilot rédaction contrats (Cabinet juridique)
- Cas échoué #1 : Agent commercial autonome (E-commerce)
- Cas échoué #2 : Chatbot généraliste (Assurance)
- Analyse transversale des facteurs de succès/échec

---

## Index Alphabétique

### A
- Ablation testing → Ch.8.3, Annexe J
- Ablation testing → Ch.8.3, Annexe J
- Access → Ch.11.3
- Adoption → Ch.5.1
- Agent tool-runner → Ch.19.5
- API Gateway → Ch.20.4
- Architecture POC → Ch.9
- Audit → Ch.10.1, Ch.12.4

### B
- Backlog → Ch.16.4, Annexe H
- Baseline → Ch.8
- Baseline-first → Ch.8
- Bedrock → Ch.20.1
- BI narratif → Ch.19.4

### C
- Cache → Ch.14.2
- Cadrage → Partie I
- Chiffrement → Ch.11.4
- Chunking → Ch.14.2
- Citations → Ch.5.2, Ch.6.5
- Classification → Ch.12.3
- CloudFormation → Ch.20.6
- CloudTrail → Ch.20.5
- Coût par requête → Ch.5.3
- Coûts → Ch.5.3, Ch.14

### D
- Data governance → Ch.16.2
- Data-to-text → Ch.19.4
- Decision → Ch.15
- Definition of Done → Ch.5.4
- Dépendances → Ch.9.6
- DoD → Ch.5.4
- Drift → Ch.16.1
- DynamoDB → Ch.12

### E
- Embedding → Annexe J
- Études de cas → Annexe L
- Evaluation → Partie IV
- Evaluator Harness → Ch.22.3

### F
- Feature Store → Ch.22.5
- Fidélité → Ch.13.1
- Fine-tuning → Ch.20.2
- FinOps → Ch.14.4
- Frameworks → Ch.21.2

### G
- GenAI → Préface
- Golden set → Ch.6, Annexe E
- Go/No-Go → Ch.15
- Governance → Ch.16.2
- GPU → Ch.9.4
- Grafana → Ch.21.3
- Guardrails → Ch.12
- Guardrails Service → Ch.12

### H
- Hallucination → Ch.13.2
- Hallucinations → Ch.13.2
- Hypotheses → Ch.3.4, Ch.4.4

### I
- IAM → Ch.20.5
- Impact → Ch.2.1
- Incident response → Ch.16.3
- Index vectoriel → Ch.9.4
- Industrialisation → Ch.16
- Inference Proxy → Ch.22.4
- Injection → Ch.7.1, Ch.11.2
- Instrumentation → Ch.10
- Instrumentation → Ch.10

### K
- Kendra → Ch.20.3
- Key Management Service → Ch.11.4
- Kill criteria → Ch.2.4
- KMS → Ch.11.4
- KPIs → Ch.5

### L
- Lambda → Ch.20.4
- LangChain → Ch.21.2
- Latence p95 → Ch.5.3
- LLM → Annexe J
- LLMOps → Ch.16.1
- LlamaIndex → Ch.21.2
- Logs → Ch.10.1

### M
- Macie → Ch.20.5
- Matrice Impact × Risque × Complexité → Ch.2.1
- Méthodes de travail → Ch.17
- Métriques → Ch.10.2
- MLOps → Ch.16.1
- Modèles → Ch.9.5
- Monitoring → Ch.16.1

### O
- Observabilité → Ch.21.3
- One-pager → Annexe A
- OpenPolicy Agent → Ch.12
- OpenSearch → Ch.20.3, Ch.21.1
- OpenTelemetry → Ch.21.3
- Organisation → Ch.18
- Out-of-scope → Ch.3.2

### P
- Patterns POC → Ch.19
- Pentest → Ch.16.3
- Performance → Ch.5.3, Ch.14
- Personas → Ch.3.3, Ch.4.2
- PII → Ch.11.1
- Pinecone → Ch.21.1
- Pipeline RAG → Ch.9.3
- Pivô → Ch.2.4
- POCs échouent → Ch.1
- Policy → Ch.11.5
- Prompt injection → Ch.7.1, Ch.11.2
- Prometheus → Ch.21.3
- Pytorc → Ch.9.4

### Q
- Qdrant → Ch.21.1
- Qualité → Ch.13

### R
- RACI → Ch.18.2
- RAG → Ch.9.3
- RAG Gateway → Ch.22.1
- RBAC → Ch.11.3
- Red team → Ch.7, Annexe F
- Reranking → Ch.8.3
- Retrieval → Ch.9.3
- Risques → Ch.15.4
- Rituals → Ch.18
- Roadmap → Annexe D
- ROI → Ch.2.2

### S
- SageMaker → Ch.20.2
- Scalabilité → Ch.16.4
- Scope → Ch.3.2
- Sécurité → Ch.11
- Segmentation → Ch.11.3
- SLO/SLA → Ch.14.3
- Stack AWS → Ch.20
- Streaming → Ch.22.4

### T
- Template "POC en 10 blocs" → Ch.4
- Terraform → Ch.20.6
- Timebox → Ch.18.2
- Tokens → Ch.5.3
- Tool-runner → Ch.19.5
- Traces → Ch.10.3
- Triptyque → Préface
- TSR → Ch.5.1
- TTFB → Ch.5.3

### U
- UI → Ch.9.1
- Utilité → Ch.13.1

### V
- Valeur → Ch.5.1
- Vectoriel → Ch.9.4
- Versioning → Ch.9.5
- VPC → Ch.20.5

### W
- Workflows → Ch.18.4

---

*Ce guide complet transforme votre approche des POC GenAI. De la sélection du cas d'usage à l'industrialisation, chaque étape est désormais structurée pour maximiser vos chances de succès.*

*Version 2.0 — Décembre 2025*
