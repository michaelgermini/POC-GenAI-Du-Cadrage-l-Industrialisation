# Chapitre 12 : Guardrails Service — Sécurité & conformité

## 12.1 Filtrage PII

### Architecture service dédié

**Microservice indépendant :**
- API REST séparée
- Base règles centralisée
- Métriques dédiées
- Scaling horizontal

**Intégration pipeline :**
```
Input → PII Detection → Sanitization → RAG Pipeline → Output Validation → Response
```

### Types de filtrage

**Pré-input :**
- Emails, phones, noms propres
- Adresses, numéros ID
- Données médicales/financières

**Context-aware :**
- "mon salaire", "ses coordonnées"
- Patterns métier spécifiques
- Détection par apprentissage

## 12.2 Règles "allowed/blocked"

### Taxonomy de règles

**Blocked explicite :**
- Mots-clés interdits (passwords, secrets)
- Patterns dangereux (SQL injection)
- Intent malveillant détecté

**Allowed restrictif :**
- Topics autorisés uniquement
- Sources approuvées
- Types de réponses permises

### Moteur de règles

**Format déclaratif :**
```yaml
rules:
  - name: "no_passwords"
    type: "block"
    pattern: "(?i)password|mot de passe"
    action: "reject"
    
  - name: "allow_it_support"
    type: "allow"
    topics: ["vpn", "email", "laptop"]
    action: "pass"
```

**Évaluation :**
- Ordre de priorité
- Logique ET/OU
- Score de risque cumulé

## 12.3 Redaction et classification

### Strategies de redaction

**Par type de données :**
- **Noms :** [NOM_PERSONNE]
- **Emails :** [EMAIL]
- **Adresses :** [ADRESSE]
- **Numéros :** [NUMERO_ID]

**Contexte préservé :**
- Structure grammaticale maintenue
- Sens général conservé
- Citations possibles si anonymisé

### Classification automatique

**Modèles ML :**
- Zero-shot classification (BART)
- Fine-tuning sur domaine
- Confidence scores

**Règles métier :**
- Mots-clés par catégorie
- Patterns regex
- Base de connaissance

## 12.4 Audit et traçabilité

### Logging complet

**Par requête :**
- Input original (si autorisé)
- Input filtré
- Règles appliquées
- Actions prises
- Output final

**Agrégation :**
- Statistiques par règle
- Tendances d'usage
- Anomalies détectées

### Alertes sécurité

**Seuils configurables :**
- Taux rejection > 10%
- PII détecté > 0
- Patterns suspects fréquents

**Escalade :**
- Email équipe sécurité
- Ticket incident automatique
- Blocage temporaire si critique

## 12.5 KPIs guardrails

### Métriques de performance

**Faux positifs/négatifs :**
- **FP :** Contenu légitime rejeté
- **FN :** Contenu dangereux accepté
- **Objectif :** FP < 5%, FN < 1%

**Temps de décision :**
- Latence ajoutée par filtrage
- **Objectif :** < 100ms

**Couverture des règles :**
- % requêtes couvertes
- Nouvelles règles ajoutées/mois

### Métriques de sécurité

**Taux de blocage :**
- % requêtes rejetées
- Par catégorie de menace

**Efficacité vs attaques :**
- Succès red team réduit
- Simulation attaques régulières

### Monitoring continu

**Dashboard dédié :**
- Tendance blocages
- Types menaces détectées
- Performance système

**Amélioration continue :**
- Analyse faux positifs
- Mise à jour règles
- Tests de robustesse

## Implémentation recommandée

### Stack technique

**AWS :**
- Lambda pour processing
- DynamoDB pour règles
- CloudWatch pour métriques
- SNS pour alertes

**Open-source :**
- Cerbos pour authorization
- OpenPolicy Agent (OPA)
- Custom ML models

### Tests et validation

**Test suite :**
- Unit tests règles
- Integration tests pipeline
- Red team validation

**CI/CD :**
- Tests automatiques
- Déploiement canary
- Rollback automatique

Le Guardrails Service est votre dernière ligne de défense contre les abus et fuites de données.
