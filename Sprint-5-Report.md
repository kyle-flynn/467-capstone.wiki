## Sprint 5 Report: 
Hayden Townley<br>
Kyle Flynn<br>
Alex Cross<br>
Sean Greene

## Introduction:
We intend project Zeus to be a live game designer based on aspects of Dungeons & Dragons and Arma 3’s Zeus gamemode. The end goal is to represent a game with the flexibility of the original pen and paper D&D but provide players with an easy to use and expandable platform to continue the game wherever and whenever they want.

In this report, we describe our intended progress, progress, and problems encountered throughout Sprints 1,2,3,4 as well as our projected progress we think is reasonable for Sprint 6 and conclusion of class.

## Intended Progress:

### Kyle Flynn
At this point we intended game functionality, that includes the core of any game such as movement, a purely basic combat system, world and object generation and for multiplayer games, an established connection that can successfully trade game states across the network.

This requires some back end work as well, some of which was completed in sprint 2 like the entity component system for the character, their stats for combat, and movement principles as well as a way to create objects to spawn around the world.



## Progress Reflection: 
World/Object Generation & Minimap implementation is for the most part, completed. A world size is based on user input and a minimap implementation of the world is generated from that. As of right now the world will have square dimensions, but this minor detail should be worked out shortly into sprint 4. We also have a basic Player Menu implementation set up that just needs to be connected to our system. This should also be wrapped up relatively quickly. Even though it has taken much longer expected, customization screens are close to being merged into master. Currently they have a back end functionality and majority of the GUI functionality just with some minor issues.
 

## Problems Encountered:
Communication has been the biggest problem with several people being away for the fall break and work involved trips. Trying to establish communication has made getting clarification a bit difficult but not impossible and progress updates have been sparse. Other issues have come up while trying to find a GUI library compatible with SFML as some features require a more expansive user interface than what we would be able to accomplish in the time provided and existing libraries, while very robust, are sparsely detailed with many functions/features being undocumented or incorrectly documented as the library updated.


## Projected Progress:
We still plan on keeping every feature we originally planned to include however after over a month we’ve realized the estimates for each issue were far lower than they should be. The issues we have include encompass much more that could have been broken down and better managed to make estimates easier. An example is the dialogue, character, and item customization, each one could have been broken many steps further to include things like the item classes themselves, the screen to be used to view/edit and then the GUI or panels to interact with the screen.

With that for sprint 4 we plan on finishing the core functionality and working towards our goal from the sprint 2 presentation of full playability and want to include issues like:
* Character Creation/Customization
* Item/Equipment implementation
* Full Combat
  * Detailed Stats
  * Armor Values
  *  Luck Rolls
* Finished World/Object Generation

This means we plan on pushing some of the more advanced issues such as questing, beginning Zeus functionality, and network sharing to later sprints. Even with a delayed schedule we won’t have to cut features yet as we had extra time planned at the end to work on extra features, not required, that could be fun or interesting.


## Update of burn down chart: 
![image](https://user-images.githubusercontent.com/31932398/67857445-33841c80-faed-11e9-9afb-31125c3b80cd.png)



## Conclusion:
Currently we are behind our Sprint 3 expectations much like we were for Sprints 1 and 2 however we haven't fallen behind our deadline for intended features. With that however, we are expecting less time at the end of the semester to work on extra features we would have liked to implement should time and feasibility allow. This delay is partly in due to the trouble we've had communicating throughout the entire semester with a larger struggle in Sprint 3 due to the break and work conflicts. We still see it reasonable to expect a deliverable, fully functional game by the end of the semester however it's going to require better communication and more frequent progress updates by individual group members so there's a better understanding by everyone where we are and what needs to be accomplished by the group as a whole.



