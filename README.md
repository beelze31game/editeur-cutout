# Cut-out Studio 2
Ouvrir index.html dans un navigateur moderne. Aucun serveur requis. Pour GitHub Pages, déposer les fichiers à la racine du dépôt puis Settings > Pages > Deploy from a branch > main / (root).

- Marcher / Discuter : animation du personnage sélectionné. Pause pour reprendre les curseurs.
- Importer une image : remplace la partie choisie. Ajuster largeur, hauteur et décalage autour du pivot. Les articulations sont prédéfinies.
- Glisser un personnage sur la scène pour le déplacer. Ajouter un second personnage si souhaité.
- Timeline : choisir un temps, régler les articulations, enregistrer une pose. Répéter puis lire. Le bouton cycle remplace les poses existantes par un cycle de marche.
- Dialogue : choisir le personnage, le temps et la durée puis ajouter une bulle.
- Sauvegarder en JSON pour retrouver le projet. Export SVG autonome échantillonné à 12 images/s, potentiellement volumineux avec des PNG. Les images importées restent matricielles.

## V3
Sélectionner une action et sa durée en secondes, puis Action pour prévisualiser en boucle. Pause fige la pose. Reset restaure la pose neutre. Ajouter action à la timeline génère des poses à 12 Hz pour le personnage sélectionné. Les poses existantes aux mêmes instants sont remplacées. Lire les poses pour jouer la timeline. Export SVG : prévisualisation active (même en pause) ou timeline. Export PNG : pose actuelle en 1360 × 680. Les gestes de poignée de main et de combat sont individuels, sans contact automatique entre personnages. Les émotions sont exprimées par la posture.
