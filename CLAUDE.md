# Bored Dev Playground

Ce projet fait partie du Bored Dev Playground : https://ghermin.github.io/ (repo `Ghermin/Ghermin.github.io`, en local `../bored-dev-playground`).
Sa page GitHub (`index.html` (la page est l'appli elle-même)) suit le kit commun du playground.

Avant de modifier la page ou le style, se demander si le changement est local ou global :

- **Global** (bandeau, cartes, boutons, puces, pied de page, couleurs neutres, comportement clair / sombre…) : ne pas le faire ici. `css/playground.css` est une copie de `kit/playground.css` du playground : modifier le kit là-bas, lancer `sh kit/sync.sh`, puis commiter dans chaque projet.
- **Local** (couleurs du projet) : le faire dans la page, en redéfinissant les variables `--pg-*` après le kit.
- Si le nom, la description, les tags, l'icône ou l'adresse du projet changent, mettre à jour sa carte dans `index.html` du playground.
- Icônes (favicons, icônes de la PWA) : générées par le playground à partir de `brand/icons/mots-fleches.svg` (`node build.js mots-fleches` dans `brand/`). Ne pas les redessiner ici : modifier le SVG là-bas, relancer, puis commiter dans les deux repos.

À garder sur la page : le bandeau `pg-strip` qui ramène au playground, le thème clair / sombre automatique, le responsive (pas de défilement horizontal sur mobile), les 2 polices du playground et aucune autre (Bricolage Grotesque via `--pg-font` du kit, JetBrains Mono via `--pg-mono`), les couleurs du dégradé de son icône (`--pg-accent` / `--pg-accent-2`) sans autre couleur décorative.

Le lien Google Fonts de cette page garde l'axe de largeur `wdth` (`opsz,wdth,wght@12..96,75..100,200..800`), que les autres pages du playground n'ont plus : les définitions des cases sont en caractères étroits (`font-stretch: 75%` dans `css/style.css`).

Le bandeau n'est que sur l'écran d'accueil et il est caché dans la PWA installée ; si les fichiers du kit changent, augmenter `CACHE` dans `sw.js`.

L'écran affiché est dans l'adresse (`syncUrl` / `openLink` dans `js/app.js`) : `?ecran=historique`, `?ecran=reglages`, `?jour=AAAA-MM-JJ` (la grille de ce jour-là, la même pour tout le monde ; un jour passé s'ouvre sans compter comme grille du jour, champ `day` de la partie), `?partie=<id>` (une autre grille : elle n'existe que sur l'appareil où elle a été créée, la recherche s'arrêtant au temps ; ailleurs le lien ramène à l'accueil avec un message). Pas de `rel="canonical"` ni d'`og:url` sur cette page : ils renverraient l'aperçu d'un tel lien vers l'accueil.
