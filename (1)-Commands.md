# Commands and Permissions:
**[] = Needed**  
**{} = Optional**  

_The permission pixelvip.cmd.player is given by default for players, and other perms only for OPs._  

# Player commands:
>Command: **/usekey [key|transaction ID]**  
Aliases: **/usarkey**  
Permission: **pixelvip.cmd.player**  
Description: _To use a generated key to activate a vip or use the payment/order id to self activation;_  

***

>Command: **/viptime**  
Aliases: **/tempovip**  
Permission: **pixelvip.cmd.player**  
Description: _If the player is vip, use to see the days left to end your vip;_  

***

>Command: **/setactive [group] {player}**  
Aliases: **/changevip, /trocarvip**  
Permission: **pixelvip.cmd.player (pixelvip.cmd.setactive for use with {player})**  
Description: _To change to other vip, if the player has activated more than one key;_  

***

>Command: **/getvariant [id] [var name]**  
Aliases: **/getvar, /getv**  
Description: _Allow the player to get available variants from a previous key activation;_  
Permission: **pixelvip.cmd.player**  


***

# Admin commands:
>Command: **/newkey [group] [days] {uses}**  
Aliases: **/gerarkey**  
Permission: **pixelvip.cmd.newkey**  
Description: _To generate a new key based on configuration lentgh and existing Vip groups, and optional amount of uses of same key;_  

***

>Command: **/newitemkey [cmd1, cmd2, ...]**  
Aliases: **/newikey, /gerarikey**  
Permission: **pixelvip.cmd.newitemkey **  
Description: _To generate a new ITEM key to give itens based on commands on use the key;_  

***

>Command: **/additemkey [key] [cmd1, cmd2, ...]**  
Aliases: **/addikey**  
Permission: **pixelvip.cmd.additemkey **  
Description: _To add items(commands) to existing VIPs keys and ITEM keys;_  

***

>Command: **/delkey [key]**  
Aliases: **none**  
Permission: **pixelvip.cmd.delkey**  
Description: _To remove any type of generated key;_  

***

>Command: **/listkeys**  
Permission: **pixelvip.cmd.listkeys**  
Description: _To list all available Keys;_  

***

>Command: **/removevip [player vip] {group}**  
Aliases: **/delvip**  
Permission: **pixelvip.cmd.removevip**  
Description: _To remove a vip of a player, or remove all vips of player (if more than one key activated and if {group} is not specified), and put the player back on previous group;_  

***

>Command: **/addvip [player] [group] [days]**  
Aliases: **/givevip, /darvip**  
Permission: **pixelvip.cmd.addvip**  
Description: _To add a vip for player without key, giving the itens on activation. If used in an existing vip plan, the days will be added;_  

***

>Command: **/setvip [player] [group] [days]**  
Permission: **pixelvip.cmd.setvip**  
Description: _To add a vip for player without key and without send activation itens. This command is like a silent activation. If used in an existing vip plan, the days will be added;_  

***

>Command: **/sendkey [player] [key|vip group] [days] {uses}**  
Permission: **pixelvip.cmd.sendkey**  
Aliases: **/enviarkey**  
Description: _To generate a key and send to a player, or send a previous generated key;_  

***

>Command: **/givepackage [player] [id]**  
Aliases: **/gpkg, /gpackage, /givep**  
Permission: **pixelvip.cmd.givepackage**  
Description: _To give a package of commands and variants (if setup) to player. Commonly used by console for self activations;_  

***

>Command: **/listpackages**  
Aliases: **/listp**  
Permission: **pixelvip.cmd.listpackage**  
Description: _To list all available packages and if has variants;_  

***

>Command: **/addpackage [id] [hand|command] {command1, command2}**  
Aliases: **/addp**  
Permission: **pixelvip.cmd.addpackage**  
Description: _To add a package from your item hand or a command with {p} as placeholder;_  

***

>Command: **/delpackage [id]**  
Aliases: **/delp**  
Permission: **pixelvip.cmd.delpackage**  
Description: _To remove a package;_  

***

>Command: **/pixelvip reload**  
Permission: **pixelvip.cmd.pixelvip**  
Description: _To reload the configuration from file;_  

***
