<!-- Generated from CONTRIBUTING.md; edit the repository source. -->

# Développer ALWIS

[← Accueil](https://github.com/Bastian-Noel/ALWIS/blob/adec99bd84da83601f82d693ed076cc5241fb8c8/README.md) · [Architecture](https://github.com/Bastian-Noel/ALWIS/wiki/Architecture) · [Hébergement](https://github.com/Bastian-Noel/ALWIS/wiki/Publication)

## 1. Préparer les outils

| Outil | Version / condition |
|---|---|
| Node.js | 24 ou plus récent, avec npm |
| Python | 3.12 ou plus récent |
| GitHub CLI (`gh`) | Connecté à un compte GitHub |

## 2. Lancer le projet

```sh
git clone https://github.com/Bastian-Noel/ALWIS.git
cd ALWIS
npm ci
npm run editor:build
node scripts/serve-studio.mjs
```

Ouvrez **http://127.0.0.1:8080**.
Le moteur natif historique n'est plus disponible sur GitHub. La CI des **contrats source** est indépendante du moteur. Pour exécuter les tests navigateur PHP/SQL, il faut un WASM obtenu depuis une source autorisée et vérifier son empreinte ; consulter le [plan de parité](https://github.com/Bastian-Noel/ALWIS/wiki/Parite-PHP).

## 3. Vérifier une modification

```sh
npm test
python3 -m unittest discover -s tests/wiki -v
python3 scripts/build-wiki.py --output build-work/wiki-preview
# Une fois le runtime WASM autorisé disponible :
# node scripts/package-studio.mjs
# node tests/browser/site-package.mjs
```

Ajoutez les parcours concernés :

| Changement | Test navigateur |
|---|---|
| Éditeur et complétion | `tests/browser/editor-intelligence.mjs` |
| Code, données, schéma, sessions | `tests/browser/alwis-workbench.mjs` |
| Dossier local et simplicité de l’interface | `tests/browser/ide-usability.mjs` |
| Accessibilité | `tests/browser/alwis-accessibility.mjs` |
| Clavier, focus et maintien d’Alt | `tests/browser/keyboard.mjs` |
| Accueil, projets récents et import ZIP | `tests/browser/launcher.mjs` |

Les tests navigateur nécessitent Playwright et ses navigateurs. La [CI](https://github.com/Bastian-Noel/ALWIS/blob/adec99bd84da83601f82d693ed076cc5241fb8c8/.github/workflows/check.yml) décrit leur installation.

## Repères

- Travaillez sur une branche dédiée et ouvrez une pull request sur `main`. Conservez les tests et les contrôles de licences obligatoires.
- Suivez le [registre de provenance](https://github.com/Bastian-Noel/ALWIS/blob/adec99bd84da83601f82d693ed076cc5241fb8c8/provenance/README.md) et consignez toute copie ou adaptation dans `provenance/reuse-ledger.csv`.
- Gardez les licences de chaque composant et vérifiez les notices dans chaque artefact distribué ; le `THIRD-PARTY.txt` de l'éditeur ne couvre pas automatiquement le moteur natif.
- Consultez [`LICENSE.md`](https://github.com/Bastian-Noel/ALWIS/blob/adec99bd84da83601f82d693ed076cc5241fb8c8/LICENSE.md), les [notices tierces](https://github.com/Bastian-Noel/ALWIS/blob/adec99bd84da83601f82d693ed076cc5241fb8c8/THIRD-PARTY-NOTICES.md), l'[audit des licences](https://github.com/Bastian-Noel/ALWIS/blob/adec99bd84da83601f82d693ed076cc5241fb8c8/provenance/licensing-decision.md) et la [cartographie par composant](https://github.com/Bastian-Noel/ALWIS/blob/adec99bd84da83601f82d693ed076cc5241fb8c8/provenance/component-license-map.md) avant toute redistribution. La publication reste bloquée tant que le statut de licence n'est pas `ready`.
- Ne versionnez pas `build-work/`, `sources/`, `upstream/` ou `node_modules/`.
- Une validation locale ne prouve pas qu’une version publiée contient la modification.

<details>
<summary>Modifier le moteur PHP / MariaDB</summary>

1. Suivez la [recette native](https://github.com/Bastian-Noel/ALWIS/blob/adec99bd84da83601f82d693ed076cc5241fb8c8/engine/native/build/README.md).
2. Recompilez et validez le moteur modifié.
3. Après le commit de ses sources, préparez la distribution :

   ```sh
   python3 scripts/manifest-native-build.py
   ```

Les fichiers et empreintes sont générés dans `build-work/native-distribution/`.
Les preuves de validation doivent correspondre au WASM exact. Ne changez pas les empreintes pour contourner une vérification.

</details>

## Publier la documentation

Le [wiki GitHub](https://github.com/Bastian-Noel/ALWIS/wiki) suit automatiquement les modifications sur `main` : [configuration et vérification](https://github.com/Bastian-Noel/ALWIS/wiki/Publication-du-wiki).
