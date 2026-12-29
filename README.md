# Custom Crosshair

Viseur (crosshair) personnalisable pour Windows. Il s'affiche par-dessus vos jeux, laisse
passer les clics et reste toujours au premier plan, sans toucher aux fichiers du jeu.

Ce dépôt contient uniquement les versions publiées de l'application (fichier `.exe`).

## Télécharger

**[Télécharger la dernière version](https://github.com/Joris-HURTEL/Custom-Crosshair/releases/latest/download/Custom-Crosshair.exe)**

Les versions précédentes et les nouveautés de chaque version sont sur la page
[Releases](https://github.com/Joris-HURTEL/Custom-Crosshair/releases).

## Installation

Il n'y a rien à installer : placez `Custom-Crosshair.exe` où vous voulez (par exemple dans
`Documents`) et lancez-le.

Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur », car
l'application n'est pas signée. Cliquez sur **Informations complémentaires**, puis sur
**Exécuter quand même**.

Configuration : Windows 10 ou 11, 64 bits.

## Utilisation

1. Lancez l'application : le viseur apparaît au centre de l'écran et la fenêtre de réglages s'ouvre.
2. Choisissez la forme, la couleur, la taille, l'épaisseur, l'écart et le contour. Le viseur
   change en direct.
3. Fermez la fenêtre : le viseur reste affiché. L'icône près de l'horloge permet de rouvrir les
   réglages ou de quitter. Double-cliquer à nouveau sur le fichier de l'application rouvre aussi
   la fenêtre de réglages, au premier plan.

### Raccourcis

| Touche | Action |
|---|---|
| **F8** | Afficher / masquer le viseur |
| **F9** | Passer au profil suivant |
| Au choix, dans **Options** | Viser : affiche la variante en visée du profil |
| Au choix, dans **Profils** | Afficher directement ce profil |

### Ce que vous pouvez faire

- **Profils** : gardez plusieurs viseurs (un par jeu, par exemple) et passez de l'un à l'autre avec F9,
  ou donnez à chacun sa touche (celle de l'arme dans le jeu, par exemple).
- **Viseur en visée** : chaque profil peut montrer un autre viseur pendant que vous visez : le même en
  plus petit (créé tout seul), un viseur à part, ou rien du tout. Choisissez d'abord la touche pour viser.
- **Viseur dessiné à la main** : la forme « Perso » permet de dessiner votre viseur pixel par pixel.
- **Couleurs animées** : arc-en-ciel, liste de couleurs, ou couleur inversée selon le fond.
- **Codes VALORANT** : importez un code de viseur VALORANT, ou copiez celui de votre viseur.
- **Aperçu sur un fond de jeu** : testez le viseur sur une capture d'écran, y compris les vôtres.
- **Thème clair ou sombre**, qui suit celui de Windows par défaut.
- **Anglais ou français** : l'application est en anglais par défaut ; le bouton **EN / FR** en haut
  de la fenêtre change la langue, qui est gardée pour les prochains lancements.

### Menu Options

- **Garder le viseur quand je ferme la fenêtre** (activé par défaut).
- **Lancer au démarrage de Windows** : seul le viseur s'affiche, la fenêtre reste fermée.
- **Prévenir si un jeu est en plein écran exclusif** : voir ci-dessous.
- **Rechercher les mises à jour au démarrage**, et le bouton **Vérifier maintenant**.

## Plein écran exclusif

Aucun viseur externe ne peut s'afficher sur un jeu en **plein écran exclusif** sans s'injecter
dans le jeu, ce que les anti-triches sanctionnent. Custom Crosshair ne le fait pas.

Dans les options graphiques du jeu, choisissez **Plein écran fenêtré** (parfois appelé
« Sans bordure » ou « Borderless »). Si un jeu est en plein écran exclusif, l'application vous
prévient une fois par une alerte sonore.

## Mises à jour

Au démarrage, l'application regarde si une nouvelle version est publiée ici. Si c'est le cas, un
bandeau vert apparaît en haut de la fenêtre. Depuis la v0.1.3, cliquez sur **Mettre à jour et
redémarrer** : l'application télécharge la nouvelle version, vérifie qu'elle est intacte, remplace
le fichier au même endroit et redémarre. La version précédente est gardée en une seule copie de
secours dans `%APPDATA%\CustomCrosshair\update`.
Avec une version plus ancienne, cliquez sur **Télécharger**, quittez l'application et remplacez
l'ancien fichier par le nouveau.
Vos réglages sont conservés.

## Vos réglages

Les réglages et profils sont enregistrés dans `%APPDATA%\CustomCrosshair\config.toml`.

Pour désinstaller : décochez « Lancer au démarrage de Windows », quittez l'application,
supprimez le fichier `.exe` et le dossier `%APPDATA%\CustomCrosshair`.

## Licence

Copyright (c) 2026 Joris Hurtel. Distribué sous la licence
[PolyForm Strict 1.0.0](LICENSE) : utilisation libre à des fins non commerciales, sans
redistribution ni modification.
