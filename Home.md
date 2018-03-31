# Factions Framework Developer API

Welcome to the FactionsFramework wiki! This wiki page will tell you all you need to know about FactionsFramework and how to use it to enhance your factions plugins and bring them to the best they can be. FactionsFramework hooks into FactionsUUID and all versions of Factions 2. I'm going to go over a lot of the things you can do with FactionsFramework and help out developers everywhere.

### Make sure to import all objects from this wiki from FactionsFramework or they might not work properly.

# Getting the FPlayer / FPlayers

So, the first step in working with the API is probably getting either an FPlayer or a Faction, but in this section were working with FPlayers. So, the first step is to get the FPlayer. You can do this by ID or by a sender object, which if you are working with a command, is already supplied. You can of course just use a Player object, too. So, here's how to do it:

`FPlayer fplayer = FPlayers.getBySender(sender);`

`FPlayer fplayer2 = FPlayers.getBySender(player);`

There are numerous things you can do with an FPlayer object, but here are a few examples.

`Player player = fplayer.asBukkitPlayer();`

`if (fplayer.isOnline() && fplayer.isUsingAdminMode()) {
  // do stuff
}`

# Getting the Faction / Factions

Secondly, you're probably going to want to get yourself a Faction object to continue usage of the FactionsFramework API. Faction objects can once again be used to do a variety of things. There are multiple ways of getting these objects. So, here's how to do it:

`Faction faction = fplayer.getFaction();`

`Faction faction = Factions.getByName("Faction");`

`Faction faction = Factions.getNone(Bukkit.getWorld("world"));`

`Faction faction = Factions.getSafeZone(Bukkit.getWorld("world"));`

`Faction faction = Factions.getWarZone(Bukkit.getWorld("world"));`

Those are just a few ways to get a Faction object. You can do many things with these objects. Here are a few examples:

`faction.addMember(fplayer);`

`faction.getMembers();`

`faction.getName();`

`faction.getDescription();`

`faction.getHome();`

# Listening to Faction Events

FactionsFramework events work like any other event, but I'm going to show you how to do it anyway. Don't forget to implement Listener and register the event in your onEnable though. This is a basic event that cancels all creation of Factions. So, here's how to do it:

`@EventHandler
public void onEvent(FactionCreateEvent e) {
e.setCancelled(true);
}`

There are many Faction events. If you are using Eclipse IDE, type "Faction" and hit Ctrl + Spacebar to see a list of Faction related events. You can do a lot with these events so I'll leave that up to you to explore.

# Creating Commands

// Coming soon!

# Conclusion

All-in-all, the FactionsFramework API is an extremely powerful hook into many popular Factions plugins like FactionsUUID and it can really speed up the development process and help enhance developers experiences and of course, the community's experience with Factions as a game mode. Factions has really evolved and this API can give you a powerful set of tools to properly interact with Factions.
