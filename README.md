# oneAI — site de téléchargement

Site statique, sans backend ni dépendances. `index.html` est à la racine et se sert directement sur Vercel.

Le bouton télécharge `oneai-setup.exe` depuis la racine du site. Gardez ce fichier à cet emplacement; le nom est volontairement stable afin que le lien reste le même entre les versions.

Les visuels `oneai-mark.png`, `aurora-space.svg` et `favicon.ico` sont repris des ressources de l’application oneAI.

Pour publier depuis GitHub, placez le contenu de ce dossier (dont `oneai-setup.exe`, `oneai-mark.png`, `aurora-space.svg` et `favicon.ico`) à la racine de la branche `main`, puis importez ce dépôt dans Vercel avec le preset **Other** et sans commande de build. Aucun `vercel.json` n’est nécessaire.

