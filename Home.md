# Bienvenue sur le projet LogicGate

C'est un projet qui a pour but d'initier les enfants aux portes logiques de manière ludique.
Ce projet est développé sur le moteur de jeu Unity3D. 

## Installer le jeu
Pour installer le jeu il suffit de télécharger:
* Pour Android: Il faut télécharger le fichier .apk dans le dossier LogicGateAndroid l'envoyer sur votre téléphone et le lancer. Il vous proposera ensuite de l'installer.
* Pour PC: Il faut télécharger le fichier contenu dans le dossier LogicGatePC il contient un exécutable qu'il suffit de lancer pour démarrer le jeu. (Version non vraiment réalisée un portage sera nécsessaire.)

## Éditer le jeu
Pour pouvoir modifier le jeu avec Unity il faut télécharger le dossier LogicGateDev et ouvrir celui-ci comme un nouveau projet Unity.

# Manuel d'utilisation

## Pour un joueur:
### Menu principal:
Permet d’accéder aux options, crédits, mode bac à sable et mode campagne. Le bouton unlocker sert à verrouiller et déverrouiller des niveaux de jeu.
Le bouton quitter permet de fermer le jeu.

### Options:
On peut régler le volume des sons du jeu et activer ou désactiver les vibrations.

### Mode bac à sable et écrans de jeu:
Pour placer une porte touchez dans la barre en bas de l'écran et déplacez là jusqu’à l’endroit souhaité en maintenant votre doigt appuyé puis relâchez là.
Pour détruire une porte déposez la sur la poubelle.
Pour connecter une porte appuyez une des ses flèches rouges et maintenez votre doigt appuyé. Un trait gris devrait alors se créer avec l'entrée connectable la plus proche de votre doigt. Pour changer d'entrée déplacer simplement votre doigt vers une autre entrée. Pour vous connecter relâchez simplement votre doigt.
Pour couper un fil cliquez sur la flèche rouge auquel il est connecté. Attention: on ne peut pas couper les fils faits automatiquement.
On peut changer les options ou quitter la partie depuis l'écran de jeu.
Pour réinitialiser le niveau cliquez sur là flèche ronde en bas à gauche.
Pour changer la valeur d'un interrupteur cliquez dessus.
Les lampes doivent être reliés à un porte mais ne peuvent pas se connecter directement à un interrupteur. Le but est d'arriver à allumer la lampe.

### Sélecteur de niveau.
Pour lancer un niveau cliquez sur le bouton correspondant. Les niveaux en gris ne sont pas encore déverrouillées.

## Pour un développeur:

### Écrans du jeu:
#### Options:
Un bouton non activé pour changer est présent pour la scène. Il pourra être activé pour permettre à l'utilisateur de changer la couleur des fils ou portes.
#### Unlocker vous permet de verrouiller ou déverrouiller des niveaux à volonté. Il ne devra pas être accessible à l'utilisateur dans la version finale.

#### Bac à sable:
Permet de tester le bon fonctionnement du jeu et se comporte comme une écran de jeu normal sauf que allumer les lampes ne fait pas passer au niveau suivant.

#### Sélecteur de Niveaux:
On peut régler les nombre de lignes et de colonnes ainsi que le décalage du menu dans l'écran. Pour modifier cela il faut changer les valeurs du script Levels Grid attaché au canvas de la scène MenuNiveau depuis l'éditeur Unity. On devra sans doute le modifier pour le portage sur PC.

#### Crédits:
On ne touche pas au tourbillon de billets.

#### Écrans de jeu et bac à sable

IMAGE DE NIVEAU

Code couleur:
* Rouge: Le jeu bug sans cela
* Rouge clair: On ne pourra pas jouer normalement sans.
* Vert: Rajoute des fonctionnalités utiles.

| Numéro de l'objet | Description |
| ------------- | ------------- |
| A  | Générés automatiquement par Unity. La caméra doit être en mode orthographic avec une taille de 100 et le canevas en mode screen-space --caméra. |
| Pop-up  | Peut être désactivé pour ne rien afficher à l'utilisateur on peut aussi changer son texte.|
| QuitButton | Charge la scène du menu principal.|
| OptionButton | Charge la scène des options en la superposant à la scène actuelle.|
| Bin | Pour détruire les portes, peut être remplacé par n'importe quel objet appelé Bin |
| Toolbox | Pour choisir quelles portes l'utilisateur pourra poser dans un niveau. Pour éditer modifiez le script Toolbox attaché à l'objet Toolbox. Il faudra modifier la taille des trois liste publiques ce qui permet pour chaque portes de la toolbox de choisir sont type ainsi que son nombre d'entrées et sorties. (Les types de portes possibles sont visibles dans le gros switch au début du code de toolxbox, ceci devra être modifié pour un mode respectueux des principes SOLID si nous ne l'avons pas fait).
| GridHolder | Chargé de générer toutes les ancres du jeu puis d’instancier, placer et connecter tous les objets ayant le tag "DevPlaced"(Ceux-ci doivent obligatoirement implémenter l'interface DevObjInit). Pour utiliser correctement les emplacements de portes InitialState doit être mis à faux depuis l'éditeur. On peut aussi modifier les nombre d’ancres de la grille et le matériel des ancres. |
| Switch | Doit avoir le tag DevPlaced. On peut définir une connexion initiale depuis l'éditeur en éditant les variables publiques InitialConnection et InputNumber du script SwitchChanger attaché au switch. Initial connexion prend un GameObject et un numéro d'input auquel se connecter. Attention: le gameObject doit soit avoir des inputs ou en générer au moment de la création du jeu via l'interface DevObjInit. |
| Lamp | S'allume si elle reçoit du courant. |
| LampWin | Non présente dans l'écran. Se comporte comme une lampe normale mais fait passer au niveau suivant si on l’allume |
| Reset | Réinitialise le niveau si on clique dessus. Pour le moment le Pop-Up réapparaitra à chaque fois.
| AdminGate | Les portes placées par les développeurs. Doivent avoir le tag DevPlaced. On peut les personnaliser en changeant les valeurs du script AdminScript qui leurs sont attachées depuis l'éditeur. Pour changer leur type et I/O: donner un GameObject possédant un comportement à Comp(Trouvable dans OurScript/Porte/Comportement)  et changer la valeur de Nb_outputs et Nb_inputs. La variable symbole défini ce qui sera écris sur la porte. Pour choisir les connections initiales: changer la taille de ListToConnecte puis leur donner un GameObject comme pour le Switch on peut choisir l'input auquel se connecter via la liste Connections IO. La porté généré automatique ses I/O à la création du jeu.|
| Parameters | Utilisé pour charger, sauvegarder et acceder aux paramètres. Celui-ci possède un script l’empêchant d’être detruit entre les scènes. Il est créé dans le menu principal. |
| Speaker | Comme Parameters mais chargé de jouer les sons du jeu et la musique principale. |
| Emplacement porte | Non présent sur le dessins. Doit être utilisé avec un grille ayant un InitialState à faux car il fonctionne en rajoutant une grille libre à la grille. |
| Entrée/Sorties| Non présentes sur le schéma. Doivent avoir le tag Input ou Output. Sont générées automatiquement par les portes. |

Notes: 
* Les connections initiales ne seront pas déconnectables par les joueurs.
* Tous les objets ayant le comportement d'un Switch, lampe ou porte initiales doivent avoir le tag DevPlaced et implémenter l'interface DevObjInit.

### Précision sur les tag:
* Parameters: pour les objets se comportant comme le préfab parameters.
* Speaker: comme le précédent mais avec speaker.
* Anchor: permet de trouver les ancres crées par GridHolder. Peut sans doute être supprimée le code en remplaçant la recherche à ce tag en regardant dans la liste des ancres de LevelGrid.
* Input/Output: pour localiser les I/O du jeu lors du traçage de câble et de la connection. Ce tag est automatiquement assigné aux I/O lors de leur création.
* Lamp/Switch maintenant inutile.
* DevPlaced: pour repérer les objets placées par les utilisateur. Si vous assignez ce tag à un objet vous devez le faire implémenter DevObjInit.
* Pop-up: pour repérer les pop-up d'information.

### Les préfabs:
Les préfabs à utiliser dans l'éditeur sont dans le dossier préfab. Ceux disponibles dans le dossier ressources ne doivent pas être déplacés car ils sont chargés en jeu via une fonction prenant leur emplacement.

### Rajouter un niveau:
La nouvelle scène devra impérativement comme nom: NiveauxX avec X le numéro du niveau voulu. Le plus simple pour en refaire un est de copier un existant puis de modifier le nombre de switch et lampes, rajouter des adminGate et éditer leurs caractéristiques ainsi que celles de la toolbox.
Après avoir crée le niveau la variable nbLevels du script paramètre doit être augmenté pour permettre au menu des niveaux de l'afficher.

# Pour les bugs et choses à faire consulter la section Issues de gitHub.


# Auteurs
* Devaux Cédric
* Topalian Jeremy
* Sefer William
* Clain Jordan
