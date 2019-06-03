### Précision sur les interfaces:
* DevObjInit utilisé pour instancier les objets ayant le tag DevPlaced qui sont les objets utilisés pour créer les niveaux.
* Notifiable permet d'actualiser la valeur des fils, portes et I/O à chaque changement et non pas à chaque update ce qui est beaucoup trop consommateur.
* Anchor permet de décrire l'état d'une ancre de la grille afin de mieux gérer les collisions.
* Fixable permet de gérer les objets fixable sur la grille par l'utilisateur comme les portes.
* IInOut permet de factoriser le code concernant le changement d'état dans le circuit.
