### Les scènes du projet:
#### Options:
On peut dans cet écran changer le volume du jeu, activer les tutoriels et les vibrations. Il est possible également de changer la couleur des portes et la taille du Bac à sable.
#### Unlocker:
Unlocker vous permet de verrouiller ou déverrouiller des niveaux à volonté. Il ne devra pas être accessible à l'utilisateur dans la version finale.

#### Bac à sable:
Permet de tester le bon fonctionnement du jeu et se comporte comme une écran de jeu normal sauf que allumer les lampes ne fait pas passer au niveau suivant. Le nombre de lampes et d’interrupteurs dans le ce mode de jeu peut être personnalisé dans les options.

#### Sélecteur de Niveaux:
On peut régler les nombre de lignes et de colonnes ainsi que le décalage du menu dans l'écran. Pour modifier cela il faut changer les valeurs du script Levels Grid attaché au canvas de la scène MenuNiveau depuis l'éditeur Unity. On devra sans doute le modifier pour le portage sur PC.

#### Crédits:
Affiche le nom des personnes ayant participé à la réalisation de ce projet agrémenté d'un tourbillon de billets.

### Précision sur les dossiers

* Materials: Dossier où sont rangés tous les materiaux utilisables par les objets
* OurScripts: Dossier où sont rangés tout les script C#
  * Anchors: Dossier où sont rangés les scripts liés aux ancres 
  * Buttons: Dossier où sont rangés les scripts contenant les méthodes appelées lors de l'interaction avec les boutons
  * Destroyer: Dossier où sont rangés les script de destruction d'objet et de non destruction pour les paramètres et le speaker
  * Dragging: Dossier où sont rangés les script permettant le Drag&Drop
  * Grid: Contient les scripts liés à la génération et configuration de la grille
  * Parameters: Contient les scripts contenant tous les paramètres allant être sauvegardé à la fermeture du jeu
  * Porte: Contient tous les scripts de génération et d'utilisation d'une porte logique ainsi que leurs comportements
  * Toolbox: Contient tous les scripts ayant un rapport avec la toolbox
  * Util: Contient les scripts uilitaire contenant des méthode statique
* Prefab: La où sont placé tout les préfabs qui ne seront pas à charger lors de l'execution du jeu
* Resources: emplacement de tout les fichiers chargés pendant l’exécution du jeu comme un son ou un préfab
* Scenes: Emplacement de tout les niveaux disponibles ainsi que le mode Bac à Sable et les fenêtres des menus
* Textures: Toutes les textures utilisées en jeu

### Précision sur les interfaces:
* DevObjInit utilisé pour instancier les objets ayant le tag DevPlaced qui sont les objets utilisés pour créer les niveaux.
* Notifiable permet d'actualiser la valeur des fils, portes et I/O à chaque changement et non pas à chaque update ce qui est beaucoup trop consommateur.
* Anchor permet de décrire l'état d'une ancre de la grille afin de mieux gérer les collisions.
* Fixable permet de gérer les objets fixable sur la grille par l'utilisateur comme les portes.
* IInOut permet de factoriser le code concernant le changement d'état dans le circuit.

### Précision sur les tag:
* Parameters: pour les objets se comportant comme le préfab parameters.
* Speaker: comme le précédent mais avec speaker.
* Anchor: permet de trouver les ancres crées par GridHolder. Peut sans doute être supprimée le code en remplaçant la recherche à ce tag en regardant dans la liste des ancres de LevelGrid.
* Input/Output: pour localiser les I/O du jeu lors du traçage de câble et de la connection. Ce tag est automatiquement assigné aux I/O lors de leur création.
* Lamp/Switch maintenant inutile.
* DevPlaced: pour repérer les objets placées par les utilisateur. Si vous assignez ce tag à un objet vous devez le faire implémenter DevObjInit.
* Pop-up: pour repérer les pop-up d'information.

### Les préfabs:
Les préfabs à utiliser dans l'éditeur sont dans le dossier Prefabs. Ceux disponibles dans le dossier ressources ne doivent pas être déplacés car ils sont chargés en jeu via une fonction prenant leur emplacement. 

### Les animations:
Les animations utilisées en jeu sont également dans le dossier Prefabs. Money est l'animation du tourbillon de billets des credits. TutoRing est l'animation de la roue bleue qui tourne autour d'un objet pour indiquer son importance lors des tutoriels. Des prefabs ont des animations contenue au sein de l'objet. CursedSwitch possède l’animation Ring qui indique par son cercle de couleur sombre tournoyant de manière trouble que cet interrupteur ne peut pas être pressé. AdminGate contient l'animation ElectEffect, des arcs électriques parcourent la porte montrant qu'elle ne peut être déplacée. LampWin dispose de l'animation Light, une texture de rayon de lumière est émise par la lampe pour montrer qu'elle est allumée. Il existe des animations non utilisée en jeu il s'agit de Fire et Smoke pour ajouter une animation à un objet il suffit de la faire glisser du dossier Prefabs vers l'objet que l'on veut porteur de cette animation. Les animations d'anneau (TutoRing et Ring) sont les plus facilement personnalisables à l'aide du menu Particle System d'Unity. Emission permet d'augment le nombre de particule dans la scene afin de rendre l'objet plus epais. Shape permet de changer la taille de l'anneau ainsi que le temps que mettent les particules à faire le tour du cercle. Color Over Lifetime permet d'assigner une couleur aux particules, une couleur de type gradient est possible et permet d'obtenir des effets de variation de couleurs. Noise permet d'ajouter des perturbations aux mouvement des particules plus la force est élevé plus le résultat sera chaotique.


### Rajouter un niveau:
La nouvelle scène devra impérativement comme nom: NiveauxX avec X le numéro du niveau voulu. Le plus simple pour en refaire un est de copier un existant puis de modifier le nombre de switch et lampes, rajouter des adminGate et éditer leurs caractéristiques ainsi que celles de la toolbox.
Après avoir créer le niveau la variable nbLevels du script paramètre doit être augmenté pour permettre au menu des niveaux de l'afficher. Chaque nouvelle scène doit être ajoutée dans les options de build d'Unity pour pouvoir ensuite être chargée en jeu.

### Redimensionnement des I/O:
Sur la précédente version du projet on partait de la gauche, du haut ou du bas de la porte en fonction des Entrées/Sorties et on calculait à partir de leur nombre nombre l'espace à créer entre chaque IO.
Désormais sur la version la plus récente on calcule à l'aide du nombre d'ancre pour placer symétriquement les Entrées/Sorties au centre de la porte afin d'obtenir un coté esthétique.
Le calcul prend en compte de manière automatique la taille de la porte, la parité du nombre d'IO et l'espace entre chaque ancre pour assurer le meilleur placement.

### Traçage des câbles:
De manière algorithmique, le traçage de câble va chercher, ancre après ancre, à s'approcher de son objectif en partant de l'ancre de départ donné. Il va privilégier effectuer une montée plutôt que des déplacements latéraux et va faire des compromis en cas de restriction de déplacement lorsqu'une ancre qu'il veut traverser est déjà prise.