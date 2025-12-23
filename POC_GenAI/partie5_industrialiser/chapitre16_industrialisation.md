# Chapitre 16 : Industrialisation

## Introduction

Passer d'un POC à un produit en production nécessite une industrialisation rigoureuse : MLOps, gouvernance des données, sécurité opérationnelle, et un backlog priorisé. Ce chapitre détaille les étapes essentielles.

## 16.1 MLOps / LLMOps

### CI/CD pour modèles et prompts

**Objectif :** Automatiser le déploiement des modèles et prompts.

**Pipeline CI/CD :**

```
1. Code commit → Trigger CI
2. Tests unitaires (golden set)
3. Tests de régression
4. Build & package
5. Tests d'intégration
6. Déploiement staging
7. Tests de validation
8. Déploiement prod (si OK)
```

**Versioning :**
- Prompts versionnés (Git)
- Modèles taggés (S3, registre)
- Configurations versionnées

**Exemple :**
```yaml
# .github/workflows/deploy.yml
- name: Test golden set
  run: python eval/run_golden_set.py
  
- name: Deploy to staging
  if: success()
  run: ./scripts/deploy.sh staging
```

### Tests de régression sur golden set

**Objectif :** Détecter les régressions avant le déploiement.

**Implémentation :**
- Tests automatiques sur golden set
- Comparaison avec baseline (version précédente)
- Alerte si TSR baisse > 5%

**Exemple :**
```python
def test_regression():
    baseline_tsr = 0.78
    current_tsr = run_golden_set()
    assert current_tsr >= baseline_tsr - 0.05, "Regression detected"
```

### Monitoring qualité + drift

**Métriques à monitorer :**
- TSR en temps réel
- Satisfaction utilisateur
- Taux d'erreur
- Latence p95

**Détection de drift :**
- Comparaison distribution des questions (entrée)
- Comparaison qualité des réponses (sortie)
- Alertes si dérive détectée

**Outils :**
- Prometheus + Grafana
- CloudWatch (AWS)
- Custom dashboards

### Retraining si nécessaire

**Quand retrainer :**
- Drift qualité détecté (> 10% baisse TSR)
- Nouvelles données disponibles
- Nouveau domaine à couvrir

**Processus :**
1. Collecter nouvelles données
2. Mettre à jour golden set
3. Retrainer/ajuster modèle
4. Tests de validation
5. Déploiement progressif (canary)

## 16.2 Data governance

### Lineage des données

**Objectif :** Traçabilité complète des données.

**Éléments à tracer :**
- Source des données (d'où viennent-elles ?)
- Transformations appliquées
- Utilisation (quand, par qui ?)
- Version des données

**Outils :**
- Data catalog (AWS Glue, Collibra)
- Metadata management
- Lineage graphs

### Accès et rétention

**Politique d'accès :**
- RBAC (rôles, permissions)
- Audit des accès
- Rotation des accès

**Politique de rétention :**
- Logs : 90 jours minimum
- Données utilisateur : selon RGPD
- Modèles : versioning permanent

**Exemple :**
```
Logs : 90 jours
Données PII : Suppression après 30 jours inactivité
Modèles : Archivage permanent
```

### Classification des données

**Niveaux de classification :**
- **Public** : Données non sensibles
- **Interne** : Données internes
- **Confidentiel** : Données sensibles
- **Secret** : Données très sensibles

**Application :**
- Tagging automatique
- Politiques de traitement par niveau
- Guardrails selon classification

### Politique de suppression

**RGPD compliance :**
- Droit à l'oubli
- Suppression automatique après expiration
- Audit des suppressions

**Implémentation :**
- Jobs de nettoyage automatiques
- API de suppression
- Logs de suppression

## 16.3 Sécurité opérationnelle

### Pentest régulier

**Fréquence :** 1-2 fois par an

**Scope :**
- Tests d'injection
- Tests d'exfiltration
- Tests de contournement
- Tests de disponibilité (DoS)

**Processus :**
1. Scope défini
2. Pentest externe
3. Rapport de vulnérabilités
4. Correction des failles
5. Retest

### Abuse monitoring

**Détection d'abus :**
- Usage anormal (volume, patterns)
- Tentatives d'injection répétées
- Tentatives d'exfiltration
- Rate limiting violations

**Alertes :**
- Email aux admins
- Dashboard sécurité
- Blocage automatique si seuil dépassé

### Incident response / runbooks

**Runbooks essentiels :**
- Incident sécurité (PII leak)
- Incident performance (latence élevée)
- Incident disponibilité (downtime)
- Incident qualité (TSR baisse)

**Format runbook :**
```markdown
# Runbook : PII Leak Détecté

## Symptômes
- Alerte PII detection
- Logs montrent PII dans output

## Actions immédiates
1. Blocage automatique de la requête
2. Notification équipe sécurité
3. Isolation de la requête

## Investigation
1. Analyser les logs
2. Identifier la source
3. Vérifier l'étendue

## Correction
1. Corriger le bug
2. Déployer le correctif
3. Retest
```

## 16.4 Backlog priorisé POC → Prod

### P0 (indispensable)

**Éléments critiques :**

**Auth (SSO), RBAC, journalisation audit**
- Authentification SSO obligatoire
- RBAC avec rôles définis
- Logs d'audit complets

**Tests auto sur golden set (régression)**
- CI/CD avec tests golden set
- Alerte si régression
- Blocage déploiement si échec

**Monitoring p95 + coût/req + erreurs**
- Dashboard temps réel
- Alertes sur seuils
- Métriques essentielles

**Politique rétention logs + data classification**
- Rétention définie
- Classification automatique
- Politique de suppression

### P1 (scalabilité)

**Éléments importants :**

**Cache sémantique, optimisation chunking/rerank**
- Cache pour réduire coûts
- Optimisations performance
- A/B testing des configurations

**Observabilité OpenTelemetry**
- Traces complètes
- Métriques distribuées
- Debug facilité

**Evaluation continue + drift**
- Monitoring qualité continu
- Détection de drift
- Alertes automatiques

### P2 (maturité)

**Éléments de maturité :**

**Workflow humain (validation + feedback)**
- Validation manuelle si nécessaire
- Feedback utilisateur
- Amélioration continue

**Analytics adoption + satisfaction**
- Dashboard adoption
- Métriques satisfaction
- Insights utilisateurs

**Catalogue de cas d'usage + gouvernance**
- Documentation des cas d'usage
- Governance board
- Standards et best practices

## Checklist industrialisation

- [ ] CI/CD pour modèles et prompts
- [ ] Tests de régression golden set
- [ ] Monitoring qualité + drift
- [ ] Data governance (lineage, accès, rétention)
- [ ] Sécurité opérationnelle (pentest, monitoring)
- [ ] Backlog priorisé (P0, P1, P2)
- [ ] Runbooks opérationnels
- [ ] Documentation complète

## Conclusion

L'industrialisation d'un POC GenAI nécessite une approche structurée : MLOps pour l'automatisation, gouvernance pour la conformité, sécurité opérationnelle pour la robustesse, et un backlog priorisé pour guider le passage en production.
