# Chapitre 14 : Évaluer coûts et performance à l'échelle

## Introduction

Un POC qui coûte 0.01€/requête peut devenir 1000€/mois en production si le volume est élevé. Évaluer les coûts et la performance à l'échelle est essentiel pour valider la viabilité économique du POC.

## 14.1 Projection : volume × coût/req

### Estimation du nombre de requêtes

**Méthodes d'estimation :**

**1. Basé sur l'existant**
- Volume actuel de questions/tickets
- Taux d'adoption estimé (ex: 50% des utilisateurs)
- Calcul : Volume actuel × Taux adoption

**Exemple :**
- Tickets support actuels : 1000/mois
- Taux adoption estimé : 60%
- **Volume estimé : 600 requêtes/mois**

**2. Basé sur les personas**
- Nombre d'utilisateurs cibles
- Fréquence d'usage estimée
- Calcul : Utilisateurs × Fréquence

**Exemple :**
- Utilisateurs cibles : 50 agents support
- Fréquence : 5 questions/jour × 20 jours
- **Volume estimé : 5000 requêtes/mois**

**3. Basé sur les tests utilisateurs**
- Volume observé pendant le POC
- Extrapolation à l'échelle

**Exemple :**
- POC : 10 utilisateurs, 100 requêtes/semaine
- Production : 100 utilisateurs
- **Volume estimé : 1000 requêtes/semaine = 4000/mois**

### Coût mensuel projeté

**Calcul :**
```
Coût mensuel = Volume estimé (req/mois) × Coût/req
```

**Exemple :**
- Volume estimé : 5000 req/mois
- Coût/req mesuré : 0.018 CHF
- **Coût mensuel = 90 CHF**

**Avec optimisations :**
- Cache hit rate : 30%
- Réduction coût : 30% des requêtes en cache (coût réduit)
- **Coût mensuel optimisé = 70 CHF**

### Scénarios de volume

**Scénario conservateur :**
- Volume : 2000 req/mois
- Coût/req : 0.02 CHF
- **Coût : 40 CHF/mois**

**Scénario réaliste :**
- Volume : 5000 req/mois
- Coût/req : 0.018 CHF
- **Coût : 90 CHF/mois**

**Scénario optimiste :**
- Volume : 10000 req/mois
- Coût/req : 0.015 CHF (avec optimisations)
- **Coût : 150 CHF/mois**

**Recommandation :** Utiliser le scénario réaliste pour la décision.

## 14.2 Optimisations

### Chunking optimal

**Problème :**
Chunks trop petits → perte de contexte
Chunks trop grands → tokens inutiles

**Optimisation :**
- Tester différentes tailles (300, 500, 800 tokens)
- Mesurer : TSR, coût, latence
- Choisir le meilleur compromis

**Exemple :**
- Chunk 300 tokens : TSR 75%, coût 0.015 CHF
- Chunk 500 tokens : TSR 78%, coût 0.018 CHF
- Chunk 800 tokens : TSR 79%, coût 0.022 CHF
- **Choix : 500 tokens** (meilleur ratio qualité/coût)

### Top-k ajusté

**Problème :**
Top-k trop petit → sources manquées
Top-k trop grand → tokens inutiles

**Optimisation :**
- Tester top-3, top-5, top-8
- Mesurer : retrieval accuracy, coût
- Choisir le meilleur compromis

**Exemple :**
- Top-3 : Accuracy 70%, coût 0.015 CHF
- Top-5 : Accuracy 85%, coût 0.018 CHF
- Top-8 : Accuracy 87%, coût 0.022 CHF
- **Choix : Top-5** (meilleur ratio)

### Reranking sélectif

**Problème :**
Reranking améliore la qualité mais ajoute de la latence et du coût.

**Optimisation :**
- Reranking seulement si score retrieval < seuil
- Exemple : Rerank si top-1 score < 0.7

**Gain :**
- 50% des requêtes skip le reranking
- Latence réduite de 30%
- Coût réduit de 20%

### Cache sémantique

**Principe :**
Cache les réponses pour questions similaires.

**Implémentation :**
- Embedding de la question
- Recherche dans cache (similarité > 0.95)
- Si hit : retourner réponse cachée
- Si miss : appeler LLM et cacher

**Gain :**
- Cache hit rate : 30-40%
- Coût réduit de 30-40%
- Latence réduite de 50% (cache)

**Exemple :**
- Sans cache : 0.018 CHF/req
- Avec cache (30% hit) : 0.013 CHF/req
- **Réduction : 28%**

### Modèles plus petits

**Principe :**
Utiliser un modèle plus petit (moins cher) si qualité suffisante.

**Exemple :**
- GPT-4 : TSR 80%, coût 0.025 CHF/req
- Claude 3.5 Sonnet : TSR 78%, coût 0.018 CHF/req
- **Choix : Claude** (meilleur ratio)

### Réduction tokens

**Techniques :**
1. **Prompt optimisation** : Réduire le prompt système
2. **Context compression** : Résumer les chunks avant envoi
3. **Output limit** : Limiter la longueur de la réponse

**Exemple :**
- Prompt original : 500 tokens
- Prompt optimisé : 300 tokens
- **Réduction : 40%**

## 14.3 SLO/SLA : objectifs réalistes

### SLO (Service Level Objective)

**Définition :**
Objectif de performance interne (pas contractuel).

**SLOs recommandés pour POC :**

**Latence p95 :**
- POC : ≤ 3.5s
- Prod : ≤ 2.5s

**Taux d'erreur :**
- POC : ≤ 5%
- Prod : ≤ 1%

**Disponibilité :**
- POC : ≥ 95%
- Prod : ≥ 99.5%

**Exemple SLOs :**
```
Latence p95 : 95% des requêtes < 3.5s
Taux d'erreur : < 5% des requêtes
Disponibilité : 95% uptime
```

### SLA (Service Level Agreement)

**Définition :**
Engagement contractuel avec l'utilisateur.

**SLAs typiques :**
- Latence p95 : ≤ 3s (99% du temps)
- Disponibilité : ≥ 99% (hors maintenance)
- Support : Réponse sous 4h

**Différence SLO vs SLA :**
- SLO : Objectif interne (plus strict)
- SLA : Engagement externe (plus réaliste)

### Monitoring des SLOs

**Métriques à suivre :**
- Latence p50, p95, p99
- Taux d'erreur (4xx, 5xx)
- Disponibilité (uptime)
- Throughput (req/s)

**Alertes :**
- Si p95 latence > seuil → alerte
- Si taux erreur > seuil → alerte
- Si disponibilité < seuil → alerte

## 14.4 FinOps GenAI

### Budget guardrails

**Principe :**
Limiter les coûts pour éviter les surprises.

**Implémentation :**
- Budget mensuel défini (ex: 200 CHF)
- Alertes à 80% du budget
- Blocage à 100% du budget (optionnel)

**Exemple :**
```
Budget mensuel : 200 CHF
Alerte à : 160 CHF (80%)
Blocage à : 200 CHF (100%)
```

### Quotas par utilisateur/équipe

**Principe :**
Limiter l'usage par utilisateur pour contrôler les coûts.

**Implémentation :**
- Quota par utilisateur : 100 req/jour
- Quota par équipe : 1000 req/jour
- Rate limiting automatique

**Exemple :**
```
Utilisateur individuel : 100 req/jour
Équipe support : 1000 req/jour
Équipe RH : 500 req/jour
```

### Alertes de dépassement

**Types d'alertes :**
1. **Alerte précoce** : 50% du budget atteint
2. **Alerte critique** : 80% du budget atteint
3. **Alerte blocage** : 100% du budget atteint

**Actions :**
- Email aux admins
- Dashboard rouge
- Blocage automatique (optionnel)

### Dashboard FinOps

**Éléments à afficher :**
- Coût actuel (jour, semaine, mois)
- Projection fin de mois
- Top utilisateurs (coût)
- Top équipes (coût)
- Tendances (graphique)

**Exemple dashboard :**
```
Coût aujourd'hui : 5 CHF
Coût ce mois : 85 CHF / 200 CHF (42%)
Projection fin mois : 180 CHF
Top utilisateur : Jean (15 CHF)
```

## Checklist évaluation coûts

- [ ] Volume estimé calculé (scénarios)
- [ ] Coût/req mesuré pendant POC
- [ ] Coût mensuel projeté calculé
- [ ] Optimisations identifiées et testées
- [ ] SLOs définis (latence, erreur, disponibilité)
- [ ] Budget guardrails configurés
- [ ] Quotas définis (utilisateurs, équipes)
- [ ] Alertes configurées
- [ ] Dashboard FinOps opérationnel

## Conclusion

L'évaluation des coûts et de la performance à l'échelle est essentielle pour valider la viabilité économique du POC. Les optimisations permettent de réduire significativement les coûts tout en maintenant la qualité. Les SLOs et FinOps garantissent un contrôle opérationnel en production.

