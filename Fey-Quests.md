# This page is still a work in progress

This is a tutorial that will take you through the process of adding your own quests to the fey questline.

In your data pack or mod's data folder, you need to create another folder named `feywild_quests` inside of which you need to create your own json file for each quest, the name doesn't matter but it must contain the following :

* `type` 
This field should always be set equal to `quest` like so `"type" : "quest"`

* `id`
This field needs to be set to an integer, if you want to create a new quest assign it a value that wasn't used and if you want to replace an existing quest then assign it a used value