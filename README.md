# JEUXCV

Mini-jeu de voitures dans le navigateur, écrit en HTML, CSS et jQuery. La page affiche une barre de navigation, un score et une route vue de dessus sur laquelle le joueur doit éviter les autres voitures.

## Stack

- HTML et CSS (les voitures et la route sont dessinées en CSS, sans image)
- JavaScript avec jQuery 3.4.1 (copie locale dans le dépôt)
- Bootstrap et Popper sont référencés par `index.html` mais absents du dépôt (voir « Points à confirmer »)

## Arborescence

```
index.html            page unique : navigation, score, route, voitures, panneau « Restart »
style.css             mise en forme de la route, des lignes et des voitures
script.js             logique du jeu
jquery-3.4.1.js       jQuery, version non minifiée
carousel/             quatre images (slide1 à slide4), utilisées par aucun fichier du dépôt
jeuxcv.code-workspace espace de travail VS Code
```

## Ce que fait `script.js`

Le script s'exécute au chargement du document et repose sur `requestAnimationFrame`.

- **Déplacement du joueur** : les flèches du clavier déplacent la voiture `#car` tant que la touche reste enfoncée (5 px par image à gauche et à droite, 3 px par image en haut et en bas), sans sortir de la zone de jeu `#container`.
- **Trafic** : les trois autres voitures (`#car_1`, `#car_2`, `#car_3`) descendent de 2 px par image. Une voiture sortie par le bas réapparaît au-dessus de la zone, à une position horizontale aléatoire.
- **Route** : les trois lignes (`#line_1` à `#line_3`) descendent de 5 px par image et repartent du haut, ce qui donne l'impression de défilement.
- **Score** : il augmente de 1 toutes les 20 images tant que la partie continue.
- **Collision** : à chaque image, le script compare les rectangles englobants de la voiture du joueur et de `#car_1` et `#car_2`. `#car_3` n'est pas testée.
- **Fin de partie** : en cas de collision, les animations s'arrêtent et le panneau « Restart » apparaît ; le bouton recharge la page.

La fin du fichier contient d'anciennes versions des fonctions, en commentaire.

## Installation

Aucune dépendance à installer, aucune étape de build.

```bash
git clone https://github.com/Oualid-coder/JEUXCV.git
cd JEUXCV
```

## Lancement

Ouvrir `index.html` dans un navigateur. Le jeu démarre dès le chargement de la page et se joue avec les flèches du clavier.

## Tests

Aucun test dans le dépôt.

## Variables d'environnement

Aucune.

## Points à confirmer

- **Dossier `vendors/` absent** : `index.html` charge `vendors/bootstrap/css/bootstrap.min.css`, `vendors/popper/popper.min.js` et `vendors/bootstrap/js/bootstrap.min.js`, qui ne sont pas versionnés. Sans eux, la barre de navigation n'a pas le style Bootstrap ; le jeu, lui, ne dépend que de jQuery, présent dans le dépôt. Les versions de Bootstrap et de Popper attendues ne sont pas connues.
- **Carousel** : le dossier `carousel/` contient quatre images, mais aucun carousel n'existe dans `index.html`, `style.css` ou `script.js`.
- **Partie « CV »** : le nom du dépôt l'évoque, mais la page ne contient pas de CV ; les liens de la navigation (« à propos », « jeu ») pointent vers `#`.
- **`jeuxcv.code-workspace`** : il référence un second dossier par un chemin absolu propre au poste de l'auteur, inutilisable ailleurs.
- Le comportement décrit est déduit de la lecture du code ; la page n'a pas été exécutée.
