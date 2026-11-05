<!-- Generated from docs/server-deployment.md; edit the repository source. -->

# Édition serveur ALWIS

[Voir le paquet sur GitHub](https://github.com/Bastian-Noel/ALWIS/pkgs/container/alwis-server) · [Configurer et lancer avec Docker Compose](https://github.com/Bastian-Noel/ALWIS/wiki/Publication)

L’édition serveur distribue la même interface ALWIS derrière un conteneur Node.js et ajoute `/admin/server` pour configurer l’instance. Le tag `latest` suit la dernière publication du conteneur ; les tags numérotés permettent de rester sur une version précise.

Le conteneur ne lance pas PHP ni MariaDB : ces moteurs, ainsi que les projets et leurs fichiers, restent dans le navigateur. SQLite conserve uniquement les réglages de l’instance. Le partage collaboratif en direct n’est pas encore inclus ; son périmètre est décrit dans la [spécification P2P](https://github.com/Bastian-Noel/ALWIS/wiki/Collaboration-P2P).

Les paramètres Compose, variables d’environnement, secret administrateur, reverse proxy, mises à jour et sauvegarde sont regroupés dans le [guide Hébergement et publication](https://github.com/Bastian-Noel/ALWIS/wiki/Publication).
