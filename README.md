# Custom Crosshair

A customizable crosshair for Windows. It is drawn on top of your games, lets clicks through and
always stays in front, without touching the files of the game.

![The Shape page of Custom Crosshair](images/shape.png)

*Le texte en français se trouve [plus bas](#français).*

This repository only holds the published versions of the app (the `.exe` file).

## Download

**[Download the latest version](https://github.com/Joris-HURTEL/Custom-Crosshair/releases/latest/download/Custom-Crosshair.exe)**

Earlier versions, and what is new in each one, are on the
[Releases](https://github.com/Joris-HURTEL/Custom-Crosshair/releases) page.

## Installation

There is nothing to install: put `Custom-Crosshair.exe` wherever you like (in `Documents`, for
example) and run it.

The first time, Windows may show "Windows protected your PC", because the app is not signed. Click
**More info**, then **Run anyway**.

Requirements: Windows 10 or 11, 64-bit.

## Antivirus check

Version 0.6.0 was checked on [VirusTotal](https://www.virustotal.com/gui/file/edffe885c7277b3f4bfbca961f562f180f0023f749586fe2c465c5af0a5d001d): none of the 66 antivirus engines that gave a result found
anything.

<a href="https://www.virustotal.com/gui/file/edffe885c7277b3f4bfbca961f562f180f0023f749586fe2c465c5af0a5d001d"><img src="images/virustotal-0.6.0.png" width="600" alt="VirusTotal report of version 0.6.0: no detection out of 66"></a>

*The engines marked "Unable to process file type" or with a dash gave no result, so they are not counted.*

## How to use it

1. Run the app: the crosshair appears in the centre of the screen and the settings window opens.
2. Choose the shape, colour, size, thickness, gap and outline. The crosshair changes live.
3. Close the window: the crosshair stays. The icon near the clock opens the settings again or quits.
   Double-clicking the file of the app again also brings the settings window to the front.

### Shortcuts

| Key | Action |
|---|---|
| **F8** | Show / hide the crosshair |
| **F9** | Go to the next profile |
| Your choice, in **Options** | Aim: shows the aiming variant of the profile |
| Your choice, in **Profiles** | Show that profile directly |

### What you can do

- **Profiles**: keep several crosshairs and go from one to the next with F9, or give each one its own key
  (the key of the weapon in the game, for example).
- **Profiles per game**: add your games on the **Profiles** page and choose which ones each profile goes with.
  The crosshair then only shows in your games, and only the keys of their profiles work there. As long as
  you add no game, it shows everywhere.
- **Aiming crosshair**: each profile can show another crosshair while you aim: the same one made smaller
  (automatically), a separate one, or nothing at all. Choose the aiming key first.
- **Hand-drawn crosshair**: the "Custom" shape lets you draw your crosshair pixel by pixel.
- **Animated crosshair**: it turns, pulses, spreads or blinks, or plays the pictures you draw, all the time
  or with a key.
- **Animated colours**: rainbow, a list of colours, or a colour inverted against the background.
- **VALORANT and Counter-Strike 2 codes**: import a crosshair code from either game, or copy the VALORANT code
  of your own crosshair. The drawing of some CS2 styles is approximate.
- **Pictures**: import a picture as a crosshair (it is reduced when it is too large), or save yours as a PNG
  (one per picture, in a `.zip`, when it is animated).
- **Share and back up**: save a profile, or the whole app, in a `.crosshair` file and import it on another PC.
- **Undo and redo** with Ctrl+Z and Ctrl+Y, or the arrows at the top of the window.
- **Preview on a game picture**: try the crosshair on a screenshot, including your own.
- **Light or dark theme**, which follows Windows by default.
- **English or French**: the **EN / FR** button at the top of the window changes the language.

![The Animation page: rotation, pulse, spread, blink or your own pictures](images/animation.png)

![The Profiles page: the bar of games, with the games and the key of each profile](images/profiles.png)

![The Import / Export page: codes, pictures and .crosshair files](images/import-export.png)

### Options

- **Keep the crosshair when I close the window** (on by default).
- **Start with Windows**: only the crosshair appears, the window stays closed.
- **Warn when a game is in exclusive fullscreen**: see below.
- **Check at startup** for updates, and the **Check now** button.

## Exclusive fullscreen

No external crosshair can be shown over a game in **exclusive fullscreen** without injecting itself
into the game, which anti-cheats punish. Custom Crosshair does not do that.

In the graphics options of the game, choose **Borderless** (sometimes called "Windowed fullscreen").
If a game is in exclusive fullscreen, the app warns you once with a sound.

## Updates

At startup, the app checks whether a new version is published here. If so, a green band appears at the
top of the window. Since v0.1.3, click **Update and restart**: the app downloads the new version, checks
that it is intact, replaces the file in the same place and restarts. The previous version is kept as a
single backup in `%APPDATA%\CustomCrosshair\update`.
With an older version, click **Download**, quit the app and replace the old file with the new one.
Your settings are kept.

## Your settings

Settings and profiles are saved in `%APPDATA%\CustomCrosshair\config.toml`.

To uninstall: turn off "Start with Windows", quit the app, then delete the `.exe` file and the
`%APPDATA%\CustomCrosshair` folder.

## License

Copyright (c) 2026 Joris Hurtel. Distributed under the [PolyForm Strict 1.0.0](LICENSE) license: free for
non-commercial use, without redistribution or modification.

## Français

<details>
<summary>Lire en français</summary>

Viseur (crosshair) personnalisable pour Windows. Il s'affiche par-dessus vos jeux, laisse
passer les clics et reste toujours au premier plan, sans toucher aux fichiers du jeu.

Ce dépôt contient uniquement les versions publiées de l'application (fichier `.exe`).

### Télécharger

**[Télécharger la dernière version](https://github.com/Joris-HURTEL/Custom-Crosshair/releases/latest/download/Custom-Crosshair.exe)**

Les versions précédentes et les nouveautés de chaque version sont sur la page
[Releases](https://github.com/Joris-HURTEL/Custom-Crosshair/releases).

### Installation

Il n'y a rien à installer : placez `Custom-Crosshair.exe` où vous voulez (par exemple dans
`Documents`) et lancez-le.

Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur », car
l'application n'est pas signée. Cliquez sur **Informations complémentaires**, puis sur
**Exécuter quand même**.

Configuration : Windows 10 ou 11, 64 bits.

### Vérification antivirus

La version 0.6.0 a été vérifiée sur [VirusTotal](https://www.virustotal.com/gui/file/edffe885c7277b3f4bfbca961f562f180f0023f749586fe2c465c5af0a5d001d) : aucun des 66 antivirus qui ont donné un résultat n'a
trouvé quoi que ce soit.

<a href="https://www.virustotal.com/gui/file/edffe885c7277b3f4bfbca961f562f180f0023f749586fe2c465c5af0a5d001d"><img src="images/virustotal-0.6.0.png" width="600" alt="Rapport VirusTotal de la version 0.6.0 : aucune détection sur 66"></a>

*Les antivirus qui affichent « Unable to process file type » (type de fichier non pris en charge) ou un tiret n'ont pas donné
de résultat : ils ne sont pas comptés.*

### Utilisation

1. Lancez l'application : le viseur apparaît au centre de l'écran et la fenêtre de réglages s'ouvre.
2. Choisissez la forme, la couleur, la taille, l'épaisseur, l'écart et le contour. Le viseur
   change en direct.
3. Fermez la fenêtre : le viseur reste affiché. L'icône près de l'horloge permet de rouvrir les
   réglages ou de quitter. Double-cliquer à nouveau sur le fichier de l'application rouvre aussi
   la fenêtre de réglages, au premier plan.

#### Raccourcis

| Touche | Action |
|---|---|
| **F8** | Afficher / masquer le viseur |
| **F9** | Passer au profil suivant |
| Au choix, dans **Options** | Viser : affiche la variante en visée du profil |
| Au choix, dans **Profils** | Afficher directement ce profil |

#### Ce que vous pouvez faire

- **Profils** : gardez plusieurs viseurs et passez de l'un à l'autre avec F9, ou donnez à chacun sa touche
  (celle de l'arme dans le jeu, par exemple).
- **Profils par jeu** : ajoutez vos jeux dans la page **Profils** et choisissez ceux de chaque profil. Le viseur
  ne s'affiche alors que dans vos jeux, où seules les touches de leurs profils marchent. Tant que vous
  n'ajoutez aucun jeu, il s'affiche partout.
- **Viseur en visée** : chaque profil peut montrer un autre viseur pendant que vous visez : le même en
  plus petit (créé tout seul), un viseur à part, ou rien du tout. Choisissez d'abord la touche pour viser.
- **Viseur dessiné à la main** : la forme « Perso » permet de dessiner votre viseur pixel par pixel.
- **Viseur animé** : il tourne, pulse, s'écarte ou clignote, ou joue les images que vous dessinez, tout le
  temps ou avec une touche.
- **Couleurs animées** : arc-en-ciel, liste de couleurs, ou couleur inversée selon le fond.
- **Codes VALORANT et Counter-Strike 2** : importez un code de viseur de l'un de ces jeux, ou copiez le code
  VALORANT de votre viseur. Le dessin de certains styles de CS2 est approximatif.
- **Images** : importez une image comme viseur (elle est réduite si elle est trop grande), ou enregistrez le
  vôtre en PNG (une par image, dans un `.zip`, s'il est animé).
- **Partage et sauvegarde** : enregistrez un profil, ou toute l'application, dans un fichier `.crosshair` et
  importez-le sur un autre PC.
- **Annuler et rétablir** avec Ctrl+Z et Ctrl+Y, ou les flèches en haut de la fenêtre.
- **Aperçu sur un fond de jeu** : testez le viseur sur une capture d'écran, y compris les vôtres.
- **Thème clair ou sombre**, qui suit celui de Windows par défaut.
- **Anglais ou français** : l'application est en anglais par défaut ; le bouton **EN / FR** en haut
  de la fenêtre change la langue, qui est gardée pour les prochains lancements.

#### Menu Options

- **Garder le viseur quand je ferme la fenêtre** (activé par défaut).
- **Lancer au démarrage de Windows** : seul le viseur s'affiche, la fenêtre reste fermée.
- **Prévenir si un jeu est en plein écran exclusif** : voir ci-dessous.
- **Rechercher les mises à jour au démarrage**, et le bouton **Vérifier maintenant**.

### Plein écran exclusif

Aucun viseur externe ne peut s'afficher sur un jeu en **plein écran exclusif** sans s'injecter
dans le jeu, ce que les anti-triches sanctionnent. Custom Crosshair ne le fait pas.

Dans les options graphiques du jeu, choisissez **Plein écran fenêtré** (parfois appelé
« Sans bordure » ou « Borderless »). Si un jeu est en plein écran exclusif, l'application vous
prévient une fois par une alerte sonore.

### Mises à jour

Au démarrage, l'application regarde si une nouvelle version est publiée ici. Si c'est le cas, un
bandeau vert apparaît en haut de la fenêtre. Depuis la v0.1.3, cliquez sur **Mettre à jour et
redémarrer** : l'application télécharge la nouvelle version, vérifie qu'elle est intacte, remplace
le fichier au même endroit et redémarre. La version précédente est gardée en une seule copie de
secours dans `%APPDATA%\CustomCrosshair\update`.
Avec une version plus ancienne, cliquez sur **Télécharger**, quittez l'application et remplacez
l'ancien fichier par le nouveau.
Vos réglages sont conservés.

### Vos réglages

Les réglages et profils sont enregistrés dans `%APPDATA%\CustomCrosshair\config.toml`.

Pour désinstaller : décochez « Lancer au démarrage de Windows », quittez l'application,
supprimez le fichier `.exe` et le dossier `%APPDATA%\CustomCrosshair`.

### Licence

Copyright (c) 2026 Joris Hurtel. Distribué sous la licence
[PolyForm Strict 1.0.0](LICENSE) : utilisation libre à des fins non commerciales, sans
redistribution ni modification.

</details>
