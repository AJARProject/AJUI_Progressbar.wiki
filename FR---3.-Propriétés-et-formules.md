# Liste des propriétés

Chaque instance possède un ensemble de propriétés qui vont permettre de définir sa représentation dans le formulaire hôte. Dans ce chapitre, nous allons passer en revue les différentes propriétés existantes accessibles par une formule faisant office de Setter mais également de Getter si on ne leur passe aucun paramètre. Toutes les formules pourront être appelées au premier niveau de l’objet.

## Propriétés de la barre de progression linéaire

### Zone de progression

Propriétés liées à la zone de progression se trouvant au deuxième niveau de l’objet : MyBar.**progressArea**

| Formule | Description |
| --- | --- |
| **PBBGColor** -> string<br>_Par défaut_ : none<br>_Paramètre_ :<br> * Couleur de fond (string) | Couleur de fond de l’arrière-plan. |
| **PBBorderColor** -> string<br>_Par défaut_ : #3276DC<br>_Paramètre_ :<br> * Couleur de bordure (string) | Couleur de la bordure extérieur. |
| **PBBorderSize** -> longint<br>_Par défaut_ : 1<br>_Paramètre_ :<br> * Taille de bordure (longint) | Taille de la bordure extérieure. |
| **PBCornerRadius** -> longint<br>_Par défaut_ : 2<br>_Paramètre_ :<br> * Rayon des angles (longint) | Arrondi des angles de la bordure extérieur. |
| **PBAreaHeight** -> longint<br>_Par défaut_ : 20<br>_Paramètre_ :<br> * Taille en hauteur (longint) | Hauteur de la zone de progression. |
| **PBAreaWidth** -> longint<br>_Par défaut_ : 360<br>_Paramètre_ :<br> * Taille en largeur (longint) | Largeur de la zone de progression. |

<br>

### Zone SVG

Propriété liée à la zone SVG se trouvant au deuxième niveau de l’objet  : MyBanner.**svgArea**

| Formule | Description |
| --- |  --- |
| **PBWindowColor** -> string<br>_Par défaut_ : white:0<br>_Paramètre_ :<br> * Couleur de fond (string)| Couleur de fond de la zone SVG. Il est possible de définir un taux d’opacité (%).<br>Voir valeur par défaut |

<br>

### Contenu textuel

Propriétés liées au contenu textuel se trouvant au deuxième niveau de l’objet : MyBanner.**text**

| Formule | Description |
| --- | --- |
| **PBTextPosition** -> string<br>_Par défaut_ : middle<br>_Paramètre_ :<br> * Position du titre  (string) | Position du titre par rapport à la barre de progression.<br>Valeurs possibles : « top », « middle » et « bottom ».<br>A noter que la taille de la police du titre s’adapte à la taillle de la barre s’il est positionné à l’intérieur (middle). |
| **PBTitle** -> string<br>_Par défaut_ : $value_l<br>_Paramètre_ :<br> * Label du titre  (string) | Label du titre. Deux « placeholder » sont disponible pour afficher la valeur actuelle de la barre de progression.<br><br>Placeholders :<br>- Valeur en longint : $value_l<br>- Valeur en réel : $value_r |

<br>

### Barre de progression

Propriétés liées à la barre se trouvant au deuxième niveau de l’objet  : MyBanner.**bar**

| Formule | Description |
| --- | --- |
| **PBBarColor** -> string<br>_Par défaut_ : #3B88FD:80<br>_Paramètre_ :<br> * Couleur de la barre (string) | Couleur de la barre de progression. Il est possible de définir un taux d’opacité (%).<br>Voir valeur par défaut. |
| **PBBarOffset** -> real<br>_Par défaut_ : 1.5<br>_Paramètre_ :<br> * Taille du padding (real) | Padding entre la bordure extérieure et la barre de progression. |
| **PBPictFormObjName** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètre_ :<br> * Nom de l'objet de formulaire (string) | Nom de l’objet de formulaire de type image accueillant la barre de progression. |
| **PBBarSpeed** -> real<br>_Par défaut_ : 1<br>_Paramètre_ :<br> * Vitesse d'animation (real) | La vitesse représente des tics.<br>Cela correspond au temps de transition entre chaque pourcent lors de l’animation. |

<br>

### Pourcentage et format du texte

Propriétés liées au pourcentage et format du texte se trouvant au deuxième niveau de l’objet  : MyBanner.**percent**

| Formule | Description |
| --- | --- |
| **PBActivateAnimation** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Activation des animations (boolean) | Activation/désactivation des effets d’animations sur les transitions entre l’ancienne et la nouvelle valeur. |
| **PBDisplayText** -> boolean<br>_Par défaut_ : True<br>_Paramètre_ :<br> * Afficher/Cacher le texte (boolean) | Afficher/Cacher le titre. |
| **PBFontColor** -> string<br>_Par défaut_ : black<br>_Paramètre_ :<br> * Couleur de la police (string) | Couleur de la police. |
| **PBFontName** -> string<br>_Par défaut_ : Helvetica,Arial<br>_Paramètre_ :<br> * Nom de police (string) | Nom de la police appliqué aux éléments textuels. |
| **PBFontSize** -> longint<br>_Par défaut_ : 12<br>_Paramètre_ :<br> * Taille de police (longint) | Taille de la police appliquée aux éléments textuels. |
| **PBFontStyle** -> string<br>_Par défaut_ : bold<br>_Paramètre_ :<br> * Style du texte (string) | Style appliqué aux éléments textuels.<br>Les valeurs suivantes sont acceptées :<br><br>- Bold<br>- Italic<br>- Strikethrough<br>- Underline |
| **PBPercentValue** -> real<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Valeur courante (real)| Valeur courante de la barre de progression. La valeur peut se situer de 0 à 100. |

<br>

## Propriétés de la barre de progression circulaire

### Taille du cercle

Propriété liée à la taille du cercle se trouvant au deuxième niveau de l’objet  : MyBar.**cpb**

| Formule | Description |
| --- | --- |
| **CPBExternalRadius** -> longint<br>_Par défaut_ : 100<br>_Paramètre_ :<br> * Rayon de la barre (longint) | Taille du rayon de la barre de progression en pixels |
| **CPBRadiusAutoSize** -> boolean<br>_Par défaut_ : True<br>_Paramètre_ :<br> * Activer le calcul automatique (boolean) | Permet d’activer le calcul automatique de la taille du rayon en fonction de la taille de l’objet de formulaire associé à l’instance.<br>La plus petite valeur entre la largeur et la longueur de l’objet de formulaire est utilisée. |

<br>

### Arrière-plan de la barre

Propriétés liées à la d’arrière-plan de la barre se trouvant au troisième niveau de l’objet  : MyBanner.cpb.**bgBar**

| Formule | Description |
| --- | --- |
| **CPBBackgroundColor** -> string<br>_Par défaut_ : lightgray<br>_Paramètre_ :<br> * Couleur de l'arrière-plan (string) | Couleur de fond de l’arrière-plan de la barre de progression. |
| **CPBBackgroundFillColor** -> string<br>_Par défaut_ : none<br>_Paramètre_ :<br> * Couleur du centre (string) | Couleur de fond de l'intérieur de la barre de progression. |
| **CPBBackgroundWidth** -> longint<br>_Par défaut_ : 16<br>_Paramètre_ :<br> * Largeur de l'arrière-plan (longint) | Largeur de l’arrière-plan de la barre |

<br>

### Barre de progression

Propriétés liées à la barre de progression se trouvant au troisième niveau de l’objet : MyBanner.cpb.**bar**

| Formule | Description |
| --- | --- |
| **CPBBarColor** -> string<br>_Par défaut_ : #3B88FD:80<br>_Paramètre_ :<br> * Couleur de la barre (string) | Couleur de la barre de progression. Il est possible de définir un taux d’opacité (%).<br>Voir valeur par défaut. |
| **CPBBarLinecap** -> string<br>_Par défaut_ : butt<br>_Paramètre_ :<br> * Forme des côtés (string) | Forme des extrémités de la barre de progression. Valeurs possibles :<br>- butt<br>- round<br>- square |
| **CPBPictFormObjName** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètre_ :<br> * Nom de l'objet de formulaire (string) | Nom de l’objet de formulaire de type image accueillant la barre de progression. |
| **CPBBarSpeed** -> real<br>_Par défaut_ : 1<br>_Paramètre_ :<br> * Vitesse d'animation (real) | La vitesse représente des ticks. Cela correspond au temps de transition entre chaque pourcent lors de l’animation. |
| **CPBBarWidth** -> longint<br>_Par défaut_ : 12<br>_Paramètre_ :<br> * Largeur de la barre (string) | Largeur de la barre de progression. |
<br>

### Contenu textuel

Propriétés liées aux contenus textuelles se trouvant au troisième niveau de l’objet : MyBanner.cpb.**text**

| Formule | Description |
| --- | --- |
| **CPBSubTitle** -> string<br>_Par défaut_ : %<br>_Paramètre_ :<br> * Label du sous-titre (string) | Label du sous-titre. Deux « placeholder » sont disponible pour afficher la valeur actuelle de la barre de progression<br><br>Placeholders :<br>- Valeur en longint : $value_l<br>- Valeur en réel : $value_r |
| **CPBTitle** -> string<br>_Par défaut_ : $value_l<br>_Paramètre_ :<br> * Label du titre (string) | Label du titre. Il utilise les mêmes « placeholders » par rapport aux sous-titres. |

<br>

### Pourcentage et format du texte

Propriétés liées au pourcentage et format du texte se trouvant au troisième niveau de l’objet  : MyBanner.cpb.**percent**

| Formule | Description |
| --- | --- |
| **CPBActivateAnimation** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * Activation des animations (boolean) | Activation/désactivation des effets d’animation sur les transitions entre l’ancienne et la nouvelle valeur. |
| **CPBDisplayText** -> boolean<br>_Par défaut_ : True<br>_Paramètre_ :<br> * Afficher/Cacher le texte (boolean) | Afficher/Cacher le titre. |
| **CPBFontColor** -> string<br>_Par défaut_ : gray:80<br>_Paramètre_ :<br> * Couleur de la police (string) | Couleur de la police. Il est possible de définir un taux d’opacité (%). Voir valeur par défaut. |
| **CPBFontName** -> string<br>_Par défaut_ : Helvetica,Arial<br>_Paramètre_ :<br> * Nom de police (string) | Nom de la police appliquée aux éléments textuels. |
| **CPBFontSize** -> longint<br>_Par défaut_ : 35<br>_Paramètre_ :<br> * Taille de police (longint) | Taille de la police appliquée aux éléments textuels. |
| **CPBFontStyle** -> string<br>_Par défaut_ : bold<br>_Paramètre_ :<br> * Style du texte (string) | Style appliqué aux éléments textuels. Les valeurs suivantes sont acceptées :<br><br>- Bold<br>- Italic<br>- Strikethrough<br>- Underline |
| **CPBPercentValue** -> real<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Valeur courante (real)| Valeur courante de la barre de progression. La valeur peut se situer de 0 à 100. |