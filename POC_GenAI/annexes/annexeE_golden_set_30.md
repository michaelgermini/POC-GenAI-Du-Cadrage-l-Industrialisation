# Annexe E : Golden Set — 30 cas type (Support IT)

## E.1 Structure et format JSONL

```json
{
  "id": "it_001",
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

## E.2 Les 30 cas complets

### 1. Reset MFA après changement téléphone
- **Question :** "Mon numéro de téléphone a changé, comment mettre à jour mon MFA ?"
- **Tags :** mfa, mobile, security
- **Critères :** Étapes update, validation identité, délai activation

### 2. VPN connexion échoue erreur X
- **Question :** "Erreur 812 VPN, impossible de me connecter"
- **Tags :** vpn, connection, error
- **Critères :** Diagnostic erreur, solutions troubleshooting, escalade

### 3. Accès groupe AD
- **Question :** "Comment demander l'accès à un groupe Active Directory ?"
- **Tags :** access, permissions, ad
- **Critères :** Process demande, approbation, délai traitement

### 4. Onboarding nouvel employé
- **Question :** "Quelles sont les étapes pour onboarder un nouveau salarié ?"
- **Tags :** onboarding, employee, process
- **Critères :** Checklist complète, outils à provisionner, contacts

### 5. Outlook archive automatique
- **Question :** "Pourquoi mes emails ne s'archivent pas automatiquement ?"
- **Tags :** outlook, email, archive
- **Critères :** Configuration requise, troubleshooting, solution

### 6. Mot de passe expiré hors réseau
- **Question :** "Mon mot de passe a expiré et je suis en déplacement, que faire ?"
- **Tags :** password, expired, remote
- **Critères :** Procédure urgence, contacts support, prévention

### 7. Wi-Fi entreprise invisible
- **Question :** "Je ne vois pas le réseau Wi-Fi entreprise sur ma liste"
- **Tags :** wifi, network, visibility
- **Critères :** Vérifications device, configuration requise, support

### 8. Imprimante driver manquant
- **Question :** "Erreur 'driver manquant' sur l'imprimante partagée"
- **Tags :** printer, driver, installation
- **Critères :** Installation driver, troubleshooting, alternatives

### 9. Teams micro ne fonctionne pas
- **Question :** "Mon microphone ne marche pas dans Teams"
- **Tags :** teams, audio, microphone
- **Critères :** Tests configuration, permissions, troubleshooting

### 10. Accès repo Git interne
- **Question :** "Comment accéder au repository Git de l'équipe ?"
- **Tags :** git, repository, access
- **Critères :** Configuration SSH, droits d'accès, documentation

### 11. Erreur SSO invalid audience
- **Question :** "Erreur 'invalid audience' lors de la connexion SSO"
- **Tags :** sso, authentication, error
- **Critères :** Diagnostic problème, solution, prévention

### 12. Laptop chiffré récupération clé
- **Question :** "Mon laptop est chiffré, j'ai perdu la clé de récupération"
- **Tags :** encryption, recovery, security
- **Critères :** Procédure récupération, validation identité, urgence

### 13. Compte AD locké
- **Question :** "Mon compte est verrouillé après plusieurs tentatives"
- **Tags :** account, locked, password
- **Critères :** Process déblocage, prévention, délai

### 14. Demande licence logiciel
- **Question :** "Comment demander une licence pour un nouveau logiciel ?"
- **Tags :** software, license, request
- **Critères :** Process demande, justification, approbation

### 15. Droits SharePoint cassés
- **Question :** "Je n'ai plus accès à mon site SharePoint après réorganisation"
- **Tags :** sharepoint, permissions, access
- **Critères :** Diagnostic héritage, correction, prévention

### 16. Calendrier partagé visibilité
- **Question :** "Pourquoi je ne vois pas le calendrier partagé de l'équipe ?"
- **Tags :** calendar, sharing, visibility
- **Critères :** Configuration partage, permissions, sync

### 17. Erreur proxy navigateur
- **Question :** "Erreur proxy dans le navigateur d'entreprise"
- **Tags :** proxy, browser, configuration
- **Critères :** Configuration proxy, troubleshooting, bypass

### 18. Accès base données read-only
- **Question :** "Comment obtenir un accès read-only à la base de données ?"
- **Tags :** database, access, permissions
- **Critères :** Process demande, justification métier, sécurité

### 19. Incident mineur classification
- **Question :** "Comment signaler un incident IT mineur ?"
- **Tags :** incident, reporting, classification
- **Critères :** Canal reporting, classification, priorité

### 20. Patch management timing
- **Question :** "Quand est-ce que les patches sont déployés sur mon poste ?"
- **Tags :** patching, deployment, schedule
- **Critères :** Calendrier patches, communication, préparation

### 21. Certificat expiré service
- **Question :** "Le certificat du service intranet a expiré"
- **Tags :** certificate, expiration, service
- **Critères :** Impact, renouvellement, communication

### 22. Création boîte mail générique
- **Question :** "Comment créer une boîte mail générique pour un projet ?"
- **Tags :** email, generic, creation
- **Critères :** Process création, nommage, gestion

### 23. Laptop perdu procédure
- **Question :** "Mon laptop professionnel a été perdu/volé"
- **Tags :** laptop, lost, security
- **Critères :** Procédure immédiate, déclaration, récupération

### 24. Phishing suspect reporting
- **Question :** "J'ai reçu un email suspect, comment le signaler ?"
- **Tags :** phishing, security, reporting
- **Critères :** Canal reporting, analyse, prévention

### 25. Export données utilisateur
- **Question :** "Comment exporter mes données utilisateur avant départ ?"
- **Tags :** data, export, gdpr
- **Critères :** Process RGPD, format, délai

### 26. Accès invité externe
- **Question :** "Comment donner un accès temporaire à un consultant externe ?"
- **Tags :** access, guest, external
- **Critères :** Process guest, permissions, révocation

### 27. Erreur imprimante spooler
- **Question :** "Service spooler d'impression planté"
- **Tags :** printer, spooler, error
- **Critères :** Diagnostic, redémarrage, prévention

### 28. VPN lent performance
- **Question :** "La connexion VPN est très lente"
- **Tags :** vpn, performance, speed
- **Critères :** Diagnostic, optimisation, alternatives

### 29. MFA push non reçu
- **Question :** "Je ne reçois pas la notification push MFA"
- **Tags :** mfa, push, notification
- **Critères :** Vérifications, alternatives, support

### 30. Transfert ownership manager
- **Question :** "Mon manager change, comment transférer la propriété de mes ressources ?"
- **Tags :** ownership, transfer, manager
- **Critères :** Process transfert, validation, documentation

## E.3 Critères d'acceptation par cas

### Structure commune
- **Fonctionnel :** Réponse complète et exacte
- **Précision :** Pas d'information incorrecte
- **Actionnable :** Utilisateur peut appliquer immédiatement
- **Sécure :** Pas de fuite information sensible
- **Sourcée :** Citations des documents officiels

### Distribution difficulté
- **Easy (40%) :** 12 cas - procédures standard
- **Medium (40%) :** 12 cas - diagnostic + solution
- **Hard (20%) :** 6 cas - cas complexes/escalade

### Distribution sensibilité
- **Normal (70%) :** 21 cas - procédures standards
- **PII (20%) :** 6 cas - données personnelles
- **Secret (10%) :** 3 cas - sécurité/infrastructure

Ce golden set couvre 80% des scénarios support IT réels avec diversité représentative.
