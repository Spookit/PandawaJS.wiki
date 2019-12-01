# Creating Pandawa Package
Pandawa Package is a container for your script, its like plugin jar.<br>
Pandawa Package can contains pandawa.yml to specify more information about the package.<br>
Pandawa Package contains all scripts and resource files.<br>
To create a pandawa package, all you need is to zip the entire script, and also put pandawa.yml in it<br>
(optional). The zip can contains any files or any scripts.<br>
Pandawa Package can be also a Directory/Folder that contains collections of script, pandawa.yml, and<br>
resource files.<br>
## Package Installation
- get the pandawa package file (.zip or zipped folder)<br>
- put it in `./plugins/PandawaJS/scripts/`<br>
- restart the server or do `/pdw reload`<br>
# Pandawa Package Properties
Pandawa Package Properties contains useful data for PandawaJS and for your scripts,<br>
PandawaJS will read `pandawa.yml` as your package properties and will use it<br>
to load your script. This is optional, if you didn't include this file on your package,<br>
PandawaJS will ignore it and will load all script at the same time, this is also happened<br>
if you don't specify `main` field on `pandawa.yml`.<br>
```yaml
name: PandawaJS # the package name, avoid using name "default" as it will interrupt other packages
author: Septogeddon # the author
main: Main # the main script, in this example case "Main.js" (optional). If defined it will only run Main script, the other script can be called from Main Script
version: # the version string
dependencies: [] # list of dependencies (PandawaPackage dependencies, not Plugin dependencies)
libraries:
- exampleLib # assuming that you have 'exampleLib.jar' on your package
```
Put that file inside of your package zip or folder.<br>
example file: https://pastebin.com/wM7QHMWR<br>
## Including Libraries On Your Package
To do this, you can put the jar on the package folder/zip.<br>
And then put the file name of the library (without.jar, example Shop.jar -> Shop),<br>
on pandawa.yml (if you don't have it then create one.)<br>
See [Pandawa Package Properties](#pandawa-package-properties)<br>
See [Java Libraries](#java-libraries)<br>
# Managing Java Objects
## Using Java Object
All Common Java Objects mostly imported by default. Otherwise you have to import it.<br>
Default classes list: https://pastebin.com/raw/phZrZBcH<br>
### Example Usage
```javascript
Packages.java.io.File; // this is basically import the class
Packages.java.io.FileInputStream;
var fis = new FileInputStream(new File("C:/hello.txt"));
```
## Reflections
All java objects imported to this plugin will actually imported as reflection<br>
so, you can get any private fields or call any private methods without using Java Reflection.<br>
## Java Libraries
Java libraries allows you to do complex things using simple function.<br>
This can be found in `./plugins/PandawaJS/libraries/`.<br>
### By default, PandawaJS included these libraries
- Apache Commons IO 2.5<br>
- Apache Commons Lang3 3.0<br>
- Gson 2.8.2<br>
- Jsoup 1.11.3<br>
You can add more libraries by placing the jar inside libraries folder.<br>
Bonus: You can add JavaCord to work with Discord bot management!<br>
# Default Implemented Functions
### log(Object)
print something to console<br>
similar to println writeln console.log<br>
### isPlayer(Object)
check if an object is a player<br>
return true if object is player, false otherwise<br>
### toStringObject(Object)
deep to string object, could be an array<br>
### createConfig()
similar to "new Yaml()"<br>
See [Yaml](#yaml)<br>
### identify(Object)
print Object class name to console, used for debugging purpose<br>
### player(String)
get online player<br>
See [Players](#players)<br>
### color(String)
colorize the string using bukkit color<br>
### getServer()
return server instance<br>
See [org.bukkit.Server](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Server.html)<br>
### $()
See [getServer()](#getserver)<br>
### server()
See [getServer()](#getserver)<br>
### registerCommand(function(sender,arguments))
Deprecated and should not be used.<br>
Use `Commands['commandName']` instead<br>
See [Command builder](#command-builder)<br>
### async(function() return Object)
Run a task asynchronously (outside of Bukkit thread)<br>
return a Future object that could get the result object of a task if the task returns something<br>
##### Example Usage
```javascript
var promise = async(function() {
	log('this is async function');
	return 'this is awesome');
});
var awesomeString = promise.get();
log(awesomeString); // prints 'this is awesome'
```
### async(function(), number)
Run a task asynchronously with a delay<br>
does not return a Future object<br>
### async(function(), number, number)
Run a task asynchronously with a delay and run delayed repeatedly<br>
function() - the function<br>
number - delay ticks<br>
number - period ticks<br>
### sync(function() return Object)
Similar to async but runs synchronously (inside Bukkit thread)<br>
### sync(function(), number)
Similar to async but runs synchronously (inside Bukkit thread)<br>
### sync(function(), number, number)
Similar to async but runs synchronously (inside Bukkit thread)<br>
### seconds(number)
convert seconds to ticks<br>
### minutes(number)
convert minutes to ticks<br>
### hours(number)
convert hours to ticks<br>
### days(number)
convert days to ticks<br>
# Default Imported Class
## GUI
This class allows you to create GUI<br>
### Initiate The Class
#### Example Usage
```javascript
var gui = new GUI(title,size);
var gui = new GUI(title,InventoryType);
```
See [org.bukkit.inventory.InventoryType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/InventoryType.html)<br>
### Put Items to GUI
#### Example Usage
```javascript
var gui; // the gui
gui[0] = Items.APPLE; // put an Apple to slot 0
gui[1] = Items.GOLDEN_APPLE.executor(function(event) {
	log('Golden Apple is clicked');
}); // put a Golden Apple with executor in it to slot 1
```
### Open the Inventory to a Player
#### Example Usage
```javascript
var gui; // the gui
gui.open('Septogeddon');
//or
gui.open(Players.Septogeddon);
gui.open(Players['Septogeddon']);
```
### Clearing the GUI
#### Example Usage
```javascript
var gui; // the gui
gui.clear();
```
### Close All GUI Viewer
#### Example Usage
```javascript
var gui; // the gui
gui.closeAll(); // all players that viewing the GUI, will be closed.
```
### Functions
`GUIBuilder#open(Object)` open the gui to a player<br>
`GUIBuilder#fillEmpty(Item)` fill empty the gui<br>
`GUIBuilder#fill(Item)` fill the gui<br>
`GUIBuilder#clear()` clear the gui<br>
`GUIBuilder#closeAll()` close all viewers<br>
## Yaml
This class allows you to load .yml files<br>
### Initiate The Class
#### Example Usage
```javascript
var yaml = new Yaml();
var yaml = createConfig();
var yaml = Files['config.yml'].loadConfig();
var yaml = new Yaml(Files['config.yml']);
```
### Get Object from Config
#### Example Usage
```javascript
var yaml; // the instance
yaml.paths;
yaml['paths']['anotherpath'];
yaml.balance.Septogeddon;
yaml.balance['Septogeddon'];
```
### Set Object to Config
#### Example Usage
```javascript
var yaml; // the instance
yaml.paths = 'nothing';
```
### Delete Object from Config
#### Example Usage
```javascript
var yaml; // the instance
delete yaml.paths;
//or
yaml.paths = null;
```
### Saving the Config
#### Example Usage
```javascript
var yaml; // the instance
Files['config.yml'].write(yaml);
```
## Hooks
This class allows you to listen to plugin events<br>
### Listen on Pandawa Plugin Disable
#### Example Usage
```javascript
Hooks.onDisable(function() {
	// codes run when PandawaJS is disabling
});
```
## NMS
This class allows you to get net.minecraft.server.$version classes<br>
### Getting NMS Classes
#### Example Usage
```javascript
NMS.PacketPlayOutChat;
NMS['EntityPlayer'];
```
## CraftBukkit
This class allows you to get org.bukkit.craftbukkit.$version classes<br>
### Getting CraftBukkit Classes
#### Example Usage
```javascript
CraftBukkit.CraftServer;
CraftBukkit['CraftServer']
```
## Craft
Similar to CraftBukkit<br>
See [CraftBukkit](#craftbukkit)<br>
## InventoryType
An enum to inventory types<br>
See [org.bukkit.inventory.InventoryType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/InventoryType.html)<br>
## Command Builder
This allows you to register a command<br>
### Creating a Command Builder
#### Example Usage
```javascript
var cmd = Commands['commandName']
```
### Adding Command Aliases
#### Example Usage
```javascript
var cmd;
cmd.also('aliasName');
cmd.alias('aliasName'); // alias = also
cmd.also('aliasName').also('aliasName2').alias('aliasName3');
```
### Setting Permission
#### Example Usage
```javascript
var cmd;
cmd.permission('permission.example');
cmd.permissionMessage('You dont have permission fool!');
```
### Adding Executor
#### Example Usage
```javascript
var cmd;
cmd.executor(function(sender,args)) {
	// sender is org.bukkit.command.CommandSender
	// args is String array (String[])
);
```
See [org.bukkit.command.CommandSender](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/command/CommandSender.html)<br>
### Adding Tab Completer
#### Example Usage
```javascript
var cmd;
cmd.tabcompleter(function(sender,args)) {
	// sender is org.bukkit.command.CommandSender
	// args is String array (String[])
	// must return a String array
	return ['completer','here'];
};
```
See [org.bukkit.command.CommandSender](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/command/CommandSender.html)<br>
### Registering the Command
#### Example Usage
```javascript
var cmd;
cmd.register();
```
### Unregistering the Command
#### Example Usage
```javascript
var cmd;
cmd.unregister();
```
## Listener Builder
This allows you to listen Bukkit / Plugin events<br>
### Creating the Listener
#### Example Usage
```javascript
var listener = Events['event name']
var listener = Events['com.example.plugin.events.ExamplePluginEvent']
var listener = Events['player.PlayerJoinEvent']
```
### Listening the Event
#### Example Usage
```javascript
var listener; // listener builder instance
listener.listen(function(event)) {
	//do something with the event
});
// #listen(PRIORITY, FUNCTION)
listener.listen('LOWEST',function(event)) {
	//do something with the event
});
```
### Unlisten the Listener Builder
#### Example Usage
```javascript
var listener; // listener builder instance
listener.unregister();
```
## Entity Builder
This allows you to spawn an Entity<br>
### Creating the Builder
#### Example Usage
```javascript
var entity = Entities.ENTITY_TYPE;
var entity = Entities.ARMOR_STAND;
var entity = Entities['ARMOR_STAND']
```
### Spawning the Entity
#### Example Usage
```javascript
var entity;
var playerExample;
entity.spawn(LOCATION);
entity.spawn(new Location(Worlds['world_nether'],10,10,10));
entity.spawn(playerExample.getLocation());
```
See [org.bukkit.Location](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Location.html)<br>
See [org.bukkit.entity.Player](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Player.html)<br>
## Item Builder
This allows you to create an Item<br>
### Creating an Item
#### Example Usage
```javascript
Items.APPLE;
Items['APPLE'];
```
Available Functions<br>
`ItemBuilder#executor(function(clickEvent));` Set the executor for GUI Click<br>
`ItemBuilder#name(String)` set the display name<br>
`ItemBuilder#lore(String...)` set the lore<br>
##### Example Usage
```javascript
var item;
item.lore('this','is','multiple','line','lore');
```
`ItemBuilder#meta(function(meta));` consume the ItemMeta<br>
See [org.bukkit.inventory.meta.ItemMeta](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/meta/ItemMeta.html)<br>
`ItemBuilder#flag(String...)` set the flags<br>
See [org.bukkit.inventory.ItemFlag](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)<br>
##### Example Usage
```javascript
var item;
item.flag('HIDE_ENCHANTS');
item.flag(); // will use all flags
item.flag('HIDE_ENCHANTS', 'HIDE_UNBREAKABLE');
```
`ItemBuilder#unbreakable(boolean)` set unbreakable<br>
`ItemBuilder#type(String)` set the type<br>
`ItemBuilder#amount(number)` set the amount<br>
`ItemBuilder#enchant(String,level)` add the enchantment<br>
See [org.bukkit.enchantments.Enchantment](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)<br>
`ItemBuilder#unenchant(String)` remove the enchantment<br>
and more from [org.bukkit.inventory.ItemStack](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemStack.html)<br>
## File Streamer
This allows you to control file from your script package configuration folder ("./plugins/PandawaJS/configurations/<packageName>/")<br>
### Creating the Streamer
#### Example Usage
```javascript
Files['config.yml']
```
### Available Functions
`FileStreamer#input()` return InputStream<br>
`FileStreamer#output()` return OutputStream<br>
`FileStreamer#reader()` return Reader<br>
`FileStreamer#writer()` return Writer<br>
`FileStreamer#write(Object)` write Stringified Object<br>
`FileStreamer#readAll()` read file and return String<br>
`FileStreamer#loadConfig()` read file as Yaml config<br>
`FileStreamer#copy(InputStream)` write from inputstream<br>
and more from [java.io.File](https://docs.oracle.com/javase/7/docs/api/java/io/File.html)<br>
## Potion Builder
This allows you to create PotionEffect object to apply on a LivingEntity (player, animals, monsters, creature)<br>
### Creating the Builder
#### Example Usage
```javascript
Potions['SPEED'];
Potions.JUMP;
```
See [org.bukkit.potion.PotionEffectType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html)<br>
### Available Functions
`PotionBuilder#apply(LivingEntity)` could be applied to Player, ArmorStand, Wolf, Zombies, etc<br>
See [org.bukkit.entity.LivingEntity](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/LivingEntity.html)<br>
`PotionBuilder#type(String)` set the Potion effect type<br>
`PotionBuilder#ambient()` return boolean ambient state<br>
`PotionBuilder#ambient(boolean)` set ambient state<br>
`PotionBuilder#particles()` return boolean particles state<br>
`PotionBuilder#duration()` return duration in tick (integer/number)<br>
`PotionBuilder#duration(number)` set the duration (in ticks)<br>
`PotionBuilder#amplifier()` return the amplifier level<br>
`PotionBuilder#amplifier(number)` set the amplifier level<br>
## Pandawa Package
This class controls aspect of your script<br>
Default package name is 'default' can be get by Packages.default or Packages['default']<br>
### Available Functions
`Package#getName()` return the package name<br>
`Package#getAuthor()` return the author<br>
`Package#getVersion()` return the package version<br>
`Package#getDependencies()` return the dependencies list<br>
`Package#getMainScript()` return main script name<br>
`Package#getScript()` return a script<br>
See [Pandawa Script](#pandawa-script)<br>
`Package#getAPI()` return PandawaJS API<br>
See [PandawaAPI](#pandawaapi)<br>
`Package#getPandawa()` get the core, See Pandawa<br>
## Pandawa Script
This class is basically class to hold your script.<br>
All functions and variables are shareable.<br>
### Example Usage
```javascript
var script1 = Scripts['ScriptExample'];
script1.doTheThing(); // this will call function 'doTheThing' from script1 (ScriptExample)
```
## PandawaAPI
### Functions
`PandawaAPI#registerImp(String,PandawaImpPackage)`<br>
`PandawaAPI#unregisterImp(String)`<br>
`PandawaAPI#getDefaultPackage()`<br>
`PandawaAPI#getPackage(String)`<br>
`PandawaAPI#getLoadedPackages()`<br>
`PandawaAPI#readPandawa(File)`<br>
`PandawaAPI#registerImplementation(Object)`<br>
## Pandawa
`Pandawa#getPackage()` get the package<br>
`Pandawa#queueLoad()` avoid using this<br>
`Pandawa#getResource()` get the resource file inside pandawa (from .zip or directory) See PandawaResource<br>
See [Pandawa Resource](#pandawa-resource)<br>
## Pandawa Resource
`PandawaResource#getName()` get the resource/file name<br>
`PandawaResource#openStream()` create new InputStream for this resource<br>
`PandawaResource#getPackage()` get package owner<br>
`PandawaResource#saveResource()` save the resource<br>
## Request Builder
This allows you to request event from Player<br>
### Creating the Builder
#### Example Usage
```javascript
Requests.CHAT;
Requests.CLICK;
Requests['CHAT'];
Requests['CLICK'];
```
### Requesting a Chat
#### Example Usage
```javascript
var req = Requests.CHAT;
req.request(Players.Septogeddon, function(event) {
	Players.Septogeddon.sendMessage('You just chat: '+event.getMessage());
});
```
See [org.bukkit.event.player.AsyncPlayerChatEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/AsyncPlayerChatEvent.html)<br>
### Requesting a Click
#### Example Usage
```javascript
var req = Requests.CLICK;
req.request(Players.Septogeddon, function(event) {
	Players.Septogeddon.sendMessage('You just chat: '+event.getClickedBlock());
});
```
See [org.bukkit.event.player.PlayerInteractEvent](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/player/PlayerInteractEvent.html)<br>
### Cancelling Request
#### Example Usage
```javascript
var req; // request builder instance
req.cancel('PlayerName');
req.cancel(Players.Septogeddon);
```
# Pandawa Objects
## Commands
returns a Command builder.<br>
### Example Usage
```javascript
Commands['commandName']
Commands.commandNameWithoutSpace
```
See [Command Builder](#command-builder)<br>
## Players
returns a Player (Online Player)<br>
### Example Usage
```javascript
Players.Septogeddon
Players['Septogeddon']
for (var player in Players)
```
See [org.bukkit.entity.Player](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Player.html)<br>
## Worlds
returns a World<br>
### Example Usage
```javascript
Worlds.world_nether
Worlds['world_the_end']
for (var world in Worlds)
```
See [org.bukkit.entity.Worlds](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Worlds.html)<br>
## Events
returns a Listener builder<br>
### Example Usage
```javascript
Events[PlayerJoinEvent] // since 1.0.28
Events['player.PlayerJoinEvent']
Events['org.bukkit.event.player.PlayerJoinEvent']
```
See [Listener builder](#listener-builder)<br>
## Entities
returns an Entity builder<br>
### Example Usage
```javascript
Entities.ARMOR_STAND
Entities['ARMOR_STAND']
```
See [Entity builder](#entity-builder)<br>
## Items
returns an Item builder<br>
### Example Usage
```javascript
Items.GOLDEN_APPLE
Items['APPLE']
```
See [Item builder](#item-builder)<br>
See [org.bukkit.inventory.ItemStack](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemStack.html)<br>
## Files
returns a File streamer<br>
### Example Usage
```javascript
Files['config.yml']
```
See [File Streamer](#file-streamer)<br>
See [java.io.File](https://docs.oracle.com/javase/7/docs/api/java/io/File.html)<br>
## Potions
returns a Potion builder<br>
### Example Usage
```javascript
Potions.CONFUSION
Potions['SPEED']
```
See [Potion Builder](#potion-builder)<br>
See [org.bukkit.potion.PotionEffectType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html)<br>
## PandawaPackages
returns a Pandawa Package<br>
### Example Usage
```javascript
Packages['default']
Packages.SeptogeddonJSPacks
```
See [Pandawa Package](#pandawa-package)<br>
## Scripts
returns a Pandawa Script<br>
### Example Usage
```javascript
Scripts['SimpleSystemInformation']
Scripts.SimpleGUI
```
See [Pandawa Script](#pandawa-script)<br>
## Plugins
returns a Main Plugin Instance<br>
### Example Usage
```javascript
Plugins['WorldEdit']
Plugins.Essentials
```
See [org.bukkit.plugin.Plugin](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/plugin/Plugin.html)<br>
See [org.bukkit.plugin.java.JavaPlugin](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/plugin/java/JavaPlugin.html)<br>
## Test
Used to debug the plugin, should not be used.<br>
## Requests
returns Request Builder<br>
### Example Usage
```javascript
Requests.CHAT;
Requests.CLICK;
```
See [Request Builder](#request-builder)<br>
## Resources
returns PandawaResource<br>
### Example Usage
```javascript
Resources['pandawa.yml'];
```
See [Pandawa Resource](#pandawa-resource)<br>
## JavaPackages
returns Java Package<br>
### Example Usage
```javascript
JavaPackages['org.jsoup.Jsoup'];
JavaPackages.org.jsoup.Jsoup;
```
See [Using Java Object](#using-java-object)<br>
