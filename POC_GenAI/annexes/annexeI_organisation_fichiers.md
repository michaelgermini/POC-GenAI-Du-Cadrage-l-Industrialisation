# Annexe I : Organisation des fichiers projet

## Structure Recommandée

```
projet_poc_genai/
├── docs/                          # Documentation
│   ├── POC_onepager.md           # One-pager initial
│   ├── rapport_final.md          # Rapport Go/No-Go
│   ├── runbook.md                # Guide opérationnel
│   └── architecture.md           # Documentation technique
├── data/                          # Données et datasets
│   ├── golden_set.jsonl          # Cas de test représentatifs
│   ├── red_team_set.jsonl        # Tests sécurité
│   ├── baseline_results.json     # Résultats baseline
│   └── sources/                  # Documents sources
│       ├── docs_pdf/            # PDFs originaux
│       ├── docs_processed/      # Texte extrait
│       └── docs_chunks/         # Segments vectorisés
├── eval/                          # Évaluation et métriques
│   ├── scripts/
│   │   ├── evaluate_model.py    # Script évaluation principal
│   │   ├── security_tests.py    # Tests sécurité automatisés
│   │   ├── baseline_comparison.py # Comparaison baseline/POC
│   │   └── generate_report.py   # Génération rapports
│   ├── metrics/
│   │   ├── prometheus.yml       # Configuration monitoring
│   │   ├── grafana_dashboards.json # Dashboards visualisation
│   │   └── alerts.yml           # Configuration alertes
│   └── reports/                  # Rapports générés
│       ├── eval_weekly.json     # Évaluation hebdomadaire
│       └── security_audit.json  # Audit sécurité
├── app/                           # Code application
│   ├── api/                      # API backend
│   │   ├── main.py              # Point d'entrée FastAPI
│   │   ├── routes.py            # Définition routes
│   │   ├── models.py            # Modèles Pydantic
│   │   ├── rag_pipeline.py      # Pipeline RAG principal
│   │   ├── security.py          # Logique sécurité
│   │   └── config.py            # Configuration
│   ├── ui/                       # Interface utilisateur
│   │   ├── app.py               # Application Streamlit
│   │   ├── components.py        # Composants UI
│   │   └── pages/               # Pages Streamlit
│   └── core/                     # Logique métier
│       ├── embedding.py         # Gestion embeddings
│       ├── vector_store.py      # Interface vector DB
│       └── llm_client.py        # Client LLM
├── security/                      # Sécurité et conformité
│   ├── pii_tests.py             # Tests détection PII
│   ├── injection_tests.py       # Tests injection prompts
│   ├── guardrails.py            # Logique guardrails
│   └── audit_logs.py            # Gestion logs audit
├── ops/                          # Operations et déploiement
│   ├── docker/
│   │   ├── Dockerfile           # Image application
│   │   ├── docker-compose.yml   # Environnement local
│   │   └── nginx.conf           # Configuration proxy
│   ├── infra/
│   │   ├── cloudformation.yml   # Infrastructure AWS
│   │   ├── terraform/           # Alternative Terraform
│   │   └── kubernetes/          # Manifests K8s
│   └── monitoring/
│       ├── health_checks.py     # Health checks
│       └── runbooks/            # Runbooks opérationnels
│           ├── incident_response.md
│           ├── deployment.md
│           └── troubleshooting.md
├── tests/                         # Tests automatisés
│   ├── unit/                    # Tests unitaires
│   ├── integration/             # Tests intégration
│   ├── e2e/                     # Tests end-to-end
│   └── performance/             # Tests performance
├── .github/workflows/            # CI/CD GitHub Actions
│   ├── ci.yml                   # Intégration continue
│   ├── evaluate.yml             # Évaluation modèle
│   ├── security.yml             # Tests sécurité
│   └── deploy.yml               # Déploiement
└── requirements/                 # Dépendances
    ├── requirements.txt         # Python dependencies
    ├── package.json             # Node.js (si UI)
    └── pyproject.toml           # Poetry (alternative)
```

## Conventions de Nommage

### Fichiers Python
- **Modules :** `snake_case.py` (ex: `rag_pipeline.py`)
- **Classes :** `PascalCase` (ex: `RAGPipeline`)
- **Fonctions :** `snake_case` (ex: `process_query()`)
- **Variables :** `snake_case` (ex: `user_query`)

### Fichiers de Données
- **JSON/JSONL :** `snake_case.jsonl` (ex: `golden_set.jsonl`)
- **CSV :** `snake_case.csv` (ex: `baseline_results.csv`)
- **Parquet :** `snake_case.parquet` (ex: `embeddings.parquet`)

### Fichiers de Configuration
- **YAML :** `snake_case.yml` (ex: `prometheus.yml`)
- **JSON :** `snake_case.json` (ex: `config.json`)
- **ENV :** `.env.example` (template variables d'environnement)

## Gestion de Version

### Code
- **Git :** Versioning complet avec Git
- **Branches :** `main`, `develop`, feature branches
- **Tags :** `v1.0.0`, `v1.0.1` pour releases
- **Commits :** Messages descriptifs en anglais

### Données
- **DVC :** Data Version Control pour datasets volumineux
- **Versioning :** Hash des datasets dans métadonnées
- **Archivage :** Datasets importants sauvegardés

### Modèles
- **Version explicite :** `claude-3-sonnet-20240229-v1.2.3`
- **Registry :** Catalogue modèles versionnés
- **Reproducibilité :** Seeds et paramètres sauvegardés

## Workflows de Développement

### Environnements
- **Local :** Développement avec Docker Compose
- **Dev :** Environnement partagé équipe
- **Staging :** Pré-production avec données réelles
- **Prod :** Production avec monitoring complet

### CI/CD Pipeline
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run tests
        run: pytest tests/
      - name: Security scan
        uses: github/super-linter@v5
```

### Qualité Code
- **Linting :** Black, flake8, mypy
- **Tests :** pytest avec coverage > 80%
- **Security :** Bandit, Safety
- **Documentation :** Sphinx pour docs automatiques

## Sécurité Organisationnelle

### Accès
- **RBAC :** Rôles définis (dev, reviewer, admin)
- **Secrets :** Gestion via GitHub Secrets ou AWS Secrets Manager
- **Audit :** Logs accès et modifications

### Données Sensibles
- **Masquage :** PII automatiquement masquée dans logs
- **Chiffrement :** Données sensibles chiffrées au repos
- **Accès :** Justificatif pour données sensibles

Cette structure assure maintenabilité, sécurité et scalabilité du projet POC GenAI.
