# Do the following before the first day of class

1.  [Join the Slack](https://join.slack.com/t/intermediategamedev18/shared_invite/enQtMzAxOTkzOTQ0Mzc0LTVkNDA3YTU4YmJkZTFiNTU0OWM4N2Y5YjViYzBmYzI4NGJmZjE1MjNmZjM4OTZkOTEwNDQ3NjdmNWQwZWQzNjU)
  - Use your @nyu.edu email address to sign up
  - I will use this for class communications
  - [Download the desktop or mobile client](https://slack.com/downloads)

2. [Download Unity](https://store.unity.com/download?ref=personal)
  - You should be using version `2017.3`

3. [Create a JetBrains student account](https://www.jetbrains.com/student/)
  - Make sure to sign up using your @nyu.edu email

4. [Download JetBrains Rider](https://www.jetbrains.com/rider/)
  - You should be using version `2017.3`

5. [Download SourceTree](https://www.sourcetreeapp.com)
 - You will need to make an account
 - Connect your GitHub account after you install the app

6. Make a GitHub account
 - Star this repository

7. Make an [Itch.io](Itch.io) account


***


# RESOURCES
## Quick Info
- [Unity cheat sheet](http://radiatoryang.github.io/unity-cheat-sheet/) by Robert Yang and Ramsey Nasser
- [Catlike Coding](http://catlikecoding.com/unity/tutorials/)
- [P4Merge](https://www.perforce.com/downloads/visual-merge-tool)

## References
- [Unity Documentation](http://docs.unity3d.com/Manual/index.html)
- [MSDN C# Reference](https://msdn.microsoft.com/en-us/library/618ayhy6.aspx)
- [The Nature of Code](http://natureofcode.com/book/) - Uses [Processing](http://processing.org) and Java, but the code is simple enough to transcribe to C# easily. [Chapter 1 - Vectors](http://natureofcode.com/book/chapter-1-vectors/) is a very good introduction to vectors and linear algebra in a programming context.
- [Game Programming Patterns](http://gameprogrammingpatterns.com) - Most of the content in this book is too specific and beyond the scope of this class, but I add it here if you're curious.

## Community Answers
- [Unity Answers](http://answers.unity3d.com)
- [Stack Overflow](http://stackoverflow.com)

- class Slack https://nyuintermediatesp2017.slack.com

### GIT COLLABORATION PROCESS

1. Commit and push your work on [your branch]
2. Right-click on your remote in the left sidebar, select "Fetch"
3. Right-click on [REMOTE]/master, select "Merge [REMOTE]/master into [your branch]"
4. Merge Conflicts may appear! Click on the merge conflicts and resolve them... you usually need to pick between the version in [your branch] or the version on [remote/master].
5. Make sure the merge-commit is finished, and then push [your branch]
6. Create a new Pull Request on GitHub.com
7. Ask a group member to review your PR. NEVER APPROVE YOUR OWN PR!!!

<!--
### HOW TO EXPORT WEBGL, UPLOAD YOUR GAME TO ITCH.IO, AND TURN IN PROJECTS
0. install Unity, MAKE SURE YOU CHECKBOXED "WebGL Build Support" IN THE INSTALLER! [it looks like this image](https://static1.squarespace.com/static/54a80d12e4b03ccd2a07ba13/t/56ae9001be7b96d398624585/1454280730161/?format=750w)
1. in Unity, switch to WebGL build target, and click "Build" (if WebGL is not enabled, re-install Unity and make sure to also install the WebGL module during installation)
2. in Windows Explorer or OSX Finder, ZIP the entire folder that Unity produces..... on Windows, right-click on folder and select "Send To >> Compressed Folder"... on Mac OSX, right-click on folder and select "Compress Items"
3. on itch.io, create a new game; select "HTML" format; upload the ZIP file; change dimensions to 1000 x 800; click "Save" at bottom;
4. on itch.io, click "view page" or browse to your game's actual page; verify it works
5. ... then copy the "Secret Link" URL at the top and paste it into the wiki for homework (or, set your game to "Public")
-->

***
HOMEWORK GOES BELOW HERE
***

## FINAL PROJECT DELIVERABLE due one week after last day of class (May 11)

### INDIVIDUAL: personal post-mortem, DM to me via Slack
- give specific examples of a 3D asset task, a code task, and a design task you did on the project
- write 1 paragraph: 
	- did you do what you set out to do? 
	- what did you expect, and what surprised you? 
	- when you had conflicts or project-planning problems or confusion, why do you think that happened? (don't just say "___ is a jerk and I was right"... in life, you'll have to work with all kinds of jerks, and you'll have to defuse the situation anyway)

### GROUP: public webpage with playable game, send me a URL
- make a publicly-accessible webpage on itch.io with:
    - name of your game
	- short 1 paragraph description: what is this game? what do we do in it? what was interesting about this meme / aspect of internet culture?
	- short 1 paragraph process: what was easy to do, what was hard to do? what systems in unity do you rely upon?
	- 3 screenshots (1280x720 or higher resolution)
	- link to 1-2 minute YouTube video (record your game using OBS https://obsproject.com/)
	- group member names, credits
	- at least one contact e-mail address / twitter / personal site URL
- WebGL build
- bonus: PC and OSX standalone downloadable builds, in ZIP files

***

# WEEK 11 HOMEWORK: due 4/18
- PLAYTEST ON TUESDAY!!! NO EXCUSES!!!!!!!! 👍👍👍👍👍
- update your Github Project task cards!!!
- if you don't update them, I will be upset!!!
- if you want to show in the end-of-year show, SLACK-DM me your info

***

# WEEK 10 HOMEWORK, due 4/11
- did you have a kinda-together prototype ready on Thursday 4/6?... if you didn't, you should be kind of worried
- have a working "integrated systems" prototype ready for playtest on Thursday 4/13

***

# WEEK 9 HOMEWORK, due 4/4
- identify 4 directions / systems / features... **assign task cards on your GitHub repo's "Projects" tab!**
- prototype your task in Unity... **WORK ONLY ON YOUR PERSONAL BRANCH, DO NOT WORK ON "MASTER" BRANCH**
- one way to think of your prototyping directions:
    - look and feel (how do users interact with it?) (e.g. player movement, controls, UI)
    - role (why would users use it? what's the point?) (e.g. game design, level design, user experience)
    - implementation (does this even work?) (e.g. tech demos, isolated game systems, stress test, etc)
- **no WebGL build required this week**

# FINAL PROJECT BRIEF:
- in groups of 4, make a short 1 or 2 player WebGL game about **an internet meme / aspect of internet culture**
    - uses 3D assets
    - keyboard and/or mouse only
    - designed for public consumption
    - 2-5 minutes per playthrough (keep it small and short)
- the meme must be school-appropriate, real, not-fascist, and, uh, "good" ("dank")
- your game design should engage with the essence of the meme / what ___ means in internet culture

***

# WEEK 8 HOMEWORK, due 3/28
- code from class: https://github.com/radiatoryang/spring2017_intermediate/tree/master/week08_instantiation/Assets/scripts
### PROC GEN TECH DEMO LAB: https://github.com/radiatoryang/spring2017_intermediate/wiki/WEEK-08-LAB:-Vlambeer-style-proc-gen
### JOURNAL 08: https://github.com/radiatoryang/spring2017_intermediate/wiki/WEEK-08-JOURNAL:-what-do-prototypes-prototype%3F
***
add links to GitHub repos + WebGL tech demos below here:
***


***

# MIDTERM DELIVERABLE, due Monday, March 13th
- (functional!!!) WebGL player!!
- have a title screen + list instructions + tell us the goal of the game? we should be able to play the game from start to finish without many questions
- 3 paragraph writeup should be on your WebGL page... "post-partrum" / post-mortems
	- 1: what the game is? what's the concept?
	- 2: what were your problems/successes during development? what were your solutions or workarounds, if any?
	- 3: if you had more time, what else would you do? how would you take this project further?
- link to an updated GitHub repository

***
add links to your midterm pages below here (+ link to your github repo)
***

***

# WEEK 6 HOMEWORK

### iterate on your midterm project
- start some kind of art pass, art-pass gameplay critical objects first
- your game should be, like, super playable for Tuesday
	- we should be able to reach an outcome
	- controls should be clear (maybe add instructions?)
	- someone should be able to successfully play with you being there, telling them how to play
- it's OK to cut features / mechanics!! MAKE YOUR LIFE EASIER!!
- test-build out to WebGL and see if your game works in WebGL?

***
***

# WEEK 5 HOMEWORK, due Feb 28

## iterate on your midterm project
- playtest on Tuesday
- needs to be lose-able and/or winnable, "completely playable from start to end"
- yes, your game must have some sort of outcome and/or ending
- make sure most of your game is functioning! this week we'll start thinking about the art pass

## download and install Substance Painter for next week (you get a free license with your nyu.edu) https://www.allegorithmic.com/products/substance-painter


***
***

# WEEK 4 homework, due Feb 21
- prototype your midterm project, have progress to show... next Thursday, we will do playtests

***
add links to your github midterm repos below
***


***

# MIDTERM PROJECT
- individually, make a short small 2-5 minute AUTOBIOGRAPHICAL game
- banned things: military, comics, anime, fantasy, sci-fi, no licensed IP
- character-based game (move a character around in a world)
- in Maya: 
    - make 1+ "player character assets"
    - make 1+ "environment assets"
    - make 1+ "gameplay objects / powerup"
- code most of it yourself, don't use Unity Standard Assets
- regularly update your GitHub repo throughout development
- must use keyboard and/or mouse, must build out to WebGL


***
***

# WEEK 3 HOMEWORK, due Feb 14

## read 10PRINT ch. 25 "Ports" https://github.com/radiatoryang/spring2017_intermediate/wiki/Week-03-journal,-10PRINT-ch-25

## develop: a Rube Goldberg machine
- 7+ phases (i.e. 7 dominos = 1 phase)
- model at least 4 things in Maya, and use Mesh Colliders on them (e.g. model a funnel, or a pipe, or a curved ramp, etc)
- include school-appropriate background music (but OK GO music is banned)
- no default Unity colors (no white cubes plz)
- let the player start it by pressing SPACE (e.g. press space to open a door, that lets a ball drop down...)
- have some kind of "finale" / "finish" using physics triggers to detect when something falls into place, e.g. ball falls into a basket and makes the text "THE END" appear... [video tutorial on triggers](https://unity3d.com/learn/tutorials/topics/physics/colliders-triggers)
- re: the camera, choose an implementation:
     - (simple) use 1 static unmoving camera that's zoomed out all the way, and can see everything happen, no code
     - (moderate) use a sequence of cameras, and use code to enable / disable cameras based on the Time.time or triggers
     - (complex) choreograph camera(s) to move / rotate at certain times based on Time.time or triggers
- an example: https://rahuljoshi.itch.io/rube-goldberg?secret=vU4FXNUHOUihZR0fQQm5tJMGc

## download and install GitKraken... we will learn about it next week


***
add links to Goldberg WebGL players below here:

***


















***

# REMINDER: download, install, and activate Maya 2017 before class on Thursday

# WEEK 2 HOMEWORK, due Feb 7

## journal 02: read 10PRINT ch. 10 "Introduction" https://github.com/radiatoryang/spring2017_intermediate/wiki/Week-02-journal,-10PRINT-ch.-10

## develop: a 2-5 minute "treasure hunt" game
- short game about exploring a space, finding landmarks / clues, culminating in a "treasure"
- camera perspective can be 2.5D "top down" / or a "third person" mode, up to you? also, you can write camera code, OR you can just parent the camera to your player object, it's up to you

1. take 1-2 minutes to briefly sketch the entire game world... a little bit of planning will save you a lot of time
2. prototype the world in the Unity editor... roughly place landmarks / obstacles / game objects, for now just use colored cubes
3. code, test, and integrate the following systems:
    - a simple character controller that lets us move around using WASD / ArrowKeys
    - a hint system that measures the distance / player position, and offers appropriate on-screen text clues, for example:
         <pre>if ( Vector3.Distance(player.position, palmTree.position) > 10f ) { uiText.text = "go West until the palm tree!"; }
         else if ( player.position.z < -30f ) { uiText.text = "you went too far south!"; }</pre>
    - a treasure script that lets us press [SPACE] near the treasure to win, with text that says "press [SPACE] to pick up treasure"... and then text changes to "you win!" after we pick up the treasure
4. when you are done prototyping with cubes/spheres, do an "art pass" and model these assets in Maya + integrate in-game
    - player model (could be a pirate ship? a person hunting for treasure? a UFO looking for cows to abduct?)
    - 4+ unique landmark models (a shipwreck? a duck-shaped rock? a palm tree? a giant floating apple? be as weird as you want, just as long as it's not too simple and not too complex and you made it yourself in Maya)
    - the treasure object
- NOTE: when you replace art assets in-game, just parent the Maya models to your prototype objects, and turn off the placeholders... e.g. if you had a capsule character controller, drag your new Maya character onto the player object, then turn off the capsule's mesh renderer... there, done! do NOT remake the entire object from scratch!
- example from last semester: https://livicole.itch.io/treasurehunt

***
add links to treasure hunt WebGL players below here:

***



***
week 1
***

# WEEK 1 HOMEWORK, due Jan 31
### complete handout "Intro to Code 4+5" (you'll get this in lab on Thurs)
### journal 01: "the door problem", read and write a short response https://github.com/radiatoryang/spring2017_intermediate/wiki/Week-01,-The-Door-Problem
### make a "poetic landscape"
- using the Unity Terrain tool, make a landscape ([Unity manual + guide here](https://docs.unity3d.com/Manual/terrain-UsingTerrains.html))
- add fog (check the bottom of the ["Lighting" tab in Unity](http://docs.unity3d.com/Manual/GlobalIllumination.html) )
- make a custom skybox [video tutorial HERE](https://www.youtube.com/watch?v=QT-6u6NLaus)
- add custom music (school-appropriate) [video tutorial HERE](https://www.youtube.com/watch?v=OvM5kW8PdGo)
- import a custom font (www.dafont.com) (http://docs.unity3d.com/Manual/class-Font.html)
- compose or paste a fitting poem or lyrics (cite the author if you didn't write it) using UI Text objects (http://docs.unity3d.com/Manual/script-Text.html)
- static camera ONLY! no player controllers or input allowed
- EXAMPLE: https://avvids.itch.io/poetic-landscape

***
UPLOAD A WEBGL PLAYER ONTO ITCH.IO AND LINK TO IT BELOW!
***