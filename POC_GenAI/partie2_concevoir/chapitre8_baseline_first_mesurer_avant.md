# Chapitre 8 : Baseline-first — Mesurer avant d'améliorer

## Introduction

"Baseline-first" : mesurez vos performances actuelles AVANT d'implémenter l'IA. Cette approche anti-biais prouve la valeur ajoutée réelle de votre POC.

## 8.1 Types de baselines

### FAQ / règles métier

**Description :** Système de règles if-then-else codifiées.

**Exemple :**
- Si "mot de passe" ET "oublié" → réponse procédure reset
- Si "VPN" ET "connexion" → guide troubleshooting

**Avantages :**
- Rapide à implémenter
- Déterministe (pas de surprises)
- Coût marginal nul

**Limites :**
- Ne gère que les cas prévus
- Pas de compréhension sémantique
- Maintenance lourde pour évolutions

### Search classique (interne + copier-coller)

**Description :** Recherche textuelle dans la documentation + synthèse manuelle.

**Processus :**
1. Recherche mots-clés dans base docs
2. Lecture des résultats pertinents
3. Synthèse manuelle de la réponse
4. Vérification auprès d'expert si nécessaire

**Métriques typiques :**
- **Temps :** 10-20 minutes par question
- **TSR :** 60-70% (dépend qualité docs)
- **Coût :** Temps humain

### LLM sans RAG

**Description :** Modèle de langage seul, sans contexte documentaire.

**Cas d'usage :**
- Questions générales
- Conseil basé sur connaissance générale
- Quand docs insuffisants

**Limites :**
- Hallucinations fréquentes
- Pas de sources spécifiques entreprise
- Connaissance générale, pas expertise métier

### RAG sans reranking

**Description :** Retrieval basique + génération, sans optimisation résultats.

**Pipeline simple :**
1. Embedding question
2. Recherche top-k chunks similaires
3. Concaténation contexte + prompt
4. Génération réponse

**Performances typiques :**
- **TSR :** 40-60% (dépend qualité index)
- **Pertinence :** Variable selon similarité cosinus

## 8.2 Protocole de comparaison

### Métriques identiques POC vs baseline

**Mêmes KPIs pour tous :**
- Task Success Rate (TSR)
- Temps de résolution (TTR)
- Taux d'escalade
- Satisfaction utilisateur
- Coût par requête

**Conditions contrôlées :**
- **Mêmes questions :** Golden set identique
- **Mêmes évaluateurs :** Juges humains cohérents
- **Mêmes critères :** Acceptance criteria uniformes

### Processus d'évaluation

**Étape A : Baseline**
1. Sélectionner type baseline approprié
2. Mesurer sur golden set complet
3. Enregistrer métriques détaillées
4. Documenter limitations observées

**Étape B : POC**
1. Implémenter solution IA
2. Tester sur même golden set
3. Comparer métriques directement
4. Analyser gains et pertes

## 8.3 Ablation testing (une variable à la fois)

### Méthode scientifique

**Principe :** Changer une seule variable à la fois pour isoler son impact.

**Variables à tester :**
- Chunk size (300 vs 800 tokens)
- Top-k retrieval (3 vs 8 documents)
- Reranking (on/off)
- Citations (obligatoires/optionnelles)
- Modèle (GPT-4 vs Claude vs autre)

### Exemples de tests

**Chunking :**
- **300 tokens :** Précision haute, couverture faible
- **800 tokens :** Précision moyenne, couverture meilleure
- **Résultat :** 800 tokens +25% TSR, -10% latence

**Top-k :**
- **k=3 :** Réponses concises, parfois incomplètes
- **k=8 :** Réponses complètes, parfois verbeuses
- **Résultat :** k=5 compromis optimal

**Reranking :**
- **Sans :** Ordre par similarité brute
- **Avec :** Réordonnancement par pertinence
- **Résultat :** +30% TSR, +0.5s latence

### Protocole rigoureux

**Pour chaque variable :**
1. Fixer toutes autres variables
2. Tester sur sous-ensemble golden set (20-30 cas)
3. Mesurer impact sur KPIs clés
4. Valider statistical significance
5. Documenter trade-offs

## 8.4 Quand un POC ne doit pas battre la baseline (rare)

### Cas exceptionnels

**Baseline déjà excellente :**
- TSR baseline > 85%
- Process manuel très efficace
- IA n'apporte pas de valeur marginale

**Coûts disproportionnés :**
- Amélioration mineure vs coût élevé
- Cas d'usage très spécifique
- Volume trop faible pour ROI

### Décision basée sur coût global

**Calcul économique :**
```
Valeur ajoutée = (Gain POC - Gain baseline) × volume annuel
Coût total = développement + infrastructure + maintenance
ROI = valeur ajoutée / coût total
```

**Seuil de Go :** ROI > 200% (payback < 6 mois)

## Mise en œuvre pratique

### Outils pour baselines

**FAQ rules :** Dialogflow, custom rules engine
**Search :** Elasticsearch, Solr
**LLM seul :** API directe (OpenAI, etc.)
**RAG simple :** LangChain basic pipeline

### Template d'évaluation

**Rapport baseline :**
- Type de baseline utilisé
- Configuration technique
- Résultats par métrique
- Limitations identifiées
- Recommandations pour POC

**Comparaison structurée :**
| Métrique | Baseline | POC | Gain | Significatif? |
|----------|----------|-----|------|---------------|
| TSR | 65% | 82% | +17pts | Oui |
| TTR | 12min | 4min | -67% | Oui |
| Coût | 0.15€ | 0.025€ | -83% | Oui |

### Erreurs à éviter

**Biais de sélection :**
- Baseline testée sur "bons" cas seulement
- POC testé sur cas optimisés

**Conditions différentes :**
- Baseline sans temps pression
- POC avec optimisations performance

**Métriques inadéquates :**
- Focus sur métriques vanity
- Oubli des coûts réels

## Exemple concret : Support IT

### Baseline : Search + synthèse manuelle

**Configuration :**
- Recherche ElasticSearch sur docs IT
- Synthèse par analyste expérimenté
- Temps limité à 15 minutes

**Résultats :**
- TSR : 68% (bonnes réponses)
- TTR : 12 minutes moyen
- Satisfaction : 3.8/5
- Coût : 0.20€/requête (salaire analyste)

### POC RAG optimisé

**Configuration :**
- Qdrant vector DB
- Claude 3 + reranking Cohere
- Citations obligatoires
- Cache sémantique

**Résultats :**
- TSR : 84% (+16pts)
- TTR : 3 minutes (-75%)
- Satisfaction : 4.4/5 (+0.6pts)
- Coût : 0.022€/requête (-89%)

### Analyse des gains

**Améliorations significatives :**
- Vitesse : 4x plus rapide
- Coût : 9x moins cher
- Qualité : +24% TSR

**Trade-offs :**
- Dépendance fournisseur cloud
- Moins de jugement humain
- Risque hallucinations (mitigé par citations)

La méthode baseline-first élimine les biais et prouve objectivement la valeur de votre POC GenAI.
