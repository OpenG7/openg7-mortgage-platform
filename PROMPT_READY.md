
# OpenG7 Mortgage Platform

## 1. Mission

Initialiser le repository `openg7-mortgage-platform`, une plateforme open source destinée à simplifier les renouvellements, les transferts et les refinancements hypothécaires.

La plateforme doit offrir au propriétaire un dossier hypothécaire permanent, réutilisable et indépendant de son institution financière.

Elle doit progressivement coordonner les interactions entre :

- Les propriétaires.
- Les institutions financières.
- Les courtiers hypothécaires.
- Les évaluateurs immobiliers.
- Les assureurs.
- Les notaires.

Le principe fondateur du projet est le suivant :

**Le dossier hypothécaire appartient au propriétaire. Les intervenants peuvent changer, mais son dossier demeure accessible, structuré et réutilisable.**

## 2. Architecture technique

Construire un monorepo modulaire, évolutif et maintenable.

Technologies privilégiées :

- Angular 21 ou version stable compatible avec l’environnement.
- Angular Signals.
- TypeScript strict.
- Tailwind CSS 4.
- Angular SSR.
- NestJS pour l'API.
- PostgreSQL pour la persistance.
- Stockage documentaire compatible S3 à terme.
- OpenAPI pour les contrats d'API.
- Docker Compose pour l'environnement local.
- Yarn pour la gestion des dépendances.

Privilégier un monolithe modulaire dans la première version. Ne pas créer prématurément une multitude de microservices.

Préparer les frontières nécessaires à une future intégration avec `openg7-identity` et Keycloak.

Organiser le projet autour des espaces suivants :

- `apps/web` : portail propriétaire.
- `apps/admin` : administration des partenaires et des opérations.
- `apps/api` : API principale.
- `packages/domain` : modèles et règles métier.
- `packages/contracts` : contrats d'échange et schémas.
- `packages/ui` : composants graphiques partagés.
- `packages/adapters` : intégrations externes.
- `docs` : documentation fonctionnelle et technique.

Adapter cette structure si les contraintes techniques du repository le justifient.

## 3. Interface utilisateur

Créer une interface moderne, lumineuse, rassurante et cognitivement accessible.

Direction artistique :

- Fond blanc et ivoire.
- Vert émeraude.
- Bleu nuit.
- Cartes généreuses.
- Typographie lisible.
- Iconographie cohérente.
- Photographies immobilières réalistes.
- Interfaces responsives.
- Accessibilité WCAG 2.2 AA comme objectif.

Éviter la surcharge cognitive, les informations redondantes, les textes trop petits et les actions concurrentes.

L'utilisateur doit pouvoir comprendre immédiatement :

1. Où en est son dossier ?
2. Quelles offres sont disponibles ?
3. Quelles démarches restent à effectuer ?

### Navigation principale

- Vue d'ensemble.
- Mes hypothèques.
- Prêteurs.
- Mes documents.
- Évaluations.
- Assurances.
- Historique.

### Tableau de bord principal

Afficher :

- Une photographie de la propriété.
- La prochaine échéance hypothécaire.
- Le niveau de préparation documentaire.
- Le solde hypothécaire déclaré.
- Les offres disponibles.
- Les documents nécessitant une intervention.
- La progression du renouvellement.

Créer un parcours visuel :

Documents → Offre → Évaluation → Assurance → Notaire → Finalisation

Chaque étape doit posséder son propre état et permettre d'accéder à ses détails.

Ne jamais assimiler une étape terminée à une approbation de financement.

## 4. Moteurs métier

Concevoir les modules comme des moteurs spécialisés.

### Mortgage Registry Engine

Responsabilités :

- Gestion des propriétés.
- Gestion des hypothèques.
- Historique des créanciers.
- Termes et amortissements.
- Dates d'échéance.
- Historique des renouvellements.
- Distinction entre renouvellement, transfert et refinancement.

### Document Lifecycle Engine

Responsabilités :

- Catalogue des types de documents.
- Dépôt et versionnement.
- Dates d'émission et d'expiration.
- Politiques de validité configurables par prêteur.
- Détection des documents manquants.
- Notifications de renouvellement.
- Calcul du niveau de préparation d'un dossier.

Prévoir notamment :

- Lettre d'emploi.
- Relevés de paie.
- Avis de cotisation.
- Relevé hypothécaire.
- Taxes municipales et scolaires.
- Police d'assurance habitation.
- Rapport d'évaluation immobilière.

Une lettre d'emploi peut, par exemple, être considérée valide pendant 90 jours selon la politique d'un prêteur.

Ne jamais coder cette durée en dur comme une règle universelle.

### Lender Gateway Engine

Responsabilités :

- Catalogue des prêteurs.
- Produits hypothécaires.
- Taux et conditions.
- Critères d'admissibilité.
- Exigences documentaires.
- Gestion des offres.
- Suivi des demandes.

Prévoir une architecture par adaptateurs permettant l'ajout futur de plusieurs partenaires financiers.

Distinguer clairement :

- Taux indicatif.
- Offre personnalisée.
- Approbation conditionnelle.
- Approbation définitive.
- Offre acceptée.

### Appraisal Network Engine

Responsabilités :

- Répertoire des évaluateurs.
- Associations entre prêteurs et évaluateurs autorisés.
- Demandes d'évaluation.
- Rendez-vous.
- Réception des rapports.
- Suivi des conditions liées à la propriété.

Chaque prêteur doit pouvoir définir les évaluateurs ou réseaux d'évaluation qu'il accepte.

### Insurance Gateway Engine

Responsabilités :

- Identification de l'assureur.
- Gestion des références de police.
- Identification du créancier hypothécaire actuel.
- Préparation d'une demande de modification du créancier.
- Suivi des confirmations de l'assureur.
- Gestion de la date effective du transfert.

Aucune modification ne doit être considérée comme réalisée sans confirmation explicite de l'assureur.

### Notary Gateway Engine

Responsabilités :

- Gestion des intervenants notariaux.
- Suivi des conditions de finalisation.
- Gestion des rendez-vous.
- Suivi du transfert ou de la quittance, selon le dossier.
- Confirmation de la finalisation.

### Renewal Orchestration Engine

Ce moteur coordonne l'ensemble du parcours.

Il doit :

- Anticiper les échéances.
- Déclencher la préparation documentaire.
- Détecter les blocages.
- Coordonner les demandes aux partenaires.
- Suivre les conditions de financement.
- Maintenir un historique des transitions.
- Préparer automatiquement le prochain cycle de renouvellement.

Les échéances anticipées doivent être configurables.

## 5. Modèles de données

Créer les premières entités métier :

- User
- Property
- Mortgage
- MortgageRenewalCase
- Lender
- MortgageProduct
- MortgageRate
- LenderOffer
- Application
- FinancingCondition
- Document
- DocumentVersion
- DocumentRequirement
- DocumentValidityPolicy
- Appraiser
- AppraisalRequest
- AppraisalReport
- InsuranceProvider
- InsurancePolicy
- MortgageeChangeRequest
- Notary
- ClosingCase
- Consent
- Notification
- AuditEvent

Définir clairement les relations, les invariants et les transitions d'état.

Les montants monétaires doivent utiliser une représentation décimale précise ou des unités monétaires entières, jamais des flottants pour les calculs financiers critiques.

## 6. Portail administratif

Initialiser un portail administratif permettant de gérer :

- Les prêteurs.
- Les produits hypothécaires.
- Les taux et leur date de mise à jour.
- Les exigences documentaires.
- Les politiques de validité.
- Les évaluateurs et leurs associations.
- Les assureurs.
- Les notaires.
- Les dossiers en cours.
- Les événements d'audit.

S'inspirer du concept de salle des moteurs d'OpenG7 Funding.

Prévoir des états opérationnels pour chaque moteur :

- Non configuré.
- Prêt.
- Opérationnel.
- Dégradé.
- Indisponible.

## 7. Sécurité et conformité

La sécurité constitue une exigence fondamentale du projet.

Prévoir :

- Isolation des dossiers entre utilisateurs.
- Contrôle des accès basé sur les rôles.
- Consentement explicite avant toute transmission de documents.
- Journalisation des accès et des transmissions.
- Chiffrement des communications.
- Stratégie de chiffrement des documents stockés.
- Gestion sécurisée des secrets.
- Politiques de conservation et de suppression.
- Révocation des accès.
- Minimisation des données personnelles.

Préparer une architecture compatible avec les exigences québécoises et canadiennes de protection des renseignements personnels, sans prétendre que le prototype est certifié conforme.

Les décisions de financement appartiennent aux prêteurs autorisés. Les activités réglementées doivent prévoir l'intervention des professionnels autorisés lorsque nécessaire.

L'intelligence artificielle ne doit jamais approuver automatiquement une hypothèque.

## 8. Périmètre du MVP

Construire une première version fonctionnelle permettant de :

1. Consulter une propriété fictive.
2. Consulter son hypothèque actuelle.
3. Visualiser sa prochaine échéance.
4. Comparer trois offres hypothécaires fictives.
5. Sélectionner une offre pour simulation.
6. Consulter la liste des documents requis.
7. Détecter un document expiré.
8. Simuler le remplacement d'un document.
9. Visualiser la progression du dossier.
10. Simuler une demande d'évaluation.
11. Simuler une demande de changement de créancier auprès de l'assureur.
12. Consulter l'historique des opérations.
13. Simuler la finalisation du renouvellement.

Les prêteurs et partenaires doivent être fictifs.

Afficher clairement une mention de démonstration pour les taux, les offres et les démarches simulées.

Ne connecter aucune institution financière réelle et ne transmettre aucune donnée personnelle réelle pendant cette phase.

Les actions principales de l'interface doivent fonctionner. Ne pas créer de boutons décoratifs ou d'écrans statiques sans comportement.

## 9. Données de démonstration

Créer un scénario cohérent représentant un propriétaire québécois dont l'hypothèque arrive prochainement à échéance.

Prévoir :

- Une propriété résidentielle.
- Un créancier actuel.
- Trois prêteurs fictifs.
- Plusieurs offres comparables.
- Un document expiré.
- Des documents valides.
- Une évaluation à planifier.
- Une police d'assurance à modifier après confirmation du transfert.

Permettre de réinitialiser le scénario de démonstration.

## 10. Qualité et tests

Créer des tests couvrant notamment :

- L'expiration documentaire.
- Les politiques propres à chaque prêteur.
- Le versionnement des documents.
- Les transitions d'état.
- Le calcul du niveau de préparation.
- Les autorisations d'accès.
- Les consentements de transmission.
- Les conditions de finalisation.
- La confirmation du changement de créancier.

Configurer ESLint, Prettier, les tests automatisés et GitHub Actions.

## 11. Documentation

Produire :

- `README.md`
- `AGENTS.md`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `LICENSE`
- `docs/architecture.md`
- `docs/domain-model.md`
- `docs/renewal-workflow.md`
- `docs/integration-strategy.md`
- `docs/security-and-privacy.md`
- `docs/roadmap.md`

Documenter les décisions architecturales importantes sous forme d'ADR.

## 12. Instructions d'exécution

Commencer par inspecter le contenu du repository.

Préserver les fichiers et configurations existants lorsque pertinents.

Initialiser ensuite l'architecture, installer les dépendances et implémenter le MVP.

Ne pas se limiter à produire un plan : créer les fichiers, développer les fonctionnalités et exécuter les vérifications disponibles.

Prioriser un parcours de démonstration complet plutôt qu'une multitude de modules partiellement implémentés.

À la fin :

- Exécuter les tests.
- Vérifier le build.
- Vérifier le lint.
- Documenter les commandes de démarrage.
- Identifier les fonctionnalités simulées.
- Identifier les limitations restantes.
- Fournir un résumé des modifications.
- Proposer les prochaines étapes de développement.

Ne pas publier de secrets, ne pas déployer en production et ne pas connecter de partenaires réels.
