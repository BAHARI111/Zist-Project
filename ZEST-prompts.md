# ZEST · Deux prompts à adapter

Mohammed Bahari

Adaptations des références Blendy et SUNFIZZ.

## ZEST.html · Canettes

Crée ZEST.html, une vitrine en français pour une limonade pétillante fictive. Livre un HTML autonome et lisible, sans commentaires, avec CSS et JavaScript intégrés. Regroupe les recettes, les couleurs, le prix et les durées dans les réglages.

Sur un cadre de 1 440 × 900 adapté à l’écran, place la canette noire ZEST au centre, devant le nom du goût en très grand, en Poppins blanc. Dispose cinq fruits nets et deux flous aux coins, avec des ombres douces. Prépare des visuels détourés de la canette et du fruit pour chaque recette, puis intègre-les en WebP. Décline le fond en dégradés lumineux orange, jaune citron, vert lime et rose fraise.

À l’ouverture, la canette descend en 870 ms et rebondit légèrement. Les fruits flottent. Au changement de goût, balaie l’écran en 970 ms. Décale le titre, la canette et les fruits à des vitesses différentes. Le goût suivant arrive par la droite, le précédent par la gauche.

Prévois quatre onglets soulignés à la sélection, des flèches, le clavier et le geste horizontal. Avance automatiquement toutes les 2,6 s. Suspends la lecture 6 s après une interaction et tant que le panier est ouvert. La touche Espace permet de suspendre ou de reprendre la lecture.

Commander ouvre le panier avec le goût affiché. Chaque choix met à jour la canette et le dégradé. Propose 1 à 6 canettes de 330 ml à 2,50 € l’unité. Affiche le total sur le bouton, bloque le double clic et génère un ticket de paiement simulé. Préserve la sélection à la réouverture du panier.

Sur téléphone, place le panier sous la canette. Vérifie le parcours au clavier, le contraste sur le fond jaune et le mode de mouvement réduit. Teste trois canettes Orange. Le ticket doit afficher 7,50 €.

## Zest2.html · Bouteilles

Crée Zest2.html, une présentation en anglais de la même limonade ZEST en bouteilles de verre. Livre un HTML autonome et lisible, sans commentaires. Utilise Three.js r160 sur un seul canvas WebGL. Prévois une piste de 805 vh et quatre scènes fixes pilotées par le défilement.

Fais défiler 16 bouteilles sur 12 goûts en boucle. Utilise Peach Fizz, Apricot Fizz, Rose Fizz, Blood Orange, Mango Fizz, Raspberry, Guava Fizz, Nectarine, Orange, Lemon, Lime et Strawberry. Chaque recette a sa capsule, sa couleur de jus, son fruit et son étiquette crème ZEST.

Modélise le verre et le liquide par révolution, puis la capsule à 21 crans. Ajoute condensation et longs reflets de studio. Garde le jus visible. Utilise Barlow Condensed gras italique pour les titres et Manrope pour les détails. Commence sur un fond pêche et termine sur un fond cacao.

Pendant 1,9 s, la bouteille centrale monte et les autres arrivent en arc. Permets le lancer avec inertie, le clic sur une bouteille et les flèches du clavier. Le titre et l’anneau lumineux suivent le goût actif. Conserve cette bouteille tout au long du récit.

Mesure la position en hauteurs d’écran. De 0 à 0,75, approche la bouteille. Jusqu’à 3,3, tourne-la de 180° et éclaire successivement Real Fruit, Light Fizz et No Sugar Added au dos. Synchronise le texte et les icônes. Jusqu’à 3,95, reviens à la face avant. Jusqu’à 5, fais un tour sur fond Real Fruit / Real Fizz. Jusqu’à 5,7, déploie la collection. Jusqu’à 7,05, avance de deux places. Shop mène à la collection.

Partage les géométries et adapte la résolution au temps de rendu. Arrête le rendu au repos en fin de page. Vérifie le défilement inverse, le cadrage mobile et le mode de mouvement réduit. Les recettes et les allégations sont fictives.
