Le code du Palila bot est agencé ainsi : 

#### bin
Les fichiers executables utilisés par le bot

#### commands
Le dossier contenant toutes les commandes du bot

Il est possible d'ajouter des sous-commandes. Ces dernières se trouvent dans le dossier `commands/<nom de la commande>_subcommands`.

#### config
Le dossier contenant tout les fichiers de configuration globals

#### log
Le dossier contenant tout les logs du bot

#### modules 
Le dossier contenant tout les modules du bot

#### resources
Le dossier contenant toutes les images, vidéos, musiques, etc...

#### services
Le dossier contenant tout les services : des fonctions génériques pouvant être utilisées théoriquement partout dans le bot

#### worker
Le dossier contenant tout les workers : des morceaux de codes exécutés dans un autre thread 