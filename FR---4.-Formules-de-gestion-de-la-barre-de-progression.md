Les Formules suivantes ne sont pas liées directement à une propriété mais vont les utiliser afin de gérer le cycle de vie de la barre de progression.

## Barre de progression linéaire
* **LaunchProgressBar** : Génère la barre de progression et l’associe à l’objet de formulaire image correspondant. Gère l’animation de transition si activé.
* **LaunchBarberShop** : Génère la barre de progression et l’associe à l’objet de formulaire image correspondant. Gère l’animation « barbershop » jusqu’à interruption.
* **StopPBProcess** : Interromps les animations et le Worker correspondant à l’instance.

## Barre de progression circulaire
* **LaunchCircularProgressBar** : Génère la barre de progression et l’associe à l’objet de formulaire image correspondant. Gère l’animation de transition si activé.
* **LaunchCircularBarberShop** : Génère la barre de progression et l’associe à l’objet de formulaire image correspondant. Gère l’animation « barbershop » jusqu’à interruption.
* **StopCPBProcess** : Interromps les animations et le Worker correspondant à l’instance.

:warning: Attention l’objet de formulaire image est automatiquement redimensionné après la génération du SVG peut importe le type de barre. Par contre, sa position en X et Y ne change pas.