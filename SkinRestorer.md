**Homepage:** https://www.spigotmc.org/resources/skinsrestorer.2124/<br />
**Download:** https://www.spigotmc.org/resources/skinsrestorer.2124/history<br />

--
SkinsRestorer is a plugin that can change your skin to a skin of another player in the server with just one command.<br />
It can also restore the skins for offline mode servers and give them the ability to change their skins too.

###Install:
####For Spigot & CraftBukkit:<br />​
* Place the plugin in <code>/plugins/</code> folder
* Restart the server
* Optional Edit the config inside <code>/plugins/SkinsRestorer/</code> folder

####For BungeeCord:<br />​
* Place the plugin in <code>/plugins/</code> folders of every server
* Place the plugin in <code>/plugins/</code> folder of bungeecord
* Restart the server
* Optional Edit the config inside <code>/plugins/SkinsRestorer/</code> folder.
* For Instant skin updates Place the plugin in all other Spigot.servers <code>/plugins/</code> folders and make sure you have <code>bungeecord:true</code> in each spigot.yml

###Commands:
**Player commands:** (<code>skinsrestorer.playercmds</code>)<br />
<code>/skin <skinname></code> - Sets your skin

**Admin commands:** (skinsrestorer.cmds)<br />
<code>/sr set <playername> <skinname></code> - Sets player's skin<br />
<code>/sr reload</code> - Reloads config and locale<br />
<code>/sr props <playername></code> - Returns properties of a player<br />
<code>/sr debug</code> - Creates a debug.txt file with useful info<br />
<code>/sr drop <skinname></code> - Removes skins data from database