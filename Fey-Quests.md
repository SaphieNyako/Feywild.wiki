This is a tutorial that will take you through the process of adding your own quests to the fey questline.

In your data pack or mod's data folder, you need to create another folder named `feywild_quests` inside of which you need to create your own json file for each quest, the name doesn't matter but it **must** contain the following :

`{`

  `"type": "quest",`

  `"id": "feywild:autumn_potatoes",`

  `"requirements": "feywild:autumn_init",`

  `"reputation": 5,`

  `"sound": "NULL",`

  `"repeatable": false,`

  `"extraData": "TARGET feywild:autumn_pixie ACTION use TIMES 9 USING minecraft:potato",`

  `"name": "quest.feywild.name.autumn.potatoes",`

  `"text": "quest.feywild.autumn.potatoes",`

  `"icon": {`

    "item": "minecraft:potato",

    "count": 1

  `},`

  `"reward": {`

    "item": "minecraft:potato",

    "count": 9

  `}`

`}`
  
***


* `type` -  `"type" : "quest"`  

This field should always be set equal to `quest`.
  
***
* `id` - `"id" : quest_identifier_name`  

This field needs to be set to a string, if you want to create a new quest assign it a unique name.
If you want to replace an existing quest then assign it the used name and set the name of the json the quest you want replaced.

Note: Do not change the begin.json quests. 

  
***
* `requirements`-`"requirements": "feywild:autumn_init"`
This field indicates wich quest is required to advance to this quest.


***

* `reputation` - `"reputation" : 0`  

This field tells the fey how much reputation the player should get after completing the current task.

***

* `sound` - `"sound" : "NULL"`   
This field represents the path to the sound you want the fey to play when the player starts to talk with it. For example, we use the summoning sound for the first quest with each faction: `"feywild:summoning_spring_pixie"`. If you don't want any sound to be played give it the value of `NULL`.
***
* `repeatable`-`"repeatable": false`

Set to true if you want the quest to be repeatable, and to false if not. 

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
* `"extraData": "TARGET feywild:autumn_pixie ACTION use TIMES 9 USING minecraft:potato"`

***
* `text`-`"text": "quest.feywild.autumn.potatoes"`

The text can either be a reference to a lang file or be **plain text**!

***
* `name`-`"name": "quest.feywild.name.autumn.potatoes"`

The name can either be a reference to a lang file or be plain text!
***
* `icon`- `"icon": {`

`"item": "minecraft:potato",`

`"count": 1`
`},`

The icon is a reference to an item. If there are multiple required quests or repeatable quests there will be icons displayed to represent the quest. 
***
* `reward`   -
`"reward" : {`  
    `"item": "minecraft:air",`  
    `"count": 1`  
`}`

The item reward that the player gets after completing the current task, give air if no reward is necessary.
***