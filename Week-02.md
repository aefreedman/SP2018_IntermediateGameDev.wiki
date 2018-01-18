# REMINDER: download, install, and activate Maya 2017 before class on Thursday

# WEEK 2 HOMEWORK, due Feb 7

### read 10PRINT ch. 10 "Introduction" (PDF available at 10print.org) and answer the following in ~100 words:

- what is the difference between software studies and platform studies? is this relevant to game development? why or why not?
- what is the function of the "10" in the 10PRINT code, why is it there? why do you think we DO NOT use similar practices today?
- summarize briefly how the 10PRINT line of code works, in 1-2 sentences. what does the "1" in the RND function do? why is the number 205.5 in there?

***
add your ~100 word response below; don't forget to SIGN YOUR NAME
***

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
