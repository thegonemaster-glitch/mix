# DJ GONE MIXER : fabriquer l'APK depuis un Chromebook

Tout se fait dans le navigateur, avec un compte GitHub gratuit. Compte environ 15 minutes la première fois, puis 2 minutes pour chaque mise à jour.

## 1. Préparer GitHub
1. Va sur **github.com** et crée un compte (ou connecte-toi).
2. En haut à droite, clique sur **+** puis **New repository**.
3. Nom : `dj-gone-mixer`. Choisis **Private** (privé). Laisse le reste, puis **Create repository**.

## 2. Envoyer les fichiers
1. Dans l'application **Fichiers** du Chromebook, double-clique sur le zip puis copie son contenu dans un dossier (par exemple « Téléchargements »).
2. Sur la page du dépôt, clique sur le lien **uploading an existing file** (ou **Add file > Upload files**).
3. Glisse dans la page : le dossier **www**, le dossier **resources**, et les fichiers **package.json** et **capacitor.config.json**.
4. Attends la fin du chargement, puis clique sur **Commit changes**.

## 3. Ajouter la recette de fabrication
1. Clique sur **Add file > Create new file**.
2. Dans le champ du nom, tape exactement : `.github/workflows/build-apk.yml` (les barres obliques créent les dossiers toutes seules).
3. Ouvre le fichier **workflow/build-apk.yml** du zip avec l'éditeur de texte du Chromebook, copie tout son contenu et colle-le dans la grande zone de texte de GitHub.
4. Clique sur **Commit changes** puis de nouveau sur **Commit changes**.

La fabrication démarre toute seule.

## 4. Récupérer l'APK
1. Clique sur l'onglet **Actions** en haut du dépôt.
2. Ouvre la ligne « Construire l'APK » en cours. Compte 5 à 10 minutes. Une coche verte signale la fin.
3. En bas de la page, section **Artifacts**, clique sur **DJ-GONE-MIXER-apk** : un zip se télécharge, avec `app-debug.apk` dedans.
4. Si la ligne devient rouge, ouvre-la et envoie-moi une capture du message d'erreur.

## 5. Installer sur la tablette Samsung
1. Envoie l'APK sur la tablette (Google Drive, câble USB ou Partage à proximité).
2. Sur la tablette, ouvre l'APK depuis **Mes fichiers**.
3. Android demande d'autoriser l'installation d'applications inconnues pour l'application que tu utilises : accepte, puis reviens en arrière et touche **Installer**.
4. Si Play Protect affiche un avertissement, choisis **Installer quand même**.

## Mettre à jour plus tard
Sur GitHub, ouvre `www/index.html`, remplace-le par la nouvelle version (**Add file > Upload files** en choisissant un fichier du même nom), puis **Commit changes**. Un nouvel APK se construit tout seul. Il s'installe par-dessus l'ancien et garde la bibliothèque mémorisée.

## Utilisation
- Le bouton **Dossier** ouvre la sélection de fichiers : appui long sur un morceau, puis **Tout sélectionner**.
- Limite connue : la musique peut s'arrêter quand l'application passe en arrière-plan ou que l'écran se verrouille. Un correctif existe, à demander séparément.

## Contenu du zip
- `www/` : l'application (avec les fichiers pour l'installer aussi comme PWA)
- `resources/` : icônes Android et clé de signature
- `workflow/build-apk.yml` : la recette de fabrication
- `package.json`, `capacitor.config.json` : réglages du projet
