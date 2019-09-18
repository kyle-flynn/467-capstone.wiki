 <h1>Team Open</h1>
Sean G., Kyle F., Alex C., Hayden T.
<h2>Overview</h2>
<p>We plan to create a live D&D game to allow players to create detailed environments, stories and characters with as much ease as if they were playing the usual pen and paper version. It’s based off the concepts behind Arma 3 Zeus with one major change, everything is modular and the dungeon master has complete control over the world and events. We think that by using a modular coding style we can allow players to create and expand on their story by creating user assets and share them across clients and by creating a robust world generator that players will be enticed to swap from pen and paper.</p>

<h2>Languages</h2>
<p>C++, Lua/Python, JSON</p>

<h2>Frameworks, Libraries, and APIs</h2>
<p>SFML - Open source game library</p>

<h2>Code Repository Organization</h2>
<p>With our code being hosted on GitHub, we are able to utilize branch protection and code review tooling. The ‘master’ branch will be considered the working branch in which code could be pulled at any time and build correctly for a release. New features, bugs, and testing will be done in different branches such as feature/mob-ai, or test/environment. Since this project will be done using Microsoft Visual Studio, only files pertinent to the IDE will be contained within the repository. Once code is ready to be merged into master, it must be reviewed by at least one other member of the group and be free of merge conflicts.</p>
![Repository Structure]link here

<h2>Preliminary Database Structure</h2>
<p>We’ll need several databases for items, skills, races, and classes. Since the goal of our project is to be dynamic and modular, we are deciding to use JSON files as our main storage mechanism. TODO</p>


<h2>System Organization</h2>
<p>Each client will connect to one host to start and share information through that host until a dungeon master has been picked. Afterwards during gameplay all updates/requests will be checked first by the DM’s client to make sure it’s feasible and from their sent across the network to all other clients at once. There will be no back-end server managing the connection and we hope to make use of UDP multicasting to reduce time between updates and save bandwidth.</p>

<h2>Development</h2>
<p>The project is going to be developed using Visual Studio 2019 in C++. Development will be based off principle of master branch always working and branching off for each feature, update, or fix. Testing will be done individually for small features and as a group for larger features or to ensure stability across network.</p>

<h2>Non-Trivial Requirements</h2>
<h3>World Generation</h3>
<p>We plan on having the world be a mix of random generation as well as being customizable by the dungeon master either before during gameplay or live while others are playing. For this we are going to need to design a system that doesn’t use a standard seed based generation since the DM can change anything at any time, but also needs to be small in size as sharing an entire world each update would fail once worlds reached a certain size due to network bandwidth. Our current plan is a 2D array with values referencing pre-cached tile “plates” that represent a much larger size (1 pixel to 16,384 pixels).</p>

<h3>Synchronization</h3>
<p>Since anything can change on any client we need a system to ensure everyone’s data is shared across all clients and is accurate to ensure no one can cheat and because we’re not using a game engine with built in anti-cheat we need to create a method to solve this. As it stands we plan on having the dungeon master’s client be considered as master, even if they aren’t the original host, and everyone else will need to match data to the DM. Similar to the world generation we can’t just send over all the data the DM has but instead will need to work out a way to sync just the data important to the current action whether its combat stats, equipment, currency, or quest progress.</p>

<h3>Storyline Generation</h3>
<p>Even though D&D isn’t usually played solo or in a group of 3 or less we want to have the option for the dungeon master to create side quests instantly without setup on their end. We want to have a system to generate small quests to fill gaps during larger storylines and provide an option for players to advance their progress before continuing further into the world.

<h2>WireFrames</h2>
<a href="https://github.com/kyle-flynn/467-capstone/blob/master/Wire%20Frame.pptx">WireFrame Link</a>

<h2>Division of Labor</h2>
<p>Division of labor is still being assessed with the challenges of different level of experience with this style of code. Mainly we will have Kyle and one other programmer doing the code to get the game setup and fundamentally working. While the other 3 of us slowly start helping with side add ons and eventually working towards helping kyle as our mastery of the code increases over time. 
</p>
<h2> Work Policies</h2>
<p>We are utilizing individual local environments for development and testing. We are in frequent contact via Slack, group text, discord, and email to ensure that the lines of communication are open. As previously shown we are working from and merging into the master branch with one reviewer each time before something can be sent over.. Everything else is very fluid, and we are adapting to the challenges as they're presented.</p>

<h2>Test Plan</h2>
<p>Our plan for testing is every minor feature update to test for full functionality of that feature with targeted tests by at least 2 members before merging to master. Every major feature update we’ll test the system as a whole using targeted tests as well as playing from start to feature implementation when possible. For a feature to be considered ready for a merge to master tests have to return at least 90% code coverage from all tests not including error handling.</p>

<h2>Deliverables and Milestones</h2>

<a href="https://docs.google.com/presentation/d/1aEUAcWQMROOs27GKY87vqqQ0re6nds5byNdU6KJQdBk/edit#slide=id.p">Presentation Link</a>

### Sprint 1<Br>
Character creation basics working, no menu
Minimap generation functionality, no DM customization
World Generation functioning, no plates, no user customization
Player/AI movement
Overworld to instance transition
### Sprint 2<Br>
Dungeon/Cave Generation
Basic Combat
Randomized Character Creation
Zeus Player Hud/Menu
### Sprint 3<Br>
Detailed Combat System
Basic Storytelling AI
User Asset sharing

