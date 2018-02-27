Uppercore is Upperlevel's plugin core. It contains many APIs such as for scoreboards, hotbars, GUIs, sounds, particles and so on. Let's list them all:

# Features
* Board API
* Hotbar API
* GUI API
* Sounds API
* Particles API
* Commands API (+ commands args API)
* Scripts API
* Placeholders API
* Database API
* Config API
* Economy API
* Update API
* and many utility classes

# Server operator side
Uppercore have been though to be useful just for developers, then it has not many features if used as a common plugin.
### Installation
It does not need a particular installation, just copy and paste it in the server "plugins" folder and it will work fine.
### Commands and permissions
Its commands have the only functionality to debug or analyze its APIs, then it's suggested them to be used only by server administrators. All permissions registered are associated to commands. You can find all here.

# Developer side

On the developer side, there are plenty of useful APIs and features you can use, discover them in this wiki. Uppercore's APIs permits you to make 100% config-customizable plugins (guis, hotbars, boards, sounds or whatever) in a really user-friendly way.

### Depend on Uppercore
Just add this to your "pom.xml":
```xml
<dependency>
   <groupId>xyz.upperlevel.uppercore</groupId>
   <artifactId>uppercore</artifactId>
   <version>1.0-SNAPSHOT</version>
   <scope>provided</scope>
</dependency>
```
Remember that to have your plugin which depends on Uppercore working, you must have the Uppercore jar in your server.