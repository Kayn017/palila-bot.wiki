Un module est une partie du code qui sera exécutée au démarrage du bot **AVANT** la connexion du bot à Discord.

Un exemple de module vierge est disponible [ici](https://github.com/Kayn017/palila-bot/blob/main/modules/module.example).

Pour créer un nouveau module, ouvrez un terminal à la racine et tapez la commande
```bash
cp ./modules/module.example ./modules/<nom de votre module>.js
```
sur bash ou 
```powershell
Copy-Item .\modules\module.example .\modules\<nom de votre module>.js
```
sur PowerShell.

## Les propriétés d'un module

### name
Le nom du module

### description
Une courte description sur ce que fait ce module

### init(client)
La fonction qui sera exécutée au lancement du bot

Le paramètre `client` contient le client discord (pour plus de détails, voir la [documentation officielle](https://discord.js.org/#/docs/main/stable/class/Client))