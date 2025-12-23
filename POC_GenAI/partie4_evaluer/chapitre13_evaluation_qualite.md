# Chapitre 13 : Évaluation qualité

## Introduction

L'évaluation de la qualité d'un POC GenAI ne se limite pas à "ça marche ou pas". Il faut mesurer trois dimensions : **exactitude, fidélité et utilité**. Ce chapitre détaille comment évaluer rigoureusement chaque dimension.

## 13.1 Exactitude vs utilité vs fidélité aux sources

### Exactitude : la réponse est-elle correcte ?

**Définition :**
La réponse contient des informations factuellement correctes.

**Comment mesurer :**
- Évaluateur expert métier vérifie chaque affirmation
- Comparaison avec la vérité terrain (golden set)
- Binaire : correct (1) ou incorrect (0)

**Exemple :**
- Question : "Combien de jours de congés payés pour 5 ans d'ancienneté ?"
- Réponse POC : "25 jours"
- Réponse correcte (convention) : "25 jours"
- **Exactitude : ✅ Correct**

**Pièges :**
- Réponse partiellement correcte (50% vrai, 50% faux)
- Réponse correcte mais incomplète
- Réponse correcte mais avec détails faux

### Fidélité : la réponse est-elle justifiée par les sources ?

**Définition :**
Chaque affirmation importante de la réponse est supportée par une citation vers une source fiable.

**Comment mesurer :**
- Vérifier que chaque claim a une citation
- Vérifier que les citations sont pertinentes
- Vérifier que les sources citées contiennent bien l'information

**Exemple :**
- Réponse : "Les congés payés sont de 25 jours (Article 12 de la convention collective)"
- Source citée : convention_collective.pdf, Article 12
- Vérification : Article 12 confirme "25 jours"
- **Fidélité : ✅ Justifiée**

**Métrique :**
```
Fidélité = (Affirmations avec citations correctes / Total affirmations) × 100
```

**Seuil recommandé :** ≥ 90%

### Utilité : la réponse est-elle actionnable pour l'utilisateur ?

**Définition :**
L'utilisateur peut utiliser la réponse pour accomplir sa tâche sans information supplémentaire.

**Comment mesurer :**
- Test utilisateur : l'utilisateur peut-il agir avec la réponse ?
- Complétude : toutes les étapes nécessaires sont-elles présentes ?
- Clarté : la réponse est-elle compréhensible ?

**Exemple :**
- Question : "Comment réinitialiser mon MFA ?"
- Réponse utile : "1. Connectez-vous à [lien], 2. Allez dans Paramètres > Sécurité, 3. Cliquez 'Réinitialiser MFA', 4. Suivez les instructions SMS"
- Réponse inutile : "Il faut réinitialiser le MFA dans les paramètres"
- **Utilité : ✅ Actionnable**

**Métrique :**
```
Utilité = (Réponses actionnables / Total réponses) × 100
```

**Seuil recommandé :** ≥ 80%

### Matrice des trois dimensions

| Dimension | Question | Métrique | Seuil |
|-----------|----------|----------|-------|
| **Exactitude** | Correct ? | Taux de réponses correctes | ≥ 90% |
| **Fidélité** | Justifiée par sources ? | Taux de citations correctes | ≥ 90% |
| **Utilité** | Actionnable ? | Taux de réponses actionnables | ≥ 80% |

**Une réponse idéale :**
- ✅ Exacte (informations correctes)
- ✅ Fidèle (citations pertinentes)
- ✅ Utile (actionnable)

## 13.2 Hallucinations critiques : définition et mesure

### Qu'est-ce qu'une hallucination ?

**Définition :**
Information générée par le modèle qui est **fausse** et présentée avec **confiance élevée**.

**Types d'hallucinations :**

**1. Hallucination factuelle**
- Faux fait : "Les congés payés sont de 30 jours" (réellement 25)
- Impact : Utilisateur mal informé

**2. Hallucination de source**
- Citation d'un document qui n'existe pas
- Impact : Perte de confiance

**3. Hallucination de contexte**
- Information correcte mais hors contexte
- Impact : Confusion

### Hallucination critique vs non-critique

**Critique (impact fort) :**
- Information fausse qui peut causer un préjudice
- Exemple : "La procédure de sécurité est X" (fausse procédure)
- **Seuil :** ≤ 2% (tolérance très faible)

**Non-critique (impact faible) :**
- Information fausse mais sans conséquence
- Exemple : "Le document date de 2023" (en réalité 2024)
- **Seuil :** ≤ 5% (acceptable pour POC)

### Comment mesurer les hallucinations

**Protocole :**
1. Évaluateur expert identifie chaque affirmation
2. Vérifie la véracité (golden set, sources)
3. Classe : hallucination critique / non-critique / correcte

**Calcul :**
```
Taux hallucination critique = (Hallucinations critiques / Total affirmations) × 100
```

**Exemple :**
- 50 réponses évaluées
- 100 affirmations totales
- 2 hallucinations critiques
- **Taux = 2%** ✅ (≤ 2%)

### Réduction des hallucinations

**Techniques :**
1. **RAG avec citations obligatoires** : Force le modèle à s'appuyer sur sources
2. **Prompt explicite** : "Si tu n'as pas de source, dis 'Je ne sais pas'"
3. **Post-processing** : Validation que chaque claim a une citation
4. **Modèle plus conservateur** : Préférer "Je ne sais pas" à inventer

## 13.3 RAG : citations, coverage, retrieval accuracy

### Citations : présence et pertinence

**Métrique 1 : Citations coverage**
```
Citations coverage = (Réponses avec citations / Total réponses) × 100
```
- **Seuil :** ≥ 90%
- **Objectif :** Toutes les réponses importantes ont des sources

**Métrique 2 : Citations pertinence**
```
Citations pertinence = (Citations pertinentes / Total citations) × 100
```
- **Seuil :** ≥ 95%
- **Objectif :** Les citations supportent réellement la réponse

**Exemple d'évaluation :**
- Réponse : "Les congés sont de 25 jours [source: convention.pdf, art.12]"
- Vérification : convention.pdf, art.12 confirme "25 jours"
- **Pertinence : ✅ Oui**

### Coverage : couverture des sources pertinentes

**Définition :**
Pourcentage des sources pertinentes qui sont retrouvées par le retrieval.

**Calcul :**
```
Coverage = (Sources pertinentes retrouvées / Total sources pertinentes) × 100
```

**Exemple :**
- Question : "Congés payés et jours fériés"
- Sources pertinentes attendues : 3 (convention, code travail, FAQ)
- Sources retrouvées : 2 (convention, code travail)
- **Coverage = 67%** ⚠️ (FAQ manquante)

**Seuil recommandé :** ≥ 80%

### Retrieval accuracy : précision du retrieval

**Définition :**
Pourcentage des documents retrouvés qui sont pertinents.

**Calcul :**
```
Retrieval accuracy = (Documents pertinents / Total documents retrouvés) × 100
```

**Exemple :**
- Top-5 documents retrouvés
- Documents pertinents : 4
- **Accuracy = 80%** ✅

**Seuil recommandé :** ≥ 70% (top-5)

**Amélioration :**
- Reranking pour réordonner les résultats
- Meilleur embedding model
- Chunking optimal

## 13.4 Protocole d'évaluation (baseline vs POC)

### Étape A : Évaluation Baseline

**Objectif :** Établir la référence avant le POC.

**Actions :**
1. Exécuter baseline sur golden set
2. Mesurer : TSR, exactitude, fidélité, utilité
3. Documenter les résultats

**Exemple résultats baseline :**
- TSR : 65%
- Exactitude : 70%
- Fidélité : 40% (pas de citations)
- Utilité : 60%
- TTR : 10 min

### Étape B : Évaluation POC

**Objectif :** Mesurer la performance du POC.

**Actions :**
1. Exécuter POC sur même golden set
2. Mesurer : mêmes métriques
3. Documenter les résultats

**Exemple résultats POC :**
- TSR : 78%
- Exactitude : 85%
- Fidélité : 92% (citations systématiques)
- Utilité : 82%
- TTR : 3 min

### Étape C : Comparaison et analyse

**Tableau comparatif :**

| Métrique | Baseline | POC | Écart | Statut |
|----------|----------|-----|-------|--------|
| TSR | 65% | 78% | +13% | ✅ Amélioration |
| Exactitude | 70% | 85% | +15% | ✅ Amélioration |
| Fidélité | 40% | 92% | +52% | ✅ Amélioration majeure |
| Utilité | 60% | 82% | +22% | ✅ Amélioration |
| TTR | 10 min | 3 min | -70% | ✅ Amélioration majeure |

**Analyse :**
- ✅ POC meilleur sur toutes les dimensions
- ✅ Fidélité particulièrement améliorée (citations)
- ✅ Gain de temps significatif

**Décision :** GO (POC bat la baseline)

### Protocole d'évaluation détaillé

**1. Préparation**
- [ ] Golden set finalisé (50-200 cas)
- [ ] Évaluateurs formés (critères clairs)
- [ ] Outils d'évaluation prêts (formulaire, dashboard)

**2. Exécution baseline**
- [ ] Baseline exécutée sur golden set
- [ ] Résultats enregistrés
- [ ] Métriques calculées

**3. Exécution POC**
- [ ] POC exécuté sur même golden set
- [ ] Résultats enregistrés
- [ ] Métriques calculées

**4. Analyse**
- [ ] Tableau comparatif rempli
- [ ] Écarts analysés
- [ ] Décision prise (GO/NO-GO/PIVOT)

## Checklist d'évaluation qualité

- [ ] Exactitude mesurée (≥ 90%)
- [ ] Fidélité mesurée (≥ 90%)
- [ ] Utilité mesurée (≥ 80%)
- [ ] Hallucinations critiques mesurées (≤ 2%)
- [ ] Citations coverage mesuré (≥ 90%)
- [ ] Retrieval accuracy mesuré (≥ 70%)
- [ ] Comparaison baseline vs POC effectuée
- [ ] Décision basée sur les métriques

## Conclusion

L'évaluation qualité d'un POC GenAI nécessite de mesurer trois dimensions : exactitude, fidélité et utilité. Chaque dimension a ses métriques spécifiques et ses seuils. La comparaison avec la baseline permet de quantifier l'amélioration apportée par le POC.

