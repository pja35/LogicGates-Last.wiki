### Précision sur les tags:
* Parameters: pour les objets se comportant comme le préfab parameters.
* Speaker: comme le précédent mais avec speaker.
* Anchor: permet de trouver les ancres crées par GridHolder. Peut sans doute être supprimée le code en remplaçant la recherche à ce tag en regardant dans la liste des ancres de LevelGrid.
* Input/Output: pour localiser les I/O du jeu lors du traçage de câble et de la connection. Ce tag est automatiquement assigné aux I/O lors de leur création.
* Lamp/Switch maintenant inutile.
* DevPlaced: pour repérer les objets placées par les utilisateur. Si vous assignez ce tag à un objet vous devez le faire implémenter DevObjInit.
* Pop-up: pour repérer les pop-up d'information.