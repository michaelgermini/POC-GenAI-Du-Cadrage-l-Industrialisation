# POC GenAI : Du Cadrage à l'Industrialisation

> Guide opérationnel complet pour réussir vos POC GenAI : méthodes, métriques, sécurité, coûts, MLOps & gouvernance

## 📚 À propos

Ce repository contient un guide complet et opérationnel pour conduire des POC (Proof of Concept) en Intelligence Artificielle Générative, de la phase de cadrage jusqu'à l'industrialisation.

Le guide est structuré en **6 parties principales** couvrant tous les aspects critiques d'un POC GenAI réussi :
- **Cadrage** : Choisir le bon cas d'usage, définir des hypothèses testables
- **Conception** : KPIs, métriques, golden sets, sécurité
- **Construction** : Architecture prod-ready, instrumentation, guardrails
- **Évaluation** : Qualité, coûts, rapport Go/No-Go
- **Industrialisation** : Méthodes de travail, organisation, patterns
- **Stack technique** : AWS, outils, frameworks recommandés

## 🎯 Concepts clés

### Le triptyque Valeur / Sécurité / Coûts
Tout POC GenAI doit équilibrer ces trois dimensions indissociables.

### La règle d'or
**Hypothèse testable + Protocole de mesure + Seuil de décision = POC décidable**

### Les 5 questions d'un POC réussi
1. Quelle hypothèse as-tu testée ?
2. Quelles métriques prouvent l'impact ?
3. Quels risques restent ?
4. Quel coût à l'échelle ?
5. Décision : Go / No-Go / Pivot + plan

## 📖 Structure du projet

```
poc/
├── README.md (ce fichier)
├── POC_GenAI/
│   ├── README.md          # Guide complet avec navigation
│   ├── preface/           # Préface
│   ├── partie1_cadrage/   # Partie I - Cadrage
│   ├── partie2_concevoir/ # Partie II - Conception
│   ├── partie3_construire/# Partie III - Construction
│   ├── partie4_evaluer/   # Partie IV - Évaluation
│   ├── partie5_industrialiser/ # Partie V - Industrialisation
│   ├── partie6_stack/     # Partie VI - Stack technique
│   └── annexes/           # Templates, checklists, exemples
├── table_des_matieres_poc.md
└── .gitignore
```

## 🚀 Démarrage rapide

### Pour débuter un POC
1. Lire la **[Préface](POC_GenAI/preface/preface.md)** pour comprendre les fondamentaux
2. Lire la **Partie I** pour le cadrage
3. Utiliser le **template one-pager** ([Annexe A](POC_GenAI/annexes/annexeA_onepager.md))
4. Suivre la **Partie II** pour concevoir le POC mesurable

### Guide complet
👉 **[Lire le guide complet](POC_GenAI/README.md)** pour la navigation détaillée

## 🔧 Méthodes de travail

1. **Hypothesis → Evidence → Decision** : Structure rigoureuse
2. **Baseline-first** : Anti-biais de mesure
3. **Golden set + Red team** : Qualité + sécurité
4. **Timebox + livrables** : Discipline temporelle
5. **Ablation testing** : Comprendre ce qui marche
6. **Instrument everything** : Observabilité dès V1
7. **Definition of Done** : Critères clairs de succès
8. **3 amigos** : Alignement métier/tech/sécu
9. **Kill criteria** : Courage de stopper si nécessaire

## 📋 Templates et outils disponibles

- **One-pager POC** : Template complet ([Annexe A](POC_GenAI/annexes/annexeA_onepager.md))
- **Golden set** : Format JSONL structuré ([Annexe E](POC_GenAI/annexes/annexeE_golden_set_30.md))
- **Red team set** : Catalogue d'attaques ([Annexe F](POC_GenAI/annexes/annexeF_red_team_15.md))
- **Rapport Go/No-Go** : Template 1 page ([Annexe G](POC_GenAI/annexes/annexeG_rapport_template.md))
- **Checklists complètes** : ([Annexe B](POC_GenAI/annexes/annexeB_checklists.md))
- **Plan 10 jours** : Planning détaillé ([Annexe D](POC_GenAI/annexes/annexeD_plan_10_jours.md))

## 📊 Version

**Version 2.0** — Guide opérationnel complet

Basé sur l'analyse de multiples POC GenAI et best practices de l'industrie.

## 🌐 Repository GitLab

Ce projet est hébergé sur GitLab :
**https://gitlab.com/michaelgermini/poc-genai-du-cadrage-a-industrialisation**

## 📄 Licence

Ce guide est destiné à être utilisé librement pour améliorer les pratiques de POC GenAI.

## 🤝 Contribution

Ce guide est un document vivant. N'hésitez pas à l'enrichir avec vos retours d'expérience et vos améliorations.

---

*Bonne chance avec vos POC GenAI ! 🚀*

