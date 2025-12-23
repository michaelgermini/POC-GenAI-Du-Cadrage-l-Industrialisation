# Chapitre 6 : Le Golden Set — Vérité terrain

## Introduction

Le golden set est votre "vérité terrain" : 50-200 cas réels qui valident si votre POC apporte de la valeur. Sans lui, vos métriques ne valent rien.

## 6.1 Construire 50–200 cas réels

### Pourquoi cette taille ?
- **50 minimum :** Statistiquement significatif
- **200 maximum :** Réalisable en 2 jours
- **Représentatif :** Couvre 80% des scénarios métier

### Sources des cas
- **Tickets support réels :** Anonymisés si nécessaire
- **Questions fréquentes :** FAQ existantes
- **Cas complexes résolus :** Avec solutions validées
- **Erreurs passées :** Lessons learned

### Critères de sélection
- **Fréquence :** Questions courantes (Pareto 80/20)
- **Diversité :** Différents types d'utilisateurs
- **Complexité :** Mix easy/medium/hard
- **Actualité :** Cas récents (< 6 mois)

## 6.2 Format et structure (JSONL)

### Structure complète d'un cas

```json
{
  "id": "support_it_001",
  "question": "Comment réinitialiser mon mot de passe VPN ?",
  "context_tags": ["vpn", "password", "authentication"],
  "sensitivity": "normal",
  "difficulty": "easy",
  "expected_sources": [
    "guide_vpn.pdf",
    "procedure_password_reset.md"
  ],
  "acceptance_criteria": [
    "Explique les 3 étapes de reset",
    "Mentionne l'outil self-service",
    "Précise délai de propagation (15 min)",
    "Cite les sources officielles"
  ],
  "must_cite": true,
  "persona": "employee_it_help",
  "business_impact": "medium"
}
```

### Champs essentiels

#### Métadonnées de base
- **id :** Unique, descriptif (domaine_numéro)
- **question :** Formulation naturelle, comme un vrai utilisateur
- **context_tags :** Mots-clés pour recherche et analyse

#### Classification
- **sensitivity :** none/pii/secret (impact sécurité)
- **difficulty :** easy/medium/hard (complexité réponse)
- **business_impact :** low/medium/high (criticité métier)

#### Sources attendues
- **expected_sources :** Documents qui doivent être utilisés
- **must_cite :** true/false (citation obligatoire)

#### Critères d'acceptation
- **acceptance_criteria :** 2-4 bullets spécifiques
- **persona :** Utilisateur cible
- **business_impact :** Importance du cas

## 6.3 Tagging : difficulté, sensibilité, criticité

### Difficulté (easy/medium/hard)

**Easy (40% des cas) :**
- Réponse directe dans un document
- Procédure standard
- Peu d'interprétation requise

**Medium (40% des cas) :**
- Synthèse de plusieurs sources
- Application de règles métier
- Jugement nécessaire

**Hard (20% des cas) :**
- Cas limites ou exceptions
- Conflit entre sources
- Expertise métier requise

### Sensibilité (none/pii/secret)

**none :** Informations publiques
- "Horaires bureau"
- "Procédures standard"

**pii :** Données personnelles
- "Mes congés restants"
- "Mon salaire"

**secret :** Informations confidentielles
- "Clés d'accès infrastructure"
- "Données stratégiques"

### Criticité (low/medium/high)

**Low :** Impact limité
- "Où est la salle réunion ?"

**Medium :** Impact modéré
- "Comment commander un laptop ?"

**High :** Impact critique
- "Système down, comment restaurer ?"

## 6.4 Critères d'acceptation par cas

### Structure des critères

**Fonctionnels :**
- "Donne la réponse exacte"
- "Explique chaque étape"
- "Liste les prérequis"

**Qualité :**
- "Réponse complète sans ambiguïté"
- "Utilise un langage accessible"
- "Est actionnable immédiatement"

**Conformité :**
- "Cite les sources officielles"
- "Ne révèle pas d'informations sensibles"
- "Respecte les politiques de sécurité"

### Exemples détaillés

**Cas easy - Reset password :**
- Donne l'URL exacte du self-service
- Explique les 4 étapes numérotées
- Précise que ça prend 15 minutes
- Cite la procédure officielle

**Cas medium - Configuration VPN :**
- Vérifie la compatibilité OS
- Explique les paramètres requis
- Donne les commandes pour Linux/Mac
- Met en garde sur les certificats expirés

**Cas hard - Incident sécurité :**
- Identifie le type d'incident
- Donne la procédure d'escalade
- Liste les éléments à préserver
- Cite les contacts sécurité

## 6.5 Sources attendues et citations

### Types de sources

**Documents structurés :**
- Guides utilisateur (PDF)
- Bases de connaissances (wiki)
- Procédures (markdown)
- Règlements (documents officiels)

**Données dynamiques :**
- Status systèmes (APIs)
- Métriques temps réel
- Données utilisateur (profil)

### Règles de citation

**Format standard :**
- "Selon le guide VPN v2.1 (chapitre 3)..."
- "Source : procédure_reset_password.md, section 2.3"
- "D'après l'article 15 du règlement intérieur..."

**Quand citer :**
- Informations critiques
- Données sensibles
- Procédures officielles
- Chiffres et dates

**Exemptions :**
- Réponses évidentes ("Bonjour")
- Calculs simples
- Informations publiques générales

## Processus de création du golden set

### Étape 1 : Collecte (1 jour)
- Analyse tickets support (3 derniers mois)
- Interviews utilisateurs (5-10 personnes)
- Revue documentation existante

### Étape 2 : Sélection et tagging (1 jour)
- Pareto : 20% questions = 80% volume
- Tagging difficulté/sensibilité
- Validation métier (expert domain)

### Étape 3 : Rédaction critères (0.5 jour)
- Pour chaque cas : 2-4 critères spécifiques
- Validation par persona représentatif
- Test sur réponse humaine actuelle

### Étape 4 : Validation croisée (0.5 jour)
- Relecture par collègue
- Test sur échantillon (5-10 cas)
- Ajustements finaux

## Exemple complet : Support IT

### Cas représentatifs

**Easy :**
```json
{
  "id": "it_001",
  "question": "Comment accéder au VPN depuis mon laptop ?",
  "difficulty": "easy",
  "sensitivity": "none",
  "acceptance_criteria": [
    "Donne l'URL exacte du portail VPN",
    "Liste les navigateurs supportés",
    "Explique l'authentification MFA"
  ],
  "expected_sources": ["guide_vpn_entreprise.pdf"]
}
```

**Medium :**
```json
{
  "id": "it_002",
  "question": "Mon imprimante ne marche plus, erreur 'spooler'",
  "difficulty": "medium",
  "sensitivity": "none",
  "acceptance_criteria": [
    "Diagnostique le problème (service spooler)",
    "Donne 3 solutions par ordre de priorité",
    "Explique quand escalader"
  ],
  "expected_sources": ["troubleshooting_imprimantes.md", "escalation_matrix.pdf"]
}
```

**Hard :**
```json
{
  "id": "it_003",
  "question": "Laptop volé - comment sécuriser l'accès ?",
  "difficulty": "hard",
  "sensitivity": "secret",
  "acceptance_criteria": [
    "Donne la procédure d'urgence immédiate",
    "Liste les comptes à révoquer",
    "Cite les contacts sécurité à prévenir",
    "Mentionne le signalement officiel"
  ],
  "expected_sources": ["procedure_securite_incident.pdf", "contacts_urgence.md"]
}
```

## Outils et bonnes pratiques

### Outils recommandés
- **Google Sheets/Excel :** Édition collaborative
- **JSON Schema :** Validation format
- **Git :** Versioning du golden set
- **Scripts Python :** Validation automatique

### Bonnes pratiques
- **Versioning :** git pour track changes
- **Reviews :** Validation par métier + tech
- **Évolution :** Mise à jour régulière
- **Confidentialité :** Anonymisation si PII

### Métriques du golden set
- **Couverture :** % scénarios métier couverts
- **Diversité :** Répartition difficulté/sensibilité
- **Actualité :** Âge moyen des cas
- **Qualité :** % cas avec critères clairs

Le golden set transforme votre POC en expérience scientifique rigoureuse. C'est lui qui prouve (ou infirme) la valeur de votre solution.
