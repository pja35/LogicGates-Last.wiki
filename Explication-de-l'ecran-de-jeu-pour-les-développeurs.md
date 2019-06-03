### Écran de jeu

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
* Les connections initiales et les portes ne seront pas déconnectables et déplaçables par les joueurs dans les niveaux du mode aventure.
* Tous les objets ayant le comportement d'un Switch, lampe ou d'une porte initiale doivent avoir le tag DevPlaced et implémenter l'interface DevObjInit.