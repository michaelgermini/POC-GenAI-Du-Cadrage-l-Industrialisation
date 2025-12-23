# Chapitre 10 : Instrumentation — Logs, métriques, traces

## 10.1 Logs structurés et auditabilité

### Format de logs standard

**Structure JSON :**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "INFO",
  "request_id": "req_12345",
  "user_id": "user_anon_789",
  "component": "rag_pipeline",
  "action": "query_processed",
  "input_hash": "sha256:...",
  "prompt_version": "v1.2.3",
  "model_version": "claude-3-sonnet-20240229",
  "doc_ids": ["doc_001", "doc_005"],
  "sources_used": ["guide.pdf", "procedure.md"],
  "tokens_input": 450,
  "tokens_output": 280,
  "response": "Résumé de la réponse...",
  "latency_ms": 1250,
  "cost_cents": 2.1
}
```

### Niveaux de logs

**ERROR :** Exceptions, échecs critiques
**WARN :** Anomalies non-bloquantes
**INFO :** Événements métier importants
**DEBUG :** Détails techniques (dev seulement)

### Auditabilité essentielle

**Traçabilité complète :**
- Input utilisateur (hashé si sensible)
- Prompt exact utilisé
- Sources consultées
- Output généré
- Métadonnées temporelles

**Conservation :**
- Logs métier : 2 ans
- Logs sécurité : 5 ans
- Logs technique : 90 jours

## 10.2 Métriques essentielles

### Métriques performance

**Latence :**
- p50, p95, p99 (ms)
- Par composant (retrieval, generation)
- Alertes si p95 > 3000ms

**Coût par requête :**
- €/requête moyen
- Ventilation par provider
- Budget tracking

**Taux d'erreur :**
- % requêtes échouées
- Par type d'erreur (timeout, API error)
- Tendance sur 24h

**Tokens par requête :**
- Input/output moyen
- Distribution par type de question
- Optimisation opportunités

### Métriques métier

**Task Success Rate :**
- % réponses réussies (sur golden set)
- Évolution version à version
- Par catégorie de question

**Adoption :**
- Requêtes/jour par utilisateur
- Nouveaux utilisateurs actifs
- Fonctionnalités utilisées

**Satisfaction :**
- NPS moyen
- Feedback qualitatif
- Issues remontées

## 10.3 Traces pour debug

### OpenTelemetry standard

**Spans hiérarchiques :**
```
request_handler
├── input_validation
├── pii_detection
├── query_embedding
├── vector_search
│   ├── qdrant_query
│   └── results_processing
├── reranking
│   └── cohere_rerank
├── prompt_building
├── llm_inference
│   └── bedrock_call
├── output_validation
└── response_formatting
```

**Attributs par span :**
- Durée d'exécution
- Erreurs éventuelles
- Métriques spécifiques (tokens, coût)
- Contexte métier

### Debug efficace

**Correlation ID :**
- Trace une requête complète
- De l'UI à l'inférence
- Debugging distribué

**Sampling intelligent :**
- 100% erreurs
- 10% succès normal
- 1% succès optimal

## 10.4 Dashboard et alertes

### Prometheus + Grafana

**Métriques clés :**
```prometheus
# Performance
rag_request_duration_seconds{quantile="0.95"} 2.8
rag_tokens_total 125000
rag_cost_total 450.50

# Qualité
rag_tsr_ratio 0.84
rag_error_ratio 0.02

# Sécurité
rag_pii_detected_total 0
rag_injection_attempts_total 15
```

**Dashboards :**
- **Overview :** Status général, KPIs principaux
- **Performance :** Latence, coût, erreurs
- **Qualité :** TSR, satisfaction, adoption
- **Sécurité :** PII leaks, injections, compliance

### Alertes critiques

**Performance :**
- p95 > 5s pendant 5min
- Taux erreur > 5%
- Coût/jour > budget

**Sécurité :**
- PII leak détecté
- Injection réussie
- API rate limit atteint

**Qualité :**
- TSR < 70% (dégradation modèle)
- Adoption < 50% cible

## 10.5 Sans instrumentation = impossible de fiabiliser

### Problème des POC "aveugles"

**Sans métriques :**
- Performance dégradée non détectée
- Coûts qui explosent
- Sécurité compromise

**Conséquences :**
- Décisions basées sur feeling
- Production instable
- Support réactif au lieu préventif

### ROI de l'instrumentation

**Coût initial :** 20-30% du temps POC
**Bénéfices :**
- Issues détectées tôt
- Optimisations data-driven
- Confiance pour Go/No-Go

### Checklist instrumentation

- [ ] Logs structurés avec correlation ID
- [ ] Métriques Prometheus exportées
- [ ] Traces OpenTelemetry complètes
- [ ] Dashboard Grafana configuré
- [ ] Alertes critiques définies
- [ ] Tests de charge instrumentés
- [ ] Monitoring post-déploiement

L'instrumentation transforme votre POC en système observable et maintenable.
