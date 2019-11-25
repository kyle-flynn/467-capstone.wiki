## Sprint 5 Report: 
Hayden Townley<br>
Kyle Flynn<br>
Alex Cross<br>
Sean Greene

## Introduction:
We intend project Zeus to be a live game designer based on aspects of Dungeons & Dragons and Arma 3’s Zeus gamemode. The end goal is to represent a game with the flexibility of the original pen and paper D&D but provide players with an easy to use and expandable platform to continue the game wherever and whenever they want.

In this report, we describe our intended progress, progress, and problems encountered during sprint 5 and present reasonable progress for the remainder of the project.
## Intended Progress:
### Alex Cross
I intended to have all the asset creation done and finished which would include finishing the Monster editor as well as implementing a save/load feature and providing a base for network sharing of assets. I also planned on implementing an entity collision system for overworld/cave movement. Finally I hoped to have finished the player UI present for the majority of the game giving players an interface to work with.
### Kyle Flynn
After not being able to finish the combat mechanics last sprint, I needed to finish and clean a lot of that up. The item just ended being a lot to tackle. After that, I intended to start tying a lot of the items together such as screens, and the entity system.
### Sean Greene
I was hoping to have an efficient method of random world generation ready to go for sprint 6. Right after making my current work functional with the master branch's version of the game loop.

### Hayden Townly
My intended progress so far is to have the town menu, quest menu, and player menu function and connected to the game state so far.

## Progress Reflection: 
### Alex Cross
I finished the asset creation, implementing a save load and giving a base for network sharing as well as started on the player UI and ended with a drawn layout and some functionality but wasn't able to tie it in with the overworld map. I did not start on the movement collision as some issues came up during the sprint.
### Kyle Flynn
I was able to finish the battle mechanics and a basic combat AI. I started tying the networking together with combat and character movement, but was not able to finish this. I will have to move it to our final sprint, and accomplish quite a bit.
### Sean Greene
Unfortunately making my progress compatible with the master branch's code was a much larger obstacle than I'd considered possible. The majority of my work completed this sprint was spent finding an acceptable way to add my progress without compromising the performance of the game. There was a small amount of progress towards randomized generation.

### Hayden Townly
The menus have been created with the appropriate stylizatio. I have learned how to edit it the way others have. It has been going well with creating correct stylization for the system and having it have an overall same flow.  

## Problems Encountered:
### Alex Cross
Biggest problem I encountered this sprint was managing work for other classes. Ended up with 3 major group projects and 2 individual assignments in this sprint and was unable to spend the same amount of time as I was previously. The other issues that prevented starting movement collision and finishing up the player UI was they rely on other aspects of the project that haven't been finished.
### Kyle Flynn
The combat system turned out to be quite complex. In theory, it is relatively simple, but implementing it and having it done in a way that makes the system linear/error-free took a long time. However, now that I was able to take the time to accomplish it properly, networking shouldn’t take very long.
### Sean Greene
Other classes where quite demanding this sprint, on top of the main issue being that reformatting my previous contributions was no easy task. A significant amount of time was spent struggling to a viable work around to build off of.

### Hayden Townly
This still feels like a foregion system to me and trying to understand it 100% still involves kinda 2 steps forward 1 step back with doing the code. Trying to understand it has slowed my progress and made it slower to fulfill my part of the project. Also trying to connect my screen that acts as a middle screen has relied on the completion of other screens to fulfill its objective. 

## Projected Progress:
### Alex Cross
Before project day I expect to have the UI added to the world overlay and allow interaction up to at least selecting and moving different characters. Also if the world screen is finished I plan on finishing the movement and collision of entities.
### Kyle Flynn
Sprint 6 will involve a lot of collaboration as we tie everyone's contributions together into a fully functional game. I imagine some extra time will be spent helping the others complete their features after we've established a full game integration of most of the primary functions.
### Sean Greene
Thanksgiving break should give me the time necessary to get completely caught up to my projected progress from this sprint and if schedules line up well enough, possibly get some of the world/entity interactions rolling with Alex. We want to complete as much as we can of what was discussed for the completed game.

### Hayden Townly
I have gotten the base of the screens connected and will hopefully finalize all connections and making it run smooth. Also if we can complete within the next sprint the town function of the game is completed will have to add town menu to game. 

## Update of burn down chart: 
![sprint5burndown](https://user-images.githubusercontent.com/31932398/69544657-2af0fb80-0f5e-11ea-9340-1e5eec0d46ef.JPG)



## Conclusion:
Most of us were hoping to get a lot more accomplished this sprint than actually ended up happening. Time dedicated to other classes was mostly to blame, though some of us also had trouble accurately estimating the effort needed for some tasks. We still plan on delivering at least a basic implementation of almost all the features that were discussed. The finished product will not be as sophisticated as we first imagined, however we intend to deliver on all the core characteristics of our game. That being said a reasonable amount of progress was still made this sprint. The burndown chart is not the greatest representation of our work this sprint as we threw in almost everything that still needed to be done in addition to leaving out some of our completed tasks as seen by our commit history. This final sprint will have more total hours dedicated to it than any other as there is still a significant amount of work necessary to get it into working condition, but we plan on impressing with our final demo.



