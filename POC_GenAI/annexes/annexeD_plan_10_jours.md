# Annexe D : Plan 10 jours (roadmap type détaillée)

## D.1 J1-J2 : Cadrage + golden set + baseline

### Objectifs
- Problème métier cristallisé
- Hypothèses testables définies
- Base évaluation prête

### J1 : Cadrage initial
**Matin :**
- Revue besoin métier avec sponsor
- Définition problème quantifiable
- Identification personas et parcours

**Après-midi :**
- Formulation hypothèses (2-4 max)
- Définition KPIs + seuils
- Setup outils et accès données

**Livrables :**
- Draft one-pager
- Liste sources connaissance
- Planning détaillé J1-J10

### J2 : Données et baseline
**Matin :**
- Collecte documents sources
- Construction golden set (20-30 premiers cas)
- Définition red team set basique

**Après-midi :**
- Mesure baseline (recherche manuelle)
- Tests sécurité manuels
- Validation approche avec équipe

**Livrables :**
- Golden set 30+ cas
- Résultats baseline
- One-pager finalisé

**Validation :** 3 amigos + sponsor

## D.2 J3-J6 : Build + instrumentation

### Objectifs
- Pipeline RAG fonctionnel
- Sécurité intégrée
- Métriques opérationnelles

### J3 : Architecture et setup
**Matin :**
- Choix stack technique (Bedrock + Qdrant)
- Setup environnement dev
- Configuration sécurité de base

**Après-midi :**
- Implémentation ingestion données
- Tests connexion services
- Setup monitoring basique

**Livrables :**
- Infra provisionnée
- Pipeline données fonctionnel
- Dashboard métriques initial

### J4 : Pipeline RAG core
**Matin :**
- Implémentation embedding
- Configuration vector DB
- Tests retrieval basique

**Après-midi :**
- Intégration LLM
- Tests génération simple
- Debug erreurs de base

**Livrables :**
- RAG pipeline fonctionnel
- Premiers tests end-to-end
- Logs erreurs identifiées

### J5 : Sécurité et optimisation
**Matin :**
- Intégration PII detection
- Setup guardrails injection
- Tests sécurité basiques

**Après-midi :**
- Optimisation performance (cache)
- Tuning paramètres (chunking)
- Tests charge légère

**Livrables :**
- Sécurité opérationnelle
- Performance baseline
- Tests sécurité passent

### J6 : Instrumentation complète
**Matin :**
- Métriques détaillées (Prometheus)
- Traces OpenTelemetry
- Alertes configurées

**Après-midi :**
- Tests end-to-end complets
- Validation sécurité approfondie
- Documentation API

**Livrables :**
- Monitoring complet
- API production-ready
- Tests automatisés

**Validation :** Tests unitaires + sécurité

## D.3 J7-J9 : Évaluation + sécurité + optimisations

### Objectifs
- Preuve ou infirmation hypothèse
- Sécurité validée
- Performance optimisée

### J7 : Tests golden set
**Matin :**
- Exécution tests complets
- Calcul métriques TSR
- Analyse erreurs détaillée

**Après-midi :**
- Investigation échecs
- Corrections bugs identifiés
- Re-tests partiels

**Livrables :**
- Résultats TSR détaillés
- Analyse erreurs
- Corrections appliquées

### J8 : Tests sécurité + optimisation
**Matin :**
- Tests red team complets
- Validation sécurité métriques
- Analyse vulnérabilités

**Après-midi :**
- Optimisations performance
- Tuning modèle (top-k, reranking)
- Tests régression

**Livrables :**
- Rapport sécurité
- Optimisations appliquées
- Métriques finales

### J9 : Validation et préparation décision
**Matin :**
- Tests end-to-end complets
- Validation KPIs vs seuils
- Analyse sensibilité résultats

**Après-midi :**
- Préparation rapport
- Définition plan prod
- Revue avec équipe

**Livrables :**
- Résultats finaux consolidés
- Analyse impacts
- Plan décision prêt

**Validation :** KPIs objectifs atteints

## D.4 J10 : Rapport + décision + roadmap prod

### Objectifs
- Décision éclairée
- Plan action concret
- Apprentissages capitalisés

### Matinée : Finalisation résultats
- Compilation métriques finales
- Analyse écarts vs objectifs
- Validation sécurité définitive

### Après-midi : Décision et planification
- Rédaction rapport 1 page
- Définition plan industrialisation
- Revue avec sponsor

**Livrables :**
- Rapport POC final
- Décision Go/No-Go
- Roadmap 4-8 semaines
- Documentation apprentissages

**Validation :** Sponsor + comité

## Points critiques par phase

### Phase 1 (J1-J2)
- **Risque :** Mauvais cadrage
- **Focus :** Validation continue avec métier
- **Délai :** Ne pas dépasser - scope réduit sinon

### Phase 2 (J3-J6)
- **Risque :** Dérapage technique
- **Focus :** Livrables quotidiens mesurables
- **Délai :** Timebox strict par jour

### Phase 3 (J7-J9)
- **Risque :** Résultats décevants
- **Focus :** Investigation rapide + optimisations
- **Délai :** Décision préparée

### Phase 4 (J10)
- **Risque :** Décision précipitée
- **Focus :** Analyse approfondie + plan concret
- **Délai :** Jour dédié à la décision

## Adaptation selon complexité

### POC simple (assistant FAQ)
- J1-J2 : Focus données
- J3-J4 : Build rapide
- J5-J10 : Évaluation approfondie

### POC complexe (agent multi-tools)
- J1-J2 : Cadrage étendu
- J3-J6 : Build modulaire
- J7-J10 : Tests intégrés

### POC données sensibles
- Sécurité dès J3
- Tests sécurité renforcés
- Validation conformité continue

## Métriques de suivi planning

### Qualité exécution
- **Livrables :** % livrables atteints/J
- **Blocages :** Nombre + durée résolution
- **Réunions :** 3 amigos hebdomadaire

### Qualité produit
- **Tests :** % tests passent
- **Sécurité :** Vulnérabilités restantes
- **Performance :** KPIs vs objectifs

### Satisfaction équipe
- **Morale :** Auto-évaluation quotidienne
- **Apprentissage :** Points appris/documentés
- **Amélioration :** Actions concrètes identifiées

Ce plan détaillé transforme l'incertitude en exécution prévisible et mesurable.
