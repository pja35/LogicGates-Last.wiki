
### Écrans du jeu:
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

#### Écrans de jeu

![](https://github.com/jC2862/LogicGate3/blob/master/Screenshot/niveau3.png)

Code couleur:
* Rouge: Le jeu bug sans cela
* Rouge clair: On ne pourra pas jouer normalement sans.
* Vert: Rajoute des fonctionnalités utiles.

| Nom de l'objet | Description |
| ------------- | ------------- |
| A  | Normalement générés automatiquement par Unity à la création d'une nouvelle scène (sinon on peut les creer comme des objets unity de base). La caméra doit être en mode orthographic avec une taille de 100 et le canevas en mode screen-space --caméra. |
| Pop-up  | Peut être désactivé pour ne rien afficher à l'utilisateur on peut aussi changer son texte.( Pour le moment il réparait à chaque réinitialisation du réseau.)|
| LevelName | Affiche le nom du niveau actuel dans la scène.|
| PreviousButton/NextButton| Permet de naviguer entre les niveaux du mode aventure. |
| QuitButton | Charge la scène du menu principal.|
| OptionButton | Charge la scène des options en la superposant à la scène actuelle.|
| Toolbox | Pour choisir quelles portes l'utilisateur pourra poser dans un niveau. Pour éditer modifiez le script Toolbox attaché à l'objet Toolbox. Il faudra modifier la taille des trois liste publiques ce qui permet pour chaque portes de la toolbox de choisir sont type ainsi que son nombre d'entrées et sorties. (Les types de portes possibles sont visibles dans le gros switch au début du code de toolxbox, ceci devra être modifié pour un mode respectueux des principes SOLID si nous ne l'avons pas fait).
| GridHolder | Chargé de générer toutes les ancres du jeu puis d’instancier, placer et connecter tous les objets ayant le tag "DevPlaced"(Ceux-ci doivent obligatoirement implémenter l'interface DevObjInit). Pour utiliser correctement les emplacements de portes InitialState doit être mis à faux depuis l'éditeur. On peut aussi modifier les nombre d’ancres de la grille et le matériel des ancres. |
| Switch | Doit avoir le tag DevPlaced. On peut définir une connexion initiale depuis l'éditeur en éditant les variables publiques InitialConnection et InputNumber du script SwitchChanger attaché au switch. Initial connexion prend un GameObject et un numéro d'input auquel se connecter. Attention: le gameObject doit soit avoir des inputs ou en générer au moment de la création du jeu via l'interface DevObjInit. |
| CursedSwitch| Non présent dans le schéma. Switch sans interaction entouré d'une aura indiquant que le changement de tension est impossible. |
| Lamp | S'allume si elle reçoit du courant. |
| LampWin | Se comporte comme Lamp mais en plus permet de passer au niveau suivant si on l’allume à l'aide d'une fenêtre popup. |
| AdminGate | Les portes placées par les développeurs. Doivent avoir le tag DevPlaced. On peut les personnaliser en changeant les valeurs du script AdminScript qui leurs sont attachées depuis l'éditeur. Pour changer leur type et I/O: donner un GameObject possédant un comportement à Comp(Trouvable dans OurScript/Porte/Comportement)  et changer la valeur de Nb_outputs et Nb_inputs. La variable symbole défini ce qui sera écris sur la porte. Pour choisir les connections initiales: changer la taille de ListToConnecte puis leur donner un GameObject comme pour le Switch on peut choisir l'input auquel se connecter via la liste Connections IO. La porté généré automatique ses I/O à la création du jeu.|
| Parameters | Utilisé pour charger, sauvegarder et acceder aux paramètres. Celui-ci possède un script l’empêchant d’être detruit entre les scènes. Il est créé dans le menu principal. |
| Speaker | Comme Parameters mais chargé de jouer les sons du jeu et la musique principale. |
| Emplacement porte | Non présent sur le dessins. Doit être utilisé avec un grille ayant un InitialState à faux car il fonctionne en rajoutant une grille libre à la grille. Permet en jeu d'avoir une porte avec un comportement defini par le joueur en glissant une porte de la toolbox sur l'emplacement.|
| Entrées/Sorties| Non présentes sur le schéma. Doivent avoir le tag Input ou Output. Sont générées automatiquement par les portes. |


Notes: 
* Les connections initiales ne seront pas déconnectables par les joueurs.
* Tous les objets ayant le comportement d'un Switch, lampe ou porte initiales doivent avoir le tag DevPlaced et implémenter l'interface DevObjInit.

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