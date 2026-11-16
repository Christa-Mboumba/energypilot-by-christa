# EnergyPilot by Christa

**Prototype interactif de pilotage énergétique des bâtiments** - Projet personnel, 2026.

🌐 **Site :** https://energypilot-by-christa.netlify.app/

## Présentation

EnergyPilot est un démonstrateur web de suivi énergétique multisite, conçu pour illustrer un parcours métier : **collecter, fiabiliser, analyser, agir**. Il présente un site vitrine et une application de démonstration avec des données **fictives**.

Ce projet vise deux publics :
- **Recruteurs** : démonstration de compétences en Energy Management, analyse de données, conception fonctionnelle et suivi de performance.
- **Collectivités et gestionnaires immobiliers** : exploration d'une approche de supervision énergétique de patrimoine.

## Fonctionnalités illustrées

- Suivi des consommations d'électricité, d'eau, de gaz et de chaleur
- Référentiel de bâtiments, compteurs et PDL
- Historique mensuel, graphiques et courbes de charge simulées
- Complétude et qualité des données
- Indicateurs de performance et émissions de CO2e estimées
- Alertes et plan d'action de démonstration
- Exports et saisies fictives

## Structure

```text
.
├── index.html        # Site vitrine et portfolio
├── styles.css        # Mise en forme responsive
├── script.js         # Navigation et aperçu graphique
├── demo/
│   └── index.html    # Démonstrateur autonome EnergyPilot V16
├── netlify.toml      # Configuration de déploiement statique
└── README.md
```

## Tester localement

Ouvrir `index.html` dans un navigateur, ou démarrer un serveur statique :

```bash
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000/. La démo est accessible à `/demo/`.

## Publier sur Netlify depuis GitHub

1. Créer un dépôt GitHub privé nommé `energypilot-by-christa`.
2. Importer les fichiers à la racine du dépôt, y compris le dossier `demo`.
3. Dans Netlify, relier le dépôt GitHub au **site existant** `energypilot-by-christa` (ne pas créer un second site si l'on souhaite conserver l'URL).
4. Configurer la publication à la racine du dépôt (`.`), sans commande de build.
5. Vérifier la page d'accueil, le menu mobile et l'ouverture de `/demo/` après déploiement.

## Limites importantes

- **Prototype**, pas application de production : aucune base de données centralisée, aucune authentification serveur, aucun contrôle d'accès effectif par bâtiment.
- Les données, les bâtiments illustratifs et les indicateurs de la démonstration sont fictifs ; ne pas utiliser les résultats pour des décisions opérationnelles.
- Certains paramètres ou actions sont conservés localement dans le navigateur, et ne sont pas synchronisés entre utilisateurs.
- Les facteurs d'émission présentés dans la démo sont illustratifs et doivent être vérifiés avant usage professionnel.
- Projet indépendant, **sans affiliation ni validation** par la Ville de Coulommiers, Pierre & Vacances ou Deepki.

## Feuille de route

- Tests fonctionnels et d'accessibilité multi-appareils
- Base de données et authentification
- Gestion des habilitations par bâtiment
- Connecteurs de collecte, traçabilité des sources et règles de qualité
- Analyses normalisées, alertes métier et suivi des économies vérifiées

## Droits d'utilisation

Projet personnel. **Aucune licence open source n'est accordée pour l'instant.** Contacter l'autrice avant toute réutilisation du code.
