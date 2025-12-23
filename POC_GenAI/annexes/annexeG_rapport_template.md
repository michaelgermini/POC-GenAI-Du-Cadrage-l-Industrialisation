# Annexe G : Rapport POC (template détaillé)

# RAPPORT POC GENAI : [Nom du POC]

**Date :** [JJ/MM/AAAA]  
**Durée :** [X jours]  
**Budget :** [XXX €/CHF]  
**Auteur(s) :** [Noms équipe]

---

## Résumé exécutif

### Objectif du POC
[1-2 phrases sur le problème adressé et l'hypothèse testée]

### Résultats clés
| Métrique | Résultat | Seuil | Statut |
|----------|----------|-------|--------|
| TSR | [XX%] | ≥[XX%] | ✅/❌ |
| Coût/req | [X.XX]€ | ≤[X.XX]€ | ✅/❌ |
| Sécurité | [0/XX] | [0] | ✅/❌ |
| Latence | [X.X]s | ≤[X.X]s | ✅/❌ |

### Décision
**[GO / NO-GO / PIVOT]** - [Justification en 2-3 phrases]

### Prochaines étapes
[Plan d'industrialisation en 3-4 bullets]

---

## 1. Contexte et objectif

### Problème métier
[Description quantitative du problème]

### Hypothèses testées
- **H1 :** [Hypothèse valeur]
- **H2 :** [Hypothèse sécurité]  
- **H3 :** [Hypothèse coûts]

### Périmètre
**In-scope :** [Liste inclusions]
**Out-of-scope :** [Liste exclusions]

---

## 2. Méthodologie

### Données utilisées
- **Golden set :** [X cas, couverture Y%]
- **Red team set :** [X attaques]
- **Sources :** [Types et volumes]

### Architecture technique
[Schema ASCII du pipeline]

### KPIs définis
[Tableau détaillé KPIs + seuils]

---

## 3. Résultats détaillés

### Performance valeur
- **TSR :** [XX%] vs baseline [YY%]
- **Amélioration :** [+/- ZZ%]
- **Analyse :** [Commentaires sur résultats]

### Sécurité
- **PII leaks :** [0/X] détectés
- **Injection rate :** [X%] succès
- **Conformité :** [XX%] respect règles

### Performance technique
- **Latence p95 :** [X.Xs]
- **Coût/requête :** [X.XX€]
- **Disponibilité :** [XX%]

### Adoption et UX
- **Satisfaction :** [X.X/5]
- **Taux usage :** [XX% pilotes]
- **Feedback qualitatif :** [Top 3 points]

---

## 4. Analyse des écarts

### Réussites
1. **[Métrique] :** Résultat [bon] vs seuil [atteint]
2. **[Métrique] :** Résultat [bon] vs seuil [atteint]
3. **[Métrique] :** Résultat [bon] vs seuil [atteint]

### Écarts identifiés
1. **[Métrique] :** Résultat [insuffisant] vs seuil [non atteint] - Cause : [analyse]
2. **[Métrique] :** Résultat [insuffisant] vs seuil [non atteint] - Cause : [analyse]

### Sensibilité résultats
[Analyse impact variations paramètres]

---

## 5. Risques et mitigations

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| [Risque 1] | [H/M/L] | [H/M/L] | [Action concrète] |
| [Risque 2] | [H/M/L] | [H/M/L] | [Action concrète] |
| [Risque 3] | [H/M/L] | [H/M/L] | [Action concrète] |

---

## 6. Projection coûts à l'échelle

### Modèle de coût
- **POC :** [XXX€] pour [X] requêtes
- **Production initiale :** [XXX€/mois] pour [X] req/jour
- **Scale 10x :** [XXX€/mois] avec optimisations

### ROI estimé
- **Payback :** [X] mois
- **ROI annuel :** [XXX%]
- **Sensibilité :** [Analyse scenarios]

---

## 7. Plan d'industrialisation

### Phase 1 : [2-4 semaines]
- [Tâche 1]
- [Tâche 2]
- [Tâche 3]

### Phase 2 : [4-8 semaines]
- [Tâche 1]
- [Tâche 2]
- [Tâche 3]

### Conditions succès
- [Critère 1]
- [Critère 2]
- [Critère 3]

---

## 8. Apprentissages et recommandations

### Ce qui a marché
- [Leçon 1]
- [Leçon 2]
- [Leçon 3]

### Points d'amélioration
- [Amélioration 1]
- [Amélioration 2]
- [Amélioration 3]

### Recommandations futures POC
- [Conseil 1]
- [Conseil 2]
- [Conseil 3]

---

## Annexes

### A. Métriques détaillées
[Graphiques et tableaux détaillés]

### B. Tests de sécurité
[Résultats red team détaillés]

### C. Code et architecture
[Liens vers repositories]

### D. Feedback utilisateurs
[Citations anonymisées]

---

*Rapport validé par :*  
**Métier :** ____________________ Date : ________  
**Tech :** ____________________ Date : ________  
**Sécurité :** ____________________ Date : ________
