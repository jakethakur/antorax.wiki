Savedata consists of two global varaibles (**Player** and **User**), which are both objects saved in localStorage.

**Player** stores data about a specific class such as level and inventory while **User** stores data about all three classes such as archaeology and acihevements.

# quests

**Player.quests** contains all saved information about quests.

```js
quests: {
	activeQuestArray: [],
	possibleQuestArray: [],
	completedQuestArray: [],
	canBeFinishedArray: [],

	npcProgress: {},
	questProgress: {},
	questLastFinished: {
		eaglecrestLoggingCamp: [],
		tavern: [],
		fishing: [],
	},

	randomDailyQuests: {},
}
```

* **activeQuestArray**, **possibleQuestArray**, **completedQuestArray** and **canBeFinishedArray** are all arrays of strings containing the names of all quests which have a status of active, possible, completed or canBeFinished respectively.

* **npcProgress** is an object containing information about how many NPCs a player has spoken to for each quest. The key names are the quest area followed by the quest id and the values are integers representing the number of NPCs that the player has spoken to in that quest, for example ```js loggingCamp24: 3```.

* **questProgress** is an object containing any other miscellaneous information that is needed to save the players progress in a quest. The key names and values can be set to anything.

* **questLastFinished** is an object containing an array of strings for each quest area. The last time a quest was finished is saved as a string in the format **yyyymmdd** in the quest area array with the same id as the quest id.

* **randomDailyQuests** is an object where each key is the name of a random group and the value is a string set to the name of the randomly selected daily quest from that group.