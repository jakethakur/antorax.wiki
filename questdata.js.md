Questdata consists of a global variable (**Quests**), an object containing an array for each questing location in the game.

A questing location in Antorax is generally an umbella term for a group of areas that have quests in them for a particular level group.

For example, eaglecrestLoggingCamp contains quests in Fishers' Valley, Eaglecrest Logging Camp and The Nilbog.

This page will outline the properties can (and sometimes must) be assigned to each quest.

## General quest information

**id** contains the index of the array that this quest is. This is used as a unique identifier to identify any quest.

**quest** contains the name of the quest, displayed in the NPC start, progress and finish DOMs as well as the quest log. This should also be **unique** to the quest - no two quests should have the same name.

_Generally different parts of the same quest arc have roman numerals to show which part it is. E.g: "Learning to Fish I" and "Learning to Fish II"._

These properties are **mandatory**.

```javascript
id: 0,
quest: "To the Logging Camp",
```

## NPC information

**startName** contains the name of the NPC that starts the quest, displayed in the quest start DOM. **This is redundant and will likely be removed in the near future.**

**startChat** contains the text that is said by the starting NPC when the player begins the quest, displayed in the quest start DOM.

**finishName** contains the name of the NPC that finishes the quest, displayed in the quest finish DOM. **This is redundant and will likely be removed in the near future.**

**finishChat** contains the text that is said by the end NPC when the player finishes the quest, displayed in the quest finish DOM.

These properties are **mandatory**.

```javascript
startName: "Cart Driver",
startChat: "Hi this is the Cart Driver",

finishName: "Marshall Teper",
finishChat: "Hello this is Marshall Teper.",	
```

## objectives

**objectives** is an array of strings, where each string is a condition that is required to complete the quest. This is displayed in the quest start DOM and the active quests section of the quest log.

This property is **mandatory**.

```javascript
objectives: [
	"Buy a weapon from a nearby weaponsmith.",
	"Speak to <strong>Marshall Teper</strong> at the Eaglecrest Logging Camp.",
],
```

Note that these are just cosmetic - the actual code checking if the player has done this is in the **isCompleted** property (see below).

_Make sure to include the turn-in objective (the last one)._

## isCompleted

**isCompleted** is a function that checks which objectives the player has completed. It is used to display which have been completed in the quest log, and to check if the player can complete the quest when they speak to the quest finish NPC. This property is **mandatory**.

The array that is returned contains true or false for each of the objectives. To use the above example (buy a weapon and speak to Marshall Teper), the 0th item of the array will contain true or false based on if the player has bought a weapon or not.

The turn-in objective does not have a boolean value in this array. Instead, the last value in this array contains true or false depending on if all of the quest objectives have been completed or not. This is calculated by the **isCompleted()** global function that is in questdata.js.

```javascript
isCompleted: function() {
	let completed = [];

	completed.push(Dom.inventory.check(2, "sword") || Dom.inventory.check(2, "staff") || Dom.inventory.check(2, "bow")); // can be edited
	// more completed.push(boolean)s can be added below this if necessary - make sure there is one per objective (apart from turn-in)!
				
	completed = checkFinished(completed);
				
	return completed;
},
```

All of these lines of code **must** be included as they are here, except the completed.push(boolean) lines of code.

_Please try to keep the completed.push(boolean) lines of code as one line by using **ternary operators** instead of multi-line conditional statements._

### Example objective complete booleans

TBD

## Quest start requirements

**howToStart** is a string that is shown on the possible quests section of the quest log, outlining to the player the requirements of starting the quest and how to do so (who to speak to). This is just cosmetic - the properties described below this are used to code the requirements themselves. This is **mandatory**.

**levelRequirement** is an **optional** integer property that contains the level the player has to be to start the quest.

**questRequirement** is an **optional** string property that contains the **name** of a quest that is required to start this quest. In the future, this will probably be expanded to be an array of strings instead (so multiple quests can be required to start a certain other one).

The latter two properties are **optional**.

```javascript
howToStart: "Speak to <strong>Fisherman name</strong> at the Fisher's Valley.",
levelRequirement: 2,
questRequirement: "Learning to Fish I",
```

## startRewards and rewards

TBD

## onQuestStart

TBD