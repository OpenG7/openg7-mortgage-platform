![OpenG7 – Frencg Banner](docs/banner-fr.png)

# OpenG7 Mortgage Platform

**Votre propriété. Votre dossier. Votre liberté de choisir.**

Plateforme open source d'orchestration du cycle de vie hypothécaire, conçue pour simplifier les renouvellements, les transferts et les refinancements en coordonnant les propriétaires, les prêteurs, les courtiers, les évaluateurs, les assureurs et les notaires.

> **Statut :** projet en initialisation. Les fonctionnalités, l'architecture et la feuille de route décrites dans ce document représentent la vision cible du projet. Le premier prototype utilisera uniquement des données fictives.

*OpenG7 Mortgage is an open-source platform designed to simplify mortgage renewals, lender transfers, refinancing, and the coordination of mortgage-related documents and services.*

## Pourquoi OpenG7 Mortgage ?

Renouveler une hypothèque ne devrait pas signifier reconstruire un dossier financier à chaque échéance.

Les documents, les demandes de financement, les évaluations et les confirmations d'assurance sont souvent répartis entre plusieurs intervenants. Cette fragmentation crée des démarches répétitives, des délais et une charge administrative pour les propriétaires.

OpenG7 Mortgage propose une approche centrée sur le propriétaire :

- Un dossier hypothécaire permanent, indépendant du prêteur.
- Des documents réutilisables, versionnés et actualisés au besoin.
- Une comparaison transparente des offres et de leurs conditions.
- Un parcours de renouvellement compréhensible et traçable.
- Une coordination entre partenaires, avec le consentement du propriétaire.

**Les institutions financières peuvent changer. Le dossier du propriétaire demeure.**

## Vision

Faire de la mobilité hypothécaire un processus intuitif, sécuritaire et accessible, tout en respectant les responsabilités de chaque intervenant.

La plateforme distingue trois parcours :

| Parcours | Objectif |
| --- | --- |
| Renouvellement | Convenir d'un nouveau terme hypothécaire avec le prêteur actuel. |
| Transfert | Déplacer le financement hypothécaire vers un nouveau prêteur. |
| Refinancement | Modifier le financement existant, notamment son montant ou ses modalités, selon les conditions applicables. |

Les exigences et les étapes varient selon le dossier et les partenaires sélectionnés.

## Expérience utilisateur

Le tableau de bord doit permettre au propriétaire de comprendre rapidement :

- Où en est son dossier ?
- Quelle est la prochaine échéance hypothécaire ?
- Quels documents requièrent son attention ?
- Quelles offres sont disponibles ?
- Quelles conditions restent à satisfaire ?

L'interface privilégie une navigation simple, des états explicites, une typographie lisible et une présentation progressive des informations complexes.

L'accessibilité cognitive fait partie intégrante de la conception : réduire la charge de mémorisation, limiter les changements de contexte et rendre chaque action clairement identifiable.

## Parcours hypothécaire

```mermaid
flowchart TD
    A["Dossier hypothécaire permanent"] --> B["Préparation documentaire"]
    B --> C["Comparaison des offres"]
    C --> D["Demande au prêteur sélectionné"]
    D --> E{"Décision du prêteur"}
    E -->|"Conditions à satisfaire"| F["Évaluation et autres conditions"]
    F --> E
    E -->|"Refus ou retrait"| C
    E -->|"Approbation définitive"| G["Coordination de la finalisation"]
    G --> H["Assurance et démarches notariales, si requises"]
    H --> I{"Confirmations reçues"}
    I -->|"En attente"| H
    I -->|"Confirmées"| J["Dossier finalisé"]
    J --> K["Prochain cycle de renouvellement"]
    K --> A
```

Le parcours est adaptable aux exigences réelles du prêteur et à la nature du financement. Les décisions des partenaires restent distinctes des états internes de préparation.

### Dossier documentaire vivant

Le moteur documentaire gère notamment :

| Document | Gestion prévue |
| --- | --- |
| Lettre d'emploi | Validité définie par le prêteur, par exemple 90 jours. |
| Relevés de paie | Actualisation selon la période exigée. |
| Avis de cotisation | Vérification de l'année et des versions requises. |
| Relevé hypothécaire | Suivi du solde déclaré et de l'échéance. |
| Taxes municipales et scolaires | Mise à jour selon la période applicable. |
| Assurance habitation | Suivi de la police et des confirmations. |
| Rapport d'évaluation | Vérification de son acceptabilité pour le prêteur concerné. |

Aucune durée de validité n'est universelle. Les règles doivent être configurables par prêteur et par type de document.

Le propriétaire est informé lorsqu'une pièce doit être renouvelée, sans devoir reconstruire l'intégralité de son dossier.

## Les moteurs métier

| Moteur | Responsabilité |
| --- | --- |
| **Mortgage Registry** | Propriétés, hypothèques, créanciers, échéances et historique. |
| **Document Lifecycle** | Documents, versions, exigences, expiration et niveau de préparation. |
| **Lender Gateway** | Catalogue des partenaires, produits, offres et demandes. |
| **Rate Intelligence** | Présentation et comparaison des taux, modalités et frais datés. |
| **Appraisal Network** | Évaluateurs acceptés par les prêteurs et demandes d'évaluation. |
| **Insurance Gateway** | Demandes de mise à jour du créancier et confirmation de l'assureur. |
| **Notary Gateway** | Coordination des démarches notariales et suivi des confirmations. |
| **Renewal Orchestration** | Pilotage du parcours, conditions, notifications et transitions. |
| **Audit & Consent** | Traçabilité, consentements et contrôle des échanges. |

### Réseau d'évaluateurs

Chaque prêteur participant peut définir ses propres critères d'acceptation des évaluateurs, les réseaux avec lesquels il travaille et les exigences relatives aux rapports.

Un rapport existant ne sera pas présumé acceptable par un nouveau prêteur.

### Coordination des assurances

Lors d'un transfert, la plateforme prépare et suit la demande de mise à jour du créancier hypothécaire auprès de l'assureur.

La modification n'est considérée comme effective qu'après réception de la confirmation de l'assureur et coordination de la date applicable. La plateforme ne doit pas modifier unilatéralement une police ni interrompre la couverture existante.

## Architecture cible

La première version privilégie un **monolithe modulaire**, avec des frontières métier explicites et des adaptateurs de partenaires interchangeables.

```mermaid
flowchart TB
    W["Portail propriétaire — Angular"]
    A["Portail administratif — Angular"]
    W --> API["API — NestJS"]
    A --> API
    API --> O["Orchestration des renouvellements"]
    O --> R["Registre hypothécaire"]
    O --> D["Cycle de vie documentaire"]
    O --> L["Offres et demandes"]
    O --> C["Coordination des partenaires"]
    R --> DB[("PostgreSQL")]
    D --> DB
    D --> S[("Stockage documentaire S3")]
    L --> DB
    C --> AD["Adaptateurs externes"]
    AD --> P["Prêteurs"]
    AD --> E["Évaluateurs"]
    AD --> I["Assureurs"]
    AD --> N["Notaires"]
    X["Identité, autorisations, consentements et audit"] -.-> API
    X -.-> O
```

Les intégrations externes seront introduites progressivement. Les adaptateurs fictifs du MVP permettront de tester le parcours sans transmettre de données à des partenaires réels.

### Technologies envisagées

| Couche | Technologie |
| --- | --- |
| Frontend | Angular, Signals, TypeScript strict, Tailwind CSS |
| Rendu | Angular SSR, selon les besoins |
| Backend | NestJS |
| Persistance | PostgreSQL |
| Stockage documentaire | Compatible S3 |
| Contrats | OpenAPI et schémas TypeScript |
| Identité | Intégration future à OpenG7 Identity / Keycloak |
| Environnement local | Docker Compose, Yarn |
| Qualité | ESLint, Prettier, tests automatisés, GitHub Actions |

Les versions exactes et les dépendances seront confirmées au moment de l'initialisation technique.

### Organisation proposée du monorepo

```text
openg7-mortgage-platform/
├── apps/
│   ├── web/                 # Portail propriétaire
│   ├── admin/               # Administration
│   └── api/                 # API principale
├── packages/
│   ├── domain/              # Entités et règles métier
│   ├── contracts/           # Contrats et schémas d'échange
│   ├── ui/                  # Composants partagés
│   └── adapters/            # Adaptateurs de partenaires
├── docs/                    # Architecture et décisions
├── README.md
└── AGENTS.md
```

Cette arborescence est indicative tant que le socle du monorepo n'est pas initialisé.

## Première version — MVP

- [ ] Consulter une propriété et une hypothèque fictives.
- [ ] Afficher l'échéance et la préparation du dossier.
- [ ] Gérer les documents et leurs versions.
- [ ] Détecter les pièces manquantes ou expirées.
- [ ] Comparer trois offres fictives.
- [ ] Simuler une demande de financement et ses conditions.
- [ ] Simuler une demande d'évaluation immobilière.
- [ ] Simuler une demande de changement de créancier auprès de l'assureur.
- [ ] Afficher les démarches de finalisation et leur état.
- [ ] Consulter l'historique des actions.
- [ ] Réinitialiser le scénario de démonstration.

Les taux et les décisions présentés dans le MVP seront fictifs. Un taux indicatif, une offre personnalisée, une approbation conditionnelle et une approbation définitive constituent des états différents.

## Développement local

Le repository est en phase d'initialisation. Les commandes d'installation, les variables d'environnement, les migrations et les scripts de démarrage seront documentés une fois le socle généré et testé.

Avant toute utilisation locale, le développeur devra disposer d'un environnement Node.js compatible avec les dépendances du projet, de Yarn et de Docker si les services locaux en dépendent.

Ne pas utiliser de documents financiers réels, d'identifiants bancaires ou de secrets de production dans les environnements de démonstration.

## Sécurité et confiance

La confiance constitue une exigence de conception, et non une fonctionnalité facultative.

Principes :

- Isolation des données par propriétaire et contrôle des autorisations.
- Consentement explicite, traçable et limité à chaque transmission.
- Chiffrement des communications et stratégie de chiffrement du stockage.
- Accès aux documents limité aux intervenants autorisés.
- Historique des accès, des confirmations et des transitions de dossier.
- Minimisation des données et politiques de conservation.
- Révocation des accès futurs et processus de suppression, selon les obligations applicables.
- Secrets exclus du contrôle de version.
- Absence de décisions automatisées d'approbation hypothécaire par l'IA.

L'intelligence artificielle pourra assister la préparation documentaire et la compréhension du parcours. Les décisions financières, les validations d'évaluation, les confirmations d'assurance et les démarches notariales resteront sous la responsabilité des intervenants habilités.

## Cadre d'utilisation

OpenG7 Mortgage est un projet logiciel en développement. Le prototype n'est ni un prêteur, ni un assureur, ni un service de courtage hypothécaire opérationnel.

Les fonctionnalités impliquant une activité réglementée devront être validées avec les professionnels et partenaires autorisés avant leur mise en service. La conformité aux obligations applicables au Québec et au Canada, ainsi que la sécurité, devront faire l'objet d'une évaluation dédiée avant tout traitement de données financières réelles.

Les offres fictives ne constituent pas des offres de financement.

## Feuille de route

| Phase | Objectif |
| --- | --- |
| 1 — Fondation | Monorepo, modèles métier, interface, documents et scénario fictif. |
| 2 — Orchestration | Parcours configurables, politiques documentaires, conditions et audit. |
| 3 — Partenariats | Adaptateurs de prêteurs, évaluateurs, assureurs et notaires, sous réserve d'ententes. |
| 4 — Intelligence | Assistance documentaire, anticipation des besoins et analyse transparente des offres. |
| 5 — Résilience | Extension du cycle de vie hypothécaire, accessibilité et interopérabilité. |

## Écosystème OpenG7

OpenG7 Mortgage s'inscrit dans une vision plus large de résilience économique et de coopération numérique.

Le projet est conçu pour pouvoir collaborer avec les services d'identité, d'intelligence artificielle et de sécurité de l'écosystème OpenG7 au fur et à mesure de leur disponibilité.

## Contributions

Les contributions sont les bienvenues une fois les conventions de développement établies.

Domaines de contribution recherchés :

- Développement Angular et TypeScript.
- Architecture de systèmes financiers.
- Sécurité et protection des renseignements personnels.
- Accessibilité numérique et cognitive.
- Gestion documentaire.
- Interopérabilité et intégration de partenaires.
- Tests automatisés et qualité logicielle.

Les informations sensibles et les signalements de sécurité ne doivent pas être publiés dans les issues publiques.

## Licence

Licence open source envisagée : Apache License 2.0. La licence effectivement applicable sera celle indiquée dans le fichier `LICENSE` du repository, après sa mise en place.

---

**OpenG7 Mortgage Platform — Simplifier la mobilité hypothécaire et renforcer la résilience financière des ménages.**
