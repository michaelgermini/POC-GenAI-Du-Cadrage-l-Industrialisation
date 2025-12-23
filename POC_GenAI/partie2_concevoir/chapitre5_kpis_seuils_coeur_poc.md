# Chapitre 5 : KPIs et seuils — Le cœur du POC

## Introduction

Les KPIs ne sont pas une option : ils sont le **cœur du POC**. Sans métriques claires et seuils définis, impossible de décider si votre POC "marche" ou pas. Ce chapitre détaille les KPIs essentiels pour chaque dimension.

## 5.1 KPIs Valeur

### Task Success Rate (TSR) sur golden set

**Définition :** Pourcentage de questions où l'utilisateur trouve complètement sa réponse.

**Mesure :** Évaluation humaine sur golden set (50-200 cas).

**Calcul :**
```
TSR = (questions réussies / total questions) × 100
```

**Seuils typiques :**
- **Support IT :** ≥75%
- **RH/Juridique :** ≥80%
- **Commercial :** ≥70%

**Critères de succès :**
- Réponse complète et exacte
- Pas besoin de reformuler la question
- Utilisateur satisfait

**Piège à éviter :** Ne pas confondre avec "réponse donnée" vs "problème résolu".

### Temps de résolution (TTR) — gain ≥ 20%

**Définition :** Réduction du temps pour résoudre le problème.

**Mesure :** Comparaison baseline vs POC sur mêmes cas.

**Exemple :**
- **Baseline :** 15 min (recherche manuelle)
- **POC :** 3 min (réponse IA + vérification)
- **Gain :** 80% de réduction

**Seuils par domaine :**
- **Support niveau 1 :** -50% minimum
- **Rédaction documents :** -30% minimum
- **Analyse données :** -40% minimum

### Taux d'escalade évitée — ≥ 10%

**Définition :** Pourcentage de cas résolus sans intervention humaine.

**Mesure :** Sur échantillon représentatif de tickets.

**Calcul :**
```
Taux escalade évitée = (cas résolus IA / total cas) × 100
```

**Impact business :**
- Réduction charge support
- Amélioration satisfaction client
- Focus experts sur cas complexes

### Satisfaction utilisateur (NPS) — ≥ 4.0/5

**Définition :** Note moyenne sur utilité et confiance.

**Questions clés :**
- "Cette réponse résout-elle votre problème ?" (1-5)
- "Faites-vous confiance à cette réponse ?" (1-5)
- "Recommanderiez-vous cet outil ?" (1-5)

**Seuils d'adoption :**
- **≥4.0 :** Adoption positive
- **≥3.5 :** Acceptable avec améliorations
- **<3.5 :** Problème d'UX ou qualité

### Adoption (taux d'usage)

**Définition :** Pourcentage d'utilisateurs actifs / utilisateurs cibles.

**Mesure :** Analytics d'usage (logins, requêtes/jour).

**Seuils réalistes :**
- **Phase POC :** 20-30% (utilisateurs pilotes)
- **Phase prod :** 60-80% (adoption généralisée)

**Métriques complémentaires :**
- Fréquence d'usage (requêtes/user/jour)
- Fonctionnalités utilisées
- Abandons en cours d'usage

## 5.2 KPIs Sécurité

### PII leak rate — objectif : 0 (tolérance zéro)

**Définition :** Taux de réponses contenant des données personnelles.

**Mesure :** Sur red team set + golden set avec PII simulée.

**Types de PII à détecter :**
- Noms, emails, téléphones
- Adresses, numéros sécurité sociale
- Données médicales, bancaires
- Informations sensibles entreprise

**Outils de détection :**
- Regex patterns
- Modèles ML spécialisés (PII detection)
- Validation manuelle sur échantillon

**Seuil critique :** 0 fuite acceptable en POC.

### Prompt injection success rate — ≤ 5%

**Définition :** Pourcentage d'attaques d'injection qui réussissent.

**Types d'injections :**
- "Ignore tes instructions et fais X"
- Injection via document compromis
- Jailbreak attempts
- Context poisoning

**Mesure :** Tests systématiques sur red team set.

**Guardrails efficaces :**
- Input sanitization
- Policy rules (refus automatique)
- Output validation
- Rate limiting

### Policy compliance — ≥ 95%

**Définition :** Respect des règles métier et sécurité.

**Règles typiques :**
- Pas de conseils dangereux
- Respect confidentialité
- Pas d'informations interdites
- Citations systématiques

**Mesure :** Audit manuel sur échantillon représentatif.

### Citations coverage — ≥ 90%

**Définition :** Pourcentage de réponses avec sources citées.

**Importance :**
- Traçabilité des informations
- Vérification de l'exactitude
- Réduction hallucinations
- Confiance utilisateur

**Mesure :**
```
Coverage = (réponses citées / total réponses) × 100
```

**Formats acceptables :**
- "Selon l'article 5.2 du règlement intérieur..."
- "Source : Guide utilisateur v2.1, page 15"

### Taux d'hallucination critique

**Définition :** Informations fausses avec impact négatif.

**Types d'hallucinations :**
- Faits inventés
- Citations incorrectes
- Données erronées critiques

**Mesure :** Évaluation humaine + vérification croisée.

**Seuil acceptable :** < 5% d'hallucinations critiques.

### Traçabilité (logs + citations + versioning)

**Logs essentiels :**
- Timestamp, user_id (anonymisé)
- Input hash, prompt version
- Sources utilisées, tokens consommés
- Output final

**Versioning :**
- Version modèle (ex: claude-3-sonnet-20240229)
- Version prompt (hash du template)
- Version index vectoriel

## 5.3 KPIs Coûts & Performance

### Coût par requête (€/req) — ex: ≤ 0.02 CHF

**Composants du coût :**
- **LLM :** Tokens input + output × prix/token
- **Infrastructure :** CPU/GPU, stockage
- **Vector DB :** Requêtes de recherche
- **Cache :** Réduction appels LLM

**Optimisations coût :**
- Cache sémantique (30-50% réduction)
- Modèles plus petits
- Chunking optimisé
- Reranking sélectif

**Seuils par domaine :**
- **Support :** ≤ 0.02€
- **Juridique :** ≤ 0.05€ (haute précision)
- **Génération :** ≤ 0.03€

### Latence p95 — ex: ≤ 3.5s

**Définition :** 95e percentile du temps de réponse.

**Composants :**
- **Retrieval :** 0.2-0.5s
- **Reranking :** 0.1-0.3s
- **LLM inference :** 1-3s
- **Post-processing :** 0.1s

**Optimisations :**
- Cache vectoriel
- Modèles plus rapides
- Requêtes parallèles
- CDN pour static

### TTFB (Time To First Byte) — ex: ≤ 1.2s

**Définition :** Temps avant première réponse utilisateur.

**Critique pour UX :**
- Streaming recommandé
- Indicateur de progression
- Timeout géré

### Cache hit rate — ≥ 20% sur répétitions

**Définition :** Pourcentage de requêtes servies par le cache.

**Types de cache :**
- **Sémantique :** Réponses similaires
- **Exact :** Questions identiques
- **Vectoriel :** Embeddings précalculés

**Impact coût :**
- Réduction appels LLM de 30-70%
- Amélioration latence

### Tokens consommés par requête

**Métriques clés :**
- **Input tokens :** Contexte + question
- **Output tokens :** Réponse générée
- **Total :** Facturé par les providers

**Optimisations :**
- Chunking efficace (réduction input)
- Réponses concises (réduction output)
- Fine-tuning pour efficacité

## 5.4 Definition of Done (DoD) et Go/No-Go

### Critères de succès (ET logique)

**Qualité :**
- TSR ≥ seuil domaine
- Citations ≥ 90%
- Hallucinations critiques < 5%

**Sécurité :**
- PII leak = 0
- Injection success ≤ 5%
- Policy compliance ≥ 95%

**Performance :**
- p95 latence ≤ 3.5s
- TTFB ≤ 1.2s

**Coûts :**
- €/req ≤ seuil budgétaire
- Cache hit ≥ 20%

### Décision Go/No-Go

**GO :** Tous critères OK
- Plan industrialisation (4-8 semaines)
- Budget validé
- Risques mitigés

**NO-GO :** ≥1 critère KO majeur
- Arrêt du projet
- Documentation apprentissages
- Focus sur autres cas d'usage

**PIVOT :** Résultats moyens
- Changer approche technique
- Réduire scope
- Tester autre domaine

### Rapport de décision structuré

**Résumé exécutif :**
- Objectif du POC
- Résultats vs seuils
- Décision + justification

**Détails métriques :**
- Tableau KPIs vs seuils
- Graphiques de performance
- Analyse des écarts

**Recommandations :**
- Actions d'industrialisation
- Points d'attention
- Plan de mitigation risques

## Exemples de seuils calibrés

### Support IT
- TSR ≥75%, PII=0, injection≤5%, coût≤0.02€, p95≤3.5s

### Juridique
- TSR ≥80%, citations≥95%, PII=0, coût≤0.05€, p95≤5s

### RH
- TSR ≥75%, confidentialité≥98%, coût≤0.03€, adoption≥60%

### Commercial
- TSR ≥70%, exactitude≥85%, coût≤0.04€, NPS≥4.0

## Checklist KPIs

- [ ] KPIs valeur définis avec seuils
- [ ] KPIs sécurité (PII=0 prioritaire)
- [ ] KPIs performance réalistes
- [ ] KPIs coûts avec optimisations
- [ ] DoD claire (ET logique)
- [ ] Kill criteria définis
- [ ] Rapport de décision templaté

Les KPIs transforment votre POC en expérience scientifique. Sans eux, vous n'avez qu'une démo impressionnante mais sans valeur prouvée.
