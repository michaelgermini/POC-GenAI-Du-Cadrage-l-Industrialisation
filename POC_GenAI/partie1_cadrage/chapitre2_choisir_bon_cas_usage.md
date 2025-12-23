# Chapitre 2 : Choisir le bon cas d'usage

## Introduction

Tous les cas d'usage ne se valent pas pour un POC GenAI. La sélection doit être stratégique : **impact élevé + risque maîtrisable + complexité raisonnable**.

## 2.1 Matrice Impact × Risque × Complexité

### La matrice de décision
Pour chaque idée de POC, évaluez selon 3 dimensions :

#### Impact (élevé = cible prioritaire)
- **Élevé :** Problème critique, volume important, gain significatif
- **Moyen :** Amélioration utile mais pas critique
- **Faible :** Nice-to-have, impact limité

#### Risque (faible = cible prioritaire)
- **Élevé :** Données sensibles, conformité stricte, sécurité critique
- **Moyen :** Données normales, conformité standard
- **Faible :** Données publiques, faible criticité

#### Complexité (faible = cible prioritaire)
- **Élevé :** Multi-systèmes, données complexes, intégrations lourdes
- **Moyen :** Quelques intégrations, données structurées
- **Faible :** Usage standalone, données simples

### Profil idéal : Impact haut + Risque maîtrisable + Complexité modérée

**Exemples de cibles parfaites :**
- Assistant support IT (impact élevé, risque moyen, complexité moyenne)
- Génération de rapports RH standards (impact moyen, risque moyen, complexité faible)
- Analyse de contrats juridiques (impact élevé, risque élevé, complexité élevée)

**À éviter :** "Agent IA qui fait tout automatiquement" (trop complexe, trop risqué)

### Quand le risque est élevé → design "sécu-first"

Si risque élevé (données sensibles) :
- Architecture sécurité-first dès la conception
- PII detection systématique
- Guardrails stricts
- Auditabilité complète
- Tests de sécurité avant tout

## 2.2 Critères de sélection détaillés

### Faisabilité technique
- **Données disponibles :** Base documentaire existante ?
- **Volume suffisant :** Assez de cas pour entraîner/tester ?
- **Intégrations possibles :** APIs existantes ?
- **Contraintes temps :** Réalisable en 10 jours ?

### Disponibilité des données
- **Qualité :** Documents à jour, structurés ?
- **Quantité :** Assez pour un bon RAG ?
- **Accessibilité :** Droits d'accès sécurisés ?
- **Diversité :** Cas représentatifs couverts ?

### Conformité réglementaire
- **RGPD/GDPR :** Données personnelles impliquées ?
- **Secteur régulé :** Santé, finance, etc. ?
- **Souvernaineté :** Données sensibles hors UE ?
- **Auditabilité :** Traçabilité requise ?

### ROI estimé
- **Gain quantifiable :** € économisés ou gagnés ?
- **Volume cible :** Nombre d'utilisations potentielles ?
- **Coût estimé :** Infrastructure + développement ?
- **Payback time :** Quand ROI positif ?

## 2.3 Anti-patterns : les faux bons POC

### 1. "On veut un agent autonome qui fait tout"
**Pourquoi c'est un piège :**
- Complexité technique énorme
- Risques sécurité multiples
- Difficile à mesurer précisément
- Long à développer

**Alternative :** Commencer par un assistant spécialisé sur un domaine précis.

### 2. "Pas besoin d'évaluer, on verra à la démo"
**Pourquoi c'est dangereux :**
- Décision subjective
- Pas de critères objectifs
- Risque de biais cognitif
- Impossibilité de comparer

**Alternative :** Golden set + métriques définies dès le départ.

### 3. "On n'a pas de données / pas le droit d'y accéder"
**Pourquoi c'est bloquant :**
- Impossible de faire du RAG sans données
- Tests non représentatifs
- Performance imprévisible en prod

**Alternative :** Commencer par un domaine avec données accessibles.

### 4. "Le POC doit être prod en 2 semaines"
**Pourquoi c'est irréaliste :**
- Sécurité non testée
- Pas d'architecture scalable
- Tests insuffisants
- Risques opérationnels

**Alternative :** POC en 10 jours, industrialisation en 4-8 semaines.

## 2.4 Kill / Pivot criteria avant de coder

### Criteria de kill précoce
**"Si fidélité aux sources < X%" → no-go**
- Seuil : citations correctes ≥ 90%
- Si pas atteint : problème données ou modèle

**"Si coût/req > Y → pivot"**
- Seuil : ≤ 0,03€/requête
- Si dépassé : optimiser ou changer approche

**"Si PII leak > 0 → stop et refonte"**
- Tolérance zéro sur les données personnelles
- Refonte sécurité avant continuation

### Criteria de pivot
**Changer de domaine :**
- Si données trop pauvres → domaine mieux documenté

**Changer de modèle :**
- Si performance insuffisante → modèle plus adapté

**Changer d'approche :**
- Si RAG pas adapté → fine-tuning spécialisé

## Exemples concrets de sélection

### Cas d'usage FORTEMENT recommandé
**Assistant Support IT :**
- Impact : élevé (réduction escalade tickets)
- Risque : moyen (données IT sensibles mais contrôlées)
- Complexité : moyenne (base doc + tickets)
- ROI : excellent (gains productivité)

### Cas d'usage À ÉVITER
**Agent commercial autonome :**
- Impact : élevé (ventes)
- Risque : élevé (données clients sensibles)
- Complexité : élevé (multi-systèmes CRM, etc.)
- Résultat : souvent abandonné

### Cas d'usage BON COMPROMIS
**Générateur de rapports RH :**
- Impact : moyen (productivité RH)
- Risque : moyen (données personnelles)
- Complexité : faible (templates existants)
- ROI : bon avec sécurité maîtrisée

## Checklist de sélection

- [ ] Impact métier quantifiable ≥ 20k€/an
- [ ] Données disponibles et représentatives
- [ ] Conformité réglementaire validée
- [ ] Complexité technique maîtrisable
- [ ] Équipe compétente disponible
- [ ] Kill criteria définis
- [ ] Temps de développement ≤ 10 jours

## Conclusion

Le succès d'un POC commence par le choix du cas d'usage. Privilégiez les "gagnants évidents" : impact fort, risque maîtrisable, complexité raisonnable. Évitez les "fusées spatiales" qui impressionnent mais n'atterrissent jamais.
