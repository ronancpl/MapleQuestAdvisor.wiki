### MapleQuestAdvisor

This tool is designed to be a standalone, running in Lua. As required, follow the install prodecure as depicted on the [Readme](https://github.com/ronancpl/MapleQuestAdvisor/blob/master/README.md).

The route skimming runs through a group of quests around the player's level, and displays volume measurement from quests traveled.

Basing on a player entry (with level, job, current map and inventory/quest/skill data), each generation loads a __board of quests__ that the player is very likely to try. Within the board, quests are selected arbitrarily but in an arranged way, to build a "desirable" path for the player to track.

As such, the user needs to [**input relevant information**](https://github.com/ronancpl/MapleQuestAdvisor/wiki/Gaming-Info-required) for the tool to trace good next quests.

To start using MapleQuestAdvisor, open the application by `> launch.bat`:

---
### User input

The MapleQuestAdvisor loads info from **"lib/userdata"** to predict next quests for the player, using CSV files in 4 flavors:

* Character - Pertinent info such as Level, EXP, Job...
* Inventory - Items the player has gotten.
* Quest - Holds current quest states the player has achieved.
* Rates - Environment info, such as ongoing EXP, Meso, Drop rate.

During application use, the user can view several informations regarding current quest prediction:

* The HUD Ongoing Quest element, on top of the screen, shows the quest in progress. More information about it can be retrieved from the Book icon.
* By selecting an element inside the [Resource book](https://github.com/ronancpl/MapleQuestAdvisor/wiki/User-results), the user is able to quickly reach areas in which the item can be found.
* [Sift through next quest predictions](https://github.com/ronancpl/MapleQuestAdvisor/wiki/Quest-Interaction) by quest selecting and pressing the "GO" button, or return from with the "BACK" button.
