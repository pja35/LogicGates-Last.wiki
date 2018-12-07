## Installation Unity   
On peut retrouver l'installateur à ce lien:   
https://unity3d.com/fr/get-unity/download   
   
Après avoir fini l'installation il faut d'ouvrir le dossier "Unity Project" avec Unity.   
Vous pouvez d'or et déjà vérifier que tout fonctionne en appuyant sur Play.   

Pour compiler sur téléphone Android Unity aura besoin des outils de développement Java et Android.   

## Installation JDK 
Si vous avez déjà installé la jdk passez à l'étape suivante.   
On peut récupérer l'installateur à cette adresse:   
https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html  
   
Il faut choisir une des cases ayant cette entête "Java SE Development Kit " mais ne finissant pas par "Demos and Samples Downloads" il suffit d'accepter de télécharger en fonction de sa version du système d'exploitation et l'installer.
## Installation SDK
Attention: installer seulement SDK semble crasher, la solution est donc d'installer android studio puis de le supprimer.
Si vous avez déjà installé la sdk passez à l'étape suivante.   
On peut récupérer l'installateur à cette adresse:      
https://developer.android.com/studio 
   
Il suffit d'installer Android Studio et le lancer une fois afin qu'il télécharge la SDK.   
Si vous ne pensez pas réutilisez un Environnement de développement Android alors vous pouvez désinstaller Android Studio.

## Configuration Unity 
Il faut maintenant configurer Unity pour qu'il puisse compiler en utilisant les outils que l'on a d'installer.   
Dans Unity il faut aller dans Edit->Preferences->External Tools   
A partir de la on peut descendre jusqu'à la partie concernant Android.   
On peut voir les lignes SDK et JDK. De la il peut suffire d'appuyer sur browse pour qu'Unity vous informe qu'il a trouver un chemin vers ces outils que nous avons installé.   
Si pour les deux SDK et JDK le chemin est trouver automatiquement, la configuration est maintenant terminée.   
Si cela ne fonctionne pas il va ouvrir l'explorateur de fichier, il faudra alors indiquer vous même ou se trouve le fichier correspondant:   
*  Pour le SDK il faudra chercher l'endroit ou vous avez installer la SDK et indiquer ce dossier Android\sdk.
*  Pour le JDK le dossier à spécifier est de cette forme Java\jdk1.8.0_181.   

##  Compilation pour Android
Pour compiler il suffit d'aller dans File->Build Settings->Android cochez "Export Project" et cliquer sur Build.   
Cela va générer un .apk que vous pourrez lancer sur un smartphone Android après l'avoir transféré dessus. (Pensez juste à cliquer sur Switch platform après avoir cliqué sur Android et à télécharger le patch qui apparait quand vous cliquez dessus pour la 1er fois.)