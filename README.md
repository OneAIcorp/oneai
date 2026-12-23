# oneAI — site de téléchargement

Site statique, sans backend ni dépendances. `index.html` est à la racine et se sert directement sur Vercel.

Le bouton télécharge `oneai-setup.exe` depuis la racine du site. Gardez ce fichier à cet emplacement; le nom est volontairement stable afin que le lien reste le même entre les versions.

Le numéro affiché et le lien du bouton sont chargés depuis la dernière release publique du dépôt GitHub via son API. Le site choisit l’asset qui se termine par `-setup.exe`. Le numéro `2.2.6` et `./oneai-setup.exe` servent de valeurs de secours si GitHub est indisponible. Pour les versions suivantes, publiez une release publique avec un tag semver (par exemple `v2.2.7`) et téléversez l’installateur `.exe`, sa signature `.exe.sig` et `latest.json`. Le numéro affiché et le bouton suivront la release sans modifier la page, remplacer de fichier sur `main` ou redéployer Vercel.

Les visuels `oneai-mark.png`, `aurora-space.svg` et `favicon.ico` sont repris des ressources de l’application oneAI.

Pour publier depuis GitHub, placez le contenu de ce dossier (dont `oneai-setup.exe`, `oneai-mark.png`, `aurora-space.svg` et `favicon.ico`) à la racine de la branche `main`, puis importez ce dépôt dans Vercel avec le preset **Other** et sans commande de build. Aucun `vercel.json` n’est nécessaire.

