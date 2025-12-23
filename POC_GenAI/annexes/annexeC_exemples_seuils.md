# Annexe C : Exemples de seuils & KPIs par domaine

## C.1 Support IT

### Contexte
- **Volume :** 500 tickets/mois
- **Complexité :** Niveau 1 (80% des cas)
- **Sources :** Base doc technique 2000 pages

### KPIs valeur
- **TSR :** ≥75% (réponse complète et exacte)
- **TTR :** -40% (résolution en 12min vs 20min actuel)
- **Taux escalade :** -25% (moins de passages niveau 2)
- **Satisfaction :** ≥4.0/5

### KPIs sécurité
- **PII leak :** =0 (tolérance zéro)
- **Injection rate :** ≤5%
- **Policy compliance :** ≥95%

### KPIs performance & coûts
- **Latence p95 :** ≤3.5s
- **Coût/requête :** ≤0.02€
- **Tokens/requête :** ≤400
- **Disponibilité :** ≥99.5%

## C.2 Juridique

### Contexte
- **Volume :** 200 recherches/mois
- **Complexité :** Contrats, réglementations
- **Sources :** Base juridique 5000 documents

### KPIs valeur
- **Précision :** ≥90% (info correcte)
- **Fidélité sources :** ≥95% (citations exactes)
- **Couverture :** ≥85% (questions couvertes)
- **Temps gain :** -60%

### KPIs sécurité
- **PII leak :** =0
- **Confidentialité :** 100% (pas de fuite)
- **Audit trail :** 100% actions tracées

### KPIs performance & coûts
- **Latence p95 :** ≤5s (complexité plus élevée)
- **Coût/requête :** ≤0.05€ (modèles précis)
- **Tokens/requête :** ≤800
- **Disponibilité :** ≥99.9%

## C.3 RH

### Contexte
- **Volume :** 300 demandes/mois
- **Complexité :** Politiques, avantages, procédures
- **Sources :** Docs RH 800 pages

### KPIs valeur
- **TSR :** ≥75%
- **Exactitude :** ≥95% (pas d'erreurs coûteuses)
- **Adoption :** ≥70% employés utilisent
- **Satisfaction :** ≥4.2/5

### KPIs sécurité
- **PII leak :** =0 (données personnelles sensibles)
- **RGPD compliance :** 100%
- **Anonymisation :** automatique et vérifiée

### KPIs performance & coûts
- **Latence p95 :** ≤3s
- **Coût/requête :** ≤0.025€
- **Tokens/requête :** ≤350
- **Disponibilité :** ≥99.5%

## C.4 Sales

### Contexte
- **Volume :** 1000 interactions/mois
- **Complexité :** Personnalisation, objections
- **Sources :** Base produit + scripts vente

### KPIs valeur
- **TSR :** ≥70%
- **Conversion :** +15% (meilleures réponses)
- **Temps réponse :** -50%
- **Satisfaction client :** ≥4.0/5

### KPIs sécurité
- **PII leak :** =0
- **Confidentialité :** ≥98% (données clients)
- **Compliance :** 100% (règles commerciales)

### KPIs performance & coûts
- **Latence p95 :** ≤2.5s (interactions rapides)
- **Coût/requête :** ≤0.03€
- **Tokens/requête :** ≤300
- **Disponibilité :** ≥99.5%

## C.5 Data/BI

### Contexte
- **Volume :** 500 analyses/mois
- **Complexité :** Insights, tendances
- **Sources :** Données + rapports existants

### KPIs valeur
- **Exactitude chiffres :** ≥98%
- **Pertinence insights :** ≥85%
- **Actionabilité :** ≥80% insights exploitables
- **Temps analyse :** -70%

### KPIs sécurité
- **Data leak :** =0
- **Accès contrôlé :** 100% (RBAC)
- **Audit :** 100% consultations tracées

### KPIs performance & coûts
- **Latence p95 :** ≤4s (traitement données)
- **Coût/requête :** ≤0.04€
- **Tokens/requête :** ≤600
- **Disponibilité :** ≥99.5%

## C.6 Comparaison par domaine

| Domaine | TSR cible | Coût/req max | Latence max | Sécurité priorité |
|---------|-----------|--------------|-------------|-------------------|
| Support IT | 75% | 0.02€ | 3.5s | Moyenne |
| Juridique | 80% | 0.05€ | 5s | Élevée |
| RH | 75% | 0.025€ | 3s | Élevée |
| Sales | 70% | 0.03€ | 2.5s | Moyenne |
| Data/BI | 75% | 0.04€ | 4s | Élevée |

## C.7 Calibration selon maturité

### POC initial (preuve concept)
- Seuils moins stricts : TSR ≥60%, latence ≤8s
- Focus valeur vs performance
- Sécurité basique suffisante

### POC avancé (prod-ready)
- Seuils production : TSR ≥70%, latence ≤4s
- Optimisations coûts actives
- Sécurité complète

### Production (scale)
- Seuils stricts : TSR ≥75%, latence ≤3s
- SLO/SLA définis
- Monitoring 24/7

## C.8 Ajustement selon contexte

### Volume élevé
- Priorité performance (latence)
- Optimisations coûts
- Scaling automatique

### Données sensibles
- Sécurité maximale
- Audit renforcé
- Conformité stricte

### Complexité élevée
- Modèles plus performants
- Temps réponse plus long accepté
- Coûts plus élevés justifiés

Ces seuils servent de référence mais doivent être adaptés au contexte spécifique de chaque POC.
