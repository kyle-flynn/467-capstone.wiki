### 8/28/19 (0.25 hours)
Created the initial GitHub repository for the team.

### 9/2/19 (0.5 hours)
Had a conference call with Hayden and Alex to discuss project as well as tooling.

### 9/3/19 (1 hour)
Spent the night editing and writing sections of the prospectus.

### 9/4/19 (2 hours)
Figured out how to setup C++ and SFML in Microsoft Visual Studio 2019. Successfully got a working window by the end of the night!

### 9/6/19 (0.5 hours)
Finished the `README.md` guide on how to install/setup the project.

### 9/7/19 (1.0 hours)
Researched game design patterns and prototyped versions of a 'Message Bus', a system of communicating between multiple systems.

### 9/9/19 (1.0 hours)
Successfully implemented game update loop that is detached from the main thread. Benefits of a Message Bus include ease of communication between systems (e.g. an input system communicating with a player movement system), and modularity. For example, code communicating between systems can easily be shaped into a packet and sent over a socket server for multiplayer!

### 9/9/19 (0.5 hours)
Had a conference call with a majority of the group. Discussed steps moving forward, started finalizing our plan, and 

### 9/10/19 (2.0 hours)
Spent time testing the message bus and experimenting with different update cycles. Created test messages and test systems.
It seemed to hold up very well, and should prove to be suitable for the project.

### 9/11/19 (1.0 hours)
Met with the entire group in person. Discussed our feasibility report and goals with the project.

### 9/17/19 (3.0 hours)
After re-acquainting myself with C++ and Visual Studio for an absurd amount of time, successfully imported a tileset and drew our first representation of a 'map' or 'world' using a multi-dimensional array of integers. This is a really great first milestone to have in our project!

### 9/24/19 (2.0 hours)
Spent the day researching how to implement component-based systems for our entity system. Wrote some test code and looked for other people's implementations to compare.

### 9/28/19 (3.0 hours)
After exam week finally being over, finally implemented most of the entity component system and tested it with our current code base.

### 9/29/19 (5.0 hours)
Spent the day no-lifeing the project and the component system. Had an error that perplexed me for a while, but after an hour of troubleshooting had to turn the project on to C++ 17. Entity component system is fully implemented as well as the game's screen manager. Game development can now resume with great speed!

### 10/2/19 (4.0 hours)
Implemented several particle systems. (Including lightning, rain, and snow weather systems). These are global systems that can be declared and used at any time. Lots of math and interesting GL functions were used. Created a MathUtils class for simple calculations such as distance and normalizing 2 vectors.

### 10/7/19 (2.0 hours)
Implemented a text particle system. These are effects mainly used for the main menu, but can be used for any other scenario. Started actual skeleton for main menu.

### 10/12/19 (1.0 hours)
Created a main menu option class for the main menu screen. Created a scene abstract class to handle various larger scenes. Added selectable main menu options.

### 10/13/19 (1.0 hours)
Spent a little time to implement the main menu screen as a scene, and made the main menu options actually do things.

### 10/14/19 (2.0 hours)
Worked on the sprint 2 presentation and finished merging the `feature/graphics` branch into `master`. Finished networking, and honestly it's very cool how we can use our entity component system to even develop messages that can be sent across networks.

### 10/17/19 (3.0 hours)
Led a development session at my apartment in which Alex and Sean attended. Worked out some basics for the combat screen. Added fonts, and basic graphics.

### 10/29/19 (0.5 hours)
Developed some graphics for the combat mechanics.

### 11/6/19 (2.0 hours)
Created a GameDataManager class that the team can edit. This ensures us a way of having static assets. Merged Alex's changes into master and fixed several weird merge conflicts.

### 11/9/19 (1.0 hours)
Changed the way combat text boxes were rendered. Made them all into vertex arrays instead of raw images. This gives more flexibility in creating text boxes of various widths and heights.

### 11/10/19 (7.0 hours)
Worked on combat graphics, logic, and mechanics. Got mostly through logic and a little of mechanics. Graphics are all done. Had a meeting with the team.

### 11/12/19 (1.0 hours)
Made small adjustments/tweaks to the combat graphical logic.

### 11/13/19 (5.0 hours)
Continued work on combat mechanics and overall logic. Lot of work and goods strides were made. Figuring out how to process turns correctly, then the easy part (damaging and actual battle mechanics) can be completed.

### 11/14/19 (4.0 hours)
Finished combat mechanics and turn logic. Basic enemy AI was implemented and battles were relatively fun to play!

### 11/20/19 (2.0 hours)
Spent time making network changes and trying to figure out how to tie all of this together for a playable demo.

### 11/22/19 (0.5 hours)
Had a meeting with the entire team to discuss project and updating sprint report/poster for this sprint.

### 12/5/19 (3.0 hours)
Spent the first two hours with the team doing presentations and demos at the PCEC project day. Spent the other hour trying to figure out how to get two instances of the game running at the same time.

### 12/11/19 (3.0 hours)
Something happened to the master branch and my local feature/combat branch. When I tried to merge master into feature/combat, nothing compiled anymore. I started trying to test some theories about how to complete the networking side of things, however they are not turning out.

### Kyle's Total Hours: 64.25