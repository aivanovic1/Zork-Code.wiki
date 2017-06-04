Welcome to the Zork-Code wiki!

TITLE: Trials of the Executor

IMPORTANT (KNOWN BUGS):

-GAME REQUIRES JAVA 8, CANNOT USE JAVA 7 AND VERSIONS BELOW

-There is a bug when pressing the help panel which will display red text to the console (JavaFX, the graphics software I am using, crashes when loading the HTML). This has no affect on the gameplay and is just important to keep in the back of your mind when playing through and if the bug is encountered.

MILESTONES:
I initially tracked milestones using Github, and switched over to a text file in java (called TODO.txt which you can see).

-BACKGROUND INFO-

STORY:
You play as a "freelance operator" accompanied by his AI sent to investigate the mystery of the Executor, a ship sent to carry powerful and classified cargo. 

SPOILERS: 
The ship is broken down into beginning, middle, and end. The beginning is when you try to unravel the mystery and notice dead crew members and sabotaged equipment. In the middle is when you start encountering rogue crew members and notice that they are your opposition. Towards the end of the middle you tie it together that the rogue crew members were sent to kill the crew and you by the Captain, who was behind all of this. As you reach the end, you notice that mercenaries have boarded the ship to make an arms deal (the classified cargo) with the Captain. There are several endings depending on which room you end in when the ship crashes into the planet.

Link to google doc of full story: https://docs.google.com/document/d/1gqXcN_xTd7AXh52A3T4J6-2jztMLdfWF1A8uTsuLKPA/edit
Link to google doc of full "inspect" text: https://docs.google.com/document/d/16MqiOLU_wkj8dxEIX5AK1z6nfkUYHvfC1mITDwhp8E0/edit

-PLAYING THE GAME-

COMMANDS:
There are several commands to help you play the game: direction commands, check, drop, inspect, take, and inventory. The direction commands are your movement commands (not all directions are available for all rooms so make sure to think of a mental map of the places you've already visited). 

Check is used to check all of the items in a room available to be taken. This greatly helps your take command usage. With the take command you can use it as you might expect. Once you check it lists the names of the items in the room, with a number next to them. You can: take all, take FULL name of item, and take number. Take number is tied to an ArrayList therefore it's recommended that you check, take, check, take, continue if you don't want to take all.

Drop works the same as take, but in reverse. Inventory will list all the items in your inventory (there is also a panel on the top to see all the stats of your items). Inventory will list the name and a number next to the item. To drop, you can drop all, drop FULL name of item, and drop number (just like take). There is a weight capacity so it's important to always check the weight of the items you are carrying using the inventory panel.

Inspect is the final command (besides combat). Inspect is used in only a small number of rooms and there is typically a hint in the description of the room about whether or not you can inspect an item in the room. Inspect is only used to further the story and tell you more about what happened aboard the ship.

PROGRESSING THE STORY:
As you move through the game, there are several pop-up story panels which usually detail important findings and reveal more information or key actions you take in the game.

ENDING: 
To end the game, you must fight the final boss (The Captain), in the bridge. Once you defeat him, a one minute timer begins to signify the ship crashing into the planet. You have one minute to get to a room, and depending on whether or not you are in the right room, you will receive a different ending.

-COMBAT AND STRATEGIES TO WIN-

COMBAT:
The combat in Trials of the Executor is turn-based. What this means is that you attack (by typing use plus a number next to an item in your inventory) and then the enemy attacks. Combat is complex in that there are a variety of tools you can use to help you win. There's grenades which have different abilities (for example flashbangs skip one of the opponent's turns). You can also use medicine to heal up. Weapons such as guns are powerful, but they trade off power with accuracy and ammo meaning they have a limited number of uses and a chance to miss. Once they run out of ammo, they are set to inactive and cannot be selected in combat, but will still take up space in your inventory. Melee Weapons such as knives are weaker, but always hit and don't run out. Armour is the final tool you can use which sits in your inventory and is selected when you take damage. Armour reduces the amount of damage you take, but has a durability before it becomes inactive. Every item in your inventory can be used in combat (even keys), but there isn't always a guarantee that they do something so choose wisely and don't blindly type something like 'use 5' every time, because you might be accidentally trying to kill the enemy with a key card.

TIPS:
Trials of the Executor is a slightly challenging game, but is made much easier through the collection of loot. Not all rooms have loot, but the ones that do typically have valuable items. Exploration is well rewarded because often the most linear root is the most difficult (especially going N right from the start until you hit the first fight). Collecting better and better combat tools is the key to winning each encounter, but so is strategy in case you miss out on key weapons. Grenades are extremely beneficial, especially powerhouses such as sleep powder which can be use during tough engagements with hard enemies. This leaves them open to attack for 5 turns so you can swoop in for the kill using a high powered gun or a sword.

RECOMMENDED PATH (GUIDE): 
The game is divided into three stages marked by rooms which serve as the only entry into the next part of the ship. An example of this is the ending to stage 1 which is the hallway in between the two crew quarters. Stage 1 serves as a segment to learn the controls of the game and to acquaint yourself with the story through the various discoveries your character makes. There are some items to find, but nothing too useful. In Stage 2, after ANG3L (your personal AI) breaks through a lock and sets off the alarm, you are greeted with many more useful tools to help you. Right off the start, going WEST will lead to a storage room with lots of guns. If you head back to the hallway and go NORTH, the first encounter will start where you will face 3 enemies. The better route is to go EAST into the offices, going NORTH to the kitchen and collecting one of the keys to the very rewarding armoury, and then going EAST to the prison to learn more about the story and collect a lot of high-powered combat items. From there you can return to the cafeteria (WEST, WEST) to start the fight and then the rest is up to you. Once you obtain decent weapons and armour, the second stage becomes a breeze. Stage 3 is the toughest challenge, where you can go toe to toe with mercenaries and two bosses. The east side has lots of enemies, but yields good rewards, with the ending leading to a mini-boss. The end of the ship leads to the Captain, the final boss. The ending is yours to figure out. 

-WHY TRIALS OF THE EXECUTOR IS UNIQUE-

CODE:
If you take a look at the code, there is one file that should stand out: RoomLayout.dat. This file feeds ALL the information regarding the game to the rest of the code. In the file is the map of the rooms, the inventory for the characters and rooms, the story, and much more. This is unique because this means that rarely anything is hard-coded into the game which allows my Zork to serve as a template. Say you want to switch up the game to fantasy and change the story and room layout, you can. With a simple change of that text file, the rest of the code will parse the information (mainly in RoomsAndMapParser) and will make the changes it needs to accordingly. Not all of the information is in the text file, but most is (for example what grenade and weapon abilities do is hard-coded). 

GRAPHICS:
While the code should be the most impressive part, the graphics also allow the game to be played much more differently than the original Zork. The pop-up story panels serve as a type of 'cutscene' which we see in many of today's games. It allows for dynamic storytelling and immerses the player in a way that the original Zork can't. While the graphics are great, Trials of the Executor can still be played like the regular Zork, a text game. All of the story and combat is displayed in text which means that even if you remove all of the graphics, the game is still playable. The graphics only serve as the icing on top, and should be treated as such (the base game of Zork is all there). 

ENDING:
The ending of Trials of the Executor is unique due to the alternative endings (creating different branching stories for possible sequels) and the addition of the timer which makes you act in the moment. The 'Last Minute' adds to the player's adrenaline and makes them feel the rush and frantic nature the player feels.

-RESOURCES-

-Google Images for the photos
-SceneBuilder for building the JavaFX panels
-StackOverflow for endless hints and suggestions for how to use various parts of JavaFX and how to fix certain bugs (such as multi-line printing for ListBox, multi-threading for LastMinute.java, etc.)