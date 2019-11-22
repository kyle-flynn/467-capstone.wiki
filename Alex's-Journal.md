### 9/3/2019 (0.5 hours)
Discussed prospectus over conference call between Hayden and Kyle.

### 9/9/2019 (0.5 hours)
Discord call between Hayden and Kyle. Discussed in more detail branching plans, repository management, and feasibility report. Plan for an in-person meeting 9/11/2019 at 4:30 in MAK.

### 9/11/2019 (1.5 hours)
Meeting between all members at MAK Upper C. Explained what Zeus was and how we could implement it in a live D&D styled game, detailed what we would need to create and need to explore to reach that goal and started working out some of the non-trivial tasks of the project.

Discussed the feasibility report and what would be required for it.

### 9/14/2019 (1.25 hours)
Worked on Feasibility report and ZenHub backlog items.

### 9/26/2019 (2.5 hours)
Started work on Dialogue implementation, setting up system to pull dialogue from database and send to HUD at request.

### 10/2/2019 (1.5 hours)
Continued working on Dialogue implementation, ran into trouble trying to keep it modular to save work in future with Zeus addition.

### 10/3/2019 (4 hours)
Again continued with Dialogue implementation, spent the time continuing to try and keep modularity for ease later on. Ended up discussing options with Kyle and Sean in a discord call. Created plan to move dialogue to icebox if I'm unable to get a working solution since it's function is not necessary for sprint 1/2.

### 10/7/2019 (1.25 hours)
Took another attempt at the Dialogue implementation, made much more progress than previous attempts using a different method. Haven't gotten to testing yet but am much closer than before although my plan is to set aside the dialogue for now as it's an unimportant issue and move onto something required for sprint 2.

### 10/10/2019 (1.5 hours)
Continued on Dialogue implementation, started by finishing up the behind the scenes work and started looking into the graphics implementation and requirements and existing functions of the program Kyle has already written. Ended with a starting layout and design but have not added functionality yet as I am stuck at finding a GUI library since SFML does not provide one.

### 10/14/2019 (1.5 hours)
Worked on the sprint 2 power point presentation leading up to class and afterwards worked on finishing the sprint 2 report for submission.

### 10/17/2019 (4.0 hours)
Started work on the GUI portion of the dialogue implementation, also working on keeping it flexible with item/character customization in the future. Had a group meeting from 6-8pm with Kyle and Sean to discuss/work on the project. During the meeting Kyle answered my questions regarding his existing work on the ECS and Screen manager.

### 10/23/2019 (1.5 hours)
Got the dialogue editor screen to appear properly with GUI built in, only has partial functionality due to issues that came up with the design of the screen manager.

### 10/24/2019 (4.5 hours)
Worked on fixing the issue preventing GUI functionality for dialogue and should also work with customization for characters/items/etc. Spent remainder of time working on starting to finalize the dialogue editor screen while developing a plan for other editors.

### 10/31/2019 (1.0 hours)
Fixed issues with click-dragging over multiple nodes highlighting them all and grouping them up. Fixed the delete button throwing out-of-bounds errors and exceptions with the string class. Fixed lingering nodes on screen after delete. Left dialogue implementation with only save/load feature and linking of nodes.

### 11/3/2019 (1.5 hours)
Fixed final issues with editing/linking nodes together so only functions missing are save and load. Both save and load require future features to be properly implemented so I created a pull request to merge dialogue into master branch. Started work on item creation/customization next plan to have a base version working within the next couple days using what I've learnt from the dialogue implementation.

### 11/5/2019 (3.0 hours)
Had a call with Sean to discuss our progress and work out problem aspects of the project. Went over possibilities for the world generation beyond a fixed sized board to include random generation in both the positive x and negative y axis. Demonstrated the general layout for the editor screens with the current dialogue implementation. Assisted Sean in pushing his current work into the github under a new branch so he's able to share/update everyone on his progress.<br>
Later worked on the start of the basis for the item and character customization, spent most of the time messing with the entt registry system to try and figure out a way to have one localized registry to store, edit, and share entities across all the classes as well as over the network in the future.

### 11/6/2918 (5.0 hours)
Started the item customization, ended the day with a visible editor and ability to add, cycle, view different item stats. Left off with working on editing the items individually without using TGUI to try and make it look a little nicer than the dialogue editor. Design for item customization is able to be copied for character customization with minor adjustments to text/icon position and size. Plan for next days until sprint 4 is to finish item customization, start on character creation, and add movement even if there's no world yet.

### 11/7/2019 (4.0 hours)
Continued with item customization, fixed a couple issues with item scrolling and started work on features to make searching easier. Left with editing and save/load features until its finished.

### 11/8/2019 (2.5 hours)
Finished up item customization by fixing the final issues with iterating through existing items, added edit functionality to items and proper updating of the screen during updates to show real time changes on the item list. Left the save/load function until positive on the method we're gonna be using to store objects not in use. With the fixes rewrote large portion of the graphics to be expandable and compatible with any future editors so the character/monster creation screens can reuse some of the item editor code.

### 11/9/2019 (3.5 hours)
Started and finished the character creation screen, essentially a clone of the item editor adjusted to create and edit character objects instead. Introduced character objects as well to provide an easier way to save to disc.

### 11/13/2019 (2 hours)
Created the base for the monster class and gave it an editor screen/features. Left as a slimmed down character asset for things like normal animals, beasts, and mythical creatures where it will be easier to track combat stats since there's no possibility for combat equipment.

### 11/16/2019 (3 hours)
Added the save/load functionality to existing assets and tied together with their respective editors. Created a small example set for each asset to build/expand upon as needed. Currently working on making sure the save function doesn't duplicate data however looking into the JSON library we're using for a solution to the issue.

### 11/17/2019 (3 hours)
Started work on the player UI that will run while in game. Started working on the UI not dependent on incomplete portions of the project (Quest journal, character panel, trade menu). Only got to a display point, no interaction but with most of the base work done. Plan for upcoming week is to have the entirety of the Player UI finished including overworld UI so it will look almost like a fully functioning game.

### 11/20/2019 (1 hour)
Laid out the design for the player UI that can be overlaid onto the world map to let players interact with inventory, quests, playable characters, etc.

### 11/21/2019 (3 hours)
Started work on the player UI and ended with a drawn menu with no functionality button functionality yet. Later discussed group progress in a discord call and projected progress for everyone up until GVSU project day.

### Total Hours 55.5