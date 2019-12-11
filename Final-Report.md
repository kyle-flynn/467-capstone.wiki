# Final Report:
Prepared by: Kyle F., Sean G., Alex C., and Hayden T.

## Abstract:
Project ZEUS is a special take on your traditional role-playing video game. The user has the option to create their own items, characters, movesets, and overworld map. This greatly differs from the more traditional single path that most role-playing games encapsulate. Modeled after the famed game of Dungeons & Dragons, Project ZEUS wants to give you a customized adventuring experience.

## Introduction: 
We intend project Zeus to be a live game designer based on aspects of Dungeons & Dragons and Arma 3’s Zeus gamemode. The end goal is to represent a game with the flexibility of the original pen and paper D&D but provide players with an easy to use and expandable platform to continue the game wherever and whenever they want. This meant giving players the option to create assets from their own thoughts using a basic, easy to use screen that would let them immediately see their item in game and in their characters hands. This could be supported by a small randomization aspect of items and enemies to prevent players from having to create everything they want and be able to quickly fly through a dungeon or encounter if they choose. It also meant providing a way for players to create a story and receive rewards without limiting them to a fairly linear story, this was intended but never achieved.

## Zeus
When playing Dungeon and Dragons you have to spend a lot of time to set up the game, get a hold of the books needed to play, plan out the adventure, and schedule a time and place to play the game. All of these challenges result in not as many people playing Dungeon and Dragons as much nowadays. People desire a solution that involves very little time set up and can be saved and played again very fast and easily over the internet. 

Currently at the moment the only solution that is remotely playable for Dungeon and Dragons online is a site called Roll 20. This solution allows you to play the normal version of Dungeon and Dragons online and works remarkable well. This solution thought doesn't solve the innate problems that come with the game of Dungeon and Dragons like long set up time and needed of material. 

Project Zeus hoped to tackle these issues by being a game that takes most of its characteristics from Dungeon and Dragons and makes it a game that can be played any time any where. With no setup truly needed and ability to restart and replay at a moments notice. The customization options should be endless with each playtime a different and fun experience.

What we ended up with was a fairly basic way to create, edit, and view assets and simulate combat. Although far from our goal this would give players the ability to manage items better as it's stored virtually and always available and speed up the combat, giving players more time to enjoy the adventure. What we accomplished is summarized in the following sections.

## Characters
Users are given the option to create as many players as they like and designate NPC or player, mostly as a way to help process map movement had we gotten far enough in the project to have a world. With that their is also basic options such as health, stamina and all characters are given a blank inventory and equipment set.

## Map
The map is generated based on a set size with each tile manually placed by the user. As it stands it is not possible to share across multiple clients and cannot be expanded or altered afterwards requiring users to go through the process every time they want to view a different world plate.

## Items
Similar to characters items can be created infinitely and saved locally. There currently exists four item types that range in purposes.

Weapons- Items that can be equipped in a characters mainhand or offhand and have a damage value and description. 

Equippable - Items that can be equipped in a characters head, chest, legs, or back slot that have a armor value and description

Consumable- Items that cannot be equipped but instead have a neutral value that can be used for various purposes, speed, health, stamina, mana, etc as well as a description. The effect of the consumable would have to be determined ahead of time so creating consumables at will was a feature that was never fully thought out.

Other- Items that cannot be equipped necessarily nor have a active use. Meant for random quest objects for transport, logs, books, etc. Planned on serving no purpose other than to give players the ability to collect trinkets.

Currently item stats serve no purpose on other game mechanics such as combat.

## Dialogue
Dialogues are saved as a multi-linked list to represent a dialogue tree capable of cyclical patterns as well as infinite branch possibilities. Messages to be displayed by a character are connected via option with consist of an option to select progressing the dialogue further down the tree. Cycling through dialogue was never fully implemented only the creation of trees and the ability to assign them to a character based on dialogue tree name.

## Quests
Quests are created by Zeus and added to the campaign to act more like notes at the current moment than have actually game play functionality.  It has 3 category to be filled in when created by Zeus name, end goal, and reward. They are all stored as strings and can be accessed by the Zeus and players to see when in the game. They can be edited to adjust accordingly and add more than 1 quest to have at a time.  

## Combat
The combat system in our game is functionality where encounters can occur in the over world but can be demonstrated via a side menu to see it is set up and its functionality. The combat system is done by each person having a random speed modifier added to determine who goes first. After this modifier is added and turn order is decided each person goes in their order. 

For players they have a couple different options to do for each action on their turn. They have attack which allows them to deal damage to a monster. Use an item that will have a 1 time effect to help in combat. Flee try to run away from the counter. Brace a bonus to your defense to tank hits better. Monsters have a range of attacks that can deal damage. The Zeus controls what options the monster does.

## Areas of Technical Growth

### Kyle <br>
Coming into this project, I had worked on a few games before and had mild knowledge of C/C++. Now that the semester is over, I can confidently say my C++ skills have vastly improved as well as my data structures and application of mathematical concepts in computer science. While we unfortunately didn't get to use my particle effects in the final version of the game, the math and step logic were really awe-inspiring and an amazing product to see once it was finished. I used SFML in my CIS 343 class last year, and it was a blast to use in this project. Every time I look at the documentation there is something new I discover, and I just want to implement it! However, networking wasn't as simple as I thought it was. In SFML it's relatively easy with a few function calls, but realistically there were some unforeseen problems. For example, to run a client and server there must be two separate programs, meaning two technically different games. This project has taught me many different ways to approach problems given a certain timeline.

### Sean <br>
This project was a true test of many of my skills previously learned from my time at Grand Valley. The project itself taught me amazing solutions to several complex object-oriented coding problems and exponentially more ways of how not to solve others. The majority of my time was spent on the project's map generation/game-loop, homemade SFML GUI objects, and the complexities surrounding them all. Significant portions of my time were spent re-implementing functionality that I'd already completed in order to achieve compatibility with my group-mates version of the game-loop. I've had very little experience with advanced visuals in coding so SFML took some getting used to. Dividing, mapping, and re-assembling tile-sheets from a single PNG image was a rewarding challenge that I wish I'd had more time to work on this semester. I felt that the end-product our group predicted at the start of the semester was overly ambitious, but I do recognize that my personal projected progress fell short at times as well. Though I am leaving this semester humbled by the inaccuracy of my initial day-to-day project progress, I am also leaving with a much more professional idea of collective coding projects in addition to a wide variety of experience with 3rd-party tool sets that will be undoubtedly useful in the career environment to come.

### Alex <br> 
This was the largest project I have attempted and from it I learned a lot about the importance of early-stage planning and preparing. A lot of my time was spent researching different methods as I was working with a lot of that work ended up scrapped as it wouldn't work with a future issue. Had I planned ahead on the issues I was working with I could have spent less time rewriting what I've already done and more time working on new things. With that I also learned a lot more techniques that can be used in coding to simplify issues or make things more efficient in particular in C++, a language I hadn't used as much as others such as Java or Python. The progress I personally made on the project I feel is a little insufficient given the time and goals we had for the semester but I can say I've come away from it with a better understanding of what will be required in the future and ways to accomplish future goals.

### Hayden <br> 
At the beginning of the semester I had only and introductory idea into SFML being I used it a little bit in CIS 367. After working with SFML for a whole semester I have gotten a lot better of a hold on the concepts and fundamental ideas of what SFML is made for. I have gotten a much better appreciation for why people use game engines instead of trying to create their own. 

Working in C++ was another fun endeavor for I have had a lot of experience with C++ through my time at GV but nothing can truly prepare for a whole project written in it. I faced new issues that I didn't even know existed and had to spend time researching and talking with other to figure out issues. My understanding and knowledge of C++ grew a lot threw the semester as well. 

## Software Engineering Code of Ethics and Professional Practice

### Principle 1: PUBLIC
1.3 Be honest and trustworthy.

We faced many uncertainties during the project. We had honest appraisals of our abilities and accessed how we were going to deliver what we intended for our project. 

1.5 Respect the work required to produce new ideas, inventions, creative works, and computing artifacts.

Initially reviewing the scope we were certain that there was enough work and time for all of us to complete the project. After getting involved and digging deeper we realized we had bitten off more then we can chew resulting in us not getting to the final completion as we desired. 

### Principle 2: CLIENT AND EMPLOYER
2.1 Strive to achieve high quality in both the processes and products of professional work.

When assigned this project we had bi-weekly meeting to ensure each other was completing the tasks assigned to thm. 

2.2 Maintain high standards of professional competence, conduct, and ethical practice.

This principle we pushed through challenges, and had some technical reviews to communicate and understand SFML.

2.4 Accept and provide appropriate professional review.

We actively met to ensure that everyone was on the same page from a development perspective. We sorted out testing plans and approaches while providing each other feedback before and after review changes.

### Principle 3: PRODUCT
3.3 Manage personnel and resources to enhance the quality of working life.

As various members became unavailable and busy others picked up the slack and balanced off the work, when everyone became available again. 

3.5 Create opportunities for members of the organization or group to grow as professionals.

We achieved this by initially through the design of the project. None of us had experience utilizing SFML other than Kyle. With the exprienc e we learned we all got a good basic foothold of SFML and its functionality it can offer. 

### Principle 4: JUDGEMENT
4.1 Uphold, promote, and respect the principles of the Code.

When developing the game we payed for added benefits such as book screen. 

## Teamwork Reflection
We had meetings as they were needed and schedules permitted. A lot of our communication came from the meetings we scheduled and the problems noticed during them. We communicated very little between each other on our projects with most of our communication being limited to once every week or so with a 1-2 hour long discord call discussing current progress and future plans. This caused issues halfway through the semester as progress wasn't actually being made in some aspects and getting in contact with people outside that one meeting proved to be challenging. In the end it became apparent communication and accurate reporting was a big issue with progressing this project and is definitely something we all should work on improving as we continue onto different paths.

## Conclusion
We had a successful semester none the less even with the challenges occurred. We had clear goals at the beginning of the semester and once we realized we weren't going to be able to achieve everything we thought we initial could we scaled back the project and delivered a good mock-up of the Zeus game and its capabilities it could offer. This mock-up is a great way to show off what what is initial thought of and is capable of us, with the time we had to do the project we demonstrated what we could do with more time if we had it. Zeus could become a great game with more time put into it.

### Major Challenges Encountered
We had a couple of major problems encountered during the lifespan of the project. The first big one was the actually development of the game and what we desired it to be and how it would function. We spent an extra 2 weeks just devolving the concepts and finite details of what this project actually be. Our second major problem encountered was diving down into and understanding SFML. Being it not a game engine we spent a lot of time of just understanding the code and then a lot of time initial setting up the project to be functional. Another major problem encountered was availability of individuals. During the semester each team member seemed to have a sprint where they were not available to do work to help with the project(Except Alex), which resulted in make-up work being needed to be done the following sprint. Lastly we faced a problem when connecting each others code with one another. When we initial designed our individual code we didn't take the fact of merging with one another the hardships that detailed that entailed and were bogged down trying to merge one another code. 

### Future Work
Currently Zeus is unfinished, in it's current state it's main purpose would be to simplify the clutter of papers used to traditionally play D&D and provide a way to quickly resolve combat scenarios in any campaign. Future work could include finishing up a couple of the core features still required like world generation and interaction between player and world however, a potential better route would be take extra time and learn to use an existing engine and transfer existing work over to make it flow better and clean up some of the issues we experienced, mainly UI creation was rather abysmal and forced.

### Keys to Success
We believe a big reason we didn't achieve what we wanted was communication, we have all taken courses at GVSU that gave us the knowledge to push and progress this project but we never fully committed on any one idea and development was halted by mismatched ideas and issues requiring others to finish what they were working on before they could be worked.