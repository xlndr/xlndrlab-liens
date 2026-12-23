# xlndrlab-liens

Mini-page « liens en bio » de xlndr lab (TikTok et Instagram @xlndrlab) : liste des apps publiques.
Page statique, publiée par GitHub Pages depuis main (racine). Aucun pisteur ; un seul cookie, fonctionnel, pour la connexion commune (xl_etat).
Polices Press Start 2P et Pixelify Sans sous licence OFL (fonts/).

Ajouter une app : copier un bloc `<a class="app">` dans index.html et une icône 192 px dans img/.

Les cartes et la mesure des clics sont fabriquées depuis les fiches du socle (`apps/<app>/app.json`, bloc `lab`) : ne pas les modifier ici à la main. Pour ajouter ou changer une app : remplir son bloc `lab` dans xlndrlab-socle, déposer l'icône `img/<app>.png`, déclarer l'app dans les valeurs de `clics_lien` de `kit/collecte.json`, puis `node <socle>/outils/lab.js .`.
