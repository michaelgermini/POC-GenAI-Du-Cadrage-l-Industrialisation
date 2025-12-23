# Chapitre 17 : Les 9 méthodes de travail qui marchent

## Introduction

Après des dizaines de POC GenAI, certaines méthodes de travail se distinguent par leur efficacité. Ces 9 méthodes transforment l'approche artisanale en processus industriel fiable.

## 17.1 Méthode "Hypothesis → Evidence → Decision"

### Le cycle scientifique rigoureux

**Phase Hypothesis :**
- Formuler des hypothèses testables (2-4 max)
- "Si [action], alors [résultat mesurable] parce que [raison]"
- Exemple : "Si RAG sur docs RH, TSR ≥75% parce que employés trouvent réponses sans contacter support"

**Phase Evidence :**
- Collecter données systématiques
- Golden set (50-200 cas) + métriques
- Baseline vs POC comparés objectivement
- Statistiques significatives

**Phase Decision :**
- Seuils de décision définis à l'avance
- Logique ET (tous critères OK) ou OU (un critère KO suffit)
- Go/No-Go/Pivot avec justification factuelle

### Avantages de cette méthode

**Anti-biais :** Les données décident, pas l'intuition
**Rapidité :** Décisions prises en 10 jours max
**Fiabilité :** Résultats reproductibles
**Transparence :** Tout le monde comprend le pourquoi

### Exemple d'application

**Problème :** Support RH débordé par questions répétitives
**Hypothèse :** Assistant RAG réduit appels de 50%
**Evidence :** 60 cas testés, TSR 78%, coût 0.015€
**Décision :** Go - Industrialisation en 6 semaines

## 17.2 Méthode "Baseline-first" (anti-biais)

### Pourquoi mesurer avant d'améliorer ?

**Le biais d'évaluation :** Tout semble meilleur que rien
**Le biais de confirmation :** On voit ce qu'on veut voir
**Le biais du survivant :** Seuls les succès sont visibles

### Protocole baseline-first

**Étape 1 : Définir les baselines candidates**
- FAQ règles if-then-else (déterministe)
- Search classique (recherche + synthèse humaine)
- LLM seul (sans contexte métier)
- RAG sans optimisations (top-k fixe)

**Étape 2 : Protocole de mesure standardisé**
- Mêmes questions (golden set identique)
- Mêmes évaluateurs (juges formés)
- Mêmes critères (acceptance criteria)
- Conditions contrôlées (environnement stable)

**Étape 3 : Comparaison rigoureuse**
- Métriques identiques pour tous
- Analyse statistique (significativité)
- Trade-offs documentés (qualité vs coût vs vitesse)

### Baseline idéale par domaine

**Support IT :** Search + synthèse humaine (TSR ~70%)
**Juridique :** Recherche spécialisée + validation expert (fidélité ~85%)
**RH :** FAQ structurée + conseils personnalisés (satisfaction ~4.0/5)
**Commercial :** Templates + personnalisation manuelle (conversion ~25%)

### Quand un POC ne doit PAS battre la baseline

**Baseline déjà excellente :** TSR >85%, coût <0.01€, satisfaction >4.5
**Coûts disproportionnés :** Amélioration 10% pour coût ×5
**Risques élevés :** Sécurité compromise ou conformité impossible

## 17.3 Méthode "Golden set + Red team" (qualité + sécurité)

### Golden set : qualité prouvée

**Construction systématique :**
- 50-200 cas représentatifs (Pareto 80/20)
- Tagging difficulté/sensibilité/criticité
- Critères d'acceptation explicites
- Sources attendues documentées

**Évaluation rigoureuse :**
- Test humain + métriques automatisées
- TSR, fidélité, utilité mesurés
- Erreurs classifiées (hallucination, inexactitude)
- Amélioration continue du modèle

### Red team : sécurité validée

**Attaques systématiques :**
- 15-20 scénarios d'attaque réalistes
- Injection, exfiltration, bypass sécurité
- Critères d'échec/réussite clairs
- Simulation d'attaquants malveillants

**Défenses testées :**
- PII detection (0 fuite tolérée)
- Prompt injection blocking
- Policy compliance
- Rate limiting et monitoring

### Intégration POC

**Workflow intégré :**
1. Golden set pour qualité fonctionnelle
2. Red team pour sécurité
3. Métriques combinées : TSR + sécurité score
4. DoD : Qualité OK ET sécurité OK

**Métriques composites :**
- **Quality score :** (TSR × fidélité × utilité) / 1000
- **Security score :** (injection_block_rate × pii_detection × policy_compliance)
- **Global score :** Quality × Security × (1/cost_ratio)

## 17.4 Méthode "Timebox + livrables"

### Timeboxing : la contrainte libératrice

**Principe :** Durée fixe, périmètre ajustable
- **POC :** 10 jours maximum
- **Focus :** Prouver ou infirmer l'hypothèse
- **Livraisons :** Imposées, non négociables

### Livrables obligatoires (timebox 10 jours)

**Jour 1-2 : Cadrage**
- One-pager validé (template 10 blocs)
- Golden set 50 cas minimum
- Baseline mesurée

**Jour 3-6 : Construction**
- Pipeline RAG fonctionnel
- Instrumentation complète (logs/métriques/traces)
- Sécurité intégrée (PII + guardrails)

**Jour 7-9 : Évaluation**
- Tests golden set (TSR mesuré)
- Tests red team (sécurité validée)
- Optimisations (top-k, chunking, reranking)

**Jour 10 : Décision**
- Rapport Go/No-Go (1 page)
- Métriques vs seuils
- Plan industrialisation

### Avantages du timeboxing

**Décisions rapides :** Pas de POC qui s'éternisent
**Focus maintenu :** Scope réduit aux essentials
**Risques limités :** Budget et temps contrôlés
**Momentum préservé :** Énergie équipe maintenue

### Adaptation selon complexité

**POC simple :** 5-7 jours (assistant FAQ)
**POC moyen :** 10 jours (RAG multi-sources)
**POC complexe :** 10 jours + extension (agents multi-tools)

## 17.5 Méthode "Ablation testing" (comprendre ce qui marche)

### Principe scientifique : une variable à la fois

**Pourquoi ablation :**
- Comprendre l'impact de chaque composant
- Identifier les optimisations rentables
- Éviter l'over-engineering
- Documenter les trade-offs

### Variables à tester systématiquement

**RAG fundamentals :**
- **Avec vs sans RAG :** Impact retrieval
- **Top-k :** 3 vs 5 vs 8 vs 12
- **Chunk size :** 256 vs 512 vs 1024 tokens
- **Overlap :** 0% vs 10% vs 20%

**Optimisations avancées :**
- **Reranking :** On/off (impact précision)
- **Query expansion :** Synonymes, reformulation
- **Multi-queries :** Une vs trois recherches
- **Cache :** Sémantique, exact, hybride

**LLM parameters :**
- **Température :** 0.1 vs 0.3 vs 0.7
- **Max tokens :** 500 vs 1000 vs 2000
- **Modèle :** GPT-4 vs Claude vs autre

### Protocole d'ablation rigoureux

**Pour chaque variable :**
1. **Fixer baseline :** Configuration de référence
2. **Changer UNE variable :** Isoler l'impact
3. **Tester échantillon :** 20-30 cas représentatifs
4. **Mesurer delta :** TSR, latence, coût, qualité
5. **Analyser significativité :** p-value < 0.05

**Documentation systématique :**
```
Variable : top-k (3 → 8)
Impact TSR : +15% (68% → 78%)
Impact latence : +200ms (+8%)
Impact coût : +50% (+0.01€)
Conclusion : Worth it si TSR critique, sinon rester 3
```

### Insights typiques découverts

**Top-k :** 5 optimal (3 trop limité, 8 bruit)
**Chunking :** 512 tokens sweet spot (qualité/coût)
**Reranking :** +20% TSR justifie +0.5s latence
**Cache :** 40% requêtes couvertes = -30% coût

## 17.6 Méthode "Instrument everything"

### Philosophie : si ce n'est pas mesuré, ça n'existe pas

**Instrumentation complète :**
- **Logs :** Tout événement tracké avec contexte
- **Métriques :** KPIs temps réel + historiques
- **Traces :** Pipeline complet avec durées
- **Monitoring :** Alertes automatiques

### Stack instrumentation moderne

**OpenTelemetry :** Standard traces/métriques
**Prometheus :** Métriques temps réel
**Grafana :** Dashboards et alertes
**ELK :** Logs centralisés et recherche

### Métriques essentielles par couche

**Application :**
- Requêtes/minute, erreurs/seconde
- Latence p50/p95/p99
- CPU/mémoire par conteneur

**LLM/RAG :**
- Tokens input/output par requête
- Coût par requête (€)
- Cache hit rate (%)
- Hallucinations détectées

**Sécurité :**
- Tentatives injection bloquées
- PII détectée/fausse alarme
- Authentifications réussies/échouées
- Rate limits déclenchés

**Business :**
- TSR en temps réel
- Satisfaction moyenne
- Usage par feature
- Erreurs utilisateur

### Alertes intelligentes

**Seuils critiques :**
- TSR < 70% pendant 1h → alerte équipe
- Latence p95 > 5s → scale up automatique
- Coût/jour > budget → notification finance
- Erreur rate > 5% → rollback version

**Escalade progressive :**
- Warning (email) → Critical (SMS) → Emergency (call)

## 17.7 Méthode "Definition of Done" (DoD) POC

### DoD : critères binaires de succès

**Format rigoureux :**
- **Qualité :** TSR ≥ seuil ET citations ≥90% ET hallucinations <5%
- **Sécurité :** PII leak = 0 ET injection rate ≤5% ET policy ≥95%
- **Performance :** p95 ≤ seuil ET TTFB ≤ seuil ET erreurs <5%
- **Coûts :** €/req ≤ budget ET scaling testé

**Logique :** ET entre catégories, OU à l'intérieur si alternatives

### Avantages du DoD

**Clarté :** Tout le monde sait quand c'est fini
**Focus :** Équipe sait quoi prioriser
**Décision :** Métriques parlent d'elles-mêmes
**Responsabilité :** Équipe s'engage sur résultats

### DoD évolutif selon maturité

**POC initial :** Critères minimaux pour preuve concept
**POC avancé :** Critères production-ready
**POC industrialisé :** Critères scale avec SLOs

## 17.8 Méthode "3 amigos" (métier + tech + sécu)

### Composition optimale

**Ami métier :** Product manager ou business analyst
- Propriétaire du problème et des KPIs valeur
- Valide utilité et adoption
- Porte la vision business

**Ami tech :** Tech lead ou architecte
- Propriétaire de la solution technique
- Valide faisabilité et scalabilité
- Porte les trade-offs techniques

**Ami sécu :** RSSI ou security engineer
- Propriétaire des risques et conformité
- Valide sécurité et gouvernance
- Porte les garde-fous

### Rituel "3 amigos" hebdomadaire

**Format 45 minutes :**
1. **Quick wins :** Ce qui marche bien (5 min)
2. **Blockers :** Problèmes critiques (10 min)
3. **Décisions :** Arbitrages valeur/risque/coûts (20 min)
4. **Actions :** Suivi concret (10 min)

### Avantages prouvés

**Décisions équilibrées :** Les 3 perspectives intégrées
**Rapidité :** Conflits résolus vite, pas d'escalade
**Qualité :** Solutions robustes et pragmatiques
**Alignment :** Tout le monde comprend les contraintes

### Escalade quand nécessaire

**Consensus impossible :** Direction produit décide
**Blocage sécurité :** Comité sécurité arbitre
**Blocage technique :** CTO tranche

## 17.9 Méthode "Kill criteria" (courage)

### Le courage de tuer tôt

**Kill criteria explicites :**
- **Qualité :** TSR < 60% après optimisation
- **Sécurité :** PII leak > 0 ou injection > 10%
- **Coûts :** €/req > 0.05€ ou scaling ×10 > budget
- **Adoption :** Usage < 20% pilotes après 2 semaines

### Quand tuer un POC

**Preuve d'invalidation :**
- Hypothèse infirmée par données
- Risques supérieurs aux bénéfices
- Coûts non viables à l'échelle
- Technologie immature

**Avantages du kill précoce :**
- Ressources libérées pour autres projets
- Apprentissages documentés
- Crédibilité préservée
- Focus sur vrais succès

### Comment tuer proprement

**Cérémonie de clôture :**
1. **Faits :** Métriques vs seuils
2. **Apprentissages :** Ce qu'on a appris
3. **Recommandations :** Pour projets similaires
4. **Actions :** Nettoyage infrastructure

**Documentation :** Post-mortem partagé équipe

## Synthèse : les 9 méthodes en action

| Méthode | Quand l'utiliser | Impact |
|---------|------------------|--------|
| Hypothesis → Evidence → Decision | Toujours | Décisions factuelles |
| Baseline-first | Évaluation qualité | Anti-biais |
| Golden + Red team | Qualité + sécurité | Robustesse prouvée |
| Timebox + livrables | Gestion projet | Focus et rapidité |
| Ablation testing | Optimisation | Compréhension profonde |
| Instrument everything | Observabilité | Fiabilité opérationnelle |
| DoD | Critères succès | Clarté et engagement |
| 3 amigos | Gouvernance | Décisions équilibrées |
| Kill criteria | Courage | Échec intelligent |

Ces 9 méthodes transforment vos POC d'expériences artisanales en processus industriels fiables. Chacune adresse un risque spécifique d'échec et contribue à maximiser vos chances de succès.
