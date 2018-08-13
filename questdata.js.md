Questdata consists of a global variable (**Quests**), an object containing an array for each questing location in the game.

A questing location in Antorax is generally an umbella term for a group of areas that have quests in them for a particular level group.

For example, eaglecrestLoggingCamp contains quests in Fishers' Valley, Eaglecrest Logging Camp and The Nilbog.

This page will outline the properties can (and sometimes must) be assigned to each quest.

## General quest information

**id** contains the index of the array that this quest is. This is used as a unique identifier to identify any quest.

**quest** contains the name of the quest, displayed in the NPC start, progress and finish DOMs as well as the quest log.

```javascript
id: 0,
quest: "To the Logging Camp",
```

## NPC information

**startName** contains the name of the NPC that starts the quest, displayed in the quest start DOM. **This is redundant and will likely be removed in the near future.**

**startChat** contains the text that is said by the starting NPC when the player begins the quest, displayed in the quest start DOM.

**finishName** contains the name of the NPC that finishes the quest, displayed in the quest finish DOM. **This is redundant and will likely be removed in the near future.**

**finishChat** contains the text that is said by the end NPC when the player finishes the quest, displayed in the quest finish DOM.

```javascript
startName: "Cart Driver",
startChat: "Hi this is the Cart Driver",

finishName: "Marshall Teper",
finishChat: "Hello this is Marshall Teper.",	
```