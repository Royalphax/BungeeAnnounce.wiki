At first, i've created this plugin for more emancipation than `/alert`. Indeed, with command `/announce` you're able to send an announcement to all players on all of your bungee servers. Then, i've improved my plugin and now you can send a title or action or warn message. You can also create scheduled message to repeat every X seconds.

Finally, you can specify on which server a message will be displayed. Moreover, you can create announcements which will be displayed only for players who have a specific permission <i>(you may need [BungeePEXBridge](https://www.spigotmc.org/resources/bungeepexbridge.10839/))</i>.
You can also add your name in the config and specify that when you join a server it will be displayed a big title with written "Administrator (your name) joined !"​.

# Setup
To setup the plugin, that's as usual:
* Download the plugin.
* Drop it into your bungee/proxy's plugins folder.
* Restart your proxy server with `end` command.
* Edit the configuration file to suit your needs and reload the plugin with `/ba:reload`.
* Then, Have Fun !

# Configuration
Have a look at this amazing web page that I've developed to help you to configure Bungee Announce: https://roytreo28.github.io/BungeeAnnounce/config-tool/

# Commands
<> = required | () = permission​
* `/announce <announcement>` (bungeecord.command.announce) ➽ Send an announcement on all servers.
* `/colorcode` ➽ Display the color codes help.
* `/bwarn <message>` (bungeecord.command.warn) ➽ Send a warn message on all servers.
* `/sendsubtitle <fadeIn> <stay> <fadeOut> <message>` (bungeecord.command.sendsubtitle) ➽ Send a subtitle to all players.
* `/sendtitle <fadeIn> <stay> <fadeOut> <message>` (bungeecord.command.sendtitle) ➽ Send a title to all players.
* `/sendaction <message>` (bungeecord.command.sendaction) ➽ Send a message in action bar to all players.
* `/msg <player> <message>` ➽ Talk with players through servers. (You are able to change this command to /bmsg or whatever you want)
* `/reply <message>` ➽ Reply to the last player you talked with.
* `/ba:reload` (bungeecord.command.reload) ➽ Reload the plugin's configuration.

<i>Note: Permissions have to be assigned to your group in the bungeecord configuration file.</i>
# Developers / API
Hi developer! You're able to use my plugin to send announcement as in the following example:
```
BungeeAnnouncePlugin instanceAPI = BungeeAnnouncePlugin.getInstanceAPI();
instanceAPI.send([...]);
```
Learn more about the send method [here](https://roytreo28.github.io/BungeeAnnounce/javadoc/fr/asynchronous/bungeeannounce/BungeeAnnouncePlugin.html#send-fr.asynchronous.bungeeannounce.handler.AnnounceType-net.md_5.bungee.api.CommandSender-java.lang.String-java.util.List-boolean-java.lang.String-java.lang.Integer...-).

# Javadocs
https://roytreo28.github.io/BungeeAnnounce/