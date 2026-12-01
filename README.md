# Kidicare Studio

*Français plus bas.*

Kidicare Studio is a Windows app for Kidicare. It writes bilingual (Quebec French and English)
marketing campaigns, designs new daycare products and plans whole daycares, with photorealistic
images. Every image is kept with its history and can be changed later.

This page only holds the installers. There is no source code here.

## Install

1. Open the [latest release](https://github.com/rabihkai/kidicare-studio-releases/releases/latest)
   and download `KidicareStudio-Setup-x.y.z.exe` (under **Assets**).
2. Run it. Windows may show "Windows protected your PC" because the installer is not signed yet:
   click **More info**, then **Run anyway**.
3. Kidicare Studio opens in your web browser. The first time, it opens **Settings**, where you
   paste the two API keys you were given.

The app installs for your Windows account only (no administrator rights needed). It needs
Windows 10 or 11, 64-bit, and an internet connection to make texts and images.

## Updates

Kidicare Studio checks each time it starts and once a day whether a newer version is published here.
When there is one, a notice at the top of its page shows what is new and a **Download and install**
button: the app closes, installs the update and opens again. You can also download the newest
installer from the [latest release](https://github.com/rabihkai/kidicare-studio-releases/releases/latest)
and run it over the installed app. The daily check can be turned off in Settings.

Your projects, brand kit, settings and API keys are not in the program folder, so updating or
uninstalling never removes them:

- projects and images: `Documents\Kidicare Studio Library`
- settings, brand kit changes and logs: `%LOCALAPPDATA%\Kidicare Studio`

## Check a download (optional)

Each release also has a `.sha256` file. In PowerShell:

```powershell
Get-FileHash .\KidicareStudio-Setup-x.y.z.exe -Algorithm SHA256
```

The hash shown must be the one in the `.sha256` file and in the release notes.

## Uninstall

Windows Settings > Apps > Installed apps > Kidicare Studio > Uninstall. Your projects and settings
stay where they are.

---

# Kidicare Studio (français)

Kidicare Studio est une application Windows pour Kidicare. Elle rédige des campagnes marketing
bilingues (français du Québec et anglais), conçoit de nouveaux produits pour les garderies et
planifie l'aménagement de garderies complètes, avec des images photoréalistes. Chaque image est
conservée avec son historique et peut être modifiée plus tard.

Cette page ne contient que les installateurs. Il n'y a pas de code source ici.

## Installation

1. Ouvrez la [dernière version](https://github.com/rabihkai/kidicare-studio-releases/releases/latest)
   et téléchargez `KidicareStudio-Setup-x.y.z.exe` (sous **Assets**).
2. Lancez-le. Windows peut afficher « Windows a protégé votre ordinateur », car l'installateur
   n'est pas encore signé : cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Kidicare Studio s'ouvre dans votre navigateur. La première fois, il ouvre les **Paramètres**, où
   vous collez les deux clés d'API qui vous ont été remises.

L'application s'installe pour votre compte Windows seulement (aucun droit d'administrateur requis).
Elle demande Windows 10 ou 11, 64 bits, et une connexion Internet pour créer les textes et les images.

## Mises à jour

À chaque démarrage et une fois par jour, Kidicare Studio vérifie si une nouvelle version est publiée
ici. S'il y en a une, un avis en haut de sa page montre les nouveautés et un bouton **Télécharger et
installer** : l'application se ferme, installe la mise à jour et se rouvre. Vous pouvez aussi
télécharger le plus récent installateur depuis la
[dernière version](https://github.com/rabihkai/kidicare-studio-releases/releases/latest) et le lancer
par-dessus l'application installée. La vérification quotidienne peut être désactivée dans les Paramètres.

Vos projets, votre image de marque, vos paramètres et vos clés d'API ne sont pas dans le dossier du
programme : une mise à jour ou une désinstallation ne les supprime jamais.

- projets et images : `Documents\Kidicare Studio Library`
- paramètres, modifications de l'image de marque et journaux : `%LOCALAPPDATA%\Kidicare Studio`

## Vérifier un téléchargement (facultatif)

Chaque version comprend aussi un fichier `.sha256`. Dans PowerShell :

```powershell
Get-FileHash .\KidicareStudio-Setup-x.y.z.exe -Algorithm SHA256
```

L'empreinte affichée doit être celle du fichier `.sha256` et des notes de version.

## Désinstallation

Paramètres Windows > Applications > Applications installées > Kidicare Studio > Désinstaller. Vos
projets et vos paramètres restent en place.
