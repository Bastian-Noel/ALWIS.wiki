# Bienvenue dans ALWIS

**Écrivez du code, lancez votre site et travaillez avec vos données dans le navigateur.**

[Ouvrir le studio](https://studio.mmi.place/) · [Installer ALWIS](https://github.com/Bastian-Noel/ALWIS/wiki/Installation) · [Télécharger une version](https://github.com/Bastian-Noel/ALWIS/releases)

| Créer ou importer un projet | Écrire et prévisualiser | Explorer SQL et les tables | Tester plusieurs visiteurs |
|---|---|---|---|
| ![Accueil : projet, ZIP ou dossier local.](https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-start.png) | ![Éditeur de code et aperçu du site.](https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-code-light.png) | ![Base, tables et grille de données.](https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-data-light.png) | ![Sessions de démonstration du Campus.](https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-sessions.png) |
| [Projets, ZIP et dossiers PC](https://github.com/Bastian-Noel/ALWIS/wiki/Projets-ZIP-et-dossiers) | [Code, formatage et complétion](https://github.com/Bastian-Noel/ALWIS/wiki/Editeur-et-sauvegardes) | [Bases, requêtes SQL et relations](https://github.com/Bastian-Noel/ALWIS/wiki/Bases-SQL-et-relations) | [Exemple Campus](https://github.com/Bastian-Noel/ALWIS/wiki/Campus) |

## Trouver rapidement un guide

| Vous voulez… | Ouvrez… |
|---|---|
| Découvrir l’interface en quelques étapes | [Premiers pas illustrés](https://github.com/Bastian-Noel/ALWIS/wiki/Premiers-pas) |
| Relier des clés et visualiser le schéma | [Guide SQL et relations](https://github.com/Bastian-Noel/ALWIS/wiki/Bases-SQL-et-relations) · [Capture du schéma](https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-schema-light.png) |
| Enregistrer dans le navigateur ou exporter en ZIP | [Sauvegarder et transporter un projet](https://github.com/Bastian-Noel/ALWIS/wiki/Projets-ZIP-et-dossiers) |
| Héberger l’édition serveur avec Compose | [Configuration, variables et commandes](https://github.com/Bastian-Noel/ALWIS/wiki/Publication) · [Rôle et limites du conteneur](https://github.com/Bastian-Noel/ALWIS/wiki/Serveur-Docker) |
| Comprendre les mesures mémoire | [Vue graphique](https://github.com/Bastian-Noel/ALWIS/wiki/Performance) · [Rapport complet](https://github.com/Bastian-Noel/ALWIS/wiki/Mesures-memoire-detaillees) |

## Le fonctionnement en un coup d’œil

```mermaid
flowchart LR
  P[Projet dans le navigateur] --> C[Éditeur]
  C --> A[Aperçu du site]
  A --> PHP[PHP WebAssembly]
  PHP -->|si le projet utilise SQL| DB[MariaDB WebAssembly]
  DB --> O[Données · SQL · Schéma]
  P --> S[Sauvegarde navigateur]
  S --> Z[Export ZIP]
```

**Les projets restent dans le navigateur.** Le conteneur Docker sert l’interface ; il n’héberge pas les projets ni le moteur SQL.

## Aide et guides avancés

[Compatibilité](https://github.com/Bastian-Noel/ALWIS/wiki/Compatibilite) · [Mémoire en bref](https://github.com/Bastian-Noel/ALWIS/wiki/Performance) · [Architecture](https://github.com/Bastian-Noel/ALWIS/wiki/Architecture) · [Signaler un problème](https://github.com/Bastian-Noel/ALWIS/issues)
