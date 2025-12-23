# Chapitre 18 : Organisation & rituels

## Introduction

L'organisation et les rituels sont essentiels pour la réussite d'un POC GenAI. Ce chapitre détaille les pratiques organisationnelles qui font gagner du temps et améliorent la qualité.

## 18.1 "3 amigos" (métier / tech / sécu)

### Principe

Rituel régulier (2×/semaine, 45 min) avec 3 perspectives :
- **Métier** : Valeur, ROI, adoption
- **Tech** : Faisabilité, performance, architecture
- **Sécu** : Risques, conformité, garde-fous

### Format de l'atelier

**Agenda type (45 min) :**
1. **Rappel objectifs** (5 min)
2. **Points bloquants** (10 min)
3. **Arbitrages** (20 min)
   - Valeur vs Risque
   - Coût vs Qualité
   - Rapidité vs Robustesse
4. **Actions** (10 min)

### Avantages

- Alignement des parties prenantes
- Arbitrages visibles et documentés
- Décisions partagées
- Évite les blocages en fin de POC

## 18.2 Timeboxing et décisions rapides

### Règle : 10 jours max pour un POC

**Justification :**
- Focus sur l'essentiel
- Évite le perfectionnisme
- Décision rapide

**Répartition type :**
- J1-J2 : Cadrage + golden set + baseline
- J3-J6 : Build + instrumentation
- J7-J9 : Évaluation + sécurité + optimisations
- J10 : Rapport + décision + roadmap prod

### Livrables imposés

**Pour forcer la décision :**
- Démo obligatoire J9
- Rapport Go/No-Go J10
- Pas de prolongation sans justification

### Avantages

- Discipline temporelle
- Focus sur l'essentiel
- Décision rapide

## 18.3 RACI, ownership, runbooks

### RACI (Responsible, Accountable, Consulted, Informed)

**Définition des rôles :**

| Tâche | R (Responsible) | A (Accountable) | C (Consulted) | I (Informed) |
|-------|----------------|----------------|---------------|--------------|
| Golden set | Data scientist | Product owner | Métier | Tech lead |
| Sécurité | Security engineer | RSSI | Tech | Métier |
| Architecture | Tech lead | CTO | Sécu | Product owner |

### Ownership clair

**Pour chaque élément :**
- Qui est responsable ?
- Qui valide ?
- Qui est informé ?

**Exemple :**
- Golden set : Data scientist (R), Product owner (A)
- Sécurité : Security engineer (R), RSSI (A)
- Architecture : Tech lead (R), CTO (A)

### Runbooks opérationnels

**Runbooks essentiels :**
- Incident sécurité
- Incident performance
- Incident disponibilité
- Déploiement

**Format :**
```markdown
# Runbook : [Nom]

## Symptômes
- [Symptôme 1]
- [Symptôme 2]

## Actions immédiates
1. [Action 1]
2. [Action 2]

## Investigation
1. [Étape 1]
2. [Étape 2]

## Correction
1. [Correction 1]
2. [Correction 2]
```

## 18.4 Démos utiles (pas de "wow effect")

### Principe

Focus sur les métriques, pas sur l'impression.

**Format démo :**
1. **Contexte** (2 min)
   - Problème métier
   - Objectif POC
2. **Démo** (5 min)
   - 2-3 cas réels
   - Focus sur les métriques
3. **Résultats** (3 min)
   - Tableau KPIs vs seuils
   - Ce qui marche / casse
4. **Décision** (2 min)
   - Go/No-Go/Pivot
   - Prochaines étapes

### À éviter

- Démo "wow" sans métriques
- Cas cherry-pickés
- Promesses non mesurées

### Avantages

- Décision basée sur les preuves
- Pas de biais cognitif
- Focus sur l'essentiel

## 18.5 Knowledge sharing

### Templates réutilisables

**Templates à créer :**
- One-pager POC
- Golden set structure (JSONL)
- Red team set (catalogue)
- Rapport Go/No-Go
- Plan prod

**Stockage :**
- Git repo partagé
- Wiki interne
- Documentation centralisée

### Modules / runbooks

**Modules réutilisables :**
- PII detection
- Injection heuristics
- Evaluation harness
- Monitoring dashboard

**Runbooks :**
- Déploiement
- Tests
- Troubleshooting

### Formation équipes

**Formation essentielle :**
- Méthodologie POC GenAI
- Outils et frameworks
- Best practices
- Lessons learned

**Format :**
- Sessions de formation (2h)
- Documentation
- Code examples
- Q&A

## Checklist organisation

- [ ] Rituel "3 amigos" planifié (2×/semaine)
- [ ] Timebox défini (10 jours max)
- [ ] Livrables imposés
- [ ] RACI défini
- [ ] Ownership clair
- [ ] Runbooks opérationnels
- [ ] Format démo défini (métriques)
- [ ] Templates réutilisables
- [ ] Formation équipes planifiée

## Conclusion

L'organisation et les rituels sont essentiels pour la réussite d'un POC GenAI. Le rituel "3 amigos", le timeboxing strict, le RACI clair, les démos orientées métriques, et le knowledge sharing forment un framework organisationnel complet.
