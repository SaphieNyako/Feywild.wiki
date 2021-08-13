This is a tutorial that will take you through the process of adding your own quests to the fey questline.

In your data pack or mod's data folder, you need to create another folder named `feywild_quests` inside of which you need to create a folder dedicated to each court (autumn, winter, spring, summer). In the folder of your desired court you need to create your own .json file for each quest you want to add, which should look like this:

```json
{  
  "parent": "feywild:food_complete",  
  "reputation": 5,  
  "sound": "feywild:summoning_autumn_pixie",  
  "icon": "minecraft:carved_pumpkin",  
  "start": {  
    "title": {  
      "translate": "quest.feywild.autumn.pumpkin.start.title"  
    },  
    "description": {  
      "translate": "quest.feywild.autumn.pumpkin.start.description"  
    }  
  },  
  "complete": {  
    "title": {  
      "translate": "quest.feywild.autumn.pumpkin.complete.title"  
    },  
    "description": {  
      "translate": "quest.feywild.autumn.pumpkin.complete.description"  
    }   
  },   
  "tasks": [  
    {  
      "item": {  
        "item": "minecraft:carved_pumpkin"  
      },  
      "amount": 2,  
      "id": "feywild:item"  
    }  
  ]  
}  
```
***


* `parent` -  `"parent" : "quest_name"`  

The `parent` field contains the name of single or multiple quests which the player is required to complete before having access to this one. If you need multiple quests completed use an array "parent" : ["quest1", "quest2"].

Quest names (not file names) have this structure <namespace>:<filename> so if you had a mod called "MyAwsomeMod" and you wanted to add a quest called "TheBestQuest" then its name would be "MyAwsomeMod:TheBestQuest".
  
***

* `reputation` - `"reputation" : 0`  

This field tells the fey how much reputation the player should get after completing the current task.

***

* `sound` - `"sound" : "sound_name"`   
This field represents the path to the sound you want the fey to play when the player starts to talk with it. For example, we use the summoning sound for the first quest with each faction: `"feywild:summoning_spring_pixie"`. If you don't want any sound to be played then do not include the field in your json file.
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