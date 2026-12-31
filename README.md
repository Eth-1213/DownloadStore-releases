# Download Store — Téléchargements

Ce dépôt publie les versions Windows de **Download Store (no admin)**, anciennement **App Installer**.

L’application installe et met à jour des programmes du catalogue [Scoop](https://scoop.sh), dans le dossier de l’utilisateur courant. L’interface est en français, avec deux onglets : **Découvrir** (catégories, rayon « Populaires » et recherche) et **Mes applis** (ouvrir, mettre à jour, désinstaller).

## Télécharger

Pour installer la dernière version :

1. Télécharge [DownloadStore-NoAdmin.exe](https://github.com/Eth-1213/DownloadStore-releases/releases/latest/download/DownloadStore-NoAdmin.exe).
2. Ouvre ce fichier. Il récupère et installe la dernière version publiée.

Lien fixe de cet installateur (il reste le même à chaque publication) :

<https://github.com/Eth-1213/DownloadStore-releases/releases/latest/download/DownloadStore-NoAdmin.exe>

Tu peux aussi ouvrir la page des [versions publiées](https://github.com/Eth-1213/DownloadStore-releases/releases). Chaque version publiée sous le nom Download Store contient :

- `DownloadStore-NoAdmin.exe` : installateur en ligne, qui télécharge l’application ;
- `DownloadStore_<version>_x64-setup.exe` : installateur complet de cette version ;
- `latest.json` : fichier lu par les mises à jour de l’application, et par l’installateur en ligne.

À la première ouverture, l’application prépare le catalogue (Scoop, Git et les rayons). Cette étape demande une connexion Internet et peut prendre quelques minutes. Laisse la fenêtre ouverte jusqu’à la fin.

Download Store cherche ensuite ses propres mises à jour et propose de les installer.

L’application s’appelait auparavant **App Installer**. Les fichiers actuellement publiés utilisent le nom Download Store.

## Licence

Logiciel propriétaire, tous droits réservés. Voir [LICENSE](LICENSE).
