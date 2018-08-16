# Developer API
#### Full java documentation: https://plajer-lair.github.io/BuildBattle/

## Table of contents
* [API Events](https://github.com/Plajer-Lair/BuildBattle/wiki/API#events)
* [Stats storage](https://github.com/Plajer-Lair/BuildBattle/wiki/API#stats-storage)
* Manipulating player join/leave attempts (soon)


❗️ **Contents may be not up to date! Please use java docs instead. Here you can only get some simple examples.**

# Events
`Event name [since] [extra attributes]`
* [BBEvent](https://github.com/Plajer-Lair/BuildBattle/wiki/API#bbevent-generic) [3.0.0] [Generic event]
* [BBGameJoinEvent](https://github.com/Plajer-Lair/BuildBattle/wiki/API#bbgamejoinevent-cancellable) [3.0.0] [Cancellable]
* [BBGameLeaveEvent](https://github.com/Plajer-Lair/BuildBattle/wiki/API#bbgameleaveevent) [3.0.0]
* [BBGameStartEvent](https://github.com/Plajer-Lair/BuildBattle/wiki/API#bbgamestartevent) [3.0.0]
* [BBGameEndEvent](https://github.com/Plajer-Lair/BuildBattle/wiki/API#bbgameendevent) [3.0.0]
* [BBGameStateChangeEvent](https://github.com/Plajer-Lair/BuildBattle/wiki/API#bbgamestatechangeevent) [3.0.0]
* BBPlayerStatisticChangeEvent [3.4.1]

***

### **BBEvent** (**Generic**)

The event is called **everytime** any Build Battle event is called because it's a generic event.

**Example:**
```java
    @EventHandler
    public void onEventCall(BBEvent event){
        if(event instanceof BBGameChangeStateEvent){
            Bukkit.getConsoleSender().sendMessage("BBGameChangeStateEvent was called!");
        }
    }
```

> **event#getArena()** - returns event arena for which event was called


***


### **BBGameJoinEvent** (**Cancellable**)

The event is called when a player is trying to join an arena.

**Example:**
```java
    @EventHandler
    public void onGameJoin(BBGameJoinEvent event){
        event.getPlayer().sendMessage("You have joined " + event.getArena().getID());
        event.setCancelled(true);
        event.getPlayer().sendMessage("Or maybe not? :D");
    }
```

> **event#getPlayer()** - returns player involved in this event

> **event#getArena()** - returns existing arena where player is attempting to join


***


### **BBGameStartEvent**

The event is called when the arena starts.

**Example:**
```java
    @EventHandler
    public void onGameStart(BBGameStartEvent event){
        for(Player p : event.getArena().getPlayers()){
            p.sendMessage("Game has started!");
        }
    }
```

> **event#getArena()** - returns event arena

***


### **BBGameLeaveEvent**

The event is called when a player is trying to leave an arena.

**Example:**
```java
    @EventHandler
    public void onGameQuit(BBGameLeaveEvent event){
        event.getPlayer().sendMessage("You have quitted" + e.getArena().getID());
    }
```

> **event#getPlayer()** - returns player involved in this event

> **event#getArena()** - returns existing arena what player is attempting to leave


***


### **BBGameEndEvent**

The event is called when a game has ended.

**Example:**
```java
    @EventHandler
    public void onGameStop(BBGameStartEvent event){
        for(Player p : event.getArena().getPlayers()){
            p.sendMessage("Cool game? Maybe play again?");
        }
    }
```

> **event#getArena()** - returns existing arena that is stopped


***


### **BBGameStateChangeEvent**

The event is called when a game arena state has changed.

**Example:**
```java
    @EventHandler
    public void onGameStop(BBGameStateChangeEvent event){
        ArenaState prev = event.getPreviousState();
        ArenaState curr = event.getState();
        for(Player p : event.getArena().getPlayers()){
            p.sendMessage("Game state changed from " + prev.getFormattedName() + " to " + curr.getFormattedName());
        }
    }
```

> **event.getPreviousState()** - returns arena state before change

> **event.getState()** - returns current arena state

> **event#getArena()** - returns existing arena that is stopped

***

# Stats storage

## Table of contents
* [Retrieving online players stats](https://github.com/Plajer-Lair/BuildBattle/wiki/API#retrieving-online-players-stats)
* [Requesting sorted statistics of all players](https://github.com/Plajer-Lair/Village_Defense/wiki/API#requesting-sorted-statistics-of-all-players)
* [Statistic types](https://github.com/Plajer-Lair/BuildBattle/wiki/API#available-statistic-types)

### **Retrieving online players stats**

You can easily get online players stats using BB3 API - Stats Storage class.

**Example:**
```java
    public int getWins(Player p){
        return StatsStorage.getUserStats(p, StatsStorage.StatisticType.WINS);
    }
```

Very easy, right?


***


### **Requesting sorted statistics of all players**

To access sorted statistics hMap with players you must call it from StatsStorage class.

**Example:**
```java
    public void printBestStats(StatsStorage.StatisticType statistic){
        Map<UUID, Integer> statsMap = StatsStorage.getStats(statistic);
        UUID[] uuidsArray = (UUID[]) StatsStorage.getStats(statistic).keySet().toArray();
        for(int i = 0; i < 10; i++){
            Bukkit.broadcastMessage("#" + i + " UUID: " + uuidsArray[i] + ", stats: " + statsMap.get(uuidsArray[i]));
        }
    }
```

❗️ **Be aware of IndexOutOfBoundsException as the list might be not enough big**


***


### **Available statistic types**
| Statistic name (enum) | Statistic identifier (string) (for advanced things) | Type |
|-----------------------|-----------------------------------------------------|------|
| BLOCKS_BROKEN         | blocksbroken                                        | int  |
| BLOCKS_PLACED         | blocksplaced                                        | int  |
| GAMES_PLAYED          | gamesplayed                                         | int  |
| WINS                  | wins                                                | int  |
| LOSES                 | loses                                               | int  |
| HIGHEST_WIN           | highestwin                                          | int  |
| PARTICLES_USED        | particles                                           | int  |