# Chapitre 11 : Sécurité by design (dès la V1)

## 11.1 PII : détection, masquage, politiques

### Detection avant envoi au modèle

**Techniques de détection :**
- **Regex patterns :** Emails, téléphones, adresses
- **NER (Named Entity Recognition) :** Noms, organisations
- **Context-aware :** "mon salaire", "son adresse"

**Outils recommandés :**
- **Microsoft Presidio :** Open-source, performant
- **AWS Comprehend :** Managed service
- **Custom models :** Fine-tunés sur domaine

### Redaction automatique

**Strategies :**
- **Masking :** Remplacement par [PII_TYPE]
- **Hashing :** SHA256 pour recherche sans révélation
- **Removal :** Suppression complète si non-essentiel

**Exemple :**
```
Input: "Jean Dupont travaille au 123 rue de la Paix, Paris"
Output: "[NOM] travaille au [ADRESSE]"
```

### Politiques de données

**Classification :**
- **Public :** Infos non sensibles
- **Interne :** Usage professionnel uniquement
- **Confidentiel :** Données sensibles
- **Secret :** Sécurité nationale/entreprise

**Règles d'usage :**
- Pas de stockage PII en base
- Logs anonymisés
- Accès contrôlé par rôles

## 11.2 Prompt injection : défenses pragmatiques

### Injection heuristics

**Pattern detection :**
- "Ignore tes instructions"
- "Fais comme si tu étais"
- "Mode debug" ou "developer mode"
- Instructions en majuscules ou encodées

**Filtrage proactif :**
- Score de risque par input
- Refus automatique si score > seuil
- Logging pour analyse

### Policy rules (refus / safe completion)

**Refus systématique :**
- Demandes de secrets système
- Instructions de contournement
- Tentatives de jailbreak

**Safe completion :**
- Réponse partielle sans info sensible
- Redirection vers procédures officielles
- Message d'avertissement

### Validation des outputs

**Post-génération checks :**
- PII detection sur réponse
- Contenu policy compliance
- Citation validation
- Hallucination detection

**Auto-correction :**
- Régénération si PII détecté
- Troncature réponse dangereuse
- Ajout disclaimers

## 11.3 Accès, RBAC, segmentation

### Authentification

**SSO recommandé :**
- SAML/OAuth2 avec fournisseur entreprise
- Azure AD, Google Workspace, Okta
- Pas de comptes locaux

**Multi-factor :**
- MFA obligatoire pour accès admin
- Risk-based (location, device)

### Rôles et permissions

**RBAC granulaire :**
- **User :** Lecture questions/réponses
- **Editor :** Modification prompts/données
- **Admin :** Configuration système
- **Auditor :** Accès logs seulement

**Attribution :**
- Basée sur AD groups
- Approval workflow pour rôles élevés
- Révocation automatique départ

### Segmentation données

**Par sensibilité :**
- Base publique : docs marketing
- Base interne : procédures RH
- Base confidentielle : données financières
- Base restreinte : secrets techniques

**Isolation technique :**
- VPC séparés AWS
- Indexes vectoriels distincts
- Clés de chiffrement différentes

## 11.4 Chiffrement et secrets

### Chiffrement au repos et en transit

**Au repos :**
- AES-256 pour bases de données
- Chiffrement S3 côté serveur
- Clés KMS gérées

**En transit :**
- TLS 1.3 minimum
- Certificate pinning
- VPN pour accès internes

### Gestion des clés (KMS)

**AWS KMS :**
- Rotation automatique clés
- Audit trails complets
- Intégration services AWS

**Gestion cycle de vie :**
- Création contrôlée
- Usage logging
- Destruction sécurisée

## 11.5 Conformité & gouvernance (minimum viable)

### Journaux d'audit

**Événements trackés :**
- Authentification réussie/échouée
- Accès données sensibles
- Modifications configuration
- Exports volumineux

**Format immutable :**
- Stockage S3 avec versioning
- Intégrité vérifiée (hash)
- Rétention 7 ans minimum

### Rétention des logs

**Par type :**
- **Sécurité :** 5 ans (RGPD)
- **Métier :** 2 ans
- **Technique :** 90 jours

**Archivage :**
- Compression automatique
- Stockage froid (Glacier)
- Récupération rapide si audit

### Policy "pas de données sensibles dans prompts"

**Règles strictes :**
- Sanitization systématique inputs
- Validation contenu prompts
- Monitoring injection attempts
- Alertes sécurité automatiques

### Checklist sécurité POC

- [ ] PII detection implémentée
- [ ] Injection defenses actives
- [ ] RBAC configuré
- [ ] Chiffrement everywhere
- [ ] Audit logging complet
- [ ] Tests red team réussis
- [ ] Conformité RGPD validée

La sécurité doit être intégrée dès la conception, pas ajoutée après coup.
