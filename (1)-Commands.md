# Commands and Permissions:
**[] = Needed**  
**{} = Optional**  

_The permission pixelvip.cmd.player is given by default for players, and other perms only for OPs._  

## Player commands:
>Command: **/usekey [key]**  
Aliases: **/usarkey**  
Permission: **pixelvip.cmd.player**  
Description: _To use a generated key to activate a vip;_  
![](http://image.prntscr.com/image/0e1c17f4239f436a8bb81f896758c7da.jpeg)  

***

>Command: **/viptime**  
Aliases: **/tempovip**  
Permission: **pixelvip.cmd.player**  
Description: _If the player is vip, use to see the days left to end your vip;_  
![](http://image.prntscr.com/image/dc60f32149de44d284cd40d5fe0f5318.jpeg)  

***

>Command: **/setactive [group] {player}**  
Aliases: **/changevip, /trocarvip**  
Permission: **pixelvip.cmd.player (pixelvip.setactive for use with {player})**  
Description: _To change to other vip, if the player has activated more than one key;_  
![](http://image.prntscr.com/image/fbc774e8d9ff450188ef9bb2eaa46450.jpeg)  

## Admin commands:
>Command: **/newkey [group] [days] {uses}**  
Aliases: **/gerarkey**  
Permission: **pixelvip.cmd.newkey**  
Description: _To generate a new key based on configuration lentgh and existing Vip groups, and optional amount of uses of same key;_  
![](http://image.prntscr.com/image/35870a9f31c84ab6a05635396ce0a6fc.jpeg)  

***

>Command: **/newitemkey [cmd1, cmd2, ...]**  
Aliases: **/newikey, /gerarikey**  
Permission: **pixelvip.cmd.newitemkey **  
Description: _To generate a new ITEM key to give itens based on commands on use the key;_  
![](http://image.prntscr.com/image/35870a9f31c84ab6a05635396ce0a6fc.jpeg)  

***

>Command: **/additemkey [key] [cmd1, cmd2, ...]**  
Aliases: **/addikey**  
Permission: **pixelvip.cmd.additemkey **  
Description: _To add items(commands) to existing VIPs keys and ITEM keys;_  
![](http://image.prntscr.com/image/d2e0210d255c4cbdb23453c2e2d0da62.jpeg)  

***

>Command: **/delkey [key]**  
Aliases: **none**  
Permission: **pixelvip.cmd.delkey**  
Description: _To remove any type of generated key;_  
![](http://image.prntscr.com/image/6d0e29c7585143d0924967929bb4635c.jpeg)  

***

>Command: **/listkeys**  
Permission: **pixelvip.cmd.listkeys**  
Description: _To list all available Keys;_  
![](http://image.prntscr.com/image/7e0eaac175b74e13aa0411912f00a02a.jpeg)  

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

>Command: **/pixelvip reload**  
Permission: **pixelvip.cmd.pixelvip**  
Description: _To reload the configuration from file;_  

***
