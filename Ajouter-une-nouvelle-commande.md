Un exemple de commande vierge est disponible [ici](https://github.com/Kayn017/palila-bot/blob/main/commands/command.example).

Pour créer une nouvelle commande, ouvrez un terminal à la racine et tapez la commande 
```bash
cp ./commands/command.example ./commands/<nom de votre commande>.js
```
sur Bash ou 
```powershell
Copy-Item .\commands\command.example .\commands\<nom de votre commande>.js
```
sur PowerShell.

## Les propriétés d'une commande

### name
Le nom de la commande
Il s'agit de ce que l'utilisateur doit taper pour exécuter la commande. 

**Exemple :**
Pour avoir une commande `ping`, mettez 
```js
const name = "ping";
```
et l'utilisateur devra taper la commande ainsi <br>
![screen_ping_palilabot](https://github.com/Kayn017/palila-bot/blob/main/doc/wiki/img/screen_palila_bot_ping.png)

### synthax
La synthaxe de la commande <br>
Il s'agit de comment les utilisateurs doivent utiliser la commande (présence d'arguments, de sous commandes, etc)

**Exemple :**
La commande `help` peut accepter un argument : il s'agit du nom de la commande dont on veut afficher les détails.
Mettez donc 
```js
const synthax = `${name} <commande>`
```
Pour plus de flexibilité, il est recommandé de formater la synthaxe de sorte à utiliser la variable `name` de la commande.

### description
Une courte description de ce que fait la commande

### explication
Une explication détaillée de ce que fait la commande <br>
Vous pouvez y lister la liste des arguments acceptés ou des sous-commandes existantes, par exemple.

### author
L'auteur de la commande

### execute(message, args)
Le code de la commande en elle-même <br>
Le paramètre `message` contient le message qui a déclenché la commande (pour plus de détails, voir la [documentation officielle](https://discord.js.org/#/docs/main/stable/class/Message)). <br>
Le paramètre `args` est un tableau de `string` contenant tout les arguments entrés par l'utilisateur.


