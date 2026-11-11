<!-- Generated from docs/README.md; edit the repository source. -->

# Vos premiers pas avec ALWIS

[Accueil Wiki](https://github.com/Bastian-Noel/ALWIS/wiki) · [Projets et ZIP](https://github.com/Bastian-Noel/ALWIS/wiki/Projets-ZIP-et-dossiers) · [Code](https://github.com/Bastian-Noel/ALWIS/wiki/Editeur-et-sauvegardes) · [SQL et relations](https://github.com/Bastian-Noel/ALWIS/wiki/Bases-SQL-et-relations) · [Campus](https://github.com/Bastian-Noel/ALWIS/wiki/Campus)

## 1. Créer un projet

1. Ouvrez ALWIS. [Besoin de l’installer ?](https://github.com/Bastian-Noel/ALWIS/blob/757093b7c97e72e65bbcc2f6263089d589b69e61/README.md#d%C3%A9marrer)
2. Saisissez un nom, par exemple `Mon-campus`.
3. Choisissez **Exemple scolaire**, puis créez le projet.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-start-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-start.png" alt="Nouvel accueil : créer un projet, importer un ZIP ou ouvrir un dossier du PC.">
</picture>

> [!TIP]
> Le Campus contient déjà des pages et des données. Vous pouvez essayer sans partir de zéro.

## 2. Modifier une page

1. Dans **Code**, cliquez sur un fichier à gauche.
2. Modifiez son contenu.
3. Faites **Ctrl + S**, puis ouvrez **Aperçu**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-code-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-code-light.png" alt="Un fichier PHP et son résultat dans l’aperçu intégré.">
</picture>

| Outil | À quoi sert-il ? |
|---|---|
| **Formater** | Ranger le code et son indentation |
| **Emmet** | Transformer une abréviation en HTML ou CSS |
| **Problèmes** | Lire les erreurs et les corrections proposées |
| **2 espaces / 4 espaces / Tabulations** | Choisir le décalage des lignes |

[Voir les exemples et raccourcis →](https://github.com/Bastian-Noel/ALWIS/wiki/Editeur-et-sauvegardes#%C3%A9crire-plus-vite)

## 3. Explorer les données

1. Ouvrez **Données**.
2. Dépliez la base **school**, puis cliquez sur **students**.
3. Double-cliquez sur une cellule modifiable pour changer sa valeur.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-data-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-data-light.png" alt="Tables de la base school à gauche et lignes de students dans la grille.">
</picture>

| Onglet | Pour faire quoi ? |
|---|---|
| **Données** | Lire et modifier les lignes |
| **Structure** | Ajouter ou modifier une colonne |
| **Requête SQL** | Écrire une requête, par exemple `SELECT * FROM students;` |

Un second clic sur le nom de la base replie sa liste. Les bases **système**, grisées, servent au moteur.

## 4. Comprendre les liens

Ouvrez **Schéma** : chaque bloc est une table, chaque trait représente un lien.

- **Réorganiser** rapproche les tables liées.
- Déplacez une table par son en-tête.
- **Ajouter une colonne dans Données…** ouvre le formulaire complet.

**Exemple :** une note appartient à un élève. Le lien relie la table des notes à celle des élèves.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-schema-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-schema-light.png" alt="Tables du Campus reliées par leurs clés dans l’outil Schéma.">
</picture>

## 5. Essayer plusieurs visiteurs

Dans **Sessions**, ouvrez une page pour **Professeur**, puis pour **Élève**.

![Sessions du Campus : Administration, Professeur, Élève et Parent, avec leurs boutons d’ouverture.](https://raw.githubusercontent.com/wiki/Bastian-Noel/ALWIS/assets/docs/images/alwis-sessions.png)

Les visiteurs partagent le même site et la même base, mais gardent leurs propres cookies et leur identité.

[Essayer une note ou un message →](https://github.com/Bastian-Noel/ALWIS/wiki/Campus)

## 6. Garder une copie

| Action | Résultat |
|---|---|
| **Enregistrer** ou **Ctrl + S** | Tous les brouillons, fichiers et bases sont conservés dans ce navigateur |
| **Exporter ZIP** | Une copie des fichiers et bases est téléchargée sur le PC |

Sur petit écran, retrouvez le ZIP dans le menu du projet, en haut.

> [!IMPORTANT]
> Le ZIP est votre copie transportable. Les sessions des visiteurs ne sont pas incluses.

## Un problème ?

| Ce qui arrive | Quoi faire |
|---|---|
| Du code est souligné | Ouvrez **Problèmes** |
| La page PHP ne fonctionne pas | Ouvrez **Serveur** et lisez le journal |
| Serveur affiche un nombre d’erreurs | Consultez le journal : le compteur revient à zéro, l’historique reste |
| Un fichier a changé ailleurs | Gardez une copie du brouillon avant de recharger |

[Limites connues](https://github.com/Bastian-Noel/ALWIS/wiki/Compatibilite) · [Dossier du PC et ZIP](https://github.com/Bastian-Noel/ALWIS/wiki/Projets-ZIP-et-dossiers) · [Guide SQL détaillé](https://github.com/Bastian-Noel/ALWIS/wiki/Bases-SQL-et-relations)
