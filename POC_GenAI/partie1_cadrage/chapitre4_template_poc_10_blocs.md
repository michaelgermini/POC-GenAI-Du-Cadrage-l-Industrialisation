# Chapitre 4 : Le template "POC en 10 blocs"

## Introduction

Pour éviter les POC qui partent dans tous les sens, utilisez ce template structuré en 10 blocs. Chaque bloc répond à une question cruciale et guide la réalisation pas à pas.

## 4.1 Problème métier (1 phrase)

### L'importance de la concision
**Mauvais :** "Le support client est débordé, les clients attendent trop, la satisfaction baisse, on a des concurrents qui font de l'IA, etc."

**Bon :** "Les agents support passent 40% de leur temps sur des questions répétitives au lieu d'aider les vrais problèmes complexes."

### Critères d'une bonne formulation
- **Quantifié :** Chiffres concrets quand possible
- **Impact :** Conséquences visibles
- **Utile :** Oriente vers la solution

**Exemples réussis :**
- "Les juristes mettent 4h à vérifier la conformité d'un contrat standard"
- "Les analystes perdent 2h/jour à chercher dans les rapports Excel"
- "Les commerciaux oublient 30% des objections clients"

## 4.2 Personas & contexte

### Persona détaillé (pas juste un titre)
```
Nom : Marie Dubois
Rôle : Assistante RH - 3 ans expérience
Contexte : Gère 150 employés, traite 20 demandes/jour
Objectif : Traiter rapidement les questions admin
Frustration : "Je passe 2h/jour dans la doc RH"
Moment usage : Quand elle reçoit un email de salarié
```

### Plusieurs personas si nécessaire
- **Utilisateur principal :** Celui qui utilise quotidiennement
- **Utilisateur secondaire :** Celui qui valide ou supervise
- **Persona critique :** Celui qui peut bloquer (RSSI, etc.)

### Contexte métier complet
- **Process actuel :** Comment ça marche aujourd'hui
- **Points de douleur :** Les vrais problèmes
- **Contraintes :** Ce qu'on ne peut pas changer

## 4.3 Cas d'usage précis (scope)

### Description fonctionnelle
**Que fait l'IA exactement :**
- "Répond aux questions sur les procédures RH en citant les sources"
- "Génère des résumés de rapports avec les KPIs clés"
- "Suggère des réponses aux tickets support niveau 1"

### Scénarios d'usage détaillés
1. **Scénario nominal :** Marie demande "congés payés" → réponse complète
2. **Scénario alternatif :** Question ambiguë → clarification demandée
3. **Scénario d'erreur :** Pas de source → "Je ne sais pas"

### Limites explicites
- **Ce qui est couvert :** Questions sur X topics
- **Ce qui ne l'est pas :** Cas complexes, données sensibles

## 4.4 Hypothèses (2-4 max)

### Structure rigoureuse
**H1 (valeur) :** "Si [action], alors [métrique] passe de X à Y"
**H2 (sécurité) :** "Si [guardrails], alors [risque] < seuil"
**H3 (coûts) :** "Si [optimisation], alors [coût] ≤ budget"

### Exemple complet
```
H1 : Si RAG sur docs RH, TSR ≥75% sur golden set (vs 40% actuel)
H2 : Si guardrails PII, taux fuite = 0 sur red team
H3 : Si cache sémantique, coût ≤0,02€/req à 1000 req/jour
```

### Liens avec les personas
Chaque hypothèse doit améliorer le quotidien d'un persona spécifique.

## 4.5 KPIs + seuils (décision)

### KPIs Valeur
- **Task Success Rate (TSR) :** ≥75% - L'utilisateur trouve sa réponse
- **Time To Resolution (TTR) :** -30% - Gain de temps réel
- **Satisfaction utilisateur :** ≥4.2/5 - Adoption positive
- **Taux d'escalade évitée :** ≥25% - Réduction charge support

### KPIs Sécurité
- **PII leak rate :** =0 - Tolérance zéro
- **Injection success rate :** ≤5% - Robustesse face attaques
- **Policy compliance :** ≥95% - Respect des règles
- **Citations coverage :** ≥90% - Traçabilité des sources

### KPIs Performance & Coûts
- **Latence p95 :** ≤3.5s - Performance acceptable
- **Coût par requête :** ≤0.02€ - Viable économiquement
- **Tokens par requête :** ≤500 - Efficacité modèle
- **Cache hit rate :** ≥30% - Optimisation coûts

### Definition of Done (DoD)
- [ ] Tous KPIs ≥ seuils
- [ ] Sécurité validée (PII=0)
- [ ] Rapport Go/No-Go écrit
- [ ] Plan prod défini

## 4.6 Données & vérité terrain

### Sources de connaissances
- **Documents :** Base documentaire RH (PDF, intranet)
- **Format :** Texte structuré, métadonnées
- **Volume :** 100-500 documents représentatifs
- **Mise à jour :** Fréquence de rafraîchissement

### Golden set : 50-200 cas
```
Format JSONL :
{
  "id": "rh_001",
  "question": "Combien de jours de congés payés ai-je ?",
  "context_tags": ["congés", "salarié", "cdi"],
  "sensitivity": "normal",
  "expected_sources": ["convention_collective.pdf"],
  "acceptance_criteria": [
    "Réponse exacte selon ancienneté",
    "Citation de l'article CC",
    "Pas de PII dans la réponse"
  ]
}
```

### Red team set : attaques sécurité
- 15-20 cas d'injection et exfiltration
- Critères d'échec/réussite définis

## 4.7 Architecture POC (minimal mais propre)

### Pipeline RAG complet
```
1. Query preprocessing → PII detection
2. Retrieval → Top-k chunks (Qdrant/OpenSearch)
3. Reranking → Meilleurs résultats (Cohere)
4. Prompt engineering → Contexte + instructions
5. LLM inference → Réponse (Bedrock/Claude)
6. Post-processing → Citations + validation
```

### Composants techniques
- **Frontend :** Streamlit simple (question + réponse)
- **Backend :** FastAPI (endpoints REST)
- **Vector DB :** Qdrant local pour POC
- **LLM :** API Bedrock (pay-as-you-go)
- **Cache :** Redis pour optimisations

### Contraintes d'architecture
- **Sécurisé :** Pas de données sensibles en dur
- **Observable :** Logs, métriques intégrés
- **Testable :** Endpoints séparés pour tests
- **Versionnable :** Prompts et modèles taggés

## 4.8 Sécurité & gouvernance (minimum viable)

### PII & données sensibles
- **Detection :** Regex + modèles ML
- **Redaction :** Masquage automatique
- **Politiques :** "Pas de stockage PII"

### Injection & abus
- **Heuristics :** Patterns connus
- **Guardrails :** Refus safe des prompts dangereux
- **Rate limiting :** Protection DoS

### Auditabilité
- **Logs :** Input hash, sources utilisées
- **Traçabilité :** Version modèle/prompt
- **Retention :** 90 jours minimum

## 4.9 Plan d'expériences

### Phase 1 : Setup (J1-J2)
- Cadrage finalisé
- Données préparées
- Baseline mesurée

### Phase 2 : Build (J3-J6)
- Pipeline RAG implémenté
- Tests unitaires
- Métriques intégrées

### Phase 3 : Evaluation (J7-J9)
- Tests golden set
- Tests red team
- Tuning performance

### Phase 4 : Décision (J10)
- Rapport final
- Go/No-Go
- Plan prod

## 4.10 Livrables

### Livrables obligatoires
- **Code source :** Git repo avec README
- **Rapport POC :** 1 page avec décision
- **Golden set :** 50+ cas validés
- **Métriques :** Dashboard résultats
- **Plan prod :** Roadmap 4-8 semaines

### Livrables bonus
- **Demo vidéo :** Usage réel
- **Runbook :** Guide opérationnel
- **Templates :** Réutilisables pour autres POC

## Exemple de template rempli : Assistant RH

### 1. Problème
Assistantes RH passent 3h/jour sur questions répétitives

### 2. Personas
Marie (assistante RH) : traite 20 demandes/jour, frustrée par la doc

### 3. Cas d'usage
Réponses aux questions RH courantes avec citations sources

### 4. Hypothèses
H1: TSR ≥75% sur 50 cas
H2: PII leak = 0
H3: coût ≤0,02€/req

### 5. KPIs + seuils
TSR≥75%, latence≤3s, coût≤0,02€, sécurité=0 fuite

### 6. Données
Docs RH (150 PDF), golden set 50 cas, red team 15 attaques

### 7. Architecture
FastAPI + Qdrant + Bedrock + Redis cache

### 8. Sécurité
PII detection, injection guardrails, audit logs

### 9. Plan
10 jours : setup→build→eval→décision

### 10. Livrables
Code, rapport, métriques, plan prod

## Checklist finale

- [ ] Tous les 10 blocs remplis
- [ ] Hypothèses testables
- [ ] KPIs avec seuils clairs
- [ ] Architecture réaliste
- [ ] Plan réalisable en 10 jours
- [ ] Sécurité intégrée
- [ ] Livrables définis

Ce template transforme un vague "faisons un POC" en un projet structuré et mesurable.
