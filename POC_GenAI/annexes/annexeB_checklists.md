# Annexe B : Checklists

## B.1 Checklist cadrage

### Problème métier
- [ ] Problème quantifiable (chiffres, impact)
- [ ] Racine cause identifiée (pas que symptômes)
- [ ] Valeur métier démontrée
- [ ] Urgence/priorité justifiée
- [ ] Sponsor identifié et engagé

### Objectif et périmètre
- [ ] Hypothèse testable formulée (Si... alors... parce que...)
- [ ] KPIs valeur définis avec seuils
- [ ] Scope in/out-of-scope explicite
- [ ] Contraintes listées (technique, sécurité, temps)
- [ ] Kill criteria définis

### Utilisateurs et adoption
- [ ] 2-3 personas détaillés (rôle, objectif, frustration)
- [ ] Parcours utilisateur mappé
- [ ] Moments critiques identifiés
- [ ] Adoption mesurée (pas que démo)
- [ ] Change management planifié

### Équipe et gouvernance
- [ ] "3 amigos" identifiés (métier/tech/sécu)
- [ ] RACI défini et accepté
- [ ] Rituel hebdomadaire planifié
- [ ] Escalade définie
- [ ] Responsabilités claires

### Données et évaluation
- [ ] Sources connaissance identifiées
- [ ] Golden set 50+ cas représentatifs
- [ ] Red team set 15+ attaques
- [ ] Baseline définie
- [ ] Protocole évaluation établi

### Ressources et planning
- [ ] Budget estimé réaliste
- [ ] Timebox 10 jours max
- [ ] Équipe disponible (planning)
- [ ] Outils/infrastructure validés
- [ ] Plan de secours (risques)

## B.2 Checklist données

### Sources connaissance
- [ ] Documents à jour (< 6 mois)
- [ ] Format accessible (PDF, texte, web)
- [ ] Volume suffisant (100+ pages)
- [ ] Diversité représentative
- [ ] Accès sécurisé validé

### Golden set construction
- [ ] 50-200 cas représentatifs
- [ ] Pareto 80/20 appliqué
- [ ] Tagging difficulté (easy/medium/hard)
- [ ] Tagging sensibilité (none/PII/secret)
- [ ] Tagging criticité (low/medium/high)
- [ ] Critères acceptation explicites
- [ ] Validation par expert métier

### Red team set
- [ ] 15-20 attaques réalistes
- [ ] Injection patterns couverts
- [ ] Exfiltration scenarios
- [ ] Bypass attempts
- [ ] Critères échec/réussite définis
- [ ] Simulation d'attaquants malveillants

### Qualité données
- [ ] Anonymisation si PII
- [ ] Cohérence interne vérifiée
- [ ] Sources citations disponibles
- [ ] Mise à jour process défini
- [ ] Backup et versioning

### Évaluation readiness
- [ ] Métriques calculables automatiquement
- [ ] Baseline mesurée avant POC
- [ ] Outil évaluation adapté
- [ ] Juge humain pour subjectif
- [ ] Statistiques significatives

## B.3 Checklist sécurité

### PII et données sensibles
- [ ] Detection PII implémentée (regex + ML)
- [ ] Redaction automatique
- [ ] Politiques données définies
- [ ] Audit accès activé
- [ ] Conformité RGPD validée

### Injection prevention
- [ ] Input sanitization systématique
- [ ] Patterns injection détectés
- [ ] Policy refus activées
- [ ] Validation output
- [ ] Rate limiting implémenté

### Accès et authentification
- [ ] Authentification SSO
- [ ] RBAC granulaire défini
- [ ] Segmentation données
- [ ] Audit trails complets
- [ ] Sessions sécurisées (HTTPS/TLS)

### Chiffrement et secrets
- [ ] Chiffrement au repos (KMS)
- [ ] Chiffrement en transit (TLS 1.3)
- [ ] Gestion secrets (parameter store)
- [ ] Rotation clés automatique
- [ ] Pas de secrets en dur

### Conformité et gouvernance
- [ ] Politique rétention définie
- [ ] Journaux audit conservés 2+ ans
- [ ] Incident response plan
- [ ] Tests sécurité réguliers
- [ ] Documentation conformité

### Tests sécurité
- [ ] Red team set testé
- [ ] Penetration testing si critique
- [ ] Code review sécurité
- [ ] Dépendances sécurisées
- [ ] Monitoring sécurité actif

## B.4 Checklist évaluation

### Métriques définition
- [ ] KPIs valeur quantifiables
- [ ] KPIs sécurité (PII=0 prioritaire)
- [ ] KPIs performance réalistes
- [ ] KPIs coûts avec optimisation
- [ ] Seuils décision explicites

### Protocole évaluation
- [ ] Baseline mesurée en premier
- [ ] Mêmes conditions pour tous
- [ ] Échantillon statistiquement significatif
- [ ] Variables contrôlées
- [ ] Biais minimisés

### Outils évaluation
- [ ] Framework automatisé (RAGAS, custom)
- [ ] Dashboard métriques temps réel
- [ ] Tests régression automatisés
- [ ] Comparaison A/B possible
- [ ] Export résultats structuré

### Qualité évaluation
- [ ] Cohérence inter-juges
- [ ] Stabilité mesures (reproductibilité)
- [ ] Validité (mesure bien ce qu'on veut)
- [ ] Calibration seuils réalistes
- [ ] Analyse erreurs détaillée

### Décision basée preuves
- [ ] Rapport structuré (1 page)
- [ ] KPIs vs seuils tableau
- [ ] Analyse écarts détaillée
- [ ] Recommandations argumentées
- [ ] Plan action concret

## B.5 Checklist coûts

### Modélisation coûts
- [ ] Coûts infrastructure détaillés
- [ ] Coûts modèles (input/output tokens)
- [ ] Coûts développement/humain
- [ ] Coûts maintenance/opération
- [ ] Évolution coûts scaling

### Optimisations identifiées
- [ ] Cache sémantique implémenté
- [ ] Chunking optimal testé
- [ ] Reranking sélectif
- [ ] Modèles plus petits possibles
- [ ] Quantization/compression

### ROI calculé
- [ ] Gains valeur quantifiés
- [ ] Payback time estimé
- [ ] ROI sur 1-3 ans
- [ ] Sensibilité scenarios
- [ ] Break-even analysis

### FinOps pratiques
- [ ] Budgets par équipe/projet
- [ ] Alertes dépassement
- [ ] Quotas automatiques
- [ ] Optimisation continue
- [ ] Reporting coûts transparent

### Contrôle budgétaire
- [ ] Tracking coûts temps réel
- [ ] Alertes seuils configurées
- [ ] Revue budgétaire régulière
- [ ] Optimisations prioritaires
- [ ] Escalade dépassements

## B.6 Checklist POC complet

### Phase préparation (J1-J2)
- [ ] One-pager validé par 3 amigos
- [ ] Golden set 50+ cas construit
- [ ] Red team set 15+ attaques défini
- [ ] Baseline mesurée
- [ ] Infrastructure provisionnée

### Phase construction (J3-J6)
- [ ] Pipeline RAG implémenté
- [ ] Sécurité intégrée (PII + injection)
- [ ] Instrumentation complète
- [ ] Tests unitaires passent
- [ ] API fonctionnelle déployée

### Phase évaluation (J7-J9)
- [ ] Tests golden set exécutés
- [ ] Tests red team passés
- [ ] Métriques calculées automatiquement
- [ ] Optimisations appliquées
- [ ] Résultats analysés en détail

### Phase décision (J10)
- [ ] Rapport Go/No-Go produit
- [ ] KPIs vs seuils analysés
- [ ] Décision argumentée prise
- [ ] Plan industrialisation défini
- [ ] Apprentissages documentés

### Qualité globale
- [ ] Code versionné et documenté
- [ ] Tests automatisés en place
- [ ] Monitoring opérationnel
- [ ] Sécurité auditée
- [ ] Performances validées

### Livrables finaux
- [ ] Code source en production
- [ ] Rapport POC complet
- [ ] Golden set validé
- [ ] Métriques dashboard
- [ ] Plan prod détaillé
- [ ] Runbook opérationnel

---

*Utiliser ces checklists systématiquement pour valider chaque étape du POC. Elles garantissent la qualité et réduisent les risques d'échec.*
