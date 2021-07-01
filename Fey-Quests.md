This is a tutorial that will take you through the process of adding your own quests to the fey questline.

In your data pack or mod's data folder, you need to create another folder named `feywild_quests` inside of which you need to create your own json file for each quest, the name doesn't matter but it **must** contain the following :

{  
  "type": "quest",  
  "id": 201,  
  "lines": 6,  
  "link": 202,  
  "reputation": 7,  
  "canSkip": false,  
  "reward": {  
    "item": "minecraft:air",  
    "count": 1  
  },  
  "sound": "NULL",  
  "extraData": "TARGET feywild:autumn_pixie ACTION use TIMES 9 USING minecraft:potato"  
}
  
***


* `type` -  `"type" : "quest"`  

This field should always be set equal to `quest`.
  
***
* `id` - `"id" : 0`  

This field needs to be set to an integer, if you want to create a new quest assign it a value that wasn't used and if you want to replace an existing quest then assign it a used value and set the name of the json the quest you want replaced. Quests for the spring fey should have a value between 0 - 100, quests for the summer fey should have a value between 101 - 200, quests for the autumn fey should have a value between 201 - 300 and quests for the winter fey should have a value between 301 - 400.
  
***

* `lines` - `"lines" : 0`  

This field represents the number of lines that the fey should display in the GUI the lines that you want to display should be added to your lang file.
The text lines have to use the following syntax when defined: `"quest.feywild.quest_QUEST-ID_message_MESSAGE-LINE"` where the quest id has to be the `id` you have assigned to your current quest and `message line` has to be an integer between 1 - `lines` which tells the fey in which order you want to display the lines.  

Text lines should be added in your `lang` folder inside of a resourcepack (if you are not making a mod) or the resourcepack part of your mod inside of your `assets` folder


  ***

* `reputation` - `"reputation" : 0`  

This field tells the fey how much reputation the player should get after completing the current task.

***

* `link` - `"link" : 1`  

This field tells the what the next quest id should be.

***
  


* `canSkip` - `"canSkip" : false`  

This field tells the fey whether your quest can be skipped just, useful for completion messages.

  ***


* `reward`   -
`"reward" : {`  
    `"item": "minecraft:air",`  
    `"count": 1`  
`}`

The item reward that the player gets after completing the current task, give air if no reward is necessary.
***

* `sound` - `"sound" : "NULL"`   
This field represents the path to the sound you want the fey to play when the player starts to talk with it. For example, we use the summoning sound for the first quest with each faction: `"feywild:summoning_spring_pixie"`. If you don't want any sound to be played give it the value of `NULL`.
***
  
* `extraData` - `"extraData" : "NULL"`  

This is the most complicated field of them all, in here you must specify the condition for completing the quest, if no condition is required for the completion then the value of `NULL` can be passed (it is recommended to also set `canSkip` to true in such situations).


>ACTION

All quests must have an action that the player has to complete:  
1. kill - the player must kill a target 
2. craft - the player must craft an item
3. use - the player must right-click with an item on an entity (only works with items that have an effect on right-click or if the `target` is set to the respective fey entity then the item will be takes as a gift)
4. get - the player must pick from the ground an item

>TARGET

The target onto which or with which the action must be performed. For a kill action the target is the mob that the player has to kill while for a craft action the target is the item that the player must craft.

>TIMES

How many times should the action be executed

>USING (Mandatory only for the kill and use action)

What item should the player use for completing the action. For the kill action this represents the item with which the player should kill the target and for a use action this represents the item that the player must use on the entity.  

Here is an example where the player has to give 9 potatoes to the autumn fey:  
`"extraData": "TARGET feywild:autumn_pixie ACTION use TIMES 9 USING minecraft:potato"`

***