<h1>Final Report</h1>
Prepared by: Kyle F., Sean G., Alex C., and Hayden T.<br>

<h2>Abstract</h2>
Project Zeus is a special take on your traditional role-playing video game. The user has the option to create their own items, characters, move sets, quests, and over world map. This greatly differs from the more traditional single path that most role-playing games encapsulate. Modeled after the famed game of Dungeons & Dragons, Project Zeus wants to give you a customized adventuring experience.  

The major complements of the game is players to connect with one another via a network and join all in one collective world. In this world the Zeus(GM) will control ever aspect of this game. From the initial world map and design, to custom items, custom NPC, and even custom monsters. All of this is easily adjustable an created by GM during and prior to game play. Most modification and adjustments can be done on the fly and not having to stop the game and restart it. 

The combat system in the game will be turn-based strategy similar to Pokemon and final fantasy with the players able to chose to attack, use an item, or flee. While the Zeus will control the monsters and what attacks they will do and what these attacks can do. This Combat will be highly interactive with minor graphics and text chat displaying what is going on and effects of such maneuvers. 

<h2>Introduction</h2>
We intend project Zeus to be a live game designer based on aspects of Dungeons & Dragons and Arma 3’s Zeus gamemode. The end goal is to represent a game with the flexibility of the original pen and paper D&D but provide players with an easy to use and expandable platform to continue the game wherever and whenever they want.

For character creation we intended the user to adjust the players name, HP, and mana and icon.

For quests they can adjust name, goal, and reward.

For items, they can adjust type of item, which then effects its stat dependent on what type it is. 
Weapon has a damage value.
Equitable has effect or defense value. 
Consumable has a 1 time use effect.
Others can be quest items and have no effects other than name and description. 

Map creation from the Zeus can add in many different tiles from trees, bushes, towns, to dungeons. 
They can adjust this on the fly or pre-game.

Monster editor is done by Zeus who can use pre-made ones or create their own. They can adjust their speed, mana, hp and attacks. 

<h2>Zeus</h2>
When playing Dungeon and Dragons you have to spend a lot of time to set up the game, get a hold of the books needed to play, plan out the adventure, and schedule a time and place to play the game. All of these challenges result in not as many people playing Dungeon and Dragons as much nowadays. People desire a solution that involves very little time set up and can be saved and played again very fast and easily over the internet. 

Currently at the moment the only solution that is remotely playable for Dungeon and Dragons online is a site called Roll 20. This solution allows you to play the normal version of Dungeon and Dragons online and works remarkable well. This solution thought doesn't solve the innate problems that come with the game of Dungeon and Dragons like long set up time and needed of material. 

Project Zeus hoped to tackle these issues by being a game that takes most of its characteristics from Dungeon and Dragons and makes it a game that can be played any time any where. With no setup truly needed and ability to restart and replay at a moments notice. The customization options should be endless with each playtime a different and fun experience.

What we finished up making is a base model of the game that demonstrates the concepts and designs we hoped to implement but it fails to be a complete game. In the following paragraphs ill demonstrate the features we added and what they are capable of doing and show they can effect the game. 

<h3>Player</h3>
When players join they have to create a character. They can easily navigate the screens to reach player create screen. Once there they are are prompted to create a character. They are asked for the players name, a name for the character, health stats, and mana. All of these are saved via basis c++ storage containers and the page is setup in a SFML format. With when it is saved it is shared across the bandwidth and is accessible by other characters to see but with only the person who created it the ability to edit( Zeus can edit other characters). 

<h3>Map</h3>
The map is automatically generated but has the ability for the Zeus to edit as freely. When it is generated it has a two layer effect. The first layer acts as a base foundation and style of block. These are like grass, mountains, hills, trees, lakes, and out of bounds. These are the base foundations of the map and help decide what the next layer will do to effect it. When the second layer is added onto of the first one it can either enhance it or add a feature to it. The first one changes it up accordingly like chopped won tress instead, snowy mountains, a double hill instead of singular, heavy grass lands, or shore line. To add on top of features would be like adding towns, cave entrances, flowers, a moat. These help enhance the world and make it look more realistic and not just grass for ever tile.

<h3>Items</h3>
There are four different types of items you can create. 
Weapons- are items used by players to attack creatures. There are a range of them. The stats they take in are damage and pierce damage. So some items are better against armor while other are more hack and slash. They have basic stats of name and damage values in each field
Consumable- Are one time use items that can be used once to either enhance your player when searching through the world or help you during a combat. These can heal you, make you perform a specific attack, and do a variety of other things. 
Equitable- are items that can be worn by players to help enhance their players, by adding more mana, or hp, or buffing their defense. Each player can only have 1 item equipped to them. 
Other- These items are more quest dependent items or items needed for mission. Such as a delivery. These can also be notes or information that is given to them in form of a note. 
All four have different attributes but share overly layout of setting them up and creating them. 

<h3>Quest</h3>
Quests are created by Zeus and added to the campaign to act more like notes at the current moment than have actually game play functionality.  It has 3 category to be filled in when created by Zeus name, end goal, and reward. They are all stored as strings and can be accessed by the Zeus and players to see when in the game. They can be edited to adjust accordingly and add more than 1 quest to have at a time.  

<h3>Combat</h3>
The combat system in our game is functionality where encounters can occur in the over world but can be demonstrated via a side menu to see it is set up and its functionality. The combat system is done by each person having a random speed modifier added to determine who goes first. After this modifier is added and turn order is decided each person goes in their order. 

For players they have a couple different options to do for each action on their turn. They have attack which allows them to deal damage to a monster. Use an item that will have a 1 time effect to help in combat. Flee try to run away from the counter. Brace a bonus to your defense to tank hits better. Monsters have a range of attacks that can deal damage. The Zeus controls what options the monster does. 

<h3>Multiplayer</h3>
The multiplayer of the game is set up by the host where each other player will join and connect with them. They will need the basic information of a port and ip to connect to the host. Once connected all new information will be sent to the host which then will be sent out to all the remaining players. This being map updates to new items to notes.

<h3>Zeus</h3>
 Zeus is the controller of the world. He gets to adjust map tiles. Add different features and dungeons. He can create and edit monsters on the fly. He can even adjust players as well. Pretty much the Zeus can edit anything that was created by the game and can also creature anything as well. 

<h2>Areas of Technical Growth</h2>

### Kyle <br>

### Sean <br>

### Alex <br> 

### Hayden <br> 
At the beginning of the semester I had only and introductory idea into SFML being I used it a little bit in CIS 367. After working with SFML for a whole semester I have gotten a lot better of a hold on the concepts and fundamental ideas of what SFML is made for. I have gotten a much better appreciation for why people use game engines instead of trying to create their own. 

Working in C++ was another fun endeavor for I have had a lot of experience with C++ through my time at GV but nothing can truly prepare for a whole project written in it. I faced new issues that I didn't even know existed and had to spend time researching and talking with other to figure out issues. My understanding and knowledge of C++ grew a lot threw the semester as well. 

<h2>Software Engineering Code of Ethics and Professional Practice</h2>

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

<h2>Teamwork Reflection</h2>
We had meetings as they were needed and schedules permitted. A lot of our communication came from the meetings we scheduled and the problems noticed during them. We communicated fairly often via text, discord and slack.With this communication we were able to diagnose problems and look into solutions for issues. In the end we could have still used better communication and better commenting to help with merging each others code with one another. We spent a good portion of the project just focusing on combining one another code.

<h2>Conclusion</h2><br>
We had a successful semester none the less even with the challenges occurred. We had clear goals at the beginning of the semester and once we realized we weren't going to be able to achieve everything we thought we initial could we scaled back the project and delivered a good mock-up of the Zeus game and its capabilities it could offer. This mock-up is a great way to show off what what is initial thought of and is capable of us, with the time we had to do the project we demonstrated what we could do with more time if we had it. Zeus could become a great game with more time put into it.
<br>

### Major Challenges Encountered
We had a couple of major problems encountered during the lifespan of the project. The first big one was the actually development of the game and what we desired it to be and how it would function. We spent an extra 2 weeks just devolving the concepts and finite details of what this project actually be. Our second major problem encountered was diving down into and understanding SFML. Being it not a game engine we spent a lot of time of just understanding the code and then a lot of time initial setting up the project to be functional. Another major problem encountered was availability of individuals. During the semester each team member seemed to have a sprint where they were not available to do work to help with the project(Except Alex), which resulted in make-up work being needed to be done the following sprint. Lastly we faced a problem when connecting each others code with one another. When we initial designed our individual code we didn't take the fact of merging with one another the hardships that detailed that entailed and were bogged down trying to merge one another code. 

### Future Work
Currently the Zeus game is not-complete and would benefit from more time spent into it to complete it. Some of the functionality and capabilities are limited or having some minor bugs. Currently at the moment no team member has decided to take the project and make it to anything more but it has been discussed with Kyle and Alex expressing interest in possible extending this project and seeing what they could achieve with it. 

### Keys to Success<br>
Our team feels that the current curriculum at Grand Valley, provided us with everything we needed to accomplish our capstone objects. We'd like to especially recognize the availability of, and encouragement from the faculty as a major contributing component of our success. Specifically Hans Dulimarta and his course of CIS 367 of introducing us to Computer Graphics and SFML. We could have done better with a little bit more communication and maybe doing weekly calls instead of bi-weekly. In the end we felt are deliverable is appropriate for the time we had to complete. One suggestion could be more focus on communication and the need of it in the professional world. 
