<!-- Generated from README.md; edit the repository source. -->

<div align="center">

# ALWIS

**Écrivez du PHP. Testez votre site. Explorez vos données.**

Tout dans le navigateur, avec un éditeur et une base MariaDB.

[![Validation](https://github.com/Bastian-Noel/ALWIS/actions/workflows/check.yml/badge.svg)](https://github.com/Bastian-Noel/ALWIS/actions/workflows/check.yml)
[![Préversion](https://img.shields.io/badge/statut-pr%C3%A9version-9a6700)](https://github.com/Bastian-Noel/ALWIS/releases)

[Wiki](https://github.com/Bastian-Noel/ALWIS/wiki) · [Premiers pas](#démarrer) · [Guide illustré](https://github.com/Bastian-Noel/ALWIS/wiki/Premiers-pas) · [Exemple Campus](https://github.com/Bastian-Noel/ALWIS/wiki/Campus)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-code-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-code-light.png" alt="Code PHP à gauche et aperçu du site Campus à droite dans ALWIS.">
</picture>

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

## Où aller ?

| Vous voulez… | Ouvrez… |
|---|---|
| Écrire une page et voir le résultat | **Code → Aperçu** |
| Lire ou modifier une table | **Données** |
| Voir les liens entre les tables | **Schéma** |
| Tester avec plusieurs visiteurs | **Sessions** |
| Comprendre une erreur | **Serveur** |

## Garder votre travail

**Sauvegarder le projet** conserve votre travail dans ce navigateur.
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
Les notices se trouvent dans `provenance/` et dans le fichier `THIRD-PARTY.txt` du paquet.
Aucune licence globale n’a été choisie pour le projet.

</details>
