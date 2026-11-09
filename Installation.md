<!-- Generated from README.md; edit the repository source. -->

<div align="center">

# ALWIS

**Écrivez du PHP. Testez votre site. Explorez vos données.**

Tout dans le navigateur, avec un éditeur et une base MariaDB.

[![Validation](https://github.com/Bastian-Noel/ALWIS/actions/workflows/check.yml/badge.svg)](https://github.com/Bastian-Noel/ALWIS/actions/workflows/check.yml)
[![Préversion](https://img.shields.io/badge/statut-pr%C3%A9version-9a6700)](https://github.com/Bastian-Noel/ALWIS/releases)

[Premiers pas](https://github.com/Bastian-Noel/ALWIS/wiki/Premiers-pas) · [Architecture](https://github.com/Bastian-Noel/ALWIS/wiki/Architecture) · [Collaboration](https://github.com/Bastian-Noel/ALWIS/wiki/Collaboration) · [Exemple Campus](https://github.com/Bastian-Noel/ALWIS/wiki/Campus) · [Wiki](https://github.com/Bastian-Noel/ALWIS/wiki)

</div>

![ALWIS : éditeur de code et aperçu réel du Campus des Tilleuls, prêts à tester dans le navigateur.](https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/apps/studio/social-card.png)

## Démarrer

1. Téléchargez le **paquet applicatif ZIP** depuis les [versions publiées](https://github.com/Bastian-Noel/ALWIS/releases).
2. Décompressez-le, puis ouvrez un terminal dans ce dossier.
3. Avec [Node.js 20 ou plus récent](https://nodejs.org/fr) installé, lancez :

   ```sh
   node serve.mjs
   ```

4. Ouvrez **http://127.0.0.1:8080**.
5. Nommez votre projet, choisissez **Exemple scolaire**, puis créez-le.

> [!TIP]
> Aucune installation de PHP ou de MariaDB n’est nécessaire.
> Le [guide illustré](https://github.com/Bastian-Noel/ALWIS/wiki/Premiers-pas) vous accompagne ensuite.

Pour héberger l’édition serveur, voir [Docker et sa configuration](https://github.com/Bastian-Noel/ALWIS/wiki/Serveur-Docker). **Les nouvelles publications restent bloquées tant que l’audit de licences du runtime n’est pas terminé.** Les anciennes versions disponibles ne doivent pas être prises comme preuve de conformité.

## Où aller ?

| Vous voulez… | Ouvrez… |
|---|---|
| Écrire une page et voir le résultat | **Code → Aperçu** |
| Lire ou modifier une table | **Données** |
| Voir les liens entre les tables | **Schéma** |
| Tester avec plusieurs visiteurs | **Sessions** |
| Comprendre une erreur | **Serveur** |

## Garder votre travail

**Enregistrer** conserve votre travail dans ce navigateur.
**Exporter ZIP** crée une copie à garder sur votre ordinateur.

> [!IMPORTANT]
> Effacer les données du navigateur peut effacer vos projets. Gardez un ZIP des projets importants.

## Pour continuer

- [Écrire du code, sauvegarder et ouvrir un dossier du PC](https://github.com/Bastian-Noel/ALWIS/wiki/Editeur-et-sauvegardes)
- [Essayer le Campus avec plusieurs visiteurs](https://github.com/Bastian-Noel/ALWIS/wiki/Campus)
- [Navigateurs et limites](https://github.com/Bastian-Noel/ALWIS/wiki/Compatibilite)
- [Installer les sources et contribuer](https://github.com/Bastian-Noel/ALWIS/wiki/Contribuer)

<details>
<summary><strong>Documentation technique et licences</strong></summary>

[Architecture](https://github.com/Bastian-Noel/ALWIS/wiki/Architecture) · [Performance](https://github.com/Bastian-Noel/ALWIS/wiki/Performance) · [Hébergement](https://github.com/Bastian-Noel/ALWIS/wiki/Publication)

ALWIS utilise notamment PHP, MariaDB, CodeMirror, PHPantom, SuperHTML, TypeScript, SWC et Emmet.
Les licences sont distinctes : **PolyForm Noncommercial** pour les contributions web originales indépendantes identifiées, **CC BY-NC-SA** pour la documentation originale, et **GPLv2 / licences tierces** pour les parties natives et les dépendances. La mention obligatoire d’attribution figure dans [NOTICE.md](https://github.com/Bastian-Noel/ALWIS/blob/1cdbd5e4dd967419785964d35aa407aa4eaadf54/NOTICE.md).
Le [registre des licences](https://github.com/Bastian-Noel/ALWIS/blob/1cdbd5e4dd967419785964d35aa407aa4eaadf54/LICENSE.md), les [notices tierces](https://github.com/Bastian-Noel/ALWIS/blob/1cdbd5e4dd967419785964d35aa407aa4eaadf54/THIRD-PARTY-NOTICES.md), l’[audit](https://github.com/Bastian-Noel/ALWIS/blob/1cdbd5e4dd967419785964d35aa407aa4eaadf54/provenance/licensing-decision.md) et la [cartographie par composant](https://github.com/Bastian-Noel/ALWIS/blob/1cdbd5e4dd967419785964d35aa407aa4eaadf54/provenance/component-license-map.md) détaillent les licences et les limites d’une restriction non commerciale globale.

</details>
