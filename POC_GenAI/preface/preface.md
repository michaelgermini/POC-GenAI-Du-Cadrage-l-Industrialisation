# Préface

## Qu'est-ce qu'un POC "réussi" ? (preuve, pas démo)

Un POC (Proof of Concept) GenAI réussi n'est pas une belle démonstration technique avec des effets "wow". C'est une **preuve rigoureuse** que votre idée apporte de la valeur mesurable, tout en étant sécurisée et économiquement viable.

### La différence cruciale : Démo vs Preuve

**Mauvaise approche (démo) :**
- "Regardez comme c'est beau !"
- "Ça répond à des questions complexes !"
- Focus sur la technologie, pas sur l'impact métier

**Bonne approche (preuve) :**
- "Avec notre solution, le temps de résolution des tickets support baisse de 25%"
- "Le coût par requête est de 0,015€ avec une sécurité garantie"
- Focus sur les métriques concrètes et les seuils de décision

### Les 3 piliers d'un POC réussi

1. **Valeur prouvée** : Impact métier quantifiable
2. **Sécurité maîtrisée** : Pas de risque inacceptable
3. **Coûts modélisés** : Viable à l'échelle

## Le triptyque Valeur / Sécurité / Coûts

Tout POC GenAI doit équilibrer ces trois dimensions :

### Valeur : L'impact métier
- Réduction des coûts opérationnels
- Amélioration de la productivité
- Augmentation de la satisfaction client
- Accélération des processus

### Sécurité : Le garde-fou obligatoire
- Protection des données personnelles (PII)
- Prévention des injections de prompt
- Conformité réglementaire (RGPD, etc.)
- Auditabilité et traçabilité

### Coûts : La réalité économique
- Coût par requête maîtrisé
- Infrastructure scalable
- Optimisation des ressources
- ROI positif démontré

## La règle d'or : hypothèse testable + protocole de mesure + seuil de décision

Chaque POC doit suivre cette séquence rigoureuse :

### 1. Hypothèse testable
**Mauvais :** "On va faire un chatbot IA pour le support"
**Bon :** "Si on déploie un assistant RAG sur notre base documentaire, on réduira le taux d'escalade des tickets de 30% tout en maintenant un coût < 0,02€/requête"

### 2. Protocole de mesure
- Golden set : 50-200 cas réels représentatifs
- Métriques définies : TSR, latence, coût, sécurité
- Baseline établie avant le POC
- Tests red team pour la sécurité

### 3. Seuil de décision
- KPIs avec seuils explicites (ex: TSR ≥ 75%, PII leak = 0)
- Kill criteria si les seuils ne sont pas atteints
- Rapport Go/No-Go basé sur les preuves

## Les 5 questions d'un POC réussi

À la fin de chaque POC, vous devez pouvoir répondre clairement à ces 5 questions :

### 1. Quelle hypothèse avez-vous testée ?
- Hypothèse spécifique et mesurable
- Périmètre clairement défini
- Contraintes identifiées

### 2. Quelles métriques prouvent l'impact ?
- KPIs valeur : TSR, TTR, satisfaction
- KPIs sécurité : PII leak rate, injection success rate
- KPIs coûts : €/requête, latence p95

### 3. Quels risques restez ?
- Risques sécurité identifiés et mitigés
- Risques opérationnels évalués
- Plan de mitigation documenté

### 4. Quel coût à l'échelle ?
- Projection réaliste du volume
- Coût mensuel estimé
- Optimisations identifiées

### 5. Décision : Go / No-Go / Pivot + plan
- Décision basée sur les preuves
- Plan d'industrialisation si Go
- Apprentissages documentés si No-Go

---

*Cette préface pose les bases méthodologiques d'un POC GenAI réussi. Les chapitres suivants détailleront chaque aspect de cette approche rigoureuse.*
