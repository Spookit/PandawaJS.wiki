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
See [Yaml](#yaml)
### identify(Object)
print Object class name to console, used for debugging purpose<br>
### player(String)
get online player<br>
See [Players](#players)
### color(String)
colorize the string using bukkit color<br>
### getServer()
return server instance<br>
See [org.bukkit.Server](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Server.html)
### $()
See [getServer()](#getserver)
### server()
See [getServer()](#getserver)
### registerCommand(function(sender,arguments))
Deprecated and should not be used.<br>
Use `Commands['commandName']` instead<br>
See [Command builder](#command-builder)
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