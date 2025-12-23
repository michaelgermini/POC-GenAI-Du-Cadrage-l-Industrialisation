# Chapitre 3 : Du besoin métier aux hypothèses testables

## Introduction

Transformer un besoin vague ("on veut de l'IA") en hypothèses scientifiques testables est l'art du cadrage réussi. Cette étape sépare les POC qui marchent de ceux qui échouent.

## 3.1 Job-to-be-done et critères d'acceptation

### Job-to-be-done : le vrai besoin utilisateur

**Mauvais :** "La GenAI va aider le support"
- Trop vague, pas actionnable
- Pas de contexte spécifique
- Pas de critères mesurables

**Bon :** "Quand un employé a un problème IT, il veut résoudre rapidement sans déranger l'équipe support"
- Contexte précis
- Besoin utilisateur clair
- Mesurable : temps, satisfaction

### Critères d'acceptation : ce qui fait le succès

Pour chaque job-to-be-done, définissez :
- **Résultat attendu :** "Résoudre le problème en < 5 minutes"
- **Qualité minimum :** "Réponse correcte dans 80% des cas"
- **Contraintes :** "Sans fuite de données sensibles"

## 3.2 Scope / Out-of-scope / Contraintes

### Scope : ce que le POC fait
**Écrire explicitement ce qui est inclus :**
- Domaines couverts (ex: support IT niveau 1)
- Types de questions traitées
- Sources de connaissances utilisées
- Fonctionnalités de l'interface

### Out-of-scope : ce que le POC ne fait PAS
**Crucial pour éviter les dérives :**
- "Ne gère pas les demandes complexes (escalade)"
- "Pas d'actions automatiques sur les systèmes"
- "Pas de traitement des données sensibles"
- "Pas d'intégration avec les outils tiers"

### Contraintes : les limites imposées
- **Techniques :** Modèle X, pas de fine-tuning
- **Données :** Sources approuvées uniquement
- **Sécurité :** PII détectée et masquée
- **Performance :** Latence < 3 secondes

**Exemple concret :**
```
Scope : Assistant FAQ support IT pour 20 scénarios courants
Out-of-scope : Diagnostics avancés, actions sur infrastructure
Contraintes : Réponses avec citations, coût < 0,02€/req
```

## 3.3 Personas, parcours, moments critiques

### Personas détaillés
Au-delà du titre, décrivez le contexte réel :

**Persona "Marie - Assistante RH" :**
- **Contexte :** 5 ans expérience, gère 50 employés
- **Objectif :** Traiter les demandes admin rapidement
- **Frustrations :** Perte de temps dans les docs
- **Moment d'usage :** Quand elle reçoit une demande par email

**Persona "Jean - Manager IT" :**
- **Contexte :** Tech lead, responsable stabilité
- **Objectif :** Résoudre les incidents critiques
- **Frustrations :** Tickets mal qualifiés
- **Moment d'usage :** En période de crise

### Parcours utilisateur complet
Mappez le journey de A à Z :

1. **Déclencheur :** Marie reçoit email "congés payés"
2. **Recherche :** Elle ouvre l'assistant IA
3. **Question :** "Comment calculer les congés payés ?"
4. **Réponse :** Explication + liens sources
5. **Action :** Elle applique la procédure
6. **Feedback :** "Utile" ou "pas assez précis"

### Moments critiques à couvrir
- **Pic d'activité :** Support submergé
- **Cas complexes :** Besoin d'expert
- **Erreurs potentielles :** Mauvaise interprétation
- **Urgences :** Problème bloquant

## 3.4 Formuler des hypothèses mesurables (2-4 max)

### Structure d'une bonne hypothèse
**Format rigoureux :**
"Si [action spécifique] alors [résultat mesurable] parce que [raison logique]"

### Exemples d'hypothèses bien formulées

**Hypothèse 1 (valeur) :**
"Si on déploie un assistant RAG sur la base documentaire RH, alors le taux de résolution directe des questions courantes passera de 30% à 70% parce que les employés trouveront les réponses sans contacter l'équipe"

**Hypothèse 2 (performance) :**
"Si on optimise le chunking et le reranking, alors la latence p95 restera < 2.5 secondes même avec 100 utilisateurs simultanés parce que le cache sémantique réduira les appels LLM"

**Hypothèse 3 (sécurité) :**
"Si on implémente des guardrails PII + injection, alors le taux de succès des attaques red team sera < 5% parce que les filtres détecteront et bloqueront les tentatives malveillantes"

**Hypothèse 4 (coûts) :**
"Si on utilise un modèle optimisé avec cache, alors le coût par requête sera < 0,015€ parce que seules 30% des requêtes nécessiteront un appel LLM complet"

### Règles pour de bonnes hypothèses

#### 2-4 hypothèses maximum
- Trop = dilution du focus
- Prioriser les plus impactantes

#### Testables en 10 jours
- Pas besoin de gros volumes
- Métriques calculables rapidement

#### Liées aux personas
- "Marie pourra traiter 40% plus de demandes"
- Pas de métriques abstraites

#### Avec seuil clair
- "Passera de 30% à 70%" (pas "améliorera")
- Permet décision Go/No-Go

### Anti-patterns à éviter

**Hypothèses trop vagues :**
- "L'IA aidera les utilisateurs"
- Pas mesurable

**Hypothèses trop ambitieuses :**
- "Résoudra tous les problèmes"
- Irréaliste pour un POC

**Hypothèses techniques seulement :**
- "Le modèle aura 90% accuracy"
- Oublie l'impact utilisateur

## Exemple complet : POC Assistant RH

### Problème métier
"Les assistantes RH passent 3h/jour à répondre aux questions répétitives sur congés, avantages, procédures"

### Personas
- **Marie :** Assistante RH junior, 3 ans exp
- **Sophie :** Manager RH, valide les réponses complexes

### Hypothèses testables
**H1 :** Si assistant RAG sur docs RH, alors TSR ≥75% sur 50 cas courants
**H2 :** Si guardrails sécurité, alors 0 fuite PII sur red team set
**H3 :** Si optimisation cache, alors coût ≤0,02€/req à 1000 req/jour

### Scope précis
- **In :** Questions sur congés, avantages, procédures standard
- **Out :** Cas disciplinaires, négociations salariales, juridique complexe
- **Contraintes :** Réponses sourcées, validation manager si seuil dépassé

## Checklist de validation

- [ ] Job-to-be-done clairement identifié
- [ ] 2-4 personas détaillés avec contexte
- [ ] Parcours utilisateur mappé
- [ ] Scope / out-of-scope écrits
- [ ] 2-4 hypothèses mesurables formulées
- [ ] Seuils de décision définis
- [ ] Contraintes techniques listées

## Conclusion

Un bon cadrage transforme un vague "faisons de l'IA" en un POC scientifique avec des hypothèses testables. Cette rigueur permet de prouver (ou infirmer) la valeur ajoutée avant d'investir massivement.
