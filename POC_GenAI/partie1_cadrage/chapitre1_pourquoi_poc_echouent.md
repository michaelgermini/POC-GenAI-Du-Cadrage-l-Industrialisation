# Chapitre 1 : Pourquoi la plupart des POC échouent

## Introduction

Selon les études Gartner et McKinsey, **70-80% des POC IA échouent** à passer en production. Les POC GenAI ne font pas exception. Comprendre pourquoi ils échouent permet d'éviter les pièges les plus courants.

## 1.1 Objectif flou ("faire un chatbot")

### Le problème des POC "vaporeux"
Les équipes commencent souvent avec des objectifs trop vagues :
- "On veut un assistant IA pour aider nos équipes"
- "Faisons un POC avec ChatGPT pour voir"
- "Les concurrents font du GenAI, on devrait aussi"

**Conséquence :** Pas de critères d'évaluation clairs, donc impossible de décider si ça "marche" ou pas.

### L'antidote : l'objectif SMART
**Spécifique :** "Réduire le temps de réponse aux questions RH de 40%"
**Mesurable :** Avec métriques précises (TTR -20%, TSR ≥80%)
**Atteignable :** Basé sur des données réelles
**Réaliste :** Compte tenu des contraintes techniques
**Temporel :** Résultats en 10 jours maximum

## 1.2 Pas de golden set ni baseline

### Golden set manquant
Sans jeu de données de test représentatif :
- Impossible de mesurer la performance réelle
- Tests sur des exemples cherry-pickés
- Biais de confirmation ("ça marche sur mes exemples")

### Baseline absente
Sans mesurer l'existant :
- "C'est mieux que rien" (faux critère)
- Pas de comparaison objective
- Surestimation de l'impact

**Exemple concret :** Dans un POC support IT, mesurer d'abord combien de temps prend une recherche manuelle dans la doc avant de tester l'IA.

## 1.3 Mesures absentes → impossible de décider

### Le syndrome du "ça marche"
- "Les utilisateurs disent que c'est cool"
- "Le taux d'adoption est de 60%"
- Focus sur des métriques vanity au lieu de l'impact réel

### Métriques essentielles manquantes
- Task Success Rate (TSR) : l'utilisateur trouve sa réponse ?
- Time To Resolution (TTR) : gain de temps réel ?
- Coût par requête : viable économiquement ?
- Taux d'erreur sécurité : pas de fuite de données ?

## 1.4 Sécurité traitée trop tard → blocage RSSI/DPO

### Le pattern destructeur
1. POC technique "qui marche"
2. "On va le montrer à la sécurité"
3. Découverte de failles majeures
4. Blocage du projet

### Problèmes courants
- PII (données personnelles) non détectées
- Prompt injection non testée
- Pas d'auditabilité
- Conformité RGPD ignorée

**Conséquence :** 60% des POC arrêtés pour raisons sécurité selon Forrester.

## 1.5 Coûts non modélisés → surprise en prod

### Le coût caché de l'IA
- Modèles cloud coûteux (OpenAI, Bedrock)
- Infrastructure (GPU, stockage vectoriel)
- Maintenance et monitoring
- Scaling non linéaire

### Erreurs courantes
- Tests sur petits volumes
- Oubli des coûts d'infrastructure
- Pas de modélisation du trafic réel

**Exemple :** Un POC avec 100 requêtes/jour = 3€/jour, mais 10k requêtes = 3000€/jour.

## 1.6 POC "one-shot" non réutilisable → on recommence tout

### L'approche "quick & dirty"
- Code jetable sans architecture
- Pas de versioning des prompts/modèles
- Données en dur dans le code
- Pas de tests automatisés

**Conséquence :** Quand on veut industrialiser, on doit tout refaire.

### L'approche "prod-ready"
- Architecture propre dès le départ
- Infrastructure as Code
- Tests automatisés
- Monitoring intégré

## 1.7 Les 5 questions d'un POC réussi

### 1. Quelle hypothèse as-tu testée ?
**Mauvais :** "Tester si l'IA peut aider"
**Bon :** "Hypothèse : Un RAG sur notre doc RH réduit les questions répétitives de 50%"

### 2. Quelles métriques prouvent l'impact ?
- TSR ≥ 75% sur golden set
- TTR réduit de 30%
- Coût ≤ 0,02€/requête
- Sécurité : 0 fuite PII

### 3. Quels risques restez ?
- Risque injection prompt : mitigé par guardrails
- Risque hallucination : couvert par citations systématiques
- Risque coût : modélisé jusqu'à 100k requêtes/mois

### 4. Quel coût à l'échelle ?
- Volume estimé : 50k requêtes/mois
- Coût projeté : 1500€/mois
- ROI : payback en 3 mois

### 5. Décision : Go / No-Go / Pivot + plan
- Go : Seuils atteints, plan prod défini
- No-Go : Métriques insuffisantes, apprentissages documentés
- Pivot : Changer l'approche technique

## Conclusion

Les POC échouent parce qu'ils ne suivent pas une méthodologie rigoureuse. Un POC réussi n'est pas une démo technique, c'est une preuve scientifique que votre idée apporte de la valeur mesurée, sécurisée et économiquement viable.

**Règle d'or :** Si vous ne pouvez pas répondre aux 5 questions ci-dessus, votre POC est probablement voué à l'échec.
