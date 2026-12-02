# Site portfolio – Enzo Merlino

Site statique (HTML, CSS, JavaScript) : aucune installation ni compilation. Deux pages : l'accueil (CV) et l'onglet Projets. Bouton FR / EN et thème clair / sombre inclus.

## Ce que tu peux modifier

| Je veux… | Fichier |
|---|---|
| Ajouter ou modifier un projet | `js/projects-data.js` |
| Ajouter LinkedIn / GitHub, changer l'e-mail ou le CV téléchargé | `js/site-config.js` |
| Corriger un texte en anglais | `js/translations.js` |
| Corriger un texte en français | `index.html` ou `projects.html` |
| Remplacer la photo | `assets/enzo.jpg` (même nom) |
| Mettre à jour le CV | remplacer `assets/CV-Enzo-Merlino.pdf` (même nom) |
| Changer les couleurs | début de `css/style.css` (bloc `:root`) |

Images de projets : dépose-les dans `assets/projects/` puis renseigne `image: "assets/projects/mon-image.jpg"` dans `js/projects-data.js`.

## Tester en local

Ouvre `index.html` dans ton navigateur (double-clic). Les polices Google ne s'affichent qu'avec internet.

## Mettre en ligne : GitHub puis Vercel

1. Sur github.com : **New repository**, nom `portfolio` (ou `enzo-merlino`), visibilité Public ou Private, ne coche aucune option d'initialisation.
2. Envoie les fichiers :
   - sans ligne de commande : sur la page du dépôt vide, **uploading an existing file**, glisse tout le contenu de ce dossier, puis **Commit changes** ;
   - ou en ligne de commande, depuis ce dossier :
     ```
     git init
     git add .
     git commit -m "Premier commit"
     git branch -M main
     git remote add origin https://github.com/TON-PSEUDO/portfolio.git
     git push -u origin main
     ```
3. Sur vercel.com : **Sign Up** avec ton compte GitHub, puis **Add New… > Project**, choisis le dépôt `portfolio` et clique **Deploy**. Laisse tous les réglages par défaut (Framework Preset : *Other*, pas de commande de build).
4. Vercel te donne une adresse du type `portfolio-xxxx.vercel.app`. Pour un nom plus propre : renomme le projet dans **Settings > General** (l'adresse devient `nom.vercel.app`) ou ajoute un domaine dans **Settings > Domains**.

Ensuite, chaque modification envoyée sur la branche `main` de GitHub est republiée automatiquement par Vercel en une minute environ.
