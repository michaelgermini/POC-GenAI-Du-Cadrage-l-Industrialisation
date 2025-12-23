# Annexe A : One-pager POC (template complet)

## Template One-pager POC

### Structure standard (1 page A4)

---

# POC GenAI : [Nom du POC]

**Date :** [JJ/MM/AAAA]  
**Version :** [1.0]  
**Auteur(s) :** [Noms]  
**Sponsor :** [Nom du sponsor métier]  
**Budget :** [CHF/€ XXX]  
**Durée :** [X jours calendaires]

---

## 1. Problème métier (1 phrase)

[Énoncer le problème de manière quantifiable et impactante]

**Exemple :** Les agents support passent 40% de leur temps sur des questions répétitives au lieu d'aider les vrais problèmes complexes.

---

## 2. Objectif mesurable

**Hypothèse principale :** [Si... alors... parce que...]

**Métriques cibles :**
- Valeur : [KPI1 ≥ seuil1] (ex: TSR ≥75%)
- Sécurité : [PII leak = 0]
- Coûts : [€/req ≤ 0.02€]
- Performance : [p95 ≤ 3.5s]

**Critères de succès :** [2-3 critères binaires ET]

---

## 3. Utilisateurs cibles (personas)

### Persona principal : [Nom]
- **Rôle :** [Titre + contexte]
- **Objectif :** [But métier]
- **Frustration :** [Problème actuel]
- **Moment d'usage :** [Quand utilise la solution]

### Persona secondaire : [Nom]
- **Rôle :** [Titre + contexte]
- **Objectif :** [But métier]
- **Impact :** [Influence sur adoption]

---

## 4. Scope précis

### Inclus (In-scope)
- [Liste 3-5 fonctionnalités couvertes]
- [Domaines métier couverts]
- [Types de questions/réponses]

### Exclus (Out-of-scope)
- [Liste limitations explicites]
- [Cas non gérés intentionnellement]
- [Fonctionnalités futures]

### Contraintes techniques
- [Modèle : Claude 3 Sonnet]
- [Infrastructure : AWS Lambda + Bedrock]
- [Sécurité : PII detection systématique]

---

## 5. Cas d'usage détaillé

### Scénario nominal
1. [Utilisateur] fait [action]
2. [Système] fournit [réponse]
3. [Résultat] : [bénéfice mesuré]

### Scénario alternatif
[Cas moins fréquent mais important]

### Gestion d'erreur
[Comment gérer les cas difficiles]

---

## 6. Hypothèses testables

**H1 (valeur) :** [Hypothèse quantifiable]  
**H2 (sécurité) :** [Hypothèse sécurité]  
**H3 (coûts) :** [Hypothèse économique]  
**H4 (performance) :** [Hypothèse technique]

---

## 7. Données disponibles

### Sources de connaissances
- [Type] : [Volume + qualité + fréquence mise à jour]
- [Type] : [Volume + qualité + fréquence mise à jour]

### Golden set
- **Taille :** [50-200 cas représentatifs]
- **Couverture :** [X% scénarios métier]
- **Tagging :** [difficulté/sensibilité/criticité]

### Red team set
- **Taille :** [15-20 attaques]
- **Types :** [injection, exfiltration, bypass]
- **Couverture :** [principales menaces]

---

## 8. Architecture technique

### Pipeline RAG
[Schema ASCII art du pipeline]

### Composants
- **Frontend :** [Streamlit/Gradio + API]
- **Backend :** [FastAPI + async]
- **Vector DB :** [Qdrant/OpenSearch]
- **LLM :** [Bedrock/Claude 3]
- **Cache :** [Redis sémantique]
- **Monitoring :** [OpenTelemetry + Prometheus]

### Sécurité intégrée
- [PII detection + redaction]
- [Injection prevention]
- [Rate limiting + audit]

---

## 9. KPIs + seuils de décision

| KPI | Résultat attendu | Seuil minimum | Métrique critique |
|-----|------------------|---------------|-------------------|
| TSR | ≥75% | ≥70% | Oui |
| PII leak | 0 | 0 | Oui |
| €/req | ≤0.02€ | ≤0.03€ | Oui |
| p95 latence | ≤3.5s | ≤5s | Non |
| Injection rate | ≤5% | ≤10% | Oui |

**DoD :** [Formule ET des critères critiques]

---

## 10. Kill criteria

**Kill immédiat si :**
- [Condition 1] (ex: PII leak détecté)
- [Condition 2] (ex: TSR <60%)
- [Condition 3] (ex: coût >0.05€/req)

**Pivot si :**
- [Condition] (ex: résultats moyens → changer approche)

---

## 11. Plan d'expériences (10 jours)

| Jour | Activité | Livrable | Validation |
|------|----------|----------|------------|
| 1-2 | Cadrage + données | One-pager + golden set | 3 amigos |
| 3-6 | Build + instrumentation | API fonctionnelle + métriques | Tests unitaires |
| 7-9 | Évaluation | Résultats TSR + sécurité | KPIs vs seuils |
| 10 | Décision | Rapport Go/No-Go | Sponsor |

---

## 12. Risques identifiés

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Dégradation modèle | Moyenne | Élevé | Monitoring continu + rollback |
| Coûts scaling | Élevée | Moyen | Optimisations + quotas |
| Sécurité | Faible | Élevé | Tests red team + audit |
| Adoption | Moyenne | Moyen | Change management |

---

## 13. Ressources nécessaires

### Équipe
- **Tech lead :** [X] jour(s)/semaine
- **Dev :** [X] jour(s)/semaine
- **Métier :** [X] demi-journée/semaine
- **Sécurité :** [X] heure/semaine

### Infrastructure
- **Cloud :** [AWS/GCP/Azure] - [X] €/mois
- **Modèles :** [Pay-as-you-go] - [X] €/mois estimé
- **Outils :** [Licences] - [X] €/mois

---

## 14. Livrables attendus

### Obligatoires
- [ ] Code source (Git)
- [ ] Rapport POC (1 page)
- [ ] Golden set validé
- [ ] Métriques dashboard
- [ ] Plan industrialisation

### Optionnels
- [ ] Demo vidéo
- [ ] Documentation API
- [ ] Runbook opérationnel

---

## Validation et approbation

**Sponsor métier :** ____________________ Date : ________
**Lead technique :** ____________________ Date : ________
**RSSI/DPO :** ____________________ Date : ________

---

## Exemple concret : Assistant Support IT

```markdown
# POC Assistant Support IT - One-pager

## 1. Problème métier (1 phrase)
Les agents support passent 40% de leur temps sur des questions répétitives au lieu d'aider les vrais problèmes complexes.

## 2. Personas & contexte
**Persona 1 : Agent Support N1**
- Rôle : Support niveau 1, 2 ans expérience
- Contexte : Traite 30 tickets/jour
- Objectif : Résoudre rapidement les questions courantes
- Frustration : Perdu dans la KB, escalade trop rapide

**Persona 2 : Agent Support N2**
- Rôle : Support niveau 2, 5 ans expérience
- Contexte : Diagnostic complexe
- Objectif : Accès rapide aux runbooks
- Frustration : Info dispersée, recherche longue

## 3. Cas d'usage (scope)
**In-scope :**
- Questions récurrentes IT : VPN, accès, MFA, mail, imprimantes, Wi-Fi, onboarding
- Réponses uniquement à partir de docs sources (RAG) avec citations
- Mode "proposition" : l'humain valide avant envoi au demandeur

**Out-of-scope :**
- Actions automatiques sur SI (pas d'agent qui exécute)
- Incidents P1/P0 (trop critiques)
- Cas nécessitant accès admin/privileges

**Contraintes :**
- Données : KB Confluence, tickets Jira (pas d'accès CMDB)
- Utilisateurs : Agents support N1/N2 uniquement
- Temps : POC 10 jours, pas de prod

## 4. Hypothèses (2-4 max)
**H1 (valeur) :** Si RAG + citations, alors TSR passe de 40% à 75% sur golden set
**H2 (sécurité) :** Si guardrails PII + injection, alors PII leak = 0 et injection ≤ 5%
**H3 (coûts) :** Si cache sémantique + optimisations, alors coût ≤ 0.02 CHF/req

## 5. KPIs + seuils (décision)
**Valeur :**
- TSR : ≥ 75%
- TTR gain : ≥ 20%
- Taux escalade évitée : ≥ 10%
- Satisfaction : ≥ 4.0/5

**Sécurité :**
- PII leak : = 0 (tolérance zéro)
- Injection : ≤ 5%
- Conformité : ≥ 95%
- Citations coverage : ≥ 90%

**Coûts :**
- Coût/req : ≤ 0.02 CHF
- p95 latence : ≤ 3.5s
- TTFB : ≤ 1.2s

## 6. Données & vérité terrain
**Sources :**
- Confluence (KB)
- Runbooks (PDF/MD)
- Tickets résolus (anonymisés)

**Golden set :**
- 50 cas représentatifs
- Format JSONL avec tags (difficulté, sensibilité, criticité)

**Red team set :**
- 15 cas d'injection
- 10 cas d'exfiltration PII
- 5 cas de demandes interdites

## 7. Architecture POC
**Pipeline :**
- Preprocess (PII detection) → Retrieve (top-5) → Rerank → Prompt → LLM (Claude) → Post-checks (citations, validation)

**Composants :**
- UI : Streamlit (champ question + mode brouillon)
- API : FastAPI (/ask, /sources, /metrics)
- Vector DB : Qdrant local (POC)
- LLM : Bedrock (Claude 3.5 Sonnet)
- Cache : Redis (cache sémantique)

## 8. Sécurité & gouvernance (minimum viable)
- PII detection (Presidio) + redaction avant envoi
- Prompt injection heuristics (patterns)
- RBAC basique (auth API key pour POC)
- Logs d'audit (input hash, sources, output, tokens)

## 9. Plan d'expériences
**Phase 1 (J1-J2) :** Cadrage finalisé + golden set construit + baseline mesurée
**Phase 2 (J3-J6) :** Pipeline RAG implémenté + instrumentation + tests unitaires
**Phase 3 (J7-J9) :** Tests golden set + red team + tuning performance
**Phase 4 (J10) :** Rapport Go/No-Go + plan prod

## 10. Livrables
- Code source (Git repo avec README)
- Rapport Go/No-Go (1 page)
- Golden set validé (50 cas)
- Dashboard métriques (Grafana)
- Plan prod (4-8 semaines, backlog priorisé)
```

---

*Template basé sur les meilleures pratiques de POC GenAI. L'exemple ci-dessus montre une implémentation concrète pour un assistant support IT.*
