# BungeeCoord plugin (Not available on Sponge)
PixelVip is ready(beta) to work in bungeecoord, to sync all Vip plans between all your Bungee servers.  

## How to install:
* Download the [PixelVip (Bungee embedded)](http://host.areaz12server.net.br:8081/job/PixelVip/lastBuild/) and put in your BungeeCoord plug-ins folder;
* Download the [latest version of plugin](http://host.areaz12server.net.br:8081/job/PixelVip/lastBuild/) and on your Spigot servers, go to /plugin/PixelVip and change this options on config.yml: ![](https://proxy.spigotmc.org/ea655124cb1cf32f06a7b09a50af20ef5fa87244?url=http://image.prntscr.com/image/67be9a59063c4419ad1e61804fe5bef9.jpeg)
* On serverID put the name of your server like you used on BungeeCooord config.yml. You need to give the same ID to do not make the sync loop on every command/syncronization;
* You need to add the same groups on all servers in your permissions plugin;
* Use /pixelvip reload after finish the changes;

## How this sync works:
When someone use a PixelVip command in one of the server with sync enabled, the argumments will be sent to all other server with bungee sync enabled.
The sync DONT use schedulers! This sync will only send argumments when a player:
* Activate a key;
* Generate a key;
* Change the vip to other (if more than one is activated);
* On vip finish;
* On Vip removed;

## Notes about BungeeCoord:
BungeeCoord need at least one player online on Bungee server to receive the argumments. Then if theres no player online in one of the Sync servers, the action will be pendente until a player join on server.
This feature is not 100% tested (but is 90%) waiting to be tested on more ambients and situations i can test on my server and on my off-line server.